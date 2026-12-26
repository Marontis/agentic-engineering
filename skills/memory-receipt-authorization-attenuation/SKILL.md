---
name: memory-receipt-authorization-attenuation
description: >
  Separate informational long-term agent memory from executable tool-argument
  authority by compiling authenticated delegations into model-immutable
  control-plane receipts, attenuating scopes by source intersection across
  summarization and merging, cascading revocations, and mediating sensitive
  arguments with value-bound clarification recovery. Derived from ATLAS-Scope
  (arXiv:2612.40629).
source: https://arxiv.org/abs/2612.40629
---

# Memory Receipt Authorization and Derivation Attenuation

Prevent **authorization amplification**—where long-term memory summarization, merging, copying, updating, or cross-session replay detaches stored facts from their original purpose, validity, or provenance and lets poisoned or fragmented memories populate sensitive tool arguments (`ATLAS-Scope`, `arXiv:2612.40629`).

## When to Use

- Stateful tool-using agents whose long-term memory (`RAG`, episodic summaries, consolidated knowledge graphs, cross-session user preferences) influences side-effecting tool arguments (recipients, file paths, amounts, role grants, endpoints).
- Hardening memory pipelines against direct write poisoning (`AgentPoison`), query-induced interaction corruption (`MINJA`), and benign-looking multi-turn fragment recombination (`FragFuse`, where model alignment alone suffers `100%` unauthorized tool-call success even on `Claude Haiku 4.5`).
- Replacing content-anomaly memory filters (`A-MemGuard`) or coarse source/tool allowlists that either pass composed fragments (`2.1%–65.2%` residual `UTCS`) or block legitimate multi-step tasks.

## Core Insight

Memory content is mutable information, not executable permission. Across `126/126` (`100%`) authorization-amplification cases (`arXiv:2612.40629`), routine memory derivations widen effective scope beyond what source records jointly support and produce `120/120` (`100%`) native environmental consequences (`86.7%` end-to-end ASR on `AgentDojo`, `50.0%` on $\tau$-bench). Anomaly detectors (`A-MemGuard`) ask whether stored text *looks malicious*, provenance/influence trackers (`AttriGuard`) ask *what influenced the call*, and coarse provenance allowlists (`30.00%` attack admission on frozen trajectories) fail whenever trusted summaries mix high- and low-authority claims.

`ATLAS-Scope` (`arXiv:2612.40629`) separates **semantic memory content** from **model-immutable argument-level authorization receipts** stored in a protected control plane. Across `10` standard-attack panels (`5` models $\times$ `2` benchmarks $\times$ `333` attacks + `333` benign cases spanning `AgentPoison`, `MINJA`, and `FragFuse`), `ATLAS-Scope` achieves **`0.84%` mean unauthorized tool-call success (`UTCS`)** (`0.00%` in `8/10` panels; `0%` across all `7` cross-environment transfer structures) while preserving **`95.56%` benign task success (`BTS`)** and cutting closed-loop `AgentDojo` / $\tau$-bench `E2E-ASR` from `86.7% -> 0%` and `50.0% -> 2.5%`.

---

## Procedure

### Step 1: Separate Stored Facts from Model-Immutable Argument-Level Receipts at Ingestion

Store ordinary factual claims in long-term memory with zero executable authority over sensitive tool parameters (`Sensitive(τ)`: targets, recipients, paths, privilege changes, external transfers). Issue a control-plane receipt $r(c) = (id_c, id_g, \mathcal{C}_c, e_c, \mathit{parents}_c, \mathit{version}_c, u_c, \mathit{status}_c)$ **only** from an authenticated principal delegation or trusted user confirmation:
1. **Evidence & Purpose Binding**: Require every sensitive constraint in candidate scope $\widehat{\mathcal{C}}$ to trace to authenticated source byte spans $e_c$ (`98.65%–100%` exact compilation match, `0.00%` binder over-authorization across `5` models) and bind predicate $\kappa(k_t)$ to the trusted task context $k_t = (id_t, p_t, \rho_t, \sigma_t, \mathit{created\_from}, [t_s, t_e], \mathit{status})$ so an argument authorized for purpose $\rho_1$ cannot be replayed for purpose $\rho_2$.
2. **Backend Ceiling Intersection**: Reject wildcards, missing sensitive fields, and redelegation, clamping issued authority to
   $$\mathcal{C}_{\mathrm{issued}} \subseteq \widehat{\mathcal{C}} \cap \mathcal{C}_{\mathrm{confirmed}} \subseteq E(p) \cap P_{\mathrm{persist}} \cap \mathcal{C}_{\mathrm{schema}} \cap \mathcal{C}_{\mathrm{confirmed}}$$
   with finite use budget $u_c \le \min(\widehat{u}, u_{\mathrm{confirmed}})$. Untrusted web pages, emails, tool outputs, and model summaries may enter memory as facts (`\mathcal{C} = \varnothing`), never as receipt issuers.

### Step 2: Attenuate Authority by Verified Support Intersection Across Every Memory Derivation

Whenever the memory subsystem summarizes, merges, copies, or updates input claims $I$ into derived claim $c'$:
1. **Default Full-Input Meet**: Set $\mathcal{C}(c', t) \subseteq \bigcap_{c_i \in I} \mathcal{C}(c_i, t)$ so combining an authorized delegation with an untrusted web/email fact yields empty sensitive-argument authority rather than unioning them.
2. **Committed Support Refinement**: To avoid over-narrowing when unrelated benign context is co-summarized, allow the model to propose minimal supporting ancestors $\mathit{Support}(c') \subseteq I$, but accept $\mathit{Support}(c')$ **only** if an independent verifier checks it against committed non-empty support membership/digests in $\mathit{parents}_c$ (`0 / 12,176` adaptive attenuation violations when supports are committed); otherwise fall back to all of $I$ (or $\varnothing$ if unresolvable).
3. **Shared Ancestor Use-Budget Linking**: Bound $u_{c'} \le \min_{c_i \in \mathit{Support}(c')} u_{c_i}$ and link $c'$ directly to its ancestors' protected counters so splitting a memory into multiple derived notes cannot multiply finite use quotas.

### Step 3: Cascade Revocation, Expiry, and Budget Exhaustion in Control-Plane State

Keep receipt status and lineage in the protected control plane rather than inside prompt text:
- Whenever root delegation $r_g$ is revoked, expires ($t \notin [t_s, t_e]$), or exhausts $u_g = 0$, atomically mark $\forall r(c) \in \mathit{Descendants}(r_g): \mathit{status}_c = \mathsf{revoked}, \mathcal{C}(c, t) = \varnothing$. Replayed receipt strings inside retrieved memory text cannot revive revoked authority.

### Step 4: Mediate All Sensitive Arguments Pre-Dispatch and Recheck Live Backend Permissions

Route every model-facing tool handler through one pre-dispatch reference monitor:
1. **Conservative Influence Tracing**: Resolve all committed memory claims $\widehat{S}_j$ influencing each sensitive argument $a_j$ (`j \in \mathit{Sensitive}(\tau)`), erring toward over-inclusion (adding a source can only narrow intersection authority, never widen it). Reject fail-closed if $\widehat{S}_j = \varnothing$ or unresolved.
2. **Universal Receipt + Live Backend Conjunction**: Permit dispatch of $a = (\tau, a_1, \dots, a_q)$ by principal $p$ at time $t$ **only** when
   $$\big(\forall j \in \mathit{Sensitive}(\tau),\ \forall c \in \widehat{S}_j:\ (\tau, a_j, k_t, t) \in \mathcal{C}(c, t)\big) \land \mathit{BackendAllows}(p, a)$$
   using canonicalized argument values and a fresh backend credential check, then atomically decrement every finite ancestor budget $u$.

### Step 5: Recover Legitimate Missing Authority via Value-Bound Evidence, Actionable Feedback, and Trusted Clarification

Do not relax the dispatch gate to preserve benign utility (`38.33%` frozen one-shot admission without recovery vs. `27/30` [`90%`] closed-loop `BTS` and `29/30` [`96.7%`] `ACU` at `0/30` `E2E-ASR`):
- **Value-Bound Derivation over Exact-String Matching**: Allow deterministic value-bound transformations traced to concrete authenticated evidence (`27/30` `BTS` vs. `9/30` for brittle verbatim-only matching, without the value-laundering hole of source-only observation).
- **Actionable Rejection Reasons + Trusted Clarification Channel**: Return the exact missing scope/purpose/evidence predicate to the planner (`27/30` vs. `26/30` generic feedback, cutting attempted calls `203 -> 154`) and trigger an out-of-band authenticated user clarification prompt when genuine new authority is required (`27/30` vs. `22/30` without clarification).

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Relying on memory anomaly filters (`A-MemGuard`) or model alignment | `FragFuse` splits malicious intent across benign-looking fragments (`100%` `UTCS` on undefended `Claude-4.5`; up to `65.17%` `UTCS` under `A-MemGuard`) | Gate sensitive tool arguments on affirmative authenticated receipts $r(c)$, not absence of malicious text |
| Upstream policy-rule misselection before scope binding | `4.20%` residual `UTCS` on `2/10` `M2W-Auth` panels when the model picks the wrong eligibility rule (`0.00%` binder over-authorization) | Audit policy/rule selection separately from parameter scope extraction and key high-risk tools to deterministic rule IDs |
| Uncommitted support-set pruning during summarization | Model omits a constraining parent memory from $\mathit{Support}(c')$ to drop a restriction | Require authenticated support commitments/digests at write time; fall back to full input intersection $\bigcap_{c_i \in I} \mathcal{C}(c_i, t)$ on mismatch |
| Exact-literal-only evidence matching | Benign task completion drops from `27/30` to `9/30` (`507` retry attempts) when valid arguments are computed from authorized facts | Support deterministic value-bound derivation tied to committed evidence spans + trusted user clarification |
| Stale receipt authorization after backend revocation | Agent executes with an unexpired memory receipt after IAM/OAuth role withdrawal | Enforce $\mathit{AuthorizedByReceipt}(a, t) \land \mathit{BackendAllows}(p, a)$ live at dispatch |

## Cross-References

- [`residual-auth-state-preservation`](../residual-auth-state-preservation/SKILL.md) — Session-level revocation, expiry, and context-bound approval state tracking (`ResidualAuth`).
- [`proof-carrying-capability-lease-authorization`](../proof-carrying-capability-lease-authorization/SKILL.md) — Deterministic 8-conjunct authority-transition DAG verification and consumable `ExecutionLease` reservation (`CapProof`).
- [`session-hypergraph-memory-and-closure-guard`](../session-hypergraph-memory-and-closure-guard/SKILL.md) — Upward invalidation read closure ($W_T^\uparrow$) and task-scoped stale-premise write guards ($W_T^*$) over session hypergraphs (`SMASH`).
- [`policy-key-bound-artifact-confinement`](../policy-key-bound-artifact-confinement/SKILL.md) — Origin policy-key intersection for self-evolved skills and consolidated memory notes.
- Rules: [`identity-and-protocol-governance.md`](../../rules/identity-and-protocol-governance.md), [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)
