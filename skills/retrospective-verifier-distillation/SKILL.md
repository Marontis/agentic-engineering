---
name: retrospective-verifier-distillation
description: >
  Diagnose Verification Plateaus during multi-candidate solver self-evolution via frozen-pool
  replay, route compute between solver adaptation and selector training using selection headroom
  and evidence determinability thresholds, and distill a lightweight pre-commit ranking verifier
  from abstaining claim-level post-commit execution evidence behind one-use bootstrap gate slices.
source: "arXiv:2612.12902"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Retrospective Verifier Distillation and Frozen-Pool Plateau Routing

## When to Use

Use this procedure when operating or evolving a **multi-candidate (`Best-of-k`) tool-using, coding, or repository-repair agent** that must **commit to one candidate trajectory before final outcomes are visible** and where completed development tasks produce auditable post-commit execution, test, state, or API logs:
- **Solver evolution (`GEPA`, `AgentFlow`, prompt/skill/memory search) lifts candidate-pool oracle coverage $C$ faster than realized accuracy $R$** (`Verification Plateau`), leaving correct trajectories stranded inside candidate pools because a fixed self-verifier or prompted judge passes them over.
- You need a **measured development-pool routing rule** to decide whether the next compute budget should evolve the solver or distill the selector (`VG >= 10` points and claim-label yield `>= 30%`).
- Trajectories **cannot leave premises to an external closed API judge** (or you want `GPT-5.5`-parity selection using a `38M`-parameter local LoRA adapter on an `8B` base at low rollout-free overhead, or rank-averaging complementarity `+0.7 [0.2, 1.2]` pts on top of a closed judge).

**Do NOT use when:**
- **Selection headroom or auditable determinability falls below the recovery boundary (`VG < 10` points or claim-label yield `< 30%`)**: when `VG = 2` points, verifier distillation gains `<= 1.1` points at every determinability level, and when determinability is `5%–18%` (such as `SWE-bench Verified` at `18%` yield, `+0.8` non-significant pts), spend compute on **solver/harness evolution** first (`"DO: Choose the prompt optimizer by data regime, then gate the result"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) or `trace-diagnosed-gated-harness-building`).
- **Tasks lack auditable execution, state, test, or tool feedback** (e.g., subjective prose/report quality or open-ended perceptual aesthetics): use prompted/closed multi-judge panels (`"DON'T: Trust single-score LLM-as-judge evaluations"` in [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md)) or construction-defined directional perturbation exams via `constructed-exam-nash-evaluator-evolution` (`EVA-RSI`, `arXiv:2611.23890`).
- **All $k$ candidates can be executed safely inside a side-effect-free sandbox *before* selection** (closed-form dataframe/SQL analysis) or **attempts run sequentially until first verifier accept (`stop-and-ship`)**: use post-execution contract-gated knockout + abstaining guardrails via `abstaining-guardrail-best-of-n` (`GRACE`, `arXiv:2611.20983`) or unconditional log-and-replay forfeiture calibration via `stop-and-ship-verifier-forfeiture-audit` (`Assay`, `arXiv:2612.10099`).
- **You are reranking an already-informative upstream statistical retrieval shortlist (`SASRec`, `GRU4Rec`, `BM25`) from single-click user feedback**: preserve unobserved upstream relative ranks via `prior-preserving-listwise-reranking` (`AgentCR`, `arXiv:2612.11277`).

## Core Insight

Standard end-to-end pass@1 reporting conflates **generation coverage** $C(\pi, k) = \mathbb{E}[\max_{1 \le i \le k} y(\tau_i)]$ with **realized selection accuracy** $R(\pi, v, k) = \mathbb{E}[y(\tau^*)]$, hiding the **verification gap** $\mathit{VG} = C - R \ge 0$. Across `10` `GEPA` solver-evolution rounds on `Qwen3-8B` ($k = 8$ candidates, `5` seeds; `arXiv:2612.12902`), `AppWorld` coverage climbed **`39.0% -> 57.6%`** while realized accuracy under a fixed self-verifier barely moved **`30.3% -> 33.8%`**, widening $\mathit{VG}$ nearly `3x` from **`8.7` to `23.8` points** ($D = (C_{10} - C_0) - (R_{10} - R_0) = 15.1\ [12.4, 17.8]$; `LiveCodeBench`: $C$ `48.9% -> 68.9%`, $R$ `43.8% -> 50.9%`, $\mathit{VG}$ **`5.2 -> 18.0` points**, $D = 12.8\ [10.3, 15.3]$)—and this **Verification Plateau** persisted even under a frozen **`GPT-5.5` judge** ($D = 11.4\ [8.9, 13.8]$ and $9.6\ [7.2, 11.9]$).

**Retrospective Verifier Distillation (`RVD`)** recovers missed accuracy without modifying the solver by (1) scoring strictly **pre-commit transcripts** at selection time, (2) converting post-commit development execution, API, state-transition, and test logs into **claim-level labels $\Phi(\tau, e) \in \{1, 0, \bot\}$ with explicit abstention** (`95.5%`, `96.8%`, and `91.4%` two-reviewer audited precision across `AppWorld`, `LiveCodeBench`, and `SWE-bench Verified`, extracting training pairs even from uniform all-pass/all-fail pools that supply **`28%`** of paired development tasks), (3) training a `rank-16` (`38M`-parameter) LoRA adapter via **deduplicated within-pool pairwise logistic ranking**, and (4) gating every round checkpoint on a **fresh one-use `40`-task bootstrap gate slice $G_t$**. On identical frozen test pools (`240` `AppWorld`, `300` `LiveCodeBench`, `500` `SWE-bench Verified` tasks; `5` seeds, `Table 2`), `RVD` beat the strongest practical baseline (`Pairwise prompted selector`) by **`+4.7` points on `AppWorld` (`40.1% -> 44.8%`, Holm-significant)** and **`+4.1` points on `LiveCodeBench` (`58.9% -> 63.0%`, Holm-significant; `+3.2` pts 3-benchmark mean `44.2% -> 47.4%`, recovering `23.8%` of remaining oracle headroom and `+11.7` pts on hardest `1–2/8`-correct `AppWorld` pools)**, came within **`0.6–1.2` non-significant points of closed `GPT-5.5` (`45.4% / 63.9% / 35.6%`)** while adding **`+0.7 [0.2, 1.2]` pts when rank-averaged with `GPT-5.5` (`46.3% / 64.7% / 36.1%`)**, transferred across `Qwen3-32B`, `Qwen3.6-35B-A3B`, and `Gemma 3 12B IT` (**`+1.5` to `+4.7` pts in `8/8` cells**, `Table S4`), amplified after solver evolution (`AppWorld` gain over initial verifier growing **`+4.5 -> +10.9` pts**, `LiveCodeBench` **`+2.1 -> +10.8` pts**, and beating fixed `GPT-5.5` at `GEPA` round `10` by **`+2.1 [0.5, 3.7]` pts: `44.7%` vs. `42.6%`**), and combined with `GEPA` (`GEPA + RVD`) to achieve the highest realized accuracy on all three benchmarks (**`47.6% / 61.4% / 35.0%`**, `Table 3`).

## Step-by-Step Procedure

### Step 1: Diagnose Frozen-Pool Selection Headroom and Route Adaptation Compute

Before spending GPU-hours evolving a solver or training a verifier:
1. **Save immutable ordered candidate pools on a frozen development slice**: Have the current solver $\pi$ sample $k$ trajectories per task (e.g., $k = 8$, `temperature = 0.6, top-p = 0.95, top-20`) with pinned model/environment revisions. Keep invalid actions in the pool as incorrect (`C = R = 0` if all invalid) and retry transient infrastructure errors at most once with an explicit error code so denominators never suffer survivorship inflation.
2. **Measure `(Coverage C, Realized Accuracy R, Verification Gap VG)` and plateau growth `D`**: Log $C$, $R$ (breaking verifier score ties deterministically by lowest candidate index), and $\mathit{VG} = C - R$ together. Across solver-evolution checkpoints $r_0 \to r_T$, test whether the paired `95%` bootstrap lower bound of $D = (C_T - C_0) - (R_T - R_0)$ exceeds `0` (`Verification Plateau`) and verify that substituting oracle selection on saved pools reproduces $R = C$ exactly.
3. **Apply the two-threshold routing rule (`VG >= 10` pts and `Yield >= 30%`)**:
   - Evaluate your auditable claim-level evidence policy $\Phi$ (Step 2) on development pools to measure **determinability** (non-$\bot$ candidate label yield).
   - **Route to `RVD` verifier distillation** when unadapted $\mathit{VG} \ge 10$ percentage points **and** $\Phi$ label yield $\ge 30\%$ (`8/9` prospective cells won across `~28, 50, 68` GPU-h budgets; on `AppWorld` at `28.0` GPU-h [`21.8` base + `6.2` `RVD`], `RVD` gained **`+9.8` pts vs. `+3.1` pts** for budget-matched `GEPA`).
   - **Route to solver evolution (`GEPA` / `AgentFlow`)** whenever $\mathit{VG} < 10$ pts or label yield $< 30%$ (and re-check $\mathit{VG}$ afterward, pairing `Solver Evolution + RVD` once solver gains widen $\mathit{VG}$ back above `10` pts).

### Step 2: Freeze an Auditable Claim-Level Post-Commit Evidence Policy $\Phi$ with Abstention

Enforce a strict temporal **commit line** on development rounds—the current verifier $v_{t-1}$ must commit to $\tau_{i^*}$ using only the task and pre-commit transcript *before* post-commit execution logs $e$ become readable—then label all $k$ executed development candidates via a frozen, domain-specific claim contract $\Phi(\tau, e) \in \{1, 0, \bot\}$:
1. **Judge the candidate's committed claim, not whole-task outcome $y$**:
   - ** Stateful API / application tasks (`AppWorld` pattern)**: Inspect API call validity, unhandled execution errors, audited state transitions, and localized goal checks (note: `72%` of `AppWorld` labels—API validity `31%`, execution errors `24%`, state transitions `17%`—use zero official evaluator components and retain **`73%` of `RVD`'s gain** [`44.0%` vs. `45.3%` full and `40.5%` baseline] when final-goal checks [`28%`] are dropped).
   - **Executable code synthesis (`LiveCodeBench` pattern)**: Inspect compile/runtime outcomes and frozen development tests covering the candidate's algorithmic claim.
   - **Repository repair (`SWE-bench` pattern)**: Inspect patch application, build outcomes, and caller/regression development tests exercising the edited interface.
2. **Enforce strict three-valued emission rules (`1`, `0`, `⊥`)**:
   - Emit **`1`** *only* when at least one deterministic state or test check directly covers the candidate's committed claim and **every** check on that claim passes (explicitly crediting **recovered transient errors**, e.g., a failed write retried until the audited end state matches).
   - Emit **`0`** *only* when a failure on the judged claim is **never recovered** (e.g., an unhandled tool exception, broken caller test, or rejected write left uncorrected at commit).
   - Emit **`⊥` (abstain)** whenever checks do not exercise the judged claim (partial success), deterministic checks and audited end state conflict, or quality requires subjective judgment. Never force binary labels on ambiguous traces (removing abstention inflated `AppWorld` yield `46.0% -> 91.0%` but cut label precision **`95.5% -> 84.2%`** and dropped test $R$ by **`-2.0` pts**, `45.3% -> 43.3%`).
3. **Audit precision before freezing $\Phi$**: Verify $\ge 90\%$ two-reviewer trace-supported precision across a stratified sample ($\ge 200$ emitted labels plus matched abstentions), record `(task_id, pool_hash, trajectory_hash, solver_round, rule_id, evidence_source, label)` for provenance, and freeze $\Phi$ before final evaluation.

### Step 3: Distill Within-Pool Preference Pairs into a Pre-Commit Ranking Adapter

At development round $t \in \{1, \dots, T\}$:
1. **Construct deduplicated within-pool preference pairs $\mathcal{P}_t$**: Append non-abstained development labels from round $t$ into evidence buffer $\Omega$. Form within-pool pairs $(\tau^+, \tau^-)$ for every candidate labeled $\Phi = 1$ and candidate labeled $\Phi = 0$ **from the same task's pool** (including uniform all-fail or all-pass task pools where one candidate's audited writes/claims succeeded while another's failed). Deduplicate exact-match transcripts before pair construction so repeated rollouts keep their $k$-slot budget accounting without skewing ranking loss weights.
2. **Skip training cleanly on empty supervision**: If $\mathcal{P}_t = \emptyset$ (all traces abstained), skip weight updates and set $v_t \leftarrow v_{t-1}$.
3. **Train a lightweight LoRA pairwise scorer strictly on pre-commit inputs**: Attach a small LoRA adapter (`rank = 16, alpha = 32, dropout = 0.05`, `~38M` trainable parameters on an `8B` frozen backbone; `AdamW`, `lr = 2e-5`, weight decay `0.01`, `<= 3` epochs, pair batch size `64`) scoring `(task, pre_commit_transcript)` via logistic pairwise ranking loss:
   $$\mathcal{L}_{\mathrm{rank}} = -\log \sigma\!\bigl(v_\theta(\tau^+) - v_\theta(\tau^-)\bigr)$$
   Never feed post-commit logs $e$ or execution results as verifier inputs—post-commit evidence supplies training labels only, teaching $v_\theta$ to down-rank visible pre-commit failure precursors (such as skipped state reads or unhandled tool errors). Prefer within-pool pairwise ranking over pointwise binary classification (`+1.2 [0.4, 2.0]` and `+1.3 [0.5, 2.1]` pts gain) and over whole-task outcome pairs (`+3.2` and `+1.7` pts gain; `+1.8 [0.6, 3.0]` and `+1.1 [0.2, 2.0]` even at matched pair counts).

### Step 4: Gate Every Round Checkpoint on a Fresh One-Use Slice and Promote Behind the Acceptance Gate

1. **One-use paired bootstrap gate slice $G_t$ (`n = 40` tasks)**: Initialize $v_0$ to a strong pairwise prompted selector. At each round $t$ with $\mathcal{P}_t \neq \emptyset$, evaluate candidate verifier $v'$ **exactly once** against incumbent $v_{t-1}$ on a fresh, disjoint `40`-task labeled development gate slice $G_t$. Replace $v_t \leftarrow v'$ **if and only if** the lower bound of the paired `95%` bootstrap confidence interval for $\Delta\mathrm{SelAcc} = \mathrm{SelAcc}(v', G_t) - \mathrm{SelAcc}(v_{t-1}, G_t)$ is strictly positive (`> 0`); otherwise retain $v_t \leftarrow v_{t-1}$. Never reuse $G_t$ across rounds.
2. **Re-distill across solver-evolution rounds**: On a static solver, `1`-shot distillation already captures most of the gain (`full RVD` leads `w/o continual retraining` by `+0.5 [-0.2, 1.2]` and `+0.7 [-0.1, 1.5]` pts), whereas **once the solver evolves**, re-running gated `RVD` each round tracks shifting failure modes and overtakes even a fixed frontier judge (`44.7%` vs. `42.6%` fixed `GPT-5.5` by `GEPA` round `10`).
3. **Final freeze and repository acceptance gate**: After round $T$, freeze $v_T$ before scoring untouched test pools, and pass any production deployment of $v_T$ (or joint `Solver + RVD` update) through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)—verifying zero regression beyond baseline noise margin $\delta$ across $\ge 3$ baseline runs on held-out tasks and strict zero tolerance on the immutable negative security testbed.

## Environment Caveats

- **Sparse determinability ceiling (`SWE-bench Verified` boundary)**: Although `SWE-bench Verified` had `11.8` points of selection headroom (`45.4%` coverage vs. `33.6%` prompted selector, matching `LiveCodeBench`'s `11.2` pts) and `91.4%` audited label precision, unlocalized repository test failures restricted $\Phi$'s non-abstained yield to **`18%`** (vs. `46%` on `AppWorld`), limiting `RVD`'s gain to a non-significant **`+0.8` points (`33.6% -> 34.4%`; `34.9%` on `Qwen3-32B`)**. Step 1's `>= 30%` yield threshold catches this regime upfront and routes budget to solver evolution instead.
- **Robustness to noisy and delayed feedback**: Under `10%`, `20%`, and `30%` flipped training labels on `AppWorld` (`Figure S3`), ungated `RVD` collapsed to `42.9%`, `39.4%`, and **`36.8%`** (`-3.7` pts below the `40.5%` baseline), whereas the `40`-task one-use gate held $R$ at **`43.8%`, `41.9%`, and `40.7%`**—and still held **`43.4%`, `41.5%`, and `40.6%`** when $G_t$'s own labels were flipped at the same `10%–30%` rate! Delayed post-commit evidence arriving `2` or `4` rounds late retained **`44.9%` and `44.4%`** (vs. `45.3%` on-time), and `25%` label subsampling still gained `+1.9` and `+1.7` pts.
- **Manuscript & metric accounting notes (`arXiv:2612.12902`)**: (1) `Table S2` documents `5` independently generated candidate-pool sets (`Pilot` Fig. 3, `Frozen test` Table 2, `Route-specific` Table 3, `Diagnostic replay` Fig. 4, `Ablation` Table 4), so $R$ values (`44.8%` in `Table 2` vs. `45.3%` in `Table 4`) must be compared strictly within each pool set; (2) `Table 3` prints `3`-benchmark mean `GPU-h` (`26.7` unadapted, `34.3` `RVD`, `59.9` `GEPA`, `88.1` `AgentFlow`, `67.7` `GEPA + RVD`), whereas `Main Results` (`p. 6`) and `Appendix F` (`p. 12`) report `AppWorld`-only `GPU-h` (`21.8` unadapted + `6.2` `RVD` [`4.8` LoRA + `1.4` scoring] = `28.0` total vs. `+27.2` `GEPA` and `+50.2` `AgentFlow`); (3) all gains, averages, and headroom recovery ratios (`23.8%` `Eq. S2`, `LiveCodeBench` pilot `VG_0 = 5.2` and `D = 12.8`, `Static self-verifier` `38.6%` average) are computed from unrounded per-seed means (`Appendix E`); and (4) `2612.12902_pdf.txt` (`p. 7, lines 604–614`) preserves the exact `16`-cell `Figure 5` headroom $\times$ determinability grid omitted from LaTeXML `_html.txt` (`VG ∈ {2, 8, 16, 24}` $\times$ `Det ∈ {5%, 20%, 50%, 80%}`, ranging from `-0.2` at `(2, 5%)` to `+11.8` at `(24, 80%)`).

## Failure Modes

- **Evolving the solver under a fixed selector without tracking `(C, R, VG)`**: Ten rounds of `GEPA` prompt evolution nearly tripled unrealized selection losses on `AppWorld` (`VG: 8.7 -> 23.8` pts) and `LiveCodeBench` (`5.2 -> 18.0` pts), wasting solver rollouts on correct trajectories that the static selector discarded.
- **Dropping abstention (`w/o abstention`) to maximize training pair count**: Forcing binary labels onto unlocalized or conflicting execution logs doubles candidate yield (`46.0% -> 91.0%`) at the cost of `-11.3` pp label precision (`95.5% -> 84.2%`) and `-2.0` pts realized accuracy (`45.3% -> 43.3%` on `AppWorld`, `62.3% -> 60.0%` on `LiveCodeBench`).
- **Supervising solely on terminal task-outcome flags (`y`) instead of committed claims**: Whole-task outcome pairs discard learning signal from uniform all-fail/all-pass pools (`28%` of paired dev tasks) and penalize candidates whose local claims succeeded, losing **`-3.2` pts on `AppWorld` (`42.1%` vs. `45.3%`)** and **`-1.7` pts on `LiveCodeBench` (`60.6%` vs. `62.3%`)**.
- **Using raw heuristic evidence scores directly at test time or disabling the one-use gate**: Replacing learned pairwise transcript ranking with a direct evidence heuristic loses `-3.7` and `-2.5` pts (`Table 4`), and disabling $G_t$ allows corrupted/shuffled supervision to degrade selection **`-4.3` pts below baseline (`36.2%` vs. `40.5%`)**.
- **Leaking post-commit observations into pre-commit verifier inputs**: Giving $v_\theta$ execution side effects that do not exist prior to commitment creates train–test leakage that collapses at deployment when the agent must commit before outcomes are visible.

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Invest in standalone verifiers before planning components"`, `"DO: Internalize sparse-feedback listwise reranking via Kendall-minimum prior preservation and decompose top-1 shifts into rescue minus false damage"`, and `"DON'T: Accept modifications based on aggregate metrics alone"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Calibrate stop-and-ship verifiers per agent scaffold via unconditional log-and-replay, use finite-cap within-pair forfeiture tests, and report yield-precision-coverage triads"` and `"DON'T: Benchmark candidate-ranking critics by pooled dataset AUROC or pose estimators by median error alone"`
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Replace scalar voting on label-free executed data artifacts with contract-validated pairwise knockout tournaments, abstaining code+artifact guardrails, and tier-matched (N, r) retry allocation"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Solver-vs-verifier adaptation routing, one-use gate slices, and promotion gating
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Frozen-pool `(Coverage, Realized Accuracy, Verification Gap)` tracking and claim-level audit precision
- **Related Skills**:
  - `stop-and-ship-verifier-forfeiture-audit` — Unconditional log-and-replay $(\hat{\eta}, \hat{\alpha}, \hat{J})$ calibration when attempts run sequentially to first accept (`Assay`, `arXiv:2612.10099`)
  - `abstaining-guardrail-best-of-n` — Prompt-only knockout + abstaining `(code + artifact)` guardrails when all $N$ candidates can execute before selection (`GRACE`, `arXiv:2611.20983`)
  - `prior-preserving-listwise-reranking` — Kendall-minimum listwise internalization downstream of an ordered retrieval prior (`AgentCR`, `arXiv:2612.11277`)
  - `verifier-gap-sign-pre-rl-audit` — Model-free selection-error and optimistic-gap auditing before RLVR policy updates (`arXiv:2611.21538`)
  - `constructed-exam-nash-evaluator-evolution` — Evaluator evolution in subjective/perceptual domains lacking deterministic execution checks (`EVA-RSI`, `arXiv:2611.23890`)
- **Research Briefs**:
  - `../../research-briefs/harness-value-planning-vs-verification.md` — Single-checkpoint cost–value tradeoffs between planning scaffolds and standalone verifiers (`arXiv:2609.20474`)
  - `../../research-briefs/verifier-survey-no-free-checker.md` — Coverage, soundness, and observability limits across formal, execution, and learned verifiers (`arXiv:2609.09250`)
  - `../../research-briefs/cheap-verifier-rl-rewards.md` — Compact open-weight verifier economics vs. frontier API judges (`arXiv:2609.33467`)
  - `../../research-briefs/criteria-exposure-verifier-overfitting.md` — Why unstated evaluator predicates must never leak into agent prompts (`arXiv:2611.08318`)

## Sources

- Zhang, Z., Wang, Z., Wang, Z., Jing, Y., Shen, Z., & Xiong, G. (2026). *When Solver Progress Outruns Selection in Self-Evolving Agents*. `arXiv:2612.12902` (`src:2612-12902v1`).
