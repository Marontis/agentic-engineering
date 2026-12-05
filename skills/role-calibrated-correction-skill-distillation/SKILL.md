---
name: role-calibrated-correction-skill-distillation
description: >
  Distill stepwise tool-verified self-correction trajectories into reusable
  solver-facing text skills without ground-truth labels by halting verification
  at the first failed claim, enforcing itemwise solver-role calibration both
  before and after skill-library aggregation, and keeping the runtime verifier
  unconditioned on the evolved skill library.
source: "arXiv:2612.03069"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Role-Calibrated Skill Distillation from Stepwise Self-Correction

## When to Use

Use this procedure when building a test-time or offline skill-evolution loop around a frozen LLM agent (`Solver` + `Stepwise Corrector`) on multi-step reasoning, mathematical derivation, symbolic/quantitative analysis, or constraint-checked synthesis tasks where:
- You can verify intermediate claims programmatically or with external computation tools (Python, SymPy, SQL/schema checks, domain calculators) **without ground-truth reference answers** at adaptation time.
- Standard self-correction (`Self-Refine`, `ProgCo-Py`) repairs individual episodes at high token cost (`17,004.5k` tokens/problem in `ProgCo-Py`) while discarding diagnostic experience after each task, whereas uncalibrated memory/playbook accumulators (`Dynamic Cheatsheet`, `ACE`, `EvoLib`) store post-hoc critique phrasing that fails to transfer or degrades initial solving (`-7.6` pp and `-1.8` pp on `GPT-5.6-Luna`).
- You have at least a **moderate per-problem call budget (`>= 32` model calls/problem)** across the adaptation batch (or are distilling a reusable `<= 30`-skill library offline for zero-shot deployment to unseen tasks).

**Do NOT use when:**
- **No executable or programmatic claim check exists** and you only want cheap single-problem inference scaling: use neutral full-solution Markovian carryover (`< 1,000` prompt tokens, `f / (f + b) > acc_1`) in [`markovian-refinement-test-time-scaling`](../markovian-refinement-test-time-scaling/SKILL.md) (`TT-RSI`, `arXiv:2611.30965`), or `2–3` rounds of lightweight feedback under tight `< 16`-call/problem caps (`Self-Refine` beats `SC2SE` at `16` calls: `65.9%` vs. `55.3%` in `Table 19`).
- **Your base model falls below a `~25%` initial competence floor** on the domain without a held-out validation rollback gate: on `GPT-5.6-Luna` (`23.5%` base `ACC`), unvalidated skill accumulation trailed skill-free stepwise correction (`48.2%` vs. `52.4%`, `Table 2`).
- **You are patching `SKILL.md` around inspectable local CLI/Python helper scripts** where errors stem from API flag/contract mismatches rather than domain reasoning: use AST-indexed script-contract alignment in [`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md) (`VISE`, `arXiv:2611.32480`) instead.
- **Training trajectories or external feedback channels may be adversarially poisoned**: pair literal abstraction with leave-one-edit-out (`LOEO`) carrier decoupling in [`feedback-poisoning-skill-promotion-guard`](../feedback-poisoning-skill-promotion-guard/SKILL.md) (`arXiv:2611.09348`).

## Core Insight

Raw self-correction feedback speaks from the **corrector's post-hoc perspective** (*"Step 3 divided by $z$ and missed $z = 0$ found by the script"* or *"candidate root 110 was omitted from the verification list"*), whereas a `Solver` tackling a new problem sees **only the problem conditions**—and merging new rules into an existing skill library frequently reintroduces critique-dependent phrasing (**role drift**).

In `SC2SE` (`arXiv:2612.03069`, evaluated across `DeepSeek-V4.1-Flash`, `DeepSeek-V4-Pro`, `Qwen3.6-35B-A3B`, and `GPT-5.6-Luna` on `170` competition problems spanning `AIME 2024` [`30`], `AIME 2025` [`30`], `BRUMO 2025` [`30`], `HMMT Feb 2025` [`30`], and `AMO-Bench` [`50`] without ground-truth learning feedback):
1. **Dual-stage pre- and post-aggregation Role Calibration (`\mathcal{A}_{\mathrm{cal}}`) is the decisive lever for skill usability**: In a controlled seed-matched ablation on `DeepSeek-V4.1-Flash*` (`Appendix B.3, Table 10`), enabling itemwise solver-role checks before and after library aggregation lifted **skill-assisted initial accuracy (`SC2SE_init`) by `+7.1` pp (`58.2% -> 65.3%`)** and **post-correction accuracy (`SC2SE_corr`) by `+3.5` pp (`72.9% -> 76.5%`)**, outperforming `EvoLib` (`65.9%`) by **`+10.6` pp** (`Table 9`).
2. **Skill accumulation and stepwise tool-backed correction compound rather than substitute**: Across all `4` models (`Table 1`, `Table 11`), label-free `SC2SE_init` reached **`47.1%` mean `ACC` (`+4.9` pp over `42.2%` `Base`, `95% CI [1.6, 8.2]`; `+5.5` pp `[1.4, 9.6]` across `Flash`/`Pro`/`Qwen 35B`)**, beating both `Dynamic Cheatsheet` (`42.8%`) and ground-truth-assisted `ACE` (`44.1%`). Following `SC2SE_init` with skill-blind stepwise correction (`SC2SE_corr`) reached **`64.6%` mean `ACC` (`+22.4` pp over `Base` `[18.1, 26.6]`, `+14.3` pp above the strongest baseline `Self-Refine` `50.3%`, and `+15.2` pp above `ProgCo-Py` `49.4%`)**, winning `19/20` model–dataset cells and repairing **`47.1%` of initial errors at `5.7%` regression** (`Fig. 5`, vs. `8.4%` repair / `1.2%` regression for `ProgCo` and `14.8%` / `9.3%` for `ACE`).
3. **First-inconsistency halting slashes verification tokens by `93.8%` while skills transfer zero-shot across datasets and years**: Stopping forward checks at the first failed claim beat `ProgCo-Py` on `DeepSeek Flash` by **`+12.4` pp (`74.7%` vs. `62.4%`, unrounded `21/170 = +12.35` pp; `12.3` pp from rounded table values) using `6.2%` as many tokens (`1,055.3k` vs. `17,004.5k` tokens/problem, `Table 18`)**, and prevailed under equal replay caps (`77.6%` vs. `66.5%` `ProgCo-Py` and `65.9%` `Self-Refine` at `64` model calls + `16` Python runs, `Appendix E.4`). Frozen `30`-skill leave-one-dataset-out libraries lifted unseen-dataset `DeepSeek Flash` initial accuracy **`52.9% -> 60.0%` (`+7.1` pp, `Fig. 6`)**, and pooled `2025` libraries transferred zero-shot to unseen `AIME 2026` + `HMMT Feb 2026` (`+6.35` pp initial lift on both `DeepSeek Flash*` [`63.49% -> 69.84%`, `80.95% -> 84.13%` post-corr] and `GPT-5.6-Luna` [`23.81% -> 30.16%`, `50.79% -> 57.14%` post-corr], `Table 8`).

## Step-by-Step Procedure

### Step 1: Collect First-Inconsistency Stepwise Correction Trajectories (`\mathcal{A}_{\mathrm{sol}} \to \mathcal{A}_{\mathrm{cor}}^{\mathrm{corr}}`)

For each unlabeled task $x$ in batch $\mathcal{P}$ under current skill library $L^{(i)}$ (`temperature = 0`, non-thinking deterministic decoding):
1. **Generate a skill-guided initial solution `(y_0, a_0)`**: Inject $L^{(i)}$'s skill titles and guidance into `\mathcal{A}_{\mathrm{sol}}`'s system prompt with explicit anti-copying rules (*"Use the skill document only as reusable problem-solving experience; never treat it as a source of numbers, conclusions, or final answers without deriving them anew"*), passing problem $x$ separately.
2. **Run ordered forward claim verification and halt at the first failure**: Have `\mathcal{A}_{\mathrm{cor}}^{\mathrm{corr}}` (**which does NOT read $L^{(i)}$**, keeping verifier priors independent of solver skills) draft a forward verification plan from $x$'s original conditions and check key claims sequentially—invoking Python/symbolic tools for exact arithmetic, algebraic identities, or candidate enumeration, and caching identical tool calls within the same problem:
   - **Short-circuit on first substantive inconsistency**: Immediately stop remaining checks, emit localized diagnostic feedback, and synthesize a complete revised solution $(y_k, a_k)$ that **re-derives every downstream step depending on the broken claim** rather than patching a single line. (If a discrepancy stems from a flawed verification check rather than a wrong derivation, allow `\mathcal{A}_{\mathrm{cor}}` to retain the solution, justify why, and refine the plan.)
   - **Rebuild vs. refine the verification plan**: Across up to $K = 3$ correction rounds, rebuild the verification plan from scratch whenever extracted answer $a_k$ changes, and refine the existing plan if $a_k$ is unchanged. Enforce soft/hard caps on consecutive tool calls per round.
3. **Quarantine tool-execution faults and freeze initial self-verification labels**: Exclude any trajectory whose verification aborted due to a tool/runtime execution error from skill distillation (`D^{(i)}`), and lock each surviving trajectory's `success`/`failure` label strictly to whether **initial answer `(y_0, a_0)` passed complete self-verification** (storing raw tool logs and verification scripts outside the distillation prompt).

### Step 2: Compress Supporting Solutions Selectively & Distill Candidate Edits (`\mathcal{A}_{\mathrm{evo}}^{\mathrm{reflect}}`)

1. **Preserve diagnostic anchors verbatim under context pressure**: Partition `D^{(i)}` into verified-success and failed-then-revised minibatches. Only when a reflection request hits the context-window threshold, trigger selective compression that **keeps the problem text, extracted answer, verification verdict, and first feedback item verbatim** while summarizing verbose initial/revised solution bodies (`-67.6%` [`133.2k -> 43.2k` tokens] on `DeepSeek Flash` and `-86.4%` [`137.4k -> 18.7k` tokens] on `DeepSeek Pro`, `Fig. 9`).
2. **Propose atomic, literal-free skill edits**: Prompt `\mathcal{A}_{\mathrm{evo}}^{\mathrm{reflect}}` to contrast the `Initial Response` against downstream `Forward` verification and `Revised Response` records, isolate the **first substantive failure** (or reusable strategy on verified-clean traces), and emit structured `add` / `replace` / `delete` proposals where each atomic skill carries a concise `title` and `guidance` free of task-specific numbers, variable names, or answers.

### Step 3: Enforce Dual-Stage Solver-Role Calibration Before and After Library Merging (`\mathcal{A}_{\mathrm{cal}}`)

Never merge raw reflection edits directly into $L^{(i)}$. Pass proposals through `\mathcal{A}_{\mathrm{cal}}` **twice**:
1. **Stage 2a — Pre-Aggregation Role Calibration (`E_{\mathrm{ref}}^{(i)} = \mathcal{A}_{\mathrm{cal}}(E, L^{(i)})`)**:
   - Evaluate each candidate skill $s$ individually against a strict **information-dependency invariant**: *Can a fresh solver apply $s$ from a new problem's stated conditions alone, with zero access to an existing draft, forward-verification script, tool output, or error feedback?*
   - Map each skill to one of three outcomes (`Eq. 3`):
     - **Pass ($s$)**: Already phrased as a precondition-triggered solver action or self-check (e.g., *"When lifting solutions of $f(x) \equiv 0 \pmod{p^k}$, first enumerate ALL distinct roots modulo $p$"*). Cache its content hash in a role-approval cache (`58–239` reused checks per model in `Table 23`).
     - **Minimal literal role-repair ($\tilde{s}$) + re-check**: Rewrite *only* clauses tied to post-hoc verification/correction into problem-condition triggers while preserving Role-consistent mathematical/domain text as literally as possible (no stylistic polishing, expansion, or added examples), then re-run the role check once.
     - **Discard ($\bot$)**: Drop any skill whose guidance remains meaningless without post-hoc error knowledge or fails re-checking; drop any `add`/`replace` proposal whose skills are all rejected.
2. **Stage 2b — Merge, Post-Aggregation Role Re-Check & Budgeted Ranking**:
   - Run `\mathcal{A}_{\mathrm{evo}}^{\mathrm{merge}}(E_{\mathrm{ref}}^{(i)}, L^{(i)})` to reconcile duplicates and conflicts while preserving applicability conditions.
   - **Immediately run `\mathcal{A}_{\mathrm{cal}}` a second time** on the merged proposals (`E_{\mathrm{merge}}^{(i)}`, reusing cached approvals for unchanged text) to catch **merge-induced role drift**; on any technical/schema error in `\mathcal{A}_{\mathrm{cal}}`, fail closed to $L^{(i+1)} = L^{(i)}$.
   - Rank surviving proposals within per-round edit cap $b_i$ (`|E_{\mathrm{sel}}^{(i)}| \le b_i$; always run generality/anti-trigger screening per [`feedback-poisoning-skill-promotion-guard`](../feedback-poisoning-skill-promotion-guard/SKILL.md) if inputs are untrusted) and validate target IDs before programmatic `Apply` to form candidate $L^{(i)\prime}$.

### Step 4: Gate Library Retention & Cross-Task Selection

1. **Do NOT accept all structurally valid edits blindly across fixed rounds**: In `SC2SE`'s raw `4`-round same-pool loop, accepting every structurally valid edit caused `Qwen3.6-35B-A3B` on `AIME 2025` to peak at **`70.0%` initial `ACC` at Update 3 before dropping `-16.7` pp to `53.3%` at Update 4** (`6.7%` repair vs. `13.3%` regression vs. empty library, `Table 16`). Track verification pass rate and held-out validation performance each round, stop early on plateau per [`self-evolution-stopping-rule`](../self-evolution-stopping-rule/SKILL.md), and pass any persistent skill library $L^{(T)}$ through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (verifying zero regression beyond baseline noise margin $\delta$ on protected previously-correct cases and held-out tasks, plus strict zero tolerance on your negative security testbed).
2. **Bound prompt size for cross-dataset deployment**: When pooling evolved libraries across cohorts (`90–200` cumulative additions in `Table 15a`), select a compact set (`~30` skills, `<= 8,000` rendered tokens) jointly optimizing actionability, coverage, and complementarity (`+7.1` pp zero-shot `SC2SE_init` lift in `Appendix B.2`; see [`capability-aware-skill-selection`](../capability-aware-skill-selection/SKILL.md)).

### Step 5: Execute Two-Stage Inference (`Skill-Assisted Solve -> Skill-Blind Stepwise Correction`)

At deployment on target task $x$ with frozen gated library $L^*$ (`Eq. 5`):
1. Run `\mathcal{A}_{\mathrm{sol}}(x; L^*)` to produce a skill-guided initial solution $(y_{\mathrm{init}}, a_{\mathrm{init}})$ (use standalone when `1`-call latency is required: `+4.9` to `+7.1` pp zero-shot gain).
2. Pass $(x, y_{\mathrm{init}}, a_{\mathrm{init}})$ to **skill-blind `\mathcal{A}_{\mathrm{cor}}^{\mathrm{corr}}`** (`<= 3` rounds, halting at first failed claim). Because `\mathcal{A}_{\mathrm{cor}}` verifies claims directly from $x$ without reading $L^*$, stage-2 regressions fall to **`0.0%` on `DeepSeek Flash`, `Qwen 35B`, and `GPT-5.6-Luna` (`2.4%` on `DeepSeek Pro`)** while adding another **`+7.6` to `+25.9` net percentage points** (`Table 15b`).

## Environment Caveats

- **Call-budget crossover (`16` vs. `>= 32` calls/problem)**: Including `4`-round skill learning and candidate verification (`Table 19`), `SC2SE` trails lightweight `Self-Refine` under a tight **`16`-call/problem cap (`55.3%` vs. `65.9%`)**, overtakes all baselines at **`32` calls (`71.8%` vs. `65.9%`)**, and peaks at **`64–128` calls (`79.4%` vs. `67.6%` `ProgCo-Py` and `65.9%` `Self-Refine`)**. Amortize skill distillation offline or across recurring batches rather than tiny one-off `<= 16`-call budgets.
- **Weak-executor floor (`< 25%` base accuracy)**: On `GPT-5.6-Luna` (`23.5%` `Base`), `L^{(4)}` grew aggressively (`73` initial + `127` later additions, `Table 15a`) and lifted `SC2SE_init` (`23.5% -> 26.5%`) and cross-year `2026` transfer (`23.81% -> 30.16%` init, `50.79% -> 57.14%` post-corr, `Table 8`), yet same-pool `SC2SE_corr` (`48.2%`) trailed no-skill `SC2SE` (`52.4%`, `Table 2`). Adapt or prune verbose libraries for weak executors ([`capability-matched-skill-adaptation`](../capability-matched-skill-adaptation/SKILL.md)).
- **Manuscript & API snapshot provenance**: Note that `_html.txt` omits the four `Appendix F.3` prompt boxes preserved in `_pdf.txt` (`pages 30–31`), swaps author emails on the title block, and prints section numbers (`Table B.3`) on several appendix `\ref`s; also, `Tables 8–10, 19–20, 22` use an updated provider snapshot (`DeepSeek Flash*`, `76.5%` `SC2SE_corr`) after the main-table snapshot (`DeepSeek Flash`, `74.7%`) was retired (`Appendix B.2.1` fn. `1`).

## Failure Modes

- **Skipping `Role Calibration` (`-7.1` pp initial drop)**: Merging raw reflection rules leaks corrector-only phrasing (*"re-check the failed branch from feedback"*), confusing the `Solver` and dropping `DeepSeek Flash*` initial accuracy from `65.3%` to `58.2%` (`Table 10`).
- **Calibrating only *before* merge**: Deduplicating and rewriting `E_{\mathrm{ref}}` against $L^{(i)}$ reintroduces meta-commentary about prior errors unless `\mathcal{A}_{\mathrm{cal}}` runs **again** post-merge.
- **Feeding evolved skills into the `Stepwise Corrector`**: Conditioning `\mathcal{A}_{\mathrm{cor}}` on $L^*$ couples solver heuristics with verifier checks so both miss the same edge case; keep `\mathcal{A}_{\mathrm{cor}}` anchored strictly to $x$ and tool execution.
- **Unconditional late-round library updates (`Update-4` regression)**: Accepting every valid edit without a held-out non-regression gate caused `Qwen 35B` `AIME 2025` initial accuracy to fall from `70.0%` (`Update 3`) to `53.3%` (`Update 4`, `-6.7` pp below `60.0%` empty library; `Table 16`).

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Decompose skills to subtask level"`, `"DO: Write skill bodies as natural-language text, not code"`, `"DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code"`, and `"DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Stop self-evolution loops on sequential evidence, not a fixed round budget"`, `"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"`, `"DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone"`, and `"DO: Scale unlabeled inference-time compute via neutral full-solution Markovian refinement and adjacent-pair distillation rather than consensus pseudo-labeling"`
- **Spec Templates**:
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Dual-stage solver-role skill admission, `8k`-token selection caps, and rollback gating
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Separating skill-guided solving from skill-blind stepwise verification
- **Related Skills**:
  - [`markovian-refinement-test-time-scaling`](../markovian-refinement-test-time-scaling/SKILL.md) — Tool-free neutral Markovian refinement (`TT-RSI`, `arXiv:2611.30965`)
  - [`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md) — AST-grounded `SKILL.md` revision when helper scripts exist (`VISE`, `arXiv:2611.32480`)
  - [`anti-leakage-sparse-feedback-memory-distillation`](../anti-leakage-sparse-feedback-memory-distillation/SKILL.md) — Verdict-anchored memory distillation under binary pass/fail (`ZhuLong-SE`, `arXiv:2611.26912`)
  - [`feedback-poisoning-skill-promotion-guard`](../feedback-poisoning-skill-promotion-guard/SKILL.md) — Literal-abstraction and `LOEO` defenses for `SkillOpt`-style edit loops (`arXiv:2611.09348`)
  - [`capability-aware-skill-selection`](../capability-aware-skill-selection/SKILL.md) — Set-level complementary skill selection under token budgets (`arXiv:2608.19993`)
  - [`self-evolution-stopping-rule`](../self-evolution-stopping-rule/SKILL.md) — Sequential stopping before late-round library regressions (`arXiv:2610.04756`)
- **Research Briefs**:
  - [`../../research-briefs/e2l-gradient-aligned-experience-distillation.md`](../../research-briefs/e2l-gradient-aligned-experience-distillation.md) — Weight-space experience distillation (`E2L`, `arXiv:2611.32390`)

## Sources

- Zou, R., Zhu, Y., Wei, M., & Wen, J.-R. (2026). *From Self-Correction to Self-Evolution: Agentic Test-Time Learning for Mathematical Reasoning*. `arXiv:2612.03069` (`src:2612-03069v1`). Code: `https://github.com/TicusFFF/SC2SE`.
