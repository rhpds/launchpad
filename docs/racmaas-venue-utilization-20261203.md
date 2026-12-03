# RAC DFW3 venue — attribution, utilization, and what to change

Status: observed findings, 2026-12-03. Evidence record:
`evidence/runs/racmaas-attribution-and-ab-20261203.json`.

This document does not change the venue decision. It records what the cluster is
actually doing, because the venue decision was argued on capacity and the real
constraint turned out to be allocation.

## 1. What this cluster actually serves

`ocp-rac-maas` is not a lab host and it is not idle. It is a **backend of the
public MaaS**, and its largest consumer is DeepField, indirectly:

```
DeepField (infra01) → maas-rhdp.apps.maas.redhatworkshops.io → racmaas -external routes
```

Nothing on infra01 names racmaas. The hop happens inside the public proxy. The
public MaaS's own dashboard already labels the two models `granite-3-2-8b-instruct-cpu`
and `microsoft-phi-4` as "Intel Gaudi (rac-maas)", so the path is intended — it is
just not recorded anywhere in racmaas.

Proven by controlled burst, not by inference: 15 requests to each model through the
public MaaS produced exactly +16 completions on the matching racmaas predictor
(baseline 9→25 and 2→18), while `granite-4-0-h-tiny` and the non-`-cpu`
`granite-3-2-8b-instruct` produced no change.

### Demand profile

| Model | req/24h | Share | Runs on |
|---|---|---|---|
| `granite-3.2-8b-instruct` | 26,567 | 48% | **CPU**, worker03, 32c/16Gi |
| `microsoft-phi-4` | 15,623 | 28% | 2 of 24 Gaudi |
| 12 others | 13,267 | 24% | mixed |

Flat around the clock — 741–1,337/hour on granite, 507–876/hour on phi-4, no diurnal
curve. This is a pipeline, not people. Lab seats contribute nothing measurable.

### Hardware profile

| | |
|---|---|
| Gaudi devices | 24, all reserved |
| 7-day average utilization | **2.4%** |
| 24-hour average | 2.8% |
| Devices above 0% right now | **2 of 24** |
| Device memory held | 87.6% |
| Every accelerator deployment | `minReplicas == maxReplicas` |
| Accelerator HPAs | target CPU at 60–80% — not a signal that describes inference |

So the cluster is simultaneously **full by reservation and empty by use**: 524 of
2,363 allocatable cores are requested by `llm-hosting` alone, while actual use on the
five busiest pods totals ~34 cores.

## 2. The four structural gaps

**Attribution.** 55,457 completions in 24h; 0% of them pass through a key. The
in-cluster LiteLLM records a flat 72 rows/hour, ~90 tokens each, with
`requester_ip_address` null on every row — that is its own health loop. All 13 virtual
keys have `spend = 0`. Every route carries the same 14-address `ip_whitelist`, and
ingress SNAT collapses all of them to `10.131.4.2` (worker06's OVN masquerade
address). No caller can be named from inside the cluster.

**Elasticity.** Nothing scales. Tail models hold a full reservation 24/7 to serve
nothing, and the two busy models cannot grow because `max == min`. The 95% seven-day
peak on a single node is the argument for elasticity, not against it.

**Density.** `qwen3-14b` runs `--tensor-parallel-size=4` — roughly 4× over-provisioned
for a 14B model. Three replicas of it hold 12 Gaudi devices for ~4 cores of host CPU
each and near-zero device use. Meanwhile the largest model, `llama-31-70b`, runs on
CPU with no accelerator at all.

**Storage.** One StorageClass, `local-sc`, `kubernetes.io/no-provisioner`, 30 local
PVs pinned to specific nodes. Anything that needs a PVC either lands on `worker01` or
does not run. This is the hard limit on putting new workload types here.

## 3. Ordered plan

**Step 0 — record the dependency.** Racmaas is production for a public product path.
Until that is written down, any maintenance window is an unannounced outage. This
document is the start of that record; the public MaaS owner should confirm it from
their side.

**Step 1 — make the door single.** Put LiteLLM in the path for `-external` and
`-direct` routes, or front them with a key check. Without this, every later decision
is guesswork: you cannot size, charge, rate-limit or deprecate what you cannot name.
This is the prerequisite for everything below, not an optimization.

**Step 2 — make acceleration elastic.** `minReplicas: 0` for tail models, one warm
replica for `microsoft-phi-4`, and autoscaling on queue depth or running requests
instead of CPU. This is the change that converts 22 idle devices into capacity.

**Step 3 — right-size what is left.** `qwen3-14b` TP 4→1 or 2. Correctly sized,
today's entire load fits in about two devices, which frees the rest for eval, batch
and workshop bursts.

**Step 4 — decide what the CPU arm is.** It is a comparison rig that became
production. Either isolate it (dedicated replica for DeepField, benchmark replica
behind it) or promote it deliberately with a pinned image and an autoscaler. Reading:
`granite-3-2-8b-instruct-cpu` is ~8.5 tok/s against ~36 tok/s on the other arm, ~4.3×,
with `Waiting: 0` — CPU is sufficient for this demand shape and is not the constraint.
The 4.3× should not be read as the hardware ceiling; the rig is confounded
(`--max-num-batched-tokens 256`, 73% prefix-cache hit rate, `requests: 32` vs
`limits: 128`, runtime `pip install`).

**Step 5 — only then talk about new demand.** "Utilize it more" is not solved by
finding load to justify 24 devices. It is solved by making the reservation match the
demand shape. Lab seats are not the lever — they are few, and they contribute no
measurable load.

## 4. What not to do

- Do not add nodes or accelerators. Capacity is not the binding constraint; the
  cluster is 24% requested and under 5% used, with no autoscaler to absorb the
  difference.
- Do not size on the 2.4% average alone. Serving is sized for p95 and burst; a low
  average is normal. The unambiguous defect is allocation shape — 22 reserved-idle
  devices beside 2 that carry everything.
- Do not co-locate lab seats here on the strength of "there is spare capacity". The
  blockers identified earlier (dedicated tainted pool, separate Argo, dynamic
  StorageClass, namespace pool) are unchanged, and the storage gap alone rules it out.

## 5. Reopen conditions

The venue answer changes only if all of these become true:

1. a dedicated tainted node pool on racmaas;
2. a separate Argo instance for seat workloads;
3. a dynamic StorageClass;
4. a namespace pool with quota and priority separation from `llm-hosting`.

At that point a second cluster is the simpler option, which is why the answer stays
"no".

## See also

The full platform review — architecture layer by layer, a 26-item defect register,
and a value/risk-ordered remediation plan — is in
`docs/racmaas-llm-platform-architecture-20261203.md`.
