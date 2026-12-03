# racmaas LLM platform — architecture review, defect register, and remediation plan

Status: observed 2026-12-03. Cluster `ocp-rac-maas` (`rs-dfw3`). infra01 is out
of scope. Evidence: `evidence/runs/racmaas-llm-architecture-20261203.json`.

This document answers three questions in order:

1. **What is actually built** — layer by layer, from node firmware to the published
   HTTP surface.
2. **What is wrong with it** — a numbered register, each item tied to an observation.
3. **What to change first** — ordered by value delivered per unit of risk taken.

It does not revisit lab-seat placement. That answer is settled and recorded in
`docs/racmaas-venue-utilization-20261203.md`: racmaas is a product inference
backend, not a lab host.

See also `docs/racmaas-jira-backlog-20261203.md` — the same findings split into
epics and stories with acceptance criteria, for tracking.

---

## 1. Verdict in one page

The cluster has good raw ingredients — 24 Gaudi 3 devices, 2,363 cores, a working
KServe/vLLM stack, and a labelled and operating accelerator driver chain. It is not
a weak cluster. It is an **unmanaged** one.

Five facts describe almost every defect below:

| Fact | Consequence |
|---|---|
| **No LLM object is managed by GitOps.** 24 Argo Applications exist; none targets `llm-hosting`, `maas-rhdp-dev`, `fleet-llm-d`, or `habana-ai`. Objects carry `last-applied-configuration`. | No drift detection, no rollback, no review, no reproducibility. Every fix is a hand edit. |
| **256 of 524 reserved cores in `llm-hosting` belong to one dormant benchmark** (`qwen3-14b-xeon-bench`, 4 × 64c, 5 millicores used, 0 requests served). | 44% of all cluster CPU requests buy nothing. |
| **The authenticated path is not the traffic path.** LiteLLM (`maas-rhdp-dev`) has keys, spend tracking, routing and 10 model names; 55,457 daily completions bypass it entirely over unauthenticated, IP-whitelisted routes. | No caller can be named, sized, charged, rate-limited or deprecated. |
| **All accelerator capacity is static.** Every live InferenceService is `min == max`; HPAs target CPU 60–80%, which says nothing about inference. | 22 of 24 devices idle beside 2 that carry the load, and nothing can move. |
| **Storage is a hard wall.** One StorageClass (`local-sc`, `no-provisioner`), 30 node-pinned PVs. Six predictors put weights on `emptyDir`. | Every restart re-downloads the model; no stateful workload is possible. |

The good news is that the highest-value actions are also the least risky. Three of
the top five are reversible in a single command, and the largest single win requires
no code change at all.

---

## 2. What this platform is for

State it once, because several defects exist only because the purpose was implicit:

> **racmaas is a product inference backend plus a batch compute pool.** It serves
> the public MaaS and its downstream products. It is not a lab host, and lab
> volume will never be the lever that raises its utilization.

Demand confirms this: ~38 requests/minute, flat around the clock, no diurnal
curve, 76% of it on two models. That is a pipeline, not people. Utilization must
therefore come from **allocation shape, elasticity, and batched work** — not from
finding more interactive users.

---

## 3. Architecture as built

### 3.1 Physical and platform layer

| | |
|---|---|
| Topology | 12 nodes: 3 control plane, 6 CPU workers, 3 accelerator workers |
| Provisioning | **UPI bare metal.** No Machines, no MachineSets, no ClusterAutoscaler |
| OpenShift | 4.18.36 |
| Allocatable (workers) | 2,363.5 cores · 9.17 TiB · 2,250 pods |
| CPU workers (01–06) | 255.5 cores · ~502 GiB each; no accelerators |
| Gaudi workers (07, 08) | 287.5 cores · 2.15 TiB · 8 × Gaudi 3 each (Supermicro SYS-822GA-NGR3) |
| Gaudi worker (09) | 255.5 cores · 1.96 TiB · 8 × Gaudi 3 (Dell XE9680) |
| Accelerators | 24 × `habana.ai/gaudi` (GAUDI3, device id 1060) |
| Node taints | **None on any node.** Gaudi nodes are labelled `node-role.kubernetes.io/gaudi` but not tainted |

UPI with no autoscaler is a deliberate constraint, not a defect. It does mean every
capacity decision is manual, which raises the cost of bad reservations — a point
that becomes important in §5.

### 3.2 Accelerator stack

| Component | Version / state |
|---|---|
| Driver | Habana `1.22.1` (hash `97ec1a4`) |
| Firmware | `hl-gaudi3-1.22.0-fw-61.3.2` (Zephyr) |
| Distro | RHEL 9.4 (`418.94.202603181125-0`) |
| Operator | `habana-ai-operator`, 5 DaemonSets all healthy: `device-plugin` (3/3), `driver` (3/3), `feature-discovery` (9/9), `metric-exporter` (3/3), `runtime` (3/3) |
| Metrics | `habanalabs_utilization`, `_memory_used_bytes`, `_power_mW`, `_temperature_*` scraped into `openshift-user-workload-monitoring` |

This layer is healthy and is the best-instrumented part of the platform. The defects
are above it.

### 3.3 Orchestration and serving control

- **Open Data Hub** `rhods-operator 2.25.13`, with the dashboard running.
- **KServe** in serverless mode (Knative + Istio). `kserve-local-gateway`,
  `knative-local-gateway`, `istio-ingressgateway` all present.
- **Knative** `serverless-operator 1.37.4`. `config-autoscaler` has **no**
  `scale-to-zero-*` or `min-scale` overrides set; `config-deployment`
  `progress-deadline=1200s`, queue-proxy digest-pinned.
- **8 InferenceServices**, all `Ready`, all with `minReplicas == maxReplicas`.
- **Plus 11 plain Deployments** that look like InferenceServices but are not:
  the CPU arms, the Intel/OVMS fleet models, `whisper-proxy`, and the benchmark.
  This matters because plain Deployments get no KServe scaling, no metrics service,
  and no revision history.

### 3.4 Serving runtimes

| Runtime | Used by | Image | Pinned? |
|---|---|---|---|
| `odh-vllm-gaudi-rhel9` | deepseek-r1-14b, microsoft-phi-4 | `@sha256:b5c126e9…` | **yes** |
| `unofficial-gaudi-rhaiis-test:vllm0210` | gpt-oss-120b, qwen36-35b | mutable tag | **no** |
| `vllm-installer-2.9.0` | qwen3-14b (×2), ny-08, ny-09 | one `@sha256:5a98f7dd…`, one `:latest` | **mixed** |
| `vllm-cpu-rhel9` | qwen3-14b-xeon-bench | `@sha256:578e9946…` | yes |
| `llama-cpp-python:latest` | llama-31-70b | mutable tag | **no** |
| `python-311:latest` + runtime `pip install` | granite-2b, granite-8b, granite-4-tiny, phi3-mini, qwen25-3b, whisper-proxy | mutable tag **+ network install at boot** | **no** |
| `fleet-controller:<model>` | 5 Intel/OVMS models | local tag, no ImageStream, registry removed | **no** |
| `whisper-gaudi:latest` | whisper | mutable tag | **no** |

Two different Gaudi vLLM stacks serve the same workload class (`odh-vllm-gaudi`
sha-pinned vs `unofficial-gaudi-rhaiis-test`), which means identical model types
are tuned and debugged on different engines.

### 3.5 Model inventory — declared vs actual

| Advertised name | Backing object | Replicas | Accelerator | Serving? |
|---|---|---|---|---|
| `deepseek-r1-distill-qwen-14b` | InferenceService | 1 | 4 Gaudi | yes |
| `gpt-oss-120b` / `gpt-oss-120b-gaudi` | InferenceService | **0** | 2 (unused) | **no** — declared `min=1` |
| `granite-2b-cpu` | Deployment | 1 | CPU | yes |
| `granite-3.2-8b-instruct` | Deployment (CPU arm) | 1 | CPU, worker03 | yes — 48% of traffic |
| `granite-4.0-h-tiny` | Deployment | 1 | CPU, worker06 | yes |
| `llama-31-70b` | InferenceService | 1 | **CPU** (GGUF Q4_K_M) | yes |
| `microsoft-phi-4` | InferenceService | 1 | 2 Gaudi | yes — 28% of traffic |
| `phi3-mini-cpu` | Deployment | 1 | CPU | yes |
| `qwen25-3b-cpu` | Deployment | 1 | CPU | yes |
| `qwen3-14b` | InferenceService | **2** | 8 Gaudi (TP4 ×2) | yes |
| `qwen3-14b-ny-08` | InferenceService | 1 | 4 Gaudi | yes, **as `qwen3-14b`** |
| `qwen3-14b-ny-09` | InferenceService | 1 | 4 Gaudi | yes, **as `qwen3-14b`** |
| `qwen36-35b-a3b` / `qwen-3.6-36b-a3b-test` | InferenceService | 1 | 2 Gaudi | yes |
| `qwen3-235b` | **nothing** | — | — | **no** — routes dead, LiteLLM entry live |
| `qwen3-4b-instruct-2507-cpu` | **nothing** | — | — | **no** |
| Intel granite 350m / 2b-int8 / 4.1-3b / phi3-mini / qwen25-3b | Deployments | 1 each | CPU | yes, via `fleet-controller` |
| `whisper` | Deployment + proxy | 0 + 1 | — | **no** — proxy up, model down |
| `qwen3-14b-xeon-bench` | Deployment | **4** | CPU | **dormant**, no route |

Three separate catalogues exist and disagree: the public MaaS API returns **20**
model names (11 of them backed by racmaas, §4), the in-cluster LiteLLM 10, and
KServe 8. No layer is the source of truth.

### 3.6 Ingress and routing

```
Internet
   │  (14 whitelisted /32 addresses: 12 Rackspace 72.3.134.84-92 + 72.32.204.38,
   │   4 IBM/AWS 44.253.146.107, 44.232.166.171, 54.69.12.187, 52.89.174.89)
   ▼
OpenShift router (IngressController, 3 replicas, access logging DISABLED)
   │  haproxy.router.openshift.io/ip_whitelist on all 24 routes
   ▼
24 published hosts, two naming conventions, same pods:
   -external  → predictor Service      (20 routes)
   -direct    → *-metrics Service:8080 (queue-proxy port; 4 routes)
   ▼
vLLM / OVMS / llama.cpp / custom python API
```

Characteristics:

- **No authentication.** Authorisation is an IP allowlist applied at the router.
  There is no key, no token, no per-tenant identity on the data plane.
- **No caller visibility.** Ingress SNAT collapses every caller to
  `10.131.4.2` (worker06 OVN masquerade). Router logging is off, so the
  allowlisted source is destroyed at the first hop.
- **Timeout is wrong for LLMs.** 21 of 24 routes inherit HAProxy's **30-second**
  default. Only `gpt-oss-120b-direct` (300s), `qwen3-235b-direct` (300s),
  `llama-31-70b-external` (120s), `qwen3-14b-external` (120s) and
  `qwen36-35b-a3b-external` (120s) override it. Long generations and streaming
  responses are cut at 30s on the rest.
- **Four published hosts have no backend:** `gpt-oss-120b-direct`,
  `qwen3-235b-direct`, `qwen3-235b-external`, `whisper-gaudi`.
- **A second, partially built router exists.** `fleet-llm-d/fleet-controller`
  runs in `--mode=inference` with 5 Intel/OVMS backends. `semantic-router` is
  scaled to 0 and its config references a `qwen3-8b` that is not deployed.

### 3.7 Control plane — LiteMaaS, the path not taken

`maas-rhdp-dev` runs a complete LiteLLM deployment:

| Component | State |
|---|---|
| `litellm` | 5 replicas, 2 cores / 5 GiB requested, ~4.4 GiB used |
| `litellm-postgres-0` | 1 replica, models stored in DB (`STORE_MODEL_IN_DB=True`) |
| `litellm-redis` | 1 replica |
| `litellm-frontend` | 3 replicas |
| `litellm-backend` | 1 replica |
| Models served | 10, with per-key auth and spend tracking |
| SpendLogs (24h) | 1,700 rows at a flat **72/hour**, ~90 tokens each, `requester_ip_address` null on every row |
| Virtual keys | 13 total, **0** with non-zero spend |

Seventy-two rows per hour at ninety tokens is a health loop, not traffic. This stack
has everything the platform needs — keys, aliases, budgets, routing, a UI — and it
carries none of the load. The 55,457 daily completions go around it.

Two of its ten registered models (`qwen3-235b`, `qwen3-4b-instruct-2507-cpu`) have
no backend, and two names are registered more than once (`qwen3-14b` ×4,
`gpt-oss-120b-gaudi` ×3).

### 3.8 Storage

| | |
|---|---|
| StorageClasses | **1** — `local-sc`, provisioner `kubernetes.io/no-provisioner` |
| PersistentVolumes | 30, all node-pinned local volumes |
| PersistentVolumeClaims | 18 |
| Dynamic provisioning | **none** |
| Model weights | `emptyDir` on deepseek, gpt-oss, llama-70b, phi-4, qwen3-14b, ny-09 |

`emptyDir` means the weights are fetched again on every pod start. For a 70B GGUF or
a 120B model that is tens of gigabytes per restart, with no cache and no warm start.
Six predictors are exposed to it, including both of the models that carry 76% of
accelerator traffic.

### 3.9 Observability

| Signal | State |
|---|---|
| vLLM metrics | Exposed and rich — ~351 `vllm:*` lines per InferenceService (queue depth, TTFT, KV cache, throughput) |
| Prometheus | `openshift-user-workload-monitoring`, Thanos available |
| ServiceMonitors | 8, one per InferenceService, plus `habana-ai/metric-exporter` and `bmc-monitoring` |
| Accelerator metrics | `habalanabs_utilization`, memory, power, temperature |
| **Alerting rules** | 55 PrometheusRules cluster-wide. **Zero** for vLLM, KServe, inference latency, error rate, queue depth, or accelerator utilization |
| Router access logs | **disabled** |
| PDBs in `llm-hosting` | **0** |

The platform can see almost everything and alerts on none of it. A node drain takes
the serving tier down with no PodDisruptionBudget to slow it.

### 3.10 Delivery and supply chain

| | |
|---|---|
| GitOps for LLM objects | **none** (24 Argo Applications, all infra/operator scope) |
| Registry | `managementState: Removed`, no default route |
| ImageStreams | none outside `openshift*` / `redhat-ods-*` |
| Tekton / Pipelines | 0 pipelines, 0 runs |
| Image provenance | mutable tags, locally-built `fleet-controller:*`, runtime `pip install` |

This is the root cause that makes every other defect durable: there is no mechanism
that would notice a change, review it, or revert it.

### 3.11 Configuration management — is AAP already doing this?

**It manages racmaas not at all, and wires racmaas into workshops a great deal.**
Those are different things and the distinction matters. Read directly from the
`aap2-prod0` controller database (`automationcontroller`, 281,515 job templates
carrying 12 GB of `extra_vars`):

| | Observed |
|---|---|
| Inventories | 3: `Demo Inventory`, `RHPDS default`, `babylon default` |
| Hosts | **1** (`localhost`) — racmaas is enrolled nowhere |
| Organizations | 3: Default, RHPDS, babylon |
| Job templates | 281,522 (one per run — a job-template-per-launch pattern, not a curated library) |
| Projects | 551, all `agnosticd` forks |
| Templates **named** for the cluster (`rac-maas`/`dfw3`) | **0** |
| Templates whose `extra_vars` reference `apps.ocp-rac-maas` | **38** |
| … of those, the LiteLLM endpoint (`litellm.apps.ocp-rac-maas` `/v1`) | 21 |
| … of those, the LiteMaaS frontend (`litemaas.apps.ocp-rac-maas`) | 17 |
| … of those, a direct or `-external` route | **0** |
| Templates whose `extra_vars` reference public `maas-rhdp.apps.maas` | 98,677 |

Three things follow.

1. **AAP is the RHPDS *environment-provisioning* engine, not a cluster manager.**
   It runs `ansible/main.yml` from `agnosticd` to stand up workshop environments
   and tear them down again — ~2,000 jobs/day. It never enrolls racmaas as a host
   and never applies config to it. Racmaas is a hand-built UPI cluster with no
   Machines, no MachineSets and no autoscaler; it was never an agnosticd target.
2. **"maas" in AAP usually means the opposite of racmaas.** The `maas`-named
   config families — `private-maas`, `private-llmaas`, `rhdp-maas-service` —
   provision *tenant* MaaS demo environments. They are consumers of a MaaS
   endpoint, not operators of this one. A search for "maas" returns 1,402 job
   templates, almost none of which touch `ocp-rac-maas`.
3. **But 38 templates do wire tenants to racmaas, and they wire them correctly.**
   The `maas_sandbox` block in those jobs is:

   ```json
   "maas_sandbox": {"credentials": [{
     "api_base_url": "https://litellm.apps.ocp-rac-maas.rs-dfw3.infra.demo.redhat.com/v1",
     ...
   }]}
   ```

   The 21 LiteLLM-referencing templates come from two families — `openshift-cnv`
   (15: `ocp4-lightspeed-cnv`) and `agd-v2` (6: `rhdp-maas-service`,
   `agentic-ai-openshift-aws`) — across `2026-08-18` → `2026-10-07`. They
   provision onto a **shared base cluster via the OpenShift Sandbox API**, and
   they hand the tenant a **LiteLLM virtual key**, not a direct route.

That third point changes what RAC-09 means. The governed door is not merely
provisioned; it is what AAP *tells tenants to use*. The bypass happens one layer
up, in the quickstart application configs, which hardcode direct routes — for
example `https://qwen3-14b-direct-llm-hosting.apps.ocp-rac-maas.rs-dfw3.infra.demo.redhat.com/v1`
with no key. So:

- **2.3 is not "add authentication".** Keys already exist and are already issued.
  It is "get the applications to use the keys they were given", which is a config
  and documentation problem, not a new capability.
- **The 14 allowlisted callers are most likely the shared base clusters** hosting
  these tenants. 0.2 should confirm that rather than assume it.
- **RAC-01/RAC-02 are still genuinely absent.** There is no automation to adopt
  for *managing* the cluster; AAP's role is downstream of it.

One incidental finding, outside racmaas scope but worth recording: AAP job
`extra_vars` contain plaintext `openshift_cluster_admin_token` and
`bastion_ansible_ssh_pass` values for the environments they provision (12 GB of
them). That is an AAP-side secret-handling question, not a racmaas one.

---

## 4. The request path as observed

The public MaaS catalogue is **not a side dependency of racmaas. It is the main
consumer, and racmaas is most of its product.** Live read of the public catalogue
(`/api/v1/models`, 20 entries) splits cleanly:

| Backend of the public model | Count |
|---|---|
| racmaas `-direct` / `-external` route | **11** |
| local to the public cluster (`*.svc.cluster.local`) | 9 |

Both MaaS hostnames resolve to `44.253.208.56` — one cluster, two ingresses. So the
request path is:

```
   public MaaS product catalogue (maas-rhdp…, 44.253.208.56)
     20 models · 11 of them backed by racmaas
                    │
                    │  https://maas-rhdp.apps.maas.redhatworkshops.io
                    │  model-name translation
                    │  granite-3-2-8b-instruct-cpu → granite-3.2-8b-instruct
                    ▼
   *.apps.ocp-rac-maas.rs-dfw3…  24 routes · 24/24 IP-allowlisted · no key
                    ▼
   vLLM / OVMS / llama.cpp
                    │
                    └── SNAT → 10.131.4.2 (anonymous)
```

The eleven racmaas-backed public models:

| Public model name | racmaas route |
|---|---|
| `granite-3-2-8b-instruct-cpu` | `granite-3-2-8b-instruct-external` |
| `microsoft-phi-4` | `microsoft-phi-4-direct` |
| `deepseek-r1-distill-qwen-14b` | `deepseek-r1-distill-qwen-14b-direct` |
| `openai/deepseek-r1-distill-qwen-14b` | same route, second alias |
| `qwen3-14b` | `qwen3-14b-ny-08-direct` |
| `llama-31-70b-cpu` | `llama-31-70b-external` |
| `qwen36-35b-a3b` | `qwen36-35b-a3b-external` |
| `granite-2b-cpu` | `granite-2b-cpu-external` |
| `granite-4-0-h-tiny-cpu` | `granite-4-0-h-tiny-external` |
| `phi3-mini-cpu` | `phi3-mini-cpu-external` |
| `qwen25-3b-cpu` | `qwen25-3b-cpu-external` |

The other nine (`codellama-7b-instruct`, `Docling`, `granite-3-2-8b-instruct`,
`granite-4-0-h-tiny`, `granite-guardian-3-1-8b`, `Llama-Guard-3-1B`,
`llama-scout-17b`, `nomic-embed-text-v1-5`, `qwen38-27b`) run on the public cluster.
The `-cpu` suffix is the public catalogue's own marker for "this one is remote, on
racmaas", and it is **applied inconsistently**: `granite-3-2-8b-instruct-cpu` is
remote while `granite-3-2-8b-instruct` is local, but `microsoft-phi-4`,
`qwen3-14b` and `qwen36-35b-a3b` are also remote and carry no suffix at all. The
only thing separating two clusters in the catalogue is a naming habit, and it does
not hold across the eleven.

**Allowlisting is real, and it is the whole control.** From `162.231.169.136`
(not on the allowlist) a TLS handshake to a racmaas route completes and the
connection is dropped before any HTTP response; from the same host the flightpath
console route returns 200. The 24 routes carry 14 `/32` entries — five singletons
plus the contiguous block `72.3.134.84`–`72.3.134.92`. So the security model is
"these source addresses, forever, no credential."

**Attribution, proven by controlled burst rather than inference:** 15 requests to
`granite-3-2-8b-instruct-cpu` produced exactly +16 completions on the racmaas
granite predictor (baseline 9 → 25); 15 to `microsoft-phi-4` produced +16 (2 → 18);
controls on `granite-4-0-h-tiny` and non-`-cpu` `granite-3-2-8b-instruct` produced
nothing. The public dashboard labels both models `"Intel Gaudi (rac-maas)"`, so
the relationship is intended — it is simply not recorded on the racmaas side, and
nothing on racmaas enforces or even describes it.

**What this changes about the plan.** RAC-R2 ("who owns the public-MaaS → racmaas
dependency") is not a peripheral ownership question. Eleven of twenty public
product models — including the two that carry 76% of requests — terminate on this
cluster over unauthenticated routes. Consequences:

- **2.3 is a cross-team change, not a local hardening.** Moving those eleven to an
  authenticated door needs the public MaaS owners to hold keys and update
  `apiBase`, or it is a product outage.
- **1.2 is sequenced behind the public catalogue.** `ny-08`'s second
  `--served-model-name` currently makes `qwen3-14b-ny-08-direct` answer to
  `qwen3-14b`. The public catalogue maps `qwen3-14b` → that route. Fixing the flag
  without updating the public mapping breaks a published product model.
- **0.2 is now the highest-information action on the list.** Naming the callers
  tells us whether the 55k/day is the public proxy, DeepField, or something else,
  and whether the allowlist still matches reality.

---

## 5. Allocation map — where the 24 devices went

| Node | Devices | Resident | Workload |
|---|---|---|---|
| worker07 | 8 | `qwen3-14b-predictor` ×2 (TP4 each) | same model, two replicas, same node |
| worker08 | 8 | `microsoft-phi-4` (TP2), `qwen3-14b-ny-08` (TP4), `qwen36-35b-a3b` (TP2) | phi-4 is the only busy one |
| worker09 | 8 | `deepseek-r1-14b` (TP4), `qwen3-14b-ny-09` (TP4) | deepseek ~2.2k req/day |

Consequences:

- **16 of 24 devices serve the qwen3-14b family.** All three are the same 14B model;
  two of them even answer to the same served name. `tensor-parallel-size=4` for a
  14B model is roughly 2–4× over-provisioned.
- **2 of 24 devices carry ~90% of accelerator work** (`microsoft-phi-4`).
- **CPU reservations are equally skewed:**

| Bucket | Cores requested | Actual use |
|---|---|---|
| `qwen3-14b-xeon-bench` (4 replicas) | **256** | **5 millicores** |
| Everything else in `llm-hosting` | 268 | ~34 cores across top 5 pods |
| All other namespaces combined | 52 | low |
| **Cluster total** | **576** | ~24% of allocatable |

The benchmark alone is 44% of all cluster CPU requests and 49% of `llm-hosting`.
It has served no requests and holds `ephemeral-storage: 50Gi` × 4.

**It is waste, not a wall.** Measured per node, the worst CPU-requested node is
worker01 at **38.7%**; worst memory is 33.0%; worst ephemeral-storage is 12.5%.
Nothing is saturated, and the benchmark is not preventing anything from being
scheduled. The problem it represents is that a reservation worth 44% of the cluster
was created by hand, has no quota to check it, and would have sat there forever.
That is RAC-05 and RAC-01, not capacity.

This is the clearest expression of the platform's problem: **capacity is not scarce,
reservation is.** With no autoscaler, nothing reclaims an idle reservation — and
because reservations are unobserved, nothing notices either.

---

## 6. Defect register

Severity: **S1** production risk or blocks the platform goal · **S2** material
inefficiency or correctness issue · **S3** hygiene.

### Governance and delivery

| ID | Sev | Defect | Evidence | Impact |
|---|---|---|---|---|
| RAC-01 | S1 | **No GitOps for any LLM object.** 24 Argo Applications, none targeting `llm-hosting`, `maas-rhdp-dev`, `fleet-llm-d`, `habana-ai`. | `oc get applications -A`; objects carry `last-applied-configuration` | No review, drift detection, or rollback. Every fix is a hand edit and every regression is permanent until noticed. |
| RAC-02 | S1 | **No registry, no pipelines, no ImageStreams.** `managementState: Removed`; 0 pipelines; `fleet-controller:*` tags unresolvable off-node. | registry config, `oc get pipeline -A`, `oc get imagestream -A` | Images are built elsewhere and tagged by hand. Provenance and scanning are impossible. |
| RAC-03 | S1 | **Runtime `pip install` at container start** in 6 workloads (granite-2b, granite-8b, granite-4-tiny, phi3-mini, qwen25-3b, whisper-proxy) and `torch`/`vllm-cpu` in the CPU arm. | Deployment `args` on each | Non-reproducible, egress-dependent, breaks airgap, silent version drift. Same defect class as the backend `dnf upgrade`. |
| RAC-04 | S1 | **Mutable tags on serving images:** `:latest` ×4, `unofficial-gaudi-rhaiis-test:vllm0210` ×2, `llama-cpp-python:latest`, `whisper-gaudi:latest`. | §3.4 | A repush changes behaviour with no manifest diff. |
| RAC-05 | S2 | **No ResourceQuota or LimitRange in `llm-hosting`.** 2 quotas cluster-wide, 0 LimitRanges. | `oc get resourcequota,limitrange -n llm-hosting` | One namespace can starve the cluster; caused by a benchmark, not by demand. |
| RAC-06 | S2 | **No PodDisruptionBudget in `llm-hosting`.** 21 PDBs cluster-wide, 0 here. | `oc get pdb -n llm-hosting` | Any node drain silently removes serving capacity. |

### Control plane and attribution

| ID | Sev | Defect | Evidence | Impact |
|---|---|---|---|---|
| RAC-07 | S1 | **No authentication on the data plane.** 24 routes, IP allowlist only. | route annotations | No per-tenant identity; allowlist is the entire security model. |
| RAC-08 | S1 | **Attribution impossible.** SNAT to `10.131.4.2`; router logging off; `requester_ip_address` null on all SpendLogs. | router config, LiteLLM DB | Cannot size, charge, rate-limit, or deprecate. Every later decision is guesswork. |
| RAC-09 | S1 | **The authenticated stack carries no traffic.** LiteLLM serves 10 models with keys; 55,457 daily completions bypass it. | SpendLogs 72/hr health loop; burst test | Two parallel front doors, and the governed one is decorative. |
| RAC-10 | S2 | **LiteLLM advertises two models with no backend** (`qwen3-235b`, `qwen3-4b-instruct-2507-cpu`) and duplicates two names (`qwen3-14b` ×4, `gpt-oss-120b-gaudi` ×3). | `LiteLLM_ProxyModelTable` | Requests for those names fail; duplicate rows make routing ambiguous. |
| RAC-11 | S2 | **Three disagreeing catalogues.** Public MaaS 20 names (11 racmaas-backed), in-cluster LiteLLM 10, KServe 8. | §3.5 | A rename anywhere silently reroutes traffic. `granite-3-2-8b-instruct-cpu` vs `granite-3-2-8b-instruct` is already two different clusters. |

### Routing

| ID | Sev | Defect | Evidence | Impact |
|---|---|---|---|---|
| RAC-12 | S2 | **30-second default timeout on 21 of 24 routes.** | route annotations | Long generations and streams are cut off; appears as a model fault. |
| RAC-13 | S2 | **Four published hosts have no backend:** `gpt-oss-120b-direct`, `qwen3-235b-direct`, `qwen3-235b-external`, `whisper-gaudi`. | route→endpoints check | Published 404/503 surface; confuses consumers and monitoring. |
| RAC-14 | S3 | **Two routers plus raw routes.** `fleet-controller` (5 backends) + `semantic-router` (scaled 0, config references undeployed `qwen3-8b`) + LiteLLM + direct routes. | §3.6 | Three competing answers to "where do requests enter". |

### Serving and capacity

| ID | Sev | Defect | Evidence | Impact |
|---|---|---|---|---|
| RAC-15 | S1 | **256 cores reserved by a dormant benchmark.** `qwen3-14b-xeon-bench`, 4 × 64c, 5 millicores used, 0 requests served, running since 2026-12-01. | pods, `adm top`, logs | 44% of cluster CPU requests buy nothing, and no quota prevents the next one. It does **not** block a new reservation — the worst node is 38.7% CPU-requested (§5) — so removing it is hygiene and headroom, not admission relief. |
| RAC-16 | S1 | **All live InferenceServices are `min == max`.** HPAs target CPU 60–80%. | IS/HPA specs | No elasticity, no scale-to-zero. 22 of 24 devices idle beside 2. |
| RAC-17 | S2 | **qwen3-14b family holds 16 of 24 devices**, TP4 each, two replicas co-located on worker07. | §5 | Over-provisioned by ~4×; the largest single accelerator reservation. |
| RAC-18 | S2 | **`ny-08` and `ny-09` pass two `--served-model-name` flags;** last wins (`qwen3-14b`). Three deployments answer to one name. | Deployment args | Route names lie about what is served; routing is unpredictable. |
| RAC-19 | S2 | **The largest model runs on CPU.** `llama-31-70b` Q4_K_M GGUF, 64 threads, worker01, `llama-cpp-python:latest`. | Deployment spec | 70B on CPU while Gaudi idles; highest-latency path on the platform. |
| RAC-20 | S2 | **CPU arm is production by accident.** `granite-3.2-8b` = 48% of traffic, no HPA, pinned to worker03, 32c req / 128c limit. | §3.5, A/B | A comparison rig is the busiest and least protected workload. |
| RAC-21 | S2 | **`gpt-oss-120b` declared `min=1` but running at 0 replicas** with no endpoints. | IS vs Deployment | Declared-available model is unavailable. |
| RAC-22 | S3 | **Gaudi nodes are untainted.** Tolerations reference `habana.ai/gaudi=NoSchedule`, a taint that does not exist. | `oc get nodes`, deployment tolerations | CPU workloads can consume accelerator-node CPU/memory; the tolerations are noise. |

### Storage and observability

| ID | Sev | Defect | Evidence | Impact |
|---|---|---|---|---|
| RAC-23 | S1 | **`local-sc` only, no provisioner.** 30 node-pinned PVs, 18 PVCs. | StorageClass list | Hard wall for any stateful workload or new namespace. |
| RAC-24 | S1 | **Model weights on `emptyDir`** for 6 predictors, including both hot accelerator models. | volume inspection | Full re-download on every restart; tens of GB, no cache, no warm start. |
| RAC-25 | S2 | **No LLM alerting.** 55 PrometheusRules, zero for vLLM/KServe/inference. | rule inventory | Rich metrics, no paging. Outages are found by users. |
| RAC-26 | S3 | **No NetworkPolicies in `llm-hosting`.** 34 cluster-wide, 0 here. | `oc get networkpolicy -n llm-hosting` | No tenant isolation between models. |

---

## 7. Prioritized plan — biggest value, least risk

Ranking rule: each action is scored **Value** (capacity freed, risk removed,
capability gained) against **Risk** (blast radius × reversibility). Actions are
sequenced so that no later step depends on an unproven earlier one.

### Phase 0 — reversible in one command (do this week)

| # | Action | Value | Risk | Effect |
|---|---|---|---|---|
| 0.1 | **Scale `qwen3-14b-xeon-bench` to 0** (benchmark confirmed complete, §10) | 5 | 1 | Frees **256 cores** — 44% of cluster requests. One `oc scale`, fully reversible. Pre-flight clean: bare Deployment, no Route, no matching Service, no catalogue reference. |
| 0.2 | **Enable router access logging for 24h**, then disable | 5 | 1 | Names the 14 allowlisted callers for the first time. Time-boxed, no behaviour change. Highest-information hour on the plan. |
| 0.3 | **Set `haproxy.router.openshift.io/timeout=300s`** on the 21 default routes | 4 | 1 | Removes truncation on long generations and streams. |
| 0.4 | **Delete the dead routes** — `qwen3-235b-direct` + `qwen3-235b-external` (retired, §10); scale up or delete `gpt-oss-120b-direct` + `whisper-gaudi` | 3 | 1 | Removes published 503s and catalog confusion. |
| 0.5 | **Record the public-MaaS → racmaas dependency** in the change record | 5 | 1 | Converts an unannounced outage risk into a known one. Now scoped: 11 of 20 public models terminate here, including both hot models. Documentation only. |
| 0.6 | **Write a PDB for `granite-3.2-8b` and `microsoft-phi-4`** | 3 | 1 | Stops a drain from taking the two hot models down at once. |

Phase 0 requires no image change, no restart of a serving pod, and no client
coordination. It frees a quarter of the cluster and makes the next phase measurable.

### Phase 1 — freeze and make observable (this sprint)

| # | Action | Value | Risk | Effect |
|---|---|---|---|---|
| 1.1 | **Pin every serving image by digest**, including `:latest` and `unofficial-*` | 5 | 2 | Reproducible restarts; a repush can no longer change behaviour. |
| 1.2 | **Fix the duplicate `--served-model-name`** on `ny-08`/`ny-09` | 3 | 1 | Route names become truthful. **Sequenced behind the public catalogue:** it maps `qwen3-14b` → `qwen3-14b-ny-08-direct`, so the public mapping must move in the same change or a published product model breaks (§4, RAC-R2). |
| 1.3 | **Remove phantom and duplicate LiteLLM model rows** | 2 | 1 | Eliminates known-failing names. |
| 1.4 | **Add LLM alerting:** queue depth, TTFT p95, 5xx rate, KV-cache saturation, device utilization, `Waiting > 0`, **+ router wildcard cert expiry** (live cert expires 2027-02-26; it is the only cert for all 24 routes) | 4 | 1 | Turns 351 metric lines per model into pages, and prevents a silent cert expiry from taking all 11 public product models down at once. |
| 1.5 | **Add `ResourceQuota` + `LimitRange` to `llm-hosting`**, sized after 0.1 | 4 | 2 | Prevents a benchmark from starving the cluster again. |
| 1.6 | **Taint Gaudi nodes and correct the tolerations** | 3 | 2 | Keeps CPU workloads off accelerator hosts; removes a false signal. |
| 1.7 | **Replace runtime `pip install` with built, pinned images** | 5 | 2 | Kills the largest supply-chain and cold-start liability. |

### Phase 2 — the structural fixes (next 2–3 sprints)

| # | Action | Value | Risk | Effect |
|---|---|---|---|---|
| 2.1 | **Elasticity:** `minReplicas: 0` for tail models, one warm replica for `microsoft-phi-4`, autoscale on **queue depth / concurrent requests**, not CPU | 5 | 3 | Converts 22 reserved-idle devices into capacity. This is the change that makes the cluster elastic. |
| 2.2 | **Right-size:** `qwen3-14b` TP 4→2 (or 1), collapse the three identical qwen3-14b deployments into one | 4 | 3 | Frees ~8–12 devices today. Correctly sized, current load fits in ~2 devices. |
| 2.3 | **Single authenticated door:** route all `-external`/`-direct` traffic through LiteLLM (or `fleet-controller`), retire raw unauthenticated access | 5 | 4 | The prerequisite for attribution, quota, routing and deprecation. Highest value; sequenced late because it needs client coordination. |
| 2.4 | **Consolidate the two stacks** into one control plane with one catalogue | 4 | 3 | Ends the 22-vs-10-vs-8 catalogue divergence. |
| 2.5 | **Promote the CPU arm to a defined production tier** (§10): pinned image, HPA on queue depth, own SLO — not isolated, not removed | 4 | 3 | Resolves "production-ish" into production. The tier that serves 48% of traffic stops being least protected. |

### Phase 3 — remove the walls (quarter)

| # | Action | Value | Risk | Effect |
|---|---|---|---|---|
| 3.1 | **Adopt the whole LLM stack into Argo CD** (app-of-apps over `llm-hosting`, `maas-rhdp-dev`, `fleet-llm-d`) | 5 | 2 | Drift detection, review, and rollback for the first time. Can adopt existing objects without recreation. |
| 3.2 | **Add dynamic storage** (ODF or NFS) and move model weights off `emptyDir` | 5 | 3 | Retires the storage wall; enables warm starts and stateful workloads. |
| 3.3 | **Build a model-cache and artifact path** (registry or Quay promotion + pinned digests) | 4 | 2 | Completes RAC-02/RAC-24. |
| 3.4 | **Move `llama-31-70b` to Gaudi** or retire it | 3 | 3 | Removes the worst latency path and a 64-thread CPU hog. |
| 3.5 | **Add `NetworkPolicy` to `llm-hosting`** — deny-by-default, allow ingress-router → predictors | 2 | 2 | Closes RAC-26. Safe only after 2.3 gives a single door; before that, policies would encode the four-front-door mess. |

### Phase 4 — raise utilization deliberately

| # | Action | Value | Risk | Effect |
|---|---|---|---|---|
| 4.1 | **Add a preemptible batch/eval lane** on the idle Gaudi: own namespace, `PriorityClass`, quota, and scale-to-zero | 5 | 3 | The only workload class that *wants* a fixed interruptible pool. This is how a fixed UPI cluster reaches 40–60% device utilization without new hardware. |
| 4.2 | **Pick one router and delete the others** | 3 | 2 | Ends RAC-14. |

### Cumulative effect of Phase 0 + 1

| Metric | Now | After Phase 0–1 |
|---|---|---|
| CPU requested, cluster | 576 cores | ~320 cores |
| CPU requested, `llm-hosting` | 524 cores | ~268 cores |
| Routes on 30s timeout | 21 | 0 |
| Published dead hosts | 4 | 0 |
| Named callers | 0 | 14 (from 24h of logs) |
| LLM alert rules | 0 | ~6 |
| Mutable serving images | 8+ | 0 |
| Reproducible restarts | partially | yes |

---

## 8. Target architecture

```
                        ┌──────────────────────────────────────────┐
   public MaaS ────────►│  ingress (TLS, IP allowlist, 300s, logs) │
   products             └──────────────────┬───────────────────────┘
                                           ▼
                        ┌──────────────────────────────────────────┐
                        │  ONE governed router                     │
                        │  keys · aliases · budgets · rate limits  │
                        │  model catalogue = source of truth       │
                        │  request logs with real client identity  │
                        └──────────────────┬───────────────────────┘
                                           ▼
             ┌─────────────────────────────┴──────────────────────────┐
             ▼                             ▼                          ▼
   ┌──────────────────┐        ┌────────────────────┐      ┌──────────────────┐
   │ interactive tier │        │ batch / eval tier  │      │ CPU control tier │
   │ Gaudi, min 0/1   │        │ preemptible Gaudi  │      │ pinned image,    │
   │ queue-depth AS   │        │ own PriorityClass  │      │ own HPA, own SLO │
   │ warm phi-4 only  │        │ scale to zero      │      │                  │
   └────────┬─────────┘        └─────────┬──────────┘      └────────┬─────────┘
            └──────────────┬─────────────┴──────────────────────────┘
                           ▼
            ┌──────────────────────────────────────────┐
            │ model cache (PVC / registry, digest-pin) │
            └──────────────────┬───────────────────────┘
                               ▼
            ┌──────────────────────────────────────────┐
            │ KServe + vLLM-Gaudi (one runtime family) │
            │ tainted Gaudi pool · device plugin · exp │
            └──────────────────┬───────────────────────┘
                               ▼
            ┌──────────────────────────────────────────┐
            │ Argo CD (app-of-apps) · quotas · PDBs    │
            │ alerts on TTFT/queue/5xx/device util     │
            └──────────────────────────────────────────┘
```

The target is not more hardware. It is the same 24 devices with:

1. **one door** that can name a caller,
2. **one catalogue** that is the source of truth,
3. **elasticity** on the interactive tier and a separate interruptible batch tier,
4. **weights that survive a restart**, and
5. **everything in Git**, so a change can be reviewed and undone.

---

## 9. What not to do

- **Do not add nodes or accelerators.** The cluster is 24% requested and under 5%
  used. RAC-15 alone is 44% of requests for zero work.
- **Do not size on the 2.4% average.** Serving is sized for p95 and burst; a low
  average is normal. The defect is allocation shape (RAC-16/RAC-17), which is
  fixable without touching demand.
- **Do not put lab seats here.** Unchanged: storage (RAC-23) alone rules it out,
  and the tenancy/separation work would exceed the value.
- **Do not chase lab volume to justify the reservation.** Labs are few and
  contribute no measurable load. Utilization comes from elasticity, density, and
  batch work.
- **Do not start with the proxy.** 2.3 is the highest-value change and the highest
  risk. Do 0.2 first so you know who the clients are before you ask them for keys.
- **Do not delete a "dead" workload without confirming intent.** All three are now
  confirmed: `qwen3-14b-xeon-bench` is finished (scale to 0), the `granite-3.2-8b`
  CPU arm is production (promote, do not remove), and `qwen3-235b` is retired
  (delete the routes and the LiteLLM row). See §10.

---

## 10. Decisions

Answered 2026-12-03 by the platform owner. Three are settled and change the
sequence; two remain open and are tracked as blockers, not assumed.

| # | Question | Decision | Consequence |
|---|---|---|---|
| 1 | Is `qwen3-14b-xeon-bench` finished? | **Yes — finished.** | 0.1 becomes the first action. Scale to 0 and delete; the 256-core reservation is dead weight. |
| 2 | CPU arm — comparison or production? | **Production-ish.** Treat as production. | 2.5 resolves to *promote*, not isolate: pinned image, HPA on queue depth, its own SLO. It already serves 48% of traffic. The A/B stays on record as the justification for the CPU tier, not as a reason to keep it informal. |
| 3 | Which router wins — LiteLLM or `fleet-controller`? | **Open — undecided.** | Do not force the choice. 0.2 (name the callers) and 2.4 (one catalogue) proceed because both are router-agnostic. 2.3 and 4.2 stay blocked until the evidence from 0.2/2.4 is in. |
| 4 | Who owns the public-MaaS → racmaas dependency? | **Open — owner unknown.** | 0.5 records the dependency so it is no longer unannounced, but the outage risk is not closed. Track as a standing risk until an owner is named. |
| 5 | Is `qwen3-235b` returning? | **No — retired.** | Delete the two dead routes (`qwen3-235b-direct`, `qwen3-235b-external`) and the LiteLLM model row. This resolves half of RAC-10 and one of the four entries in RAC-13. |

---

## 11. Open questions, and what would close each one

Everything above is observed. This section is the opposite: the things that are
still inference, with the cheapest observation that would settle them. None of
these block Phase 0.

| # | Question | Why it matters | Closes by |
|---|---|---|---|
| Q1 | **Who owns racmaas?** `llm-hosting` has no owner/team/contact annotation; it was created with `oc apply`. No runbook, no on-call, no SLO. | Every action in §7 is currently unowned. An unowned cluster is how RAC-01 and RAC-15 happen. | Naming a team and an escalation path. Not an observation — a decision. |
| Q2 | **Is the 55,457/day the public MaaS proxy, DeepField, or something else?** The burst test proves *a* path exists from DeepField; it does not size the split. | Decides whether 2.3 needs one stakeholder or three, and whether the allowlist is still accurate. | Action 0.2 (24 h of router logs). This is the single highest-information hour on the plan. |
| Q3 | **What are the 14 allowlisted `/32`s, organisationally?** One contiguous nine-address block (`72.3.134.84`–`72.3.134.92`) looks like a single egress pool; the five singletons have no evident relation to it. That is a shape, not an identification. | If half the list is stale, the allowlist is both the security model and a false one. | 0.2 logs, then reverse lookup / ask the public-MaaS owner. |
| Q4 | **Who owns the public MaaS catalogue, and are the 11 racmaas mappings intentional?** The dashboard labels them "Intel Gaudi (rac-maas)", so it looks deliberate — but no change record, contract, or ticket connects the two clusters. | This is the RAC-R2 owner question. Until answered, 2.3 cannot be scheduled and the dependency cannot be announced. | A named owner on the public MaaS side. Decision. |
| Q5 | **Why does `qwen3-14b` map to `ny-08` rather than the plain `qwen3-14b` route?** And why are there three identical qwen3-14b deployments? | Blocks 1.2 and 2.2: collapsing deployments requires knowing which route a published product depends on. | Read the public MaaS change history / ask Q4's owner. |
| Q6 | **Who consumes the LiteLLM stack in `maas-rhdp-dev`?** Five proxies, Postgres, Redis, frontend and backend, 10 model rows, and a flat 72 requests/hour health loop. | If the answer is "AAP-issued keys that nobody uses", 2.4 is a deletion, not a consolidation. | Query `LiteLLM_VerificationToken` for last-used timestamps, then 0.2. |
| Q7 | **What is the upgrade path, and does the Gaudi stack survive it?** Cluster is 4.18.36 on `stable-4.18`, both MCPs `Updated=True`/`Degraded=False`. Habana driver/operator compatibility with 4.19+ was not tested. | The cluster is healthy today. A platform with no owner also has no upgrade window, and accelerator drivers are the usual casualty. | Confirm supported OCP versions for the Gaudi operator + device plugin; name a window owner. |
| Q8 | **How does traffic actually get from the public cluster to these routes — internet, or private interconnect?** Both clusters are in DFW3, but the route resolves to `72.32.12.124` and the allowlist holds public ranges. | Latency, egress cost, and whether the allowlist can be narrowed to a private path. | Trace one request end to end with 0.2 enabled; check peering. |
| Q9 | **Who renews `*.apps.ocp-rac-maas…`?** Live cert expires **2027-02-26**; it is the router's default wildcard, not a managed certificate. | A silent expiry would take all 11 public product models down at once. | Identify cert management (cert-manager vs manual) and add an expiry alert. |

Two wording corrections are folded into this revision, both from re-measurement on
2026-12-03: RAC-15 previously said the benchmark "blocks any new reservation"
(it does not — no node exceeds 38.7% CPU-requested), and §4 previously drew public
MaaS as a generic tenant feeding racmaas (it is the publisher of 11 of the 20
models on it).
