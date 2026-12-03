# racmaas LLM platform — Jira backlog

Companion to `racmaas-llm-platform-architecture-20261203.md`. The architecture
doc says *what is wrong and in what order*; this says *what to file, how to split
it, and how each item is proven done*.

Everything here derives from the 26-defect register (§6) and the Phase 0–4 plan
(§7). If a story and the register disagree, the register wins.

---

## 1. How this maps into Jira

| Jira object | Here | Why |
|---|---|---|
| **Epic** | one per phase (`RAC-P0` … `RAC-P4`) | The plan is ordered by value-at-risk, and a phase is a reviewable unit of change with a shared risk profile. Phase boundaries are the natural release boundaries. |
| **Story** | one per plan action (`0.1`, `1.3`, …) | Each action is independently shippable and independently reversible. |
| **Bug** | created only for defects found in production *outside* a planned change | Defects inside a phase are the story's acceptance criteria, not duplicate tickets. Keeping them separate avoids 26 bugs shadowing 24 stories. |
| **Label** | `racmaas`, `llm-platform`, `phase-0`…`phase-4`, plus the defect id (`RAC-15`) | Labels carry traceability without a matrix of links. |
| **Component** | `racmaas/inference` | One component; the platform is one service. |
| **Fix version** | `racmaas-p0` … `racmaas-p4` | Matches the epic so burn-down is per phase. |

Two fields do the actual prioritisation work:

- **Priority** — `Highest` / `High` / `Medium` / `Low`, mapped from severity *and*
  risk in §2.
- **Risk** — a custom field or, if none exists, a prefix in the description:
  `R1` (reversible in one command, no restart), `R2` (needs a change window),
  `R3` (needs client coordination or a migration).

### Priority mapping

| Severity | Default priority | Override |
|---|---|---|
| S1 | High | → **Highest** if it is also R1 (free to fix, high value) |
| S2 | Medium | → **High** if it blocks an S1 story |
| S3 | Low | — |

Phase 0 is entirely R1, so every Phase 0 story lands at **Highest** regardless of
the severity of the defect it closes. That is the point of Phase 0: the highest
value per unit of risk on the whole board.

---

## 2. Epics

| Epic | Phase | Theme | Stories | Points | Exit condition |
|---|---|---|---|---|---|
| `RAC-P0` | 0 | **Reversible in one command** | 6 | 8 | 256 cores freed, callers named, no route on 30s, no published dead host |
| `RAC-P1` | 1 | **Freeze and make observable** | 7 | 24 | Every serving image digest-pinned, alerts firing, quota enforced |
| `RAC-P2` | 2 | **Structural fixes** | 5 | 39 | Elastic serving, one authenticated door, one catalogue |
| `RAC-P3` | 3 | **Remove the walls** | 5 | 37 | Everything in Git, weights survive restart, 70B off CPU |
| `RAC-P4` | 4 | **Raise utilization deliberately** | 2 | 11 | Batch lane live, one router left |

Phase 0 + 1 = 32 points and delivers the entire "cumulative effect" table in §7
of the architecture doc (~320 cores requested, 0 routes on 30s, 0 dead hosts,
14 named callers, ~6 alert rules, 0 mutable images).

---

## 3. Phase 0 — the executable epic

This is the only epic that should be started before the open decisions in §7 are
closed. Nothing here changes a serving pod, an image, or a client.

### `RAC-P0` — Reversible in one command

**Goal:** free a quarter of the cluster and make the next phase measurable,
without restarting a single model.

---

#### Story 0.1 — Scale `qwen3-14b-xeon-bench` to 0 and delete it

| | |
|---|---|
| Priority | **Highest** |
| Risk | R1 |
| Effort | 1 |
| Closes | RAC-15 |
| Decision | §10 #1 — benchmark confirmed finished |

**Context.** 4 replicas × `cpu:64` / `mem:96Gi` / `ephemeral-storage:50Gi`.
5 millicores used, 0 requests served since `2026-12-01T02:25:36Z`. 256 cores =
44% of cluster CPU requests, 49% of `llm-hosting`.

**Pre-flight (done 2026-12-03).** It is a bare `Deployment`, not a KServe
`InferenceService`; `args` is empty (entrypoint `python3 /setup/serve.py`); it has
no Route; no Service selector matches its pod labels; and the public MaaS catalogue
contains zero references to `xeon-bench`. Pods sit on worker01, worker02, worker03,
worker05. Deleting it strands nothing. Note: freeing it is **not** an admission
fix — no node exceeds 38.7% CPU-requested — so do not expect a scheduling failure
to disappear as a result.

**Acceptance criteria**

- [ ] `oc get deploy -n llm-hosting qwen3-14b-xeon-bench -o jsonpath='{.spec.replicas}'` returns `0`, then the Deployment is deleted.
- [ ] The manifest is saved to the change record before deletion (`oc get deploy -o yaml`).
- [ ] Cluster CPU requested falls by ~256 cores (was 576,131m).
- [ ] `llm-hosting` CPU requested falls by ~256 cores (was 524c).
- [ ] No other pod in `llm-hosting` restarts as a result (`restartCount` unchanged).
- [ ] The pre-flight is repeated at execution time: no Route, no matching Service selector, no public-catalogue reference. If any is now true, stop and re-scope.

**Verification**

```bash
oc get deploy -n llm-hosting qwen3-14b-xeon-bench 2>/dev/null || echo gone
oc adm top nodes            # node CPU should stop showing 4 × 64c requested
oc get pods -n llm-hosting -o json | jq -r '.items[] | select(.status.containerStatuses[]?.restartCount>0) | .metadata.name'
```

**Rollback:** `oc scale --replicas=4` from the saved manifest. Keep the manifest
in the change record.

---

#### Story 0.2 — Enable router access logging for 24h, then disable

| | |
|---|---|
| Priority | **Highest** |
| Risk | R1 (time-boxed) |
| Effort | 2 |
| Closes | RAC-08 (partial — names the callers) |
| Decision | §10 #3 — router choice stays open; this is the evidence that resolves it |

**Context.** SNAT collapses every caller to `10.131.4.2`; router access logging
is off; `requester_ip_address` is null on all 1,700 SpendLog rows/24h. The
14-IP allowlist is the only caller identity that exists, and it is a guess.

**Acceptance criteria**

- [ ] `IngressController/default` patched with `spec.logging.access.destination.type: Container` at a stated start time.
- [ ] After 24h, a table of observed source addresses → request counts → top model is captured in the change record.
- [ ] The caller list is reconciled against the 14-entry allowlist; any address not on the allowlist is flagged.
- [ ] Logging is **disabled** at the end and the ingress pods have rolled back to normal.
- [ ] Finding is appended to `evidence/runs/racmaas-attribution-and-ab-20261203.json` (new run, not an edit of the old one).

**Verification**

```bash
oc -n openshift-ingress logs ds/router-default --since=24h | jq -r '.host + " " + .remote_addr' | sort | uniq -c
```

**Rollback:** remove `spec.logging.access`; the operator reconciles.

**Why this is not "just enable logging":** it is time-boxed on purpose. Router
logs are high-volume and contain client addresses; permanent logging is a
retention and privacy decision that this story does not make.

---

#### Story 0.3 — Raise the 30s timeout on the 21 default routes

| | |
|---|---|
| Priority | **Highest** |
| Risk | R1 |
| Effort | 2 |
| Closes | RAC-12 |

**Context.** 21 of 24 routes inherit HAProxy's 30s default. Overrides exist only
on `gpt-oss-direct` (300s), `qwen3-235b-direct` (300s), `llama-70b-external`
(120s), `qwen3-14b-external` (120s), `qwen36` (120s).

**Acceptance criteria**

- [ ] Every route in the racmaas catalog carries `haproxy.router.openshift.io/timeout: 300s` (or an explicitly justified per-route value).
- [ ] Count of routes on the 30s default is `0`.
- [ ] A long-generation smoke test (`max_tokens` that exceeds 30s) completes without a truncated response, on at least one route per model family.
- [ ] `qwen3-235b-direct` is excluded if 0.4 has already deleted it.

**Verification**

```bash
oc get routes -A -o json | jq -r '.items[] | select(.metadata.annotations["haproxy.router.openshift.io/timeout"]==null) | .metadata.namespace+"/"+.metadata.name'
```

---

#### Story 0.4 — Delete the dead routes

| | |
|---|---|
| Priority | **Highest** |
| Risk | R1 |
| Effort | 1 |
| Closes | RAC-13, RAC-21, half of RAC-10 |
| Decision | §10 #5 — `qwen3-235b` retired |

**Context.** Four published hosts have no backend. Two are `qwen3-235b`
(declared, unbacked, never returning); `gpt-oss-120b-direct` is declared
`min=1` but at 0 replicas; `whisper-gaudi` is at 0 with `whisper-proxy` up.

**Acceptance criteria**

- [ ] `qwen3-235b-direct` and `qwen3-235b-external` routes deleted, and the `qwen3-235b` LiteLLM model row deleted (or deferred to 1.3 with a note).
- [ ] `gpt-oss-120b-direct` and `whisper-gaudi` either **deleted** or their targets **scaled to ≥1** — the choice is recorded, not left implicit.
- [ ] `gpt-oss-120b` IS `minReplicas` matches its Deployment reality (either both 1 or the IS is corrected).
- [ ] Route→endpoints check returns zero empty backends.
- [ ] Catalog / public MaaS list updated so the names stop being advertised.

**Verification**

```bash
for r in $(oc get routes -n llm-hosting -o name); do
  ep=$(oc get "$r" -o jsonpath='{.spec.to.name}')
  n=$(oc get endpoints "$ep" -n llm-hosting -o jsonpath='{.subsets[*].addresses[*].ip}' 2>/dev/null | wc -w)
  echo "$r -> $ep -> $n"
done
```

---

#### Story 0.5 — Record the public-MaaS → racmaas dependency

| | |
|---|---|
| Priority | **Highest** |
| Risk | R1 (documentation only) |
| Effort | 1 |
| Closes | — (records an unannounced outage risk) |
| Decision | §10 #4 — owner open |

**Context.** `maas-rhdp.apps.maas.redhatworkshops.io` resolves to `44.253.208.56`
(IBM dal12) — a *different* cluster — but the dependency is far larger than one
model. The public catalogue's `/api/v1/models` exposes **20 models, 11 of which
have a racmaas `-direct`/`-external` route as their backend**; the remaining 9 are
local to the public cluster. The two that carry 76% of racmaas traffic
(`granite-3-2-8b-instruct-cpu`, `microsoft-phi-4`) are both in that eleven.
Allowlisting is enforced (off-list TLS completes, then the connection is dropped
before HTTP), so the allowlist is the entire contract between the two clusters.

**Acceptance criteria**

- [ ] The dependency is written into the change record and the architecture doc's request-path section.
- [ ] **All eleven** public-name → racmaas-route mappings are enumerated, not just `granite-3-2-8b-instruct-cpu`. The `-cpu` suffix marks remote-on-racmaas for the granite family but is **not applied consistently** (`microsoft-phi-4`, `qwen3-14b`, `qwen36-35b-a3b` are remote with no suffix), so the mapping cannot be inferred from names.
- [ ] The `qwen3-14b` → `qwen3-14b-ny-08-direct` mapping is called out as a sequencing constraint on 1.2, because that route's second `--served-model-name` is what makes the published name resolve.
- [ ] An owner is requested; if none is named, a **standing risk** is opened with no close date (see §9).
- [ ] No claim is made that the risk is mitigated — it is recorded, not fixed.

---

#### Story 0.6 — PDBs for the two hot models

| | |
|---|---|
| Priority | **Highest** |
| Risk | R1 |
| Effort | 1 |
| Closes | RAC-06 (partial — the two that matter today) |

**Context.** `llm-hosting` has 0 PDBs. `granite-3.2-8b` carries 48% of traffic
and `microsoft-phi-4` 28%. A single node drain can take both down together.

**Acceptance criteria**

- [ ] `PodDisruptionBudget` exists for `granite-3.2-8b-instruct` and `microsoft-phi-4`.
- [ ] `minAvailable` is chosen so a drain cannot take the last replica (start at `1` while replica count is 1, and note that it blocks drain — that is intended).
- [ ] `oc get pdb -n llm-hosting` shows both with `ALLOWED DISRUPTIONS: 0` on a single-replica deployment, and the team understands this blocks voluntary drain.
- [ ] A documented drain procedure exists (cordon → drain → uncordon) that names who unblocks the PDB.

**Verification**

```bash
oc get pdb -n llm-hosting
oc adm drain <node> --dry-run=server   # must report "cannot evict pod as it would violate the PDB"
```

---

## 4. Phase 1 — freeze and make observable

| Story | Title | Closes | Priority | Risk | Effort |
|---|---|---|---|---|---|
| 1.1 | Pin every serving image by digest (`:latest` ×4, `unofficial-*` ×2, `llama-cpp-python:latest`, `whisper-gaudi:latest`) | RAC-04 | High | R1 | 3 |
| 1.2 | Fix the duplicate `--served-model-name` on `ny-08`/`ny-09` so three deployments stop answering to `qwen3-14b` | RAC-18 | High | R2 | 1 |
| 1.3 | Remove phantom and duplicate LiteLLM model rows (`qwen3-4b-instruct-2507-cpu`; `qwen3-14b` ×4; `gpt-oss-120b-gaudi` ×3) | RAC-10 | High | R1 | 2 |
| 1.4 | Add LLM alerting: queue depth, TTFT p95, 5xx rate, KV-cache saturation, device utilization, `Waiting > 0`, router wildcard cert expiry (2027-02-26) | RAC-25 | High | R1 | 5 |
| 1.5 | Add `ResourceQuota` + `LimitRange` to `llm-hosting`, sized after 0.1 lands | RAC-05 | High | R2 | 3 |
| 1.6 | Taint the Gaudi nodes and correct the tolerations that reference a nonexistent `habana.ai/gaudi` taint | RAC-22 | High | R2 | 2 |
| 1.7 | Replace runtime `pip install` with built, pinned images (6 workloads + the CPU arm) | RAC-03 | High | R2 | 8 |

**Phase 1 stories that need a change window (R2):** 1.2, 1.5, 1.6, 1.7. Everything
else is a config apply with no serving restart.

**1.2 is gated by the public catalogue (new, 2026-12-03).** `ny-08`'s duplicate
`--served-model-name` is not only a hygiene bug: the public MaaS catalogue maps
`qwen3-14b` → `qwen3-14b-ny-08-direct`, and that route answers to `qwen3-14b` only
because of the second flag. Removing the flag without moving the public mapping
breaks a published product model. Sequence: agree the public mapping change with
the public-MaaS owner (0.5/RAC-R2) → change both in one window → verify via the
public catalogue, not the route. Do **not** ship 1.2 alone.

**1.5 depends on 0.1.** A quota sized before the benchmark is removed would either
be violated immediately or be too loose to mean anything. Do not start 1.5 until
0.1 is closed.

**1.7 is the long pole.** If it cannot be finished this sprint, split it per
workload and ship the CPU arm first — it is the busiest (48% of traffic) and the
least protected, and §10 #2 makes it production.

---

## 5. Phase 2 — structural fixes

| Story | Title | Closes | Priority | Risk | Effort |
|---|---|---|---|---|---|
| 2.1 | Elasticity: `minReplicas: 0` for tail models, one warm `microsoft-phi-4`, autoscale on **queue depth / concurrent requests**, not CPU | RAC-16 | High | R3 | 8 |
| 2.2 | Right-size `qwen3-14b` TP 4→2 (or 1) and collapse the three identical deployments into one | RAC-17 | High | R3 | 5 |
| 2.3 | **Single authenticated door:** route all `-external`/`-direct` traffic through one router; retire raw unauthenticated access | RAC-07, RAC-08, RAC-09 | High | R3 | 13 |
| 2.4 | Consolidate the two stacks into one control plane with one catalogue (20 vs 10 vs 8) | RAC-11 | High | R3 | 8 |
| 2.5 | **Promote the CPU arm to a defined production tier:** pinned image, HPA on queue depth, own SLO | RAC-20 | High | R3 | 5 |

**2.3 and 2.4 are router-agnostic in their first half.** Catalogue
reconciliation (2.4) and caller identification (0.2) can proceed while the
LiteLLM-vs-`fleet-controller` decision is open. The *cutover* in 2.3 cannot.

**2.3 is smaller than it looks.** AAP already issues LiteLLM virtual keys to the
workshop tenants that consume racmaas (38 job templates inject
`litellm.apps.ocp-rac-maas…/v1` as `maas_sandbox.credentials.api_base_url`; see
architecture doc §3.11). The traffic bypasses the proxy because the *quickstart
application* configs hardcode direct routes with no key — not because auth does
not exist. Narrow the acceptance criteria accordingly: the measure of 2.3 is
"tenants use the keys they were given", not "keys were created".

**Add to 2.3's acceptance criteria**

- [ ] A tenant provisioned from an AAP `maas_sandbox` job generates traffic that appears in `SpendLogs` with a non-null model and a matching key alias.
- [ ] The quickstart application configs in the consuming repos no longer hardcode `-direct-`/`-external-` route URLs.
- [ ] The 14 allowlist entries are reconciled against the shared base clusters that host those tenants (§3.11), not treated as opaque IPs.

**2.5 is unblocked by §10 #2.** "Production-ish" is resolved: promote, do not
isolate. The A/B result (4.3× slower, 8.5 tok/s vs 36 tok/s) is recorded as the
justification for a distinct CPU tier, not as a reason to keep it informal.

---

## 6. Phase 3 — remove the walls

| Story | Title | Closes | Priority | Risk | Effort |
|---|---|---|---|---|---|
| 3.1 | Adopt the LLM stack into Argo CD (app-of-apps over `llm-hosting`, `maas-rhdp-dev`, `fleet-llm-d`) | RAC-01 | High | R2 | 8 |
| 3.2 | Add dynamic storage (ODF or NFS); move weights off `emptyDir` (6 predictors) | RAC-23, RAC-24 | High | R3 | 13 |
| 3.3 | Build a model-cache and artifact path: registry/Quay promotion + pinned digests + ImageStreams | RAC-02 | High | R2 | 8 |
| 3.4 | Move `llama-31-70b` to Gaudi or retire it | RAC-19 | Medium | R3 | 5 |
| 3.5 | Add `NetworkPolicy` to `llm-hosting`: deny-by-default, allow ingress-router → predictors | RAC-26 | Medium | R2 | 3 |

**3.1 can adopt existing objects without recreation** — it is the cheapest S1 on
the board after Phase 0, and it is the precondition for every later change being
reviewable. Consider pulling it forward if Phase 2 stalls on client coordination.

**3.2 is the hard wall.** `local-sc` only, 30 node-pinned PVs, no provisioner.
Everything stateful waits on it. Do not start it as part of another story.

---

## 7. Phase 4 — raise utilization deliberately

| Story | Title | Closes | Priority | Risk | Effort |
|---|---|---|---|---|---|
| 4.1 | Preemptible batch/eval lane on the idle Gaudi: own namespace, `PriorityClass`, quota, scale-to-zero | — (raises utilization) | High | R3 | 8 |
| 4.2 | Pick one router and delete the others | RAC-14 | Medium | R2 | 3 |

**4.1 is the only story that raises utilization without new hardware.** A fixed
UPI cluster reaches 40–60% device utilization only by giving the idle accelerators
a workload class that *wants* to be interrupted. 7-day average is 2.4%.

---

## 8. Traceability — every defect has a home

| RAC | Sev | Story | Phase |
|---|---|---|---|
| RAC-01 | S1 | 3.1 | 3 |
| RAC-02 | S1 | 3.3 | 3 |
| RAC-03 | S1 | 1.7 | 1 |
| RAC-04 | S1 | 1.1 | 1 |
| RAC-05 | S2 | 1.5 | 1 |
| RAC-06 | S2 | 0.6 | 0 |
| RAC-07 | S1 | 2.3 | 2 |
| RAC-08 | S1 | 0.2 (partial), 2.3 (full) | 0, 2 |
| RAC-09 | S1 | 2.3 | 2 |
| RAC-10 | S2 | 0.4 (qwen3-235b), 1.3 (rest) | 0, 1 |
| RAC-11 | S2 | 2.4 | 2 |
| RAC-12 | S2 | 0.3 | 0 |
| RAC-13 | S2 | 0.4 | 0 |
| RAC-14 | S3 | 4.2 | 4 |
| RAC-15 | S1 | 0.1 | 0 |
| RAC-16 | S1 | 2.1 | 2 |
| RAC-17 | S2 | 2.2 | 2 |
| RAC-18 | S2 | 1.2 | 1 |
| RAC-19 | S2 | 3.4 | 3 |
| RAC-20 | S2 | 2.5 | 2 |
| RAC-21 | S2 | 0.4 | 0 |
| RAC-22 | S3 | 1.6 | 1 |
| RAC-23 | S1 | 3.2 | 3 |
| RAC-24 | S1 | 3.2 | 3 |
| RAC-25 | S2 | 1.4 | 1 |
| RAC-26 | S3 | 3.5 | 3 |

26 of 26 mapped. No orphan defects, no story without a defect (except 0.5, 4.1,
which are risk/utilisation stories by design).

---

## 9. Open decisions as tracked risks

These are **not stories**. Filing them as stories would imply someone has decided
to act; they need an owner first. Track them as risks (or `Spike` issues) with no
close date until the decision is made.

| Risk | Question | Blocks | Mitigation while open |
|---|---|---|---|
| `RAC-R1` | Which router wins — LiteLLM or `fleet-controller`? | 2.3 cutover, 4.2 | Do 0.2 and 2.4's catalogue half; both are router-agnostic. |
| `RAC-R2` | Who owns the public-MaaS → racmaas dependency? | 0.5's "closed" state, **1.2**, **2.3** | Record it (0.5), do not pretend it is mitigated. Scope raised 2026-12-03: 11 of 20 public models — including the two carrying 76% of requests — terminate on racmaas over unauthenticated routes. 1.2 must move with the public `qwen3-14b` mapping; 2.3 needs this owner's agreement or it is a product outage. |
| `RAC-R3` | Who owns racmaas itself (team, on-call, SLO, upgrade window)? | Every Phase 1–3 story has an approver; Q7 (OCP/Gaudi upgrade path) | None. This is the root cause of RAC-01 and RAC-15 being possible. Escalate to whoever owns `ocp-rac-maas` capacity. |

All three are decision-shaped, not work-shaped. A `Spike` with a hard review date is
the right Jira type if the board supports one; otherwise a risk with an owner
field left empty is honest.

---

## 10. Work that is not racmaas but must not be lost

| Item | Where it goes | Why not here |
|---|---|---|
| AAP job `extra_vars` hold plaintext cluster-admin tokens and SSH passwords (12 GB of them) | **AAP-side security ticket**, not this epic | Found while answering the racmaas/AAP question. It is an AAP secret-handling defect: AAP references racmaas as a *tenant endpoint*, but does not manage the cluster (§3.11). |
| Backend's remaining 33 High CVEs (30 RPM behind 11 advisories + 3 Go) | existing backend/vendor track | Vendor-wait; unrelated to the inference platform. |
| `catalog_intake_candidate_policy.py` hardcoded `max_workshop_seats: 1` | Track B (deferred) | Seat policy, not inference. |
| Catalog hygiene: duplicate `catalog_item_id: network-operations-agent`, missing `public_access_certification_stage` | existing catalog hygiene track | Catalog data, not this platform. |

The AAP finding is called out because it is new and it is a real credential
exposure — but filing it under `RAC-P*` would bury it in an epic nobody on the
AAP team watches.

---

## 11. Definition of done (applies to every story)

A story is done when **all** of the following are true, not when the change is
applied:

1. The change is in Git (or, before 3.1, the applied manifest is in the change record).
2. The acceptance criteria are checked, with the verification output pasted into the ticket.
3. The before/after is recorded — a number, not "looks good".
4. The rollback is written down and has been *attempted in dry-run*.
5. The evidence file is updated with a **new** run, never by editing a historical record.
6. If the story changed a design assumption, the architecture doc is updated in the same change.

Criterion 6 is the one that keeps this backlog from decaying: the doc and the
board have to move together, or the doc becomes the stale thing it was written to
replace.
