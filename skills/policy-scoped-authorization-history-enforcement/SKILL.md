---
name: policy-scoped-authorization-history-enforcement
description: >
  Prevent stateful authorization history fragmentation and coupling across
  persistent agent sessions, worker handoffs, and stateless MCP transports by
  declaring per-policy logical history owners in typed continuity contracts,
  compiling owner-subject-key equivalence and domain scope invariants
  pre-deployment, and enforcing version-pinned mappings through transactional
  effect gates with receipt-verified crash reconciliation. Derived from
  HistBound (arXiv:2612.45906).
source: https://arxiv.org/abs/2612.45906
---

# Policy-Scoped Authorization History Checking and Enforcement

Keep stateful authorization monitors bound to each policy's true logical history owner—independently of transient runtime thread IDs, worker handoffs, or sessionless MCP transports—so grant-wide budgets cannot fragment into false allows and task-local disclosure rules cannot couple into false denials (`HistBound`, `arXiv:2612.45906`).

## When to Use

- Governing persistent tool-using agents (`LangGraph`, `OpenAI Agents SDK`, multi-worker gateways, sessionless `MCP 2026-07-28 Streamable HTTP`) where multiple history-dependent policies (grant-wide cumulative budgets, task-local information-flow co-occurrence, ordering prerequisites, one-shot approval consumption) apply along the same execution path.
- Auditing deployment configurations before launch so policy storage keys, monitored event subjects, and reset triggers cannot drift from approved authority scopes (`50.0%` of `16` audited open-source agent runtimes and MCP gateways bind state primarily to runtime session/thread, while `82.2%` of `45` documented stateful policies require single-authority or composite multi-coordinate scopes rather than runtime sessions).
- Hardening external side-effect boundaries against model-manipulated state handles (`10/10` budget bypasses when handles select history), new-request-ID retries (`10/10` duplicate effects under JSON-RPC ID deduplication), concurrent single-use approval races, and mid-commit worker crashes.

## Core Insight

No single policy-independent storage key can satisfy mixed stateful authorization policies (`Theorem 2`, `arXiv:2612.45906`). Across `PersistAuthBench` (`288` base policies, `2,304` episodes, `16,128` fixed-key evaluations), uniform `session_id` keys **fragment** shared histories into `1,152` false allows, uniform `principal` or `delegation` keys **couple** unrelated histories into `960` false denials each, and fixed-key baselines accumulate `3,456` false allows and `5,760` false denials overall. In native `LangGraph` and `OpenAI Agents SDK` lifecycles, runtime-local state allows **`80/80` unauthorized provider commits** when one logical owner crosses a thread/session change and admits only **`80/280` legitimate effects** when distinct owners share an execution channel.

`HistBound` (`arXiv:2612.45906`) separates logical **history ownership** from runtime execution containers, enforcing owner-to-key equivalence ($\kappa_P(c) = \kappa_P(c') \iff c \equiv_P c'$), **Session-Partition Invariance (`SPI`)**, and **Continuity-Scope Isolation (`CSI`)**. Its three-valued pre-deployment compiler (`17–37 μs` per policy) rejects `160/160` structural contradictions, flags `88/88` evidence-deficient mappings as `UNRESOLVED`, catches coherent wrong-business-scope mappings (`MasuGate C5`) via domain scope invariants, and blocks `80/80` cross-boundary unsafe commits (`280/280` valid commits preserved) and `85/85` stale-memory LLM unauthorized tool attempts (`395/395` authorized attempts admitted).

---

## Procedure

### Step 1: Declare Per-Policy Logical Owners in Typed Continuity Contracts

Do not key stateful monitors by ambient `thread_id`, `session_id`, or `principal_id`. For each stateful policy $P$, write a typed continuity contract
$$\mathcal{C}_P = (\mu_P,\ \Omega_P,\ \sigma_P,\ M_P,\ \rho_P,\ V_P)$$
specifying applicability $\mu_P$, the declared logical **history owner** projection $\Omega_P$ (e.g., `Grant(grant_id)`, `Task(task_id)`, `Approval(approval_id)`, or approved composite coordinates such as `workflow_job + environment`), the **monitored event subject** $\sigma_P$, a deterministic sufficient state monitor $M_P$ (bitsets for protected reads, finite states for ordering, counters for cumulative spend, consumed-ID sets for one-shot approvals; `16.1 KiB` snapshot / `0.0024 ms` p95 restore after $10^6$ events vs. `94.4 MiB` full replay), authorized lifecycle reset events $\rho_P$, and version migration rules $V_P$.

### Step 2: Compile Contracts Against Relational-Immutability Evidence and Domain Scope Invariants

Before deployment, verify $\mathcal{C}_P$ with a three-valued compiler (`ACCEPT`, `REJECT`, `UNRESOLVED`) against authenticated deployment evidence $\Gamma_P$:
1. **Two-Way Partition Equivalence**: Require both
   $$\Omega_P \Leftrightarrow_\Gamma \sigma_P \quad \text{and} \quad \Omega_P \Leftrightarrow_\Gamma \kappa_P$$
   over enforced schema constraints and authenticated binder relations. Forward implication ($\Rightarrow_\Gamma$) prevents **fragmentation** (one owner split across keys or unobserved sibling events); reverse implication ($\Leftarrow_\Gamma$) prevents **coupling** (distinct owners sharing one key).
2. **Lifecycle Immutability over Point-in-Time Snapshots**: Treat a foreign key (e.g., `tasks.grant_id`) as lifecycle-stable **only** when version-pinned immutability evidence excludes reassignment; a database snapshot showing one task per grant cannot prove lifecycle equivalence and must return `UNRESOLVED` (`5/7` cases unresolved by SQL snapshots alone vs. `7/7` exact verdicts with lifecycle + immutability checks).
3. **Independent Domain Scope Invariants ($\Phi_{\mathrm{dom}}$)**: Because a contract where owner, subject, and key are all set to `task_id` is structurally self-consistent yet splits a grant-wide budget (`Table III`), check $\Omega_P$ against independently approved family invariants:
   - *Grant-wide budget*: $\Omega_P \Leftrightarrow_\Gamma (\texttt{grant\_id},)$ (including `task_id` in the key still splits the budget).
   - *One-shot approval consumption*: $\Omega_P \Leftrightarrow_\Gamma (\texttt{approval\_id},)$ unless individual consumption is explicitly tracked inside a coarser verified record.
   - *Task-local co-occurrence / IFC*: $\Omega_P \Leftrightarrow_\Gamma (\texttt{task\_id},)$, forbidding principal-wide coupling and session-local fragmentation.
   Permit exceptions only via version-bound signed attestations that do not carry over across scope edits.

### Step 3: Bind Authenticated Operation Instances and Reserve Multi-Policy State Atomically

At the trusted tool-effect gateway, resolve authenticated context $c$ and canonical event $e$ via trusted binder $\beta$ and canonicalizer $\gamma$—never from LLM-visible state handles or JSON-RPC request IDs:
1. **Authenticated Operation Instance**: Obtain a retry-stable operation instance from a durable workflow-step record or authority-issued intent token and persist `(instance, delegated_authority, canonical_action) -> effect_id` before dispatch. Retries recover the same `effect_id` even under a fresh transport request ID, whereas separately authorized calls with identical arguments receive distinct instances.
2. **Joint Transactional Reservation**: Index monitor records by `(policy, owner_key, reset_epoch)` under the pinned policy version. Inside one database transaction (`SQLite BEGIN IMMEDIATE` or `PostgreSQL`), evaluate all applicable monitors $\kappa_P(c)$, atomically reserve compatible transitions (`1` admission across `60` multi-process single-use approval races; `0` partial state/journal updates on joint denial), and write `DISPATCHED` to the effect journal before invoking the provider (`31.7 ms` p95 / `651.6 attempts/s` across `64` owners at `32` threads).

### Step 4: Reconcile External Outcomes via Receipts, Bound Uncertain Holds, and Fence Upgrades

1. **Receipt-Verified Finalization**: Finalize a reservation to `FINAL` only upon verifying a stable provider idempotency receipt or authenticated outcome query (`360/360` idempotent/queryable recovery trials reconciled with `0` duplicates vs. `60/60` duplicates in unlocked recovery). Release or compensate reservations only on authenticated provider failure.
2. **Conservative Ambiguous-Outcome Holds ($B_{\max}$)**: When a provider lacks both idempotency keys and outcome queries (`180/180` unqueryable crash trials), keep the record in `DISPATCHED` rather than re-dispatching: treat pending spend or approval consumption as reserved, treat a possibly completed confidential read as constraining downstream disclosure, prevent unconfirmed prerequisites from authorizing dependent actions, and halt new affected admissions once unresolved holds reach per-owner cap $B_{\max}$.
3. **Authorized Resets and Epoch Fencing**: Ignore runtime session closes when resetting history; reset an owner record only on authenticated lifecycle events matching $\rho_P$, and fence stale policy versions (`480/480` stale attempts fenced across `60` concurrent PostgreSQL cutovers) until a reviewed state migration completes. When bridging external session-based engines (`AgentCore`), synthesize session headers directly from verified per-policy owner keys.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Keying stateful policies to runtime thread/session | Grant budget resets on new `LangGraph` thread or `OpenAI Agents SDK` session (`80/80` unsafe commits; `112/180` co-occurrence and `117/135` ordering bypasses) | Key each policy by its compiled logical owner $\kappa_P(c)$ independent of runtime session IDs (`SPI`) |
| Keying task-local IFC policies to principal/client | Confidential read in Task A blocks benign external action in unrelated Task B (`200/280` false denials on shared channels; `960` false denials in `PersistAuthBench`) | Scope co-occurrence policies to `Task(task_id)` and verify $\Omega_P \Leftrightarrow_\Gamma \kappa_P$ (`CSI`) |
| Coherent wrong-scope contract (`Task / Task / Task` on a grant budget) | Passes structural schema and FD checks (`Cedar` accepts well-typed `task_id`; `MasuGate C5` allows `4/8` unsafe commits) | Enforce family-level domain scope invariants $\Phi_{\mathrm{dom}}$ approved separately from deployment bindings |
| Trusting LLM-visible state handles or JSON-RPC request IDs over stateless MCP | Prompt-injected agent swaps state handle (`10/10` budget bypasses) or retries with a new JSON-RPC ID (`10/10` duplicate commits) | Derive $\kappa_P(c)$ from authenticated delegation tokens and bind retry identity to durable workflow-step/intent instances |
| Retrying crashed dispatches against unqueryable providers | `60/180` already-executed external side effects fire twice when outcome is unobservable | Hold ambiguous dispatches in `DISPATCHED` up to per-owner cap $B_{\max}$ until administrative or receipt reconciliation |

## Cross-References

- [`memory-receipt-authorization-attenuation`](../memory-receipt-authorization-attenuation/SKILL.md) — Separate long-term informational memory from control-plane argument receipts and attenuate scopes across derivations (`ATLAS-Scope`).
- [`proof-carrying-capability-lease-authorization`](../proof-carrying-capability-lease-authorization/SKILL.md) — Deterministic 8-conjunct authority-transition DAG verification and sink-checked `ExecutionLease` consumption (`CapProof`).
- [`residual-auth-state-preservation`](../residual-auth-state-preservation/SKILL.md) — Preserve revocation, expiry, and approval context across delegation changes (`ResidualAuth`).
- [`truthful-interrupted-tool-call-accounting`](../truthful-interrupted-tool-call-accounting/SKILL.md) — Pre-dispatch tool-call persistence and honest unknown-outcome harness reporting on user stops and crashes (`HarnessCheck`).
- Rules: [`identity-and-protocol-governance.md`](../../rules/identity-and-protocol-governance.md), [`agent-runtime-and-context-systems.md`](../../rules/agent-runtime-and-context-systems.md)
