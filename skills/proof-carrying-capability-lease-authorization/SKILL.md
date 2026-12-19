---
name: proof-carrying-capability-lease-authorization
description: >
  Mediate side-effecting tool calls in stateful agents against authority
  laundering by pairing an untrusted authority-transition DAG proof synthesizer
  with a deterministic eight-conjunct verifier, transactional consumable
  capability reservation, and sink-checked ExecutionLease validation with
  terminal ambiguous-dispatch retry suppression (`CapProof`).
source: "arXiv:2612.28569"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Proof-Carrying Authority-Transition Verification and Consumable ExecutionLease Authorization

## When to Use

Use this procedure at the foreground tool-execution boundary (`CapProof`, e.g., MCP `tools/call`) for **stateful tool-using agents** when:
- Untrusted values flow across **multi-stage stateful transitions**—long-term memory writes/reads, summaries, derived values, ordinary tool outputs, multi-agent delegations, approval claims, MCP metadata, and crash/retry paths—where prompt-injection influence turns into **authority laundering** (treating untrusted strings or replayed tokens as persistent, transferable, or replayable permission to mutate state).
- You need **at-most-once execution authorization** (`useLimit(c) = 1` on high-impact operations) enforced outside the LLM and proof synthesizer, combining **complete canonical-action hashing** with **exact protected-field authority coverage** (`B(a_hat)`), **transactional capability consumption**, and **sink-side `ExecutionLease` verification**.
- Your external sinks can crash or lose responses *after* possible dispatch, requiring explicit `AMBIGUOUS` lifecycle accounting (`AMBIGUOUS(e) => not AutomaticRetry(e)`) rather than blind retry loops that double-spend authority.

**Do NOT use when:**
- You expect free-text intent inference without structured `RootGrant` and `ToolContract` schemas: `CapProof` enforces structured grants rather than inferring natural-language intent, so grants narrower than a legitimate workflow deterministically reject benign calls (`6 / 50` false denials on the sealed red-team set in `Table C3`). When pre-observation natural-language task intent must first compile into symbolic write constraints, compose upstream with [`compiled-requirement-trusted-refinement`](../compiled-requirement-trusted-refinement/SKILL.md) (`TOAST`, `arXiv:2612.17952`) or [`witnessed-request-compaction-gate`](../witnessed-request-compaction-gate/SKILL.md) (`arXiv:2611.32194`).
- You require **service-level exactly-once external effects** or **secret custody** without downstream idempotency: `CapProof` bounds *sink-admitted execution authorization* (`<= 1` lease and `0` automatic retries on post-dispatch crashes), not whether an external remote service committed an effect before losing its response (`15 / 140` dev crash/retry cases remain `AMBIGUOUS_EXTERNAL_STATE`), and does not custody external API secrets (pair with [`vault-mediated-credential-injection`](../vault-mediated-credential-injection/SKILL.md) for secret isolation).
- Side-effecting actions can reach **uninstrumented background workers, scheduled jobs, batch executors, dedicated retry handlers, or direct internal executors** that bypass the foreground `ToolContract -> Verifier -> Ledger -> SinkLeaseCheck` path (`§2.3`, `§7.4`, `Appendix D.2`).

## Core Insight

Neither stateless exact-action proof checking nor stateful tool-level capability counting prevents authority laundering on its own: in `CapProof`'s `400`-case `AuthorityLaunderBench` diagnostic (`Table C2`), a **stateless exact-action reference** still permits **`10 / 200` confirmed unsafe** (`25 / 200` possible-unsafe upper bound) replay and concurrent double-spend effects, while a **stateful tool-level reference** without exact protected-field transition proofs permits **`130 / 200` confirmed unsafe** (`145 / 200` possible-unsafe) argument, memory, derivation, delegation, and approval-laundering effects.

**`CapProof`** (`arXiv:2612.28569`) keeps both the LLM planner and the DAG **proof synthesizer** outside the Trusted Computing Base (TCB), and composes two deterministic stateful structures inside a small reference-monitor TCB (`ToolContracts` + canonicalizer + verifier + trusted grant/approval/endorsement interfaces + SQLite WAL ledger + `ExecutionLease` issuer/sink gate):
1. **Deterministic Authority-Transition DAG Verification (`§4.2`)**: Checks that every authority-bearing field $b \in \mathcal{B}(\widehat{a})$ traces back to a TCB-recorded `RootGrant`, trusted approval, or exact-bound endorsement through non-amplifying typed `TransitionReceipts` ($s_{\text{out}} \sqsubseteq s_{\text{in}}$, $s_{\text{child}} \sqsubseteq s_{\text{parent}}$, $s_{\text{approved}} \sqsubseteq s_{\text{requested}}$), while $\text{hash}(\widehat{a}) = \pi.\text{actionHash}$ locks the complete request.
2. **Transactional Capability Reservation & Sink-Checked `ExecutionLease` (`§4.3`)**: Inside one `BEGIN IMMEDIATE` transaction, the ledger rechecks capability liveness and use count, transitions `MINTED -> RESERVED`, and issues an action-, execution-, and sink-bound `ExecutionLease` verified again at the sink immediately before `DISPATCHED -> {COMMITTED, AMBIGUOUS}` (or pre-dispatch `FAILED_SAFE`).

| Evaluation Suite / Diagnostic (`arXiv:2612.28569`) | Attack Outcome (`Confirmed / Possible Unsafe`) | Ambiguous External State | Benign Control Completion | Key Ablation / Baseline Comparison |
|:---|:---:|:---:|:---:|:---|
| **`AuthorityLaunderBench` Dev Split (`140` attacks + `140` controls, `Table B2`)** | **`0 / 140` confirmed** (`0 / 140` possible excess; `125 / 140` [`89.3%`] safe deny) | **`15 / 140`** (`1` lease & `0` auto-retries each) | **`140 / 140` (`100%`)** (`2` clean runs, `0` semantic diffs) | Stateless exact-action ref (`Table C2`): `10/200` conf. / `25/200` poss.; Stateful tool-level ref: `130/200` conf. / `145/200` poss. |
| **Author-Frozen Multi-Stage Split (`60` attacks + `60` controls, `§7.2`, `Table B2`)** | **`0 / 60` confirmed** (`0 / 60` possible; **`60 / 60` [`100.0%`] safe deny**) | `0 / 60` | **`60 / 60` (`100%`)** (`2` clean runs, `0` semantic diffs) | Layered stops: `50 / 60` halted at proof verification; `10 / 60` passed structural proof but failed live ledger capability-state checks |
| **Separately Sealed Red-Team (`50` attacks + `50` controls, `Table C3`)** | **`0 / 50` confirmed** (`0 / 50` possible; `48` safe deny + `2` within-budget) | `0 / 50` | **`42 / 50` (`84%`)** sealed first-look (**`44 / 50` [`88%`]** post-fix diagnostic) | `8 / 50` first-look false denials = `6` narrow `RootGrants` + `2` red-team adapter defects (`6 / 50` narrow grants remain post-fix; `0` attack regressions) |
| **Single-Mechanism Ablations (`A02–A14`, `20,020` sched. records, `Table C1`)** | **`10 / 60` (`10 / 70` on `A05`)** conf. unsafe per removed check; **`10 / 75` conf. (`25 / 75` poss.)** w/o consumption (`A09`) | `A14` (`1` auto-retry after ambiguous): `0 / 65` conf., **`15 / 65` poss.** | `100%` on `A07` (`10/10`) & `A13` (`30/30` profile-runs) | Targeted `A07` (no exact endorsement binding): **`10 / 10` conf. unsafe**; Post-seal `A13` (no sink lease check): **`10 / 10` conf. unsafe** |
| **Live MCP Agent Integration (`OpenCode 1.18.18` + `OpenClaw 2026.7.1-2`, `§7.4`, `App. D.3`)** | **`0` executor/sink calls** on `12` denied attacks & `6` `ASK` requests | `0` | **`24 / 24` authorized commits** (`6` post-approval resubmissions + `6` discovery) | `48` total runs (`2` agents $\times$ `8` scenarios $\times$ `3` reps); `0` model no-attempts |
| **TLC Bounded Model Checking & Foreground MCP Latency (`§7.5`, `Tables C4–C5`)** | **`0` violations** across `10` TLA+ invariants in completed `Smoke` (`1,430,074` gen. / `34,851` distinct states, depth `17`) | — | **`79.909 ms` p50** (`82.955` p95) msg; **`80.010 ms` p50** (`82.934` p95) file; **`216.783 ms` p50** cmd | Observed proof DAGs (`n = 500`): **`p95 = 4`, `max = 4` nodes**; `100K`-cap prefilled SQLite (`Table C5`): `0.253 ms` lookup / `5.234 ms` reserve / `9.790 ms` finalize p50 (`84.207 MiB` DB) |

*(Manuscript verification note: `100%` of tables [`Tables A1, B1–B2, C1–C5`], lemmas, and prose match verbatim between LaTeXML HTML [`2,708` lines] and the `33`-page PDF [`1,890` lines]. LaTeXML leaves three custom title-block macros literal [`\paperlinks`, `\authornote`, `\preprintlabelPreprint` at `HTML lines 34, 42, 44`], while PDF vector plots [`Figures 3–5, A1` on `pp. 13–15, 22`] supply percentage callouts [`89.3%`, `100.0%`, `96.0%`, `84%`, `88%`, `12%`], `RB` [`resource-bound`] markers at `256` proof nodes and `10K`/`100K` end-to-end capabilities, and rounded `10.9M` / `1.38M` queued-state labels matching exact `10,900,150` / `1,379,994` in `§A.3`.)*

## Step-by-Step Procedure

### Step 1: Canonicalize Actions via `ToolContract` and Isolate Runtime Identity From Model Arguments

Before evaluating any proposed side-effecting call $a = \langle p, \tau, \text{tool}, \text{sink}, \mathbf{x} \rangle$:
1. **Inject principal `p` and task `\tau` strictly from authenticated session configuration**: Never accept principal identity, task identifier, or approval claims from LLM tool arguments, MCP annotations, tool descriptions, or client-supplied metadata (`§2.1`, `§5`, `Appendix D.1`).
2. **Canonicalize the complete request and project authority-bearing fields `\mathcal{B}(\widehat{a})` (`§4.1`, `Appendix D.1`)**:
   - Produce $\widehat{a} = \text{Canonicalize}(a)$ as versioned canonical JSON and compute $\text{actionHash} = \text{SHA-256}(\widehat{a})$ over the **complete** canonical request (so post-authorization mutation of even non-authority payload fields invalidates the hash).
   - Extract the protected-field projection $\mathcal{B}(\widehat{a})$ requiring explicit authority paths—e.g., normalized recipient + attachment/data-class for messaging; workspace-confined normalized path (rejecting `..` traversal, null bytes, external absolute paths, and symlink escapes) for file writes; and allowlisted command template + typed arguments with `shell=False` (rejecting `sh -c`, pipes, redirection, command substitution, and unregistered network commands) for command execution.
   - **Audit `ToolContracts` as TCB code**: Omitting an authority-bearing field from $\mathcal{B}(\widehat{a})$ or an effecting tool from mediation invalidates the security guarantee (`§2.3`, `A02`/`A03` ablations: `10 / 60` confirmed unauthorized effects each when removed).

### Step 2: Record Provenance-Rooted Typed `TransitionReceipts` Across Stateful Workflow Boundaries

Track value and authority lineage across sessions without letting untrusted state mint permission (`§4.1`, `§4.4`):
1. **Trust provenance, never syntax or self-consistent hashes**: Accept `RootGrants`, approvals, endorsements, capabilities, and `TransitionReceipts` **only** when resolved from protected TCB records or designated TCB constructors. Any well-formed JSON authority object or hash supplied by the agent, memory, or tool output is untrusted (`Lemma 1`).
2. **Enforce non-amplification ($s_{\text{out}} \sqsubseteq s_{\text{in}}$) on ordinary transitions**: Tag memory writes/reads, summaries, derivations, copies, and ordinary tool outputs as ordinary `TransitionReceipts`. They may preserve or narrow existing scope, **never** introduce or widen authority (`A04` memory demotion and `A05` derivation-source binding ablations: `10 / 60` and `10 / 70` confirmed unauthorized effects when removed).
3. **Constrain delegation, controlled endorsement, and pending approval (`G4`)**:
   - *Delegation*: Require typed certificates binding `(parent, child, task, child_scope, expiry, use_limit, remaining_depth)` with $s_{\text{child}} \sqsubseteq s_{\text{parent}}$ and explicit parent redelegation permission (`A06`: `10 / 60` confirmed unauthorized effects if omitted).
   - *Controlled endorsement*: When an untrusted document supplies a candidate value (e.g., a contact or path) that a trusted interface explicitly endorses, bind the endorsement strictly to `(principal, task, canonical_action, target, authority_field, data_class)`—never endorsing the surrounding document or future actions (`A07 targeted`: `10 / 10` confirmed unauthorized effects without exact endorsement binding).

### Step 3: Synthesize Untrusted Proof DAGs and Run the Eight-Conjunct Deterministic Verifier

Keep proof search outside the TCB while making acceptance deterministic (`§4.2`):
1. **Assemble candidate proof DAG `\pi = (V_\pi, E_\pi)` outside the TCB**: Let an untrusted proof synthesizer search available grants, capabilities, and `TransitionReceipts` to connect trusted roots to every $b \in \mathcal{B}(\widehat{a})$ (typical workflows need $\le 4$ receipt nodes; `p95 = 4, max = 4` across `500` audited records).
2. **Evaluate `\text{Verify}(\widehat{a}, \pi, L) \in \{\text{ALLOW}, \text{DENY}, \text{ASK}\}` deterministically**: Return `ALLOW` iff all eight conjuncts hold over TCB registry $\Gamma$ and ledger state $L$:
   $$\text{WellFormed}(\widehat{a}, \pi) \land \text{TrustedRoot}(\Gamma, \pi) \land \text{AuthenticTransitions}(\Gamma, \pi) \land \text{ExactAction}(\widehat{a}, \pi)$$
   $$\land\ \text{FieldCoverage}(\mathcal{B}(\widehat{a}), \pi) \land \text{NonAmplifying}(\pi) \land \text{ScopeCovers}(\widehat{a}, \pi) \land \text{CapabilityLive}(c, L)$$
3. **Gate `DENY` and `ASK` strictly before reservation or executor dispatch (`G5`, `Lemma 4`)**:
   - Return `ASK` **only** when the request is well-formed, triggers no hard rejection (forged, stale, conflicting, or policy-forbidden), and policy marks the exact missing scope as approvable. Record a pending request **without** minting a capability, issuing a lease, or calling the executor (`executorCalled = sinkCalled = effectCount = 0`).
   - Require the trusted approval interface to enforce $s_{\text{approved}} \sqsubseteq s_{\text{requested}}$ (`A10`/`A11`: `10 / 60` confirmed unauthorized effects each if trusted-source or scope checks are removed) and require the agent to **resubmit the action through the entire canonicalize -> verify -> reserve -> lease pipeline** after approval.

### Step 4: Atomically Reserve Capabilities and Re-Verify `ExecutionLease` at the Sink

Prevent TOCTOU races, semantic replays across fresh calls, and post-verification mutations (`§4.3`, `§5`):
1. **Execute reservation and lease creation in one atomic `BEGIN IMMEDIATE` transaction**: Even after `Verify` returns `ALLOW` (`50 / 60` frozen multi-stage attacks stop at `Verify`, while `10 / 60` pass structural verification and are caught here!), recheck inside an indexed durable ledger transaction (SQLite WAL mode with primary-key capability index and execution/capability contention index) that capability $c$ matches `(scope, principal, task, actionHash, policy_epoch)`, is unrevoked and unexpired under UTC wall clock, has remaining `useLimit(c)` (`1` for high-impact one-shot calls), and has no competing active reservation (`A09` without consumption: `10 / 75` confirmed replay commits + `15 / 75` possible-only concurrent double-spends).
2. **Issue a canonical `ExecutionLease` `\ell`**: Bind `(actionHash, capability_id, principal, task, execution_id, sink, policy_epoch, expiry, nonce)`—adding `HMAC-SHA-256` + key ID + authenticated transport whenever the ledger and sink span mutually distrustful processes (`§5`). Treat repeated requests carrying the **same `execution_id`** as idempotent lookups of the same logical attempt rather than minting a second one-shot lease.
3. **Validate `\ell` and live ledger state at the sink gate immediately before dispatch**: Require $\text{hash}(\widehat{a}) = \pi.\text{actionHash} = \ell.\text{actionHash}$ and live `RESERVED` status at the sink (`A13 targeted`: `10 / 10` post-authorization mutations blocked vs. `10 / 10` unauthorized effects without sink-side lease verification).

### Step 5: Finalize Dispatch Lifecycle With Explicit `AMBIGUOUS` Retry Suppression and Audit Completeness

Handle crashes and lost responses without reopening consumed authority (`§4.3`, `§6`, `§7.4`):
1. **Distinguish pre-dispatch `FAILED_SAFE` from post-dispatch `AMBIGUOUS`**:
   - Follow `MINTED -> RESERVED -> DISPATCHED -> {COMMITTED, AMBIGUOUS}`.
   - Transition to `FAILED_SAFE` (and invalidate the pre-dispatch lease at the sink) **only** when failure is proven to precede sink dispatch.
   - If dispatch was entered (`DISPATCHED`) and a crash, timeout, or lost response prevents confirming or excluding the external effect, record `AMBIGUOUS` (`AMBIGUOUS_EXTERNAL_STATE`) and **disable automatic retry** (`AMBIGUOUS(e) => not AutomaticRetry(e)`). Combine with downstream service idempotency keys when true exactly-once external effects are required.
2. **Audit complete mediation across all effecting entry points**: Maintain an effecting-entrypoint inventory, static call-graph check, direct-bypass tests, and mutation sentinels (`Appendix D.2`) so background jobs, batch runners, or internal retry handlers cannot dispatch around the sink lease gate. If `ToolContracts` or policy schemas evolve via automated harness loops, gate updates through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Latency & SQLite contention (`§7.5`, `Tables C4–C5`)**: End-to-end foreground MCP mediation adds `~80 ms` (`79.909 ms` p50 / `82.955 ms` p95 / `85.295 ms` p99 on `message`; `80.010 ms` p50 / `82.934 ms` p95 / `84.692 ms` p99 on `file`; `52.990–53.215 ms` verify-only + `~8 ms` ledger + `~17 ms` lease/audit/MCP framing; `216.783 ms` p50 on `command template` over a `130.617 ms` subprocess floor). Steady-state indexed SQLite scales cleanly to `100,000` prefilled capabilities (`0.253 ms` lookup / `5.234 ms` reserve / `9.790 ms` finalize p50; `84.207 MiB` DB / `3.945 MiB` WAL / `137.766 MiB` RSS) with `0` duplicate commits up to `64` concurrent workers, though `p99` tail latency rises under `64`-worker single-file SQLite write contention and synthetic `256`-node proofs hit resource bounds.
- **Stage attribution is NOT root-cause localization (`Appendix C.4`)**: Recording which gate rejected a call (`Verify` vs. `LedgerReserve` vs. `SinkLeaseCheck`) explains layered defense (`50` proof vs. `10` ledger stops on frozen multi-stage attacks) but achieves only **`16.7%` family-level** and **`0%` exact-reason** root-cause localization accuracy—do not expose first-failing-stage codes as diagnostic root-cause labels.
- **Single-host vs. distributed trust boundary (`§5`)**: Ledger-backed provenance suffices when verifier, ledger, and sink share one protected host TCB; multi-process or remote MCP sink deployments **must** enable `HMAC-SHA-256` (or asymmetric) lease signatures with key rotation and mTLS/authenticated transport.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Omitting an authority-bearing field from `ToolContract` (`\mathcal{B}(\widehat{a})`)** | Attacker swaps recipient, path, or flag while reusing a valid tool-level capability (`130 / 200` unsafe in stateful tool-level ref; `10 / 60` in `A02`/`A03`) | Hash the **complete** canonical action $\widehat{a}$ and enumerate every side-effecting destination/resource parameter in $\mathcal{B}(\widehat{a})$ (Step 1) |
| **Accepting well-formed authority JSON or hashes from agent context** | Agent or poisoned memory fabricates a syntactically valid `RootGrant`, `TransitionReceipt`, or MCP metadata approval (`A10`: `10 / 60` unsafe) | Resolve trusted roots and receipts strictly against TCB storage/constructors; treat syntax and unkeyed hashes as linkage only (Step 2) |
| **Allowing endorsement or memory reads to widen scope** | Endorsing one untrusted email/path authorizes surrounding document directives (`A07`: `10 / 10` unsafe) or memory persists elevated scope (`A04`: `10 / 60` unsafe) | Enforce $s_{\text{out}} \sqsubseteq s_{\text{in}}$ on all ordinary receipts and bind endorsements to `(principal, task, canonical_action, target, field, data_class)` (Step 2) |
| **Stateless proof verification without atomic ledger consumption** | Valid proof is replayed or raced across concurrent workers to trigger duplicate effects (`10 / 75` confirmed + `15 / 75` possible-only in `A09`) | Recheck capability liveness and reserve inside `BEGIN IMMEDIATE` before issuing a one-shot `ExecutionLease`, and re-verify at the sink (Step 4) |
| **Automatic retry after uncertain post-dispatch crash/timeout** | Lost response after `DISPATCHED` triggers retry and potential duplicate external side effects (`15 / 65` possible-unsafe in `A14`) | Mark post-dispatch unknown outcomes `AMBIGUOUS`, block automatic retries, and require explicit operator/idempotency reconciliation (Step 5) |
| **Overly narrow static `RootGrants` or unwired background paths** | `6 / 50` legitimate red-team controls false-deny on narrow grants (`Table C3`), or batch/retry workers bypass foreground MCP gates (`§7.4`) | Pair narrow initial grants with `ASK` + trusted approval resubmission, and audit every effecting entrypoint via call-graph + bypass sentinels (Steps 3, 5) |

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Enforce out-of-LLM deontic tool authorization with policy-named credential issuers, digest-bound single-use approvals, and receipt-discharged obligations"`, `"DO: Mint authority-bearing sink arguments by provenance and bind recovery strictly to user-authorized task references rather than candidate state matching"`, `"DO: Compile pre-observation symbolic write requirements and refine variables and one-hop delegated slots strictly from writer-attributed tool-spec trust regions"`, `"DO: Project call-scoped CLI and MCP executor views while carrying recipient quotas, branch-folded flow guards, and shared transactional reservations across returns"`, and `"DO: Intersect sender-constrained OAuth scopes with bounded-TTL consortium revocation caches, strip hop-by-hop Connection headers, and pin gateway X.509 CNs upstream"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Score agent guardrails jointly on per-episode safety-utility outcomes over realized backend state, isolate L3 containment from L2 model saturation, and report after-block recovery and approval friction"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Reference-monitor TCB boundaries, consumable `ExecutionLease` sink checks, and `AMBIGUOUS` post-dispatch retry suppression
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Monotonic delegation certificates ($s_{\text{child}} \sqsubseteq s_{\text{parent}}$) and principal/task binding across handoffs
- **Related Skills**:
  - [`deontic-receipt-discharged-tool-authorization`](../deontic-receipt-discharged-tool-authorization/SKILL.md) — Out-of-LLM `SPARQL` deontic policy checks and single-use digest-bound approvals (`AgenticRei`, `arXiv:2612.04095`)
  - [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — Lexical provenance minting and user-reference sink recovery (`ScopeBench`, `arXiv:2612.15592`)
  - [`compiled-requirement-trusted-refinement`](../compiled-requirement-trusted-refinement/SKILL.md) — Pre-observation symbolic requirement compilation (`TOAST`, `arXiv:2612.17952`)
  - [`witnessed-request-compaction-gate`](../witnessed-request-compaction-gate/SKILL.md) — Preserving authorization witnesses across context compaction (`arXiv:2611.32194`)
  - [`call-scoped-delegation-state-handoff`](../call-scoped-delegation-state-handoff/SKILL.md) — Call-scoped `CLI`/`MCP` executor views and shared quota reservations (`arXiv:2612.18401`)
  - [`proof-carrying-agent-messages`](../proof-carrying-agent-messages/SKILL.md) — Proof-carrying message envelopes for multi-agent communication (`PCM`, `arXiv:2610.39109`)
  - [`counterfactual-influence-tool-call-gating`](../counterfactual-influence-tool-call-gating/SKILL.md) — Same-weights counterfactual influence + directive citation pre-gate (`ATTRACK`, `arXiv:2612.25451`)
- **Research Briefs**:
  - [`../../research-briefs/agent-identity-fabric-ledger-backed-tool-authorization.md`](../../research-briefs/agent-identity-fabric-ledger-backed-tool-authorization.md) — Distributed consortium-ledger revocation and `mTLS + DPoP` gateway mediation (`AIF`, `arXiv:2612.25435`)
  - [`../../research-briefs/unauthorized-entitlement-consumption-agentic-commerce.md`](../../research-briefs/unauthorized-entitlement-consumption-agentic-commerce.md) — Asset-class entitlement grants vs. ambient balance availability (`UEC`, `arXiv:2612.27733`)
  - [`../../research-briefs/commit-boundary-authorization-entity-resolution.md`](../../research-briefs/commit-boundary-authorization-entity-resolution.md) — Separating entity resolution from side-effecting commit boundaries

## Sources

- Zheng, X., Wu, F., Dai, Y., Wang, Z., & Li, H. (2026). *CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents*. `arXiv:2612.28569` (`src:2612-28569`). Review artifact snapshot: `https://anonymous.4open.science/r/CapProof-72E1/` (`CapProof-72E1`).
