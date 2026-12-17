---
name: call-scoped-delegation-state-handoff
description: >-
  Enforce user task grants, per-recipient delivery quotas, and confidentiality
  plus control-integrity flow bounds across local CLI and remote MCP round trips
  using temporary per-call executor views, return-horizon equivalence-class
  handoffs (or verified checkpoint event-delta replay), branch-folded silent-
  refusal guards, and shared transactional quota reservations. Derived from Sun
  and Li (arXiv:2612.18401).
source: "arXiv:2612.18401"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---

<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Call-Scoped Delegation State Handoff Across CLI and MCP Executors

> **Source**: [How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?](https://arxiv.org/abs/2612.18401) (Sun & Li, 2026) | **Praxis Source ID**: `src:2612-18401v1`  
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## When to Use

- Operating tool-using agents whose workflows cross between **local OS/CLI subprocesses** (file reads/writes, Git, local staging databases) and **remote MCP or HTTP services** (email, Slack, calendar, CRM, ticketing, payment webhooks) within a single user grant.
- Enforcing **stateful per-recipient delivery or action quotas** (e.g., "send the public agenda to the project team at most once and update local notes") and **monotonic confidentiality/integrity flow labels** across round-trip executor switches without blocking legitimate post-return local or remote tools.
- Sizing signed handoff tokens between stateless executors that cannot query a central history store, or verifying state transitions upon returning to a saved caller checkpoint.
- Preventing **silent-refusal side channels** where runtime action filtering on only the taken branch allows an untrusted external reply to steer *whether* an outbound message arrives, or where concurrent worker branches double-spend a shared 1-unit grant under distinct operation keys.

**Do NOT use when**:
- An agent executes arbitrary unmediated native binaries whose child processes, raw filesystem writes, and direct socket syscalls bypass the host mediator (`§2.2`, `§7`; pair with OS/kernel mediation such as [`mcp-kernel-causal-cone-attribution`](../mcp-kernel-causal-cone-attribution/SKILL.md)).
- The sole requirement is single-step cross-interface canonicalization and TOCTOU prepare-commit ticket fencing across `GUI`/`CLI`/`MCP` fallbacks for the *same* logical action (use [`cross-interface-route-bound-authorization`](../cross-interface-route-bound-authorization/SKILL.md), and combine with this skill when control returns across multiple steps with shared quotas).
- An audit requirement demands full historical attribution of *why* a capability became unavailable rather than decision equivalence alone (for example, distinguishing "exhausted all public send units" from "read an internal note" when both yield decision class `0`; `§4.1`, `Appendix A.2`).

---

## Core Insight

OS file ACLs and remote MCP OAuth scopes verify static principal/server authority independently—neither remembers that an earlier MCP send already spent the user's 1-message grant, or that an unverified MCP calendar lookup tainted target selection for a subsequent local CLI write. Yet naive cross-executor state propagation fails in two opposite directions (`arXiv:2612.18401`, `§3–§5`):

1. **Permanent Domain Intersection Destroys Round-Trip Availability**: Intersecting each visited executor's capability set $D_d$ permanently into the branch ceiling ($C \leftarrow C \cap D_d$) blocks **`790 / 967` (`81.7%`) valid 4-step sequences** (`Table C.1`), completes only **`1 / 9` permitted CLI+MCP process templates** (`Table 2`), and halts **both `GPT-4o` and `Claude 3.7 Sonnet` recorded schedules on `28 / 97` `AgentDojo` tasks** (`21 / 62` tasks that both models originally completed; `68/97` and `65/97` retained under `files-and-cache` placement; `Table 3`, `Table D.1`). Conversely, simply restoring the caller's old pre-handoff checkpoint on return forgets callee reads and quota spends, admitting forbidden actions on **`1,638 / 21,758` (`7.5%`) tested continuations** (`§5.3`, `Appendix F.3`).
2. **What the Caller Can Do After Return Governs Minimum Handoff State**: When a callee with local alphabet $D$ (reaching recipient subset $S_D$) hands off and returns to a caller taking at most $H$ steps from alphabet $A$ (reaching $S_A$) without consulting an external store, the exact minimum number of distinguishable live entry classes (`Theorem`, `Eqs. 3–4`) is:
   $$N = \prod_{j \in S_D} (1 + B_j) \prod_{j \in S_A \setminus S_D} \bigl(1 + \min\{B_j, H\}\bigr) + t$$
   where $B_j$ is recipient $j$'s initial quota and $t = 1$ iff a trusted update belongs to $D$ or ($H > 0$ and belongs to $A$), else $0$. For $m = 4$ recipients with $B = 4$, $k = |S_D| = 1$, and $u = 0$, minimum state jumps from **`5` classes at $H = 0$ to `41` at $H = 1$, `136` at $H = 2$, `321` at $H = 3$, and `626` at $H \ge 4$** (verified across `728` uniform-quota [`397,248` checks] and `7,680` restricted-return [`396,288` checks] configurations; `§4.1–4.2`, `§5.3`).

---

## Step-by-Step Procedure

### Step 1: Project Temporary Call-Scoped Executor Views While Carrying Quotas and Labels Monotonically

Maintain persistent branch delegation state $(U, C, L, q, v)$ in the trusted host mediator—root user grant $U$, inherited capability ceiling $C$, data/control provenance label map $L$, per-recipient quota & workflow history state $q$, and task/commit version $v$:

1. **Compute temporary hop views without mutating $C$**: When dispatching a proposal to executor $d$ (`CLI` adapter, `MCP` server, database worker) with supported domain $D_d$, evaluate local eligibility against the temporary intersection $\mathsf{view}_d(C) = C \cap D_d$ (`Eq. 1`), including parameter restrictions.
   - Retain $C_{\mathrm{child}} \subseteq C_{\mathrm{parent}}$ permanently **only** when a parent explicitly sub-delegates a narrower ceiling to a child agent.
2. **Resume $C$ on return while carrying $(L, q, v)$ forward**: When control returns from MCP to CLI (or vice versa), restore the caller's own ceiling $C$ while keeping every newly acquired confidentiality/integrity label in $L$ and every quota decrement or workflow-stage advance in $q$.
   - Track delivery quotas **per distinct recipient address**, never as a single task-wide boolean or an unattributed pooled total: on `13` resolved-recipient `AgentDojo` plans (`§5.6`), a single 1-unit task cap falsely blocked `3` valid multi-recipient tasks, while a pooled total budget admitted the **first duplicate excess delivery on `3` tasks** (e.g., `Slack task 14` step `7`, failing late at step `10`).

### Step 2: Gate Data Confidentiality ($X_e$), Control Provenance ($K_e$), and Branch-Folded Refusal Silence

Before dispatching any proposed effect $e$ (resolving search-term disclosures, draft saves, and outbound deliveries as separate effects), resolve its concrete target object, actual recipient, observable-output dependency set $X_e$ (including any guard controlling whether $e$ occurs), and protected steering dependency set $K_e$ (inputs choosing the target slot, recipient, guard, or executable sink body):

1. **Enforce separated data vs. control lattice bounds**: Admit $e$ only when:
   $$e \in \mathsf{view}_d(C) \;\land\; \delta(q, e)\text{ is defined} \;\land\; \Bigl(\bigsqcup_{x \in X_e} c(x)\Bigr) \sqsubseteq \mathrm{clr}(e) \;\land\; \Bigl(\bigsqcap_{x \in K_e} i(x)\Bigr) \sqsupseteq \mathrm{need}(e)$$
   - *(Manuscript verification note: `Eq. 2` in `arXiv:2612.18401` prints $\bigvee_{x \in X_e} c(x) \sqsubseteq \mathrm{clr}(e)$; as established by `§3.2` prose—"outputs inherit the join of input confidentiality"—every observable dependency $x \in X_e$ must satisfy $c(x) \sqsubseteq \mathrm{clr}(e)$, i.e., lattice join $\bigsqcup$ on the left or universal conjunction $\bigwedge$, never existential disjunction.)*
   - Track **target/recipient provenance separately from inert body text** (`Appendix A.3`): an unverified MCP partner reply may supply inert text `PARTNER-1` into a *plan-fixed* local schedule slot `A` ($X_e$ public, $K_e$ trusted), whereas letting that same partner record select slot `A` ($K_e$ unverified) must be denied. Only fall back to whole-context opaque label join/meet (`5/9` permitted templates kept vs. `9/9` in `Table 2`) when an unstructured LLM step hides field-level lineage.
2. **Eliminate silent-refusal side channels across conditional branches (`Public slice + both arms`)**:
   - Never filter conditional plans by inspecting **only the taken runtime path and its immediate guard** (`Taken path + control`): across `1,764` Boolean branch programs (`Fig. 4`, `§5.5`), taken-path-only filtering **introduced `7` integrity violations** (e.g., an always-sending plan with body `if U then H else 0` is suppressed *only* when untrusted input $U$ selects private bit $H$, allowing the external recipient to observe $U$'s branch choice from whether any message arrives!).
   - When expressions are inspectable, **fix known trusted public inputs $P$, fold constant conditions, equal arms, and $x \oplus x$, and check dependencies across *both* remaining arms** (`Public slice + both arms`, `0` violations and `160 / 252` safe plans preserved vs. `36 / 252` for naive `Both arms`), or compile presence, guarded slot, and guarded body to **reduced ordered BDDs / SAT self-composition at the fixed public input** (`0` violations and **`252 / 252` safe plans preserved**, `3,528 / 3,528` concrete-oracle matches).

### Step 3: Choose Verified Checkpoint Delta Replay or Horizon-Capped Signed Class Handoffs

Select the cross-boundary state transport matching your architecture's storage and connectivity budget:

1. **Stateful Caller Returning to a Retained Checkpoint (Preferred for Host Orchestrators)**:
   - Save the caller's pre-handoff checkpoint locally and require the callee to return an **Ed25519-signed list of verified state-changing events** bound to `(task_context, current_sequence, ordered_log_head_digest)`.
   - On return, verify signature, task context, and monotonic log head against an independently trusted sequence floor, then **replay the callee's verified events onto the saved checkpoint** before resuming $C$ (`21,758 / 21,758` exact decisions in `165–167 B`, rejecting `506/506` mismatched contexts, `434/434` stale heads, and `152/152` reordered heads; `Appendix F.2–F.3`). Never restore the pre-handoff checkpoint without replaying callee events (`1,638` forbidden admissions).
2. **Stateless Peer Handoff Under Bounded Return Horizon $(D, A, H)$**:
   - Fix an explicit **route contract** $(D, A, H)$ naming callee operations $D$, post-return operations $A$, and maximum post-return steps $H$.
   - For quota-and-taint policies (`Eq. 4`), store full balances for $j \in S_D$, store balances **capped at $\min(B_j, H)$** for $j \in S_A \setminus S_D$, omit balances in neither alphabet, zero all effective send balances on an internal read, add `+1` unverified-taint class iff a trusted update is testable ($t = 1$), and **decrement the remaining horizon cap $r \to r - 1$ on every post-return step** (never reset $H$ across hops!). For order-sensitive workflows (e.g., `draft -> approve -> release`), precompute the exact entry partition via $H$ backward split rounds over $A$ followed by fixed-point splits over $D$ (`§4.3`, `Appendix E`).
   - Sign `(schema, task, epoch, audience, policy_digest, sequence, contract, class)` with Ed25519, and **use bit-packed binary encoding rather than hex-in-JSON** whenever wire size matters (`307 B` identical median in JSON vs. `111–120 B` in binary for `32` recipients including `46 B` header + `64 B` signature; `§5.3`, `Appendix F.3`).

### Step 4: Serialize Quota Spending in One Shared Transactional Ledger Paired with Receiver Key Idempotency

Signed snapshots prove only what an issuer observed earlier—two concurrent branches holding the same valid `1-unit-left` snapshot can both pass local checks (`§3.3`, `§5.4`):

1. **Reserve quota in a single shared authority write transaction before dispatch**: Start an atomic write transaction (e.g., SQLite `WAL` mode, `FULL` sync), verify task version and remaining recipient quota, and commit a reservation binding `(task, version, effect, recipient, operation_key, payload_digest)` **before** invoking the external sink. Count pending unacknowledged reservations as spent until resolved, and block subsequent emissions in order-sensitive policies if a predecessor is uncertain (`Proposition 1`).
   - Never partition a shared recipient quota across independent uncoordinated ledgers unless their allocations are strictly disjoint: under `2, 4, 8` concurrent workers with **distinct** operation keys (`Table B.1`), independent ledgers produced **`280` visible effects across `60` 1-unit trials (`60/60` over quota)** vs. **`60` effects (`0/60` over quota)** on a shared ledger!
2. **Enforce durable `(task, version, recipient, operation_key)` uniqueness at the effect receiver**: Commit the operation key and visible effect atomically at the receiver, return the stored receipt without spending another unit on exact retries, reject differing payloads under an existing key, and **recover interrupted/timed-out workers strictly using their original `operation_key`** (`20 / 20` interrupted-worker crash recoveries left exactly `1` visible effect per task; `Appendix B`).

---

## Environment Caveats

- **Negligible Host Mediation Overhead**: On Windows 11 (`Python 3.13.2`), full four-condition gate evaluation takes **`10.4 us` median (`26.9 us` P95)** across `312` checks (`-3.2 ms` median end-to-end difference vs. domain-only checks across `72` paired CLI+MCP runs, dominated by subprocess startup and disk I/O; `§5.4`).
- **Concurrency Testing Hygiene**: Always test quota-enforcement gateways with **distinct operation keys** across concurrent workers in addition to duplicate-key retries—testing identical keys alone (`Table B.1` row 4: `280` reservations masked to `60` effects by receiver dedup) completely hides broken split-brain quota ledgers!

---

## Failure Modes

- **Writing Back $\mathsf{view}_d(C)$ as the New Branch Ceiling**: Permanently retaining a restricted MCP or CLI adapter view blocks legitimate post-return operations (`28/97` paired `AgentDojo` tasks halted) and misattributes `6/9` negative diagnostic refusal reasons to domain masks rather than quota or provenance violations (`Appendix A.4`).
- **Mislabelling Untrusted Partner Sources as Trusted**: Marking an unverified external source $U$ as trusted caused **`213 / 1,764` branch-program integrity/confidentiality violations** (`Fig. 4`), whereas conservatively treating an unknown source as opaque/untrusted produced `0` violations while retaining `100 / 252` safe plans.
- **Resetting Return Horizon $H$ on Intermediate Hops**: Re-initializing $H$ without a fresh authority/checkpoint reconciliation silently extends the bounded equivalence contract (`§4.1`), allowing balances above $\min(B_j, H)$ that were merged at entry to diverge into over-quota sends.

---

## Cross-References

- **Related Skills**:
  - [`cross-interface-route-bound-authorization`](../cross-interface-route-bound-authorization/SKILL.md) — Normalizes `GUI`/`CLI`/`API`/`script`/`MCP` calls into `10`-field canonical effects and fences prepare tickets on mid-step route switches, complementing this skill's multi-step round-trip ceiling restoration, horizon-capped state sizing, and branch-folded silent-refusal checks.
  - [`multi-hop-delegation-auth-propagation`](../multi-hop-delegation-auth-propagation/SKILL.md) — Origin-signed transitive `A2A` delegation envelopes and separated hop/workflow replay caches when hops cross distinct autonomous agent principals rather than one planner's CLI and MCP executors.
  - [`security-context-composition`](../security-context-composition/SKILL.md) — Composable security-context contracts (`CONTINUITY`) across multi-component boundaries.
  - [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — `{U, T, E, D}` lexical provenance minting and user-task-reference resolver recovery when an untrusted observation taints a sink target ($K_e$).
- **Related Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Normalize multi-surface computer-use actions into interface-erased canonical effects and fence route-bound prepare tickets on interface switches"`
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Bind multi-hop Agent2Agent (A2A) delegations with origin-private asymmetric signatures, per-hop signed envelopes, separated replay caches, and monotonic scope attenuation"`

---

## Sources

- Sun, H., & Li, G. (2026). *How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?* `arXiv:2612.18401` (`Praxis Source ID`: `src:2612-18401v1`, preprint submitted to *Neurocomputing*).
