---
name: rolling-verified-stream-self-improvement
description: >
  Evolve modular agent prompts, rules, skills, and executable components online
  from batched streams of noisy, incomplete, or drifting task feedback without
  clean supervision. Separates proposal source tasks from rolling later-batch
  paired verification and monitors merged edits for dependency-closure rollback.
  Derived from RoVeRSI (arXiv:2612.25282).
source: https://arxiv.org/abs/2612.25282
repository: https://github.com/Marontis/agentic-engineering
license: CC-BY-4.0
---

# Rolling-Verified Stream Self-Improvement

> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

Use this skill when an agent must continuously refine its own modular harness
(system instructions, domain rule blocks, skills, or tool-handling code) across
arriving batches of production tasks where feedback is noisy, incomplete,
delayed, or subject to undocumented domain-rule drift.

## When to Use

- Tasks arrive sequentially in small operational batches (e.g., `8–16` tasks per
  batch) rather than as an offline clean training split.
- Post-task feedback $\widetilde{Y}$ (user corrections, ticket post-mortems,
  partially corrupted reference logs, or drifting business rules) contains
  missing, vague, incomplete, or `~8%–25%` erroneous supervision.
- Immediate single-batch prompt/skill merges absorb noisy one-off rules that
  silently degrade later batches or break dependent prompt/code blocks.
- You need bounded evolution token overhead (`1` extra counterfactual run per
  verified/monitored task–edit pair, reusing cached baseline batch outputs).

**Do NOT use when:**

- **Supervision is verified clean and stationary**: When feedback has zero noise
  and stationary ground truth, waiting a median of `2` future batches to reach
  $H_{\mathrm{merge}}$ delays valid fixes and scores `-1.13` to `-3.73` points
  below immediate merge (`68.42` vs. `72.15` on clean `RCA`; `97.75` vs.
  `98.88` on clean `ServeLearnBench` in `arXiv:2612.25282`, `Table 2`). Use a
  standard held-out gate instead.
- **Feedback noise is systematically inverted beyond the symmetric bound**:
  Under $K$-way exact-match scoring with symmetric error rate $\rho$, expected
  paired score differences satisfy $\widetilde{\Delta} = \bigl(1 - \frac{K\rho}{K-1}\bigr)\Delta$,
  which flips sign when $\rho \ge (K-1)/K$ ($\rho \ge 1/2$ for binary $K=2$),
  and coherent systematic policy errors dominating an entire task slice can
  invert local comparisons even at lower overall noise.
- **Feedback is a pure scalar bandit rating (`thumbs-up/down`) with no
  reconstructible target $\widetilde{Y}$**: Paired re-scoring $s(A_t \oplus u; I, \widetilde{Y}) - s(A_t; I, \widetilde{Y})$
  requires an actionable feedback artifact or state assertion against which a
  counterfactual re-run on input $I$ can be compared (`16/196` `RCA` items
  without a usable target must be skipped from verification scoring).

---

## Core Insight

Online self-improving agents (`GEPA`, `ACE`, `RRSI`, `Meta-Harness`,
`DREAM-RSI`) degrade sharply under noisy stream feedback (`-10.09` points on
`RCA` for `Meta-Harness`; `-24.16` points on `ServeLearnBench` for `GEPA`)
because they either commit edits on the same noisy batch that inspired them or
continually rewrite monolithic prompts without a post-merge eviction path.

**Rolling-Verified Recursive Self-Improvement (`RoVeRSI`)** prevents noisy rule
lock-in via three structural invariants:
1. **Strict out-of-source rolling verification ($t > t_u, \text{task} \notin E_u$)**:
   Candidate atomic edits $u \in \{\text{Add}, \text{Replace}, \text{Remove}\}$
   never merge on the batch or tasks $E_u$ that inspired, screened, or completed
   their outcomes; they accumulate paired score differences against the cached
   incumbent $A_t$ across subsequent batches selected **solely by task input
   $I$** (never by inspecting noisy feedback $\widetilde{Y}$).
2. **Symmetric-noise sign preservation**: Because both $A_t \oplus u$ and $A_t$
   are scored against the *same* noisy target $\widetilde{Y}$ on fresh tasks,
   random feedback noise attenuates magnitude by $1 - \frac{K\rho}{K-1}$ without
   biasing the sign of genuine improvements whenever $\rho < (K-1)/K$.
3. **Post-merge resetting adverse-count monitoring with dependency-closure
   rollback ($\operatorname{cl}(u)$)**: If a merged rule slips past verification
   (e.g., `4/14` tainted-feedback rules vs. `10/16` clean-feedback rules on
   noisy `ServeLearnBench`) or goes stale under domain drift, zero-floored
   cumulative adverse differences $W_u$ evict $u$ **together with every
   downstream edit depending on $u$** cleanly from base $A_0$.

On noisy streams (`arXiv:2612.25282`, `Table 1`), this retains **`76.8%` of
clean gain on `RCA`** (`50.44 -> 64.25` noisy `#1`, vs. `57.89` `Meta-Harness`
and `61.84` `RRSI`) and **`89.5%` of clean gain on `ServeLearnBench Banking L1`**
(`49.44 -> 92.70` noisy `#1`, vs. `69.10` `GEPA`, `88.20` `Meta-Harness`, and
`89.89` `DREAM-RSI`) while spending **`~37%` fewer evolution tokens than
`Meta-Harness` and `~63%` fewer than `DREAM-RSI`**.

---

## Procedure

### Step 1: Decompose the Agent into Addressable Components and Freeze Within Each Batch

Represent the agent starting from initial baseline $A_0$ as a deterministic
composition $A_t = \operatorname{Compose}(A_0, U_t)$ over an ordered set of
merged atomic changes $U_t$ targeting named modular components (individual
instruction sections, domain-rule blocks, skill files, or tool-wrapper
functions) with explicit prerequisite links:

1. Group incoming stream tasks into fixed-size operational batches $B_t$ (e.g.,
   $|B_t| = 12$).
2. **Freeze $A_t$ for the entire batch $B_t$**: Execute $A_t$ once on every task
   $x = (I, \widetilde{Y}) \in B_t$, serve its outputs, and cache both the
   baseline output and its feedback-aligned score $s(A_t; I, \widetilde{Y}) \in [0, 1]$
   (skipping verification scoring on items whose feedback $\widetilde{Y}$ lacks
   an evaluable target). Never mutate $A_t$ mid-batch.

### Step 2: Run Out-of-Source Paired Verification on Pending Edits ($t > t_u$)

For each pending candidate change $u$ proposed at an earlier batch $t_u < t$
with recorded source-task exclusion set $E_u$ and declared input scope:

1. **Input-only task matching with source exclusion**: From $B_t \setminus E_u$
   (excluding any repeated task ID that appeared in $E_u$), select up to
   $m_{\mathrm{in}}$ **in-scope** tasks (`8`–`12` per batch) plus
   $m_{\mathrm{out}} = 1$ **out-of-scope** canary task to catch unintended
   collateral regressions, matching **strictly on task input $I$** without
   reading $\widetilde{Y}$.
2. **Single extra counterfactual run per pair**: Form the trial agent
   $A_t \oplus u$ (applying $u$ and any unmerged prerequisites in its DAG), run
   it once on each selected task $I$, and reuse the cached Step-1 baseline score
   to update cumulative evidence $S_u$ (initialized at `0`) and separate
   in-scope evidence $S_u^{\mathrm{in}}$:
   $$d_u(x) = s(A_t \oplus u; I, \widetilde{Y}) - s(A_t; I, \widetilde{Y}), \qquad S_u \leftarrow S_u + d_u(x), \qquad S_u^{\mathrm{in}} \leftarrow S_u^{\mathrm{in}} + \mathbf{1}[x \in \text{scope}(u)]\, d_u(x)$$
3. **Evaluate verification thresholds and finite expiry**:
   - **Mark for merge** if $S_u \ge H_{\mathrm{merge}}$ (default `1.0`) **AND**
     $S_u^{\mathrm{in}} > 0$ (so an edit never merges on out-of-scope noise
     alone).
   - **Mark for rejection** if $S_u \le -H_{\mathrm{reject}}$ (default `-1.5`).
   - **Expire unverified stale candidates** if $u$ exceeds its maximum waiting
     horizon (`6`–`10` batches) or fails to match any in-scope inputs for `3`
     consecutive batches (or reaches `12` nonzero comparisons without crossing
     $H_{\mathrm{merge}}$).

### Step 3: Monitor Merged Edits and Evict Dependency Closures ($\operatorname{cl}(u)$)

For each currently active merged edit $u \in U_t$:

1. **Select a lightweight monitoring sample**: From $B_t$ (matching by input $I$
   only), sample up to `4`–`6` in-scope tasks plus `1` out-of-scope task.
2. **Reconstruct the closure-ablated counterfactual $A_t \ominus u$**: Compute
   the dependency closure $\operatorname{cl}(u)$ containing $u$ and **all**
   merged edits in $U_t$ that transitively depend on $u$, and reconstruct
   $A_t \ominus u = \operatorname{Compose}(A_0, U_t \setminus \operatorname{cl}(u))$
   from $A_0$ so removing a prerequisite never leaves dangling references (e.g.,
   a downstream prompt block referencing an `output.confidence` field added by
   $u$).
3. **Update zero-floored resetting adverse evidence $W_u$**: Run $A_t \ominus u$
   once per monitored task and reuse the cached Step-1 score of $A_t$:
   $$W_u \leftarrow \max\!\left\{0,\; W_u - \bigl[s(A_t; I, \widetilde{Y}) - s(A_t \ominus u; I, \widetilde{Y})\bigr]\right\}$$
   Positive contributions where $u$ still helps pull $W_u$ back toward `0`
   (absorbing isolated noisy feedback outliers), whereas persistent harm under
   corrupted rules or domain drift accumulates until $W_u \ge H_{\mathrm{remove}}$
   (default `3.0`), marking $\operatorname{cl}(u)$ for atomic removal.

### Step 4: Apply Atomic Batch-Boundary Updates and Propose New Traceable Edits

At the boundary after Step 2 and Step 3 finish on batch $B_t$:

1. **Apply removals and merges**: Remove $\operatorname{cl}(u)$ for any merged
   edit reaching $W_u \ge H_{\mathrm{remove}}$, merge pending edits reaching
   $S_u \ge H_{\mathrm{merge}} \land S_u^{\mathrm{in}} > 0$ into $U_{t+1}$, and
   record all merge, rejection, expiry, and closure-removal outcomes in a
   persistent **proposal memory ledger**.
2. **Propose localized edits with full source-task exclusion $E_u$**: Inspect
   low-scoring tasks in $B_t$ alongside the current modular state $U_{t+1}$ and
   the proposal memory ledger (preventing re-proposal of previously rejected or
   evicted rules). Emit atomic typed edits $u \in \{\text{Add}, \text{Replace}, \text{Remove}\}$
   with:
   - explicit target component ID and prerequisite edit IDs,
   - explicit input-matching scope predicate $\text{scope}(u)$ (never feedback-conditioned),
   - creation batch $t_u = t$, and
   - **complete source-task set $E_u$** containing *every* task ID used to
     diagnose the failure, screen the draft edit on $B_t$, or complete missing
     outcome context—guaranteeing zero data reuse when Step 2 begins at $t + 1$.

### Step 5: Promote Persistent Checkpoints Behind the Frozen Acceptance Gate

Online rolling verification governs **stream-time working-set admission** under
noisy feedback, not permanent safety-critical or release-branch promotion:

- Keep safety invariants, sandbox policies, permission boundaries, and the
  verification/monitoring thresholds outside the proposer's editable component
  set.
- Before promoting a consolidated snapshot $A_t = \operatorname{Compose}(A_0, U_t)$
  as a persistent production release, pass it through
  `"DO: Pass every self-modification through one acceptance gate"`
  ([`recursive-improvement.md`](../../rules/recursive-improvement.md)): verify
  no regression beyond baseline noise margin $\delta$ on previously-correct and
  clean held-out anchor tasks, and enforce zero tolerance on the immutable
  negative security testbed.

---

## Environment & Model Caveats

- **Verification vs. clean-stream latency trade-off**: In `arXiv:2612.25282`,
  verified edits waited a median of `2` future batches before merging, filtering
  tainted proposals on noisy `ServeLearnBench` from `14` screened (`of 30` total
  screened) down to **`4 / 14` (`28.6%`) merged** while admitting **`10 / 16`
  (`62.5%`)** clean-feedback proposals (`14` total merges vs. `21–22` unverified
  merges). Do not pay this `2`-batch delay on offline benchmarks with verified
  noiseless ground truth.
- **Scorer alignment**: When feedback $\widetilde{Y}$ is unstructured text
  (e.g., root-cause summaries in `RCA`), use a frozen deterministic or
  high-effort rubric scorer (`0 / 0.5 / 1` issue coverage) that evaluates both
  $A_t$ and $A_t \oplus u$ identically against $\widetilde{Y}$; when feedback is
  structured terminal state (e.g., `ServeLearnBench` banking account state), use
  deterministic state comparison (`0 / 1`).
- **Repeated task IDs across batches**: Streams with recurring incident or user
  templates (`48` noisy variants over `148` base tasks in `RCA`) must key $E_u$
  on canonical task/template identity rather than batch-row index alone so
  repeated variants of a proposal's inspiration task cannot self-verify $u$.

## Failure Modes

| Failure Mode | Symptom | Mitigation |
|:-------------|:--------|:-----------|
| **Source-Task Leakage into $S_u$** | $E_u$ logs only the primary failed example while omitting same-batch screening tasks, inflating $S_u \ge 1.0$ on noisy rules | Log *every* task touched during diagnosis, draft screening, or outcome lookup into $E_u$, and key $E_u$ by canonical task ID (`Step 4.2`). |
| **Feedback-Conditioned Scope Selection** | Matching tasks to $u$ using words from $\widetilde{Y}$ lets correlated noisy labels select their own verification slice | Restrict $\text{scope}(u)$ strictly to pre-execution task input $I$ (`Step 2.1`, `Step 3.1`). |
| **Dangling Prerequisite Rollback** | Evicting an early edit $u_1$ leaves downstream edit $u_2$ referencing fields, helpers, or prompt tags introduced by $u_1$ | Track an explicit edit prerequisite DAG and always test and evict the full transitive closure $\operatorname{cl}(u)$ from $A_0$ (`Step 3.2`). |
| **Out-of-Scope Noise Merge** | An edit scores `+1.0` by lucky variance on its `1` out-of-scope canary while scoring `0.0` in-scope | Require **both** $S_u \ge H_{\mathrm{merge}}$ and strictly positive in-scope gain $S_u^{\mathrm{in}} > 0$ (`Step 2.3`). |
| **Re-Proposing Evicted Noisy Rules** | After $W_u \ge 3.0$ evicts a bad rule, recurring noisy feedback causes Step 4 to synthesize the same rule again | Persist rejected, expired, and evicted edits with failure evidence in the proposal memory ledger (`Step 4.1`). |

## Cross-References

- [`recursive-improvement`](../../rules/recursive-improvement.md) — Always
  subordinate persistent checkpoint promotion to `"DO: Pass every self-modification through one acceptance gate"`, and keep constitutional safety thresholds outside autonomous edit scope.
- [`regret-guided-continual-harness-evolution`](../regret-guided-continual-harness-evolution/SKILL.md) — Reference-free continual playbook gating (`GUARD`, `arXiv:2611.23476`) when *no* external feedback $\widetilde{Y}$ arrives and edits must be scored via Turn-0 checklists.
- [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md) — Falsifiable behavioral-hypothesis memory admission and EMA violation eviction (`FGSE`, `arXiv:2611.14326`).
- [`feedback-poisoning-skill-promotion-guard`](../feedback-poisoning-skill-promotion-guard/SKILL.md) — Adversarial backdoor screening (`SkillOpt`, `arXiv:2611.09348`) when stream feedback may contain targeted prompt-injection payloads rather than random or drifting policy errors.
- [`online-fer-statistical-acceptance`](../online-fer-statistical-acceptance/SKILL.md) — Anytime-valid betting e-values (`TRUST`, `arXiv:2611.10787`) for controlling False Evolution Rate over subsampled online comparisons.
- [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Bounded editable component sets (`RRSI`, `arXiv:2609.24972`).

## Sources

- Liu, H., Wu, Z., Dong, Z., Han, Y., Li, J., Wu, X., Sun, H., Mao, R., Liu, Z., & He, Q. (2026). *RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams*. `arXiv:2612.25282` (`src:2612-25282v1`).
