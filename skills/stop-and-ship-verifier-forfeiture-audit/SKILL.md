---
name: stop-and-ship-verifier-forfeiture-audit
description: >
  Audit label-free stopping verifiers (execution checks, schema validators, and LLM judges) per agent
  scaffold via unconditional fixed-attempt log-and-replay, quantify finite-cap regressive effort
  forfeiture on hard tasks, and reallocate shared team attempt budgets by recycling unspent attempts
  to closure while reporting yield, shipment precision, and coverage triads.
source: "arXiv:2612.10099"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Stop-and-Ship Verifier Forfeiture Auditing and Shared-Budget Reallocation

## When to Use

Use this procedure whenever you operate or benchmark **self-verifying coding, scientific analysis, data-pipeline, or ticket-resolution agent teams** in the **`stop-and-ship` regime**—where attempts run sequentially up to a per-task persistence cap $K$, the first attempt accepted by a label-free verifier (test suite, schema check, or LLM judge) immediately ships and closes the task, and unused attempts return to a shared compute or dollar budget $B$:
- You need to **price how a verifier's false accepts ($\alpha > 0$) distort both shipment precision and per-task effort** across easy versus hard tasks before deploying a verifier threshold, multimodal judge input pipeline, or retry cap.
- You are **comparing or upgrading agent scaffolds** (e.g., direct one-shot generation vs. self-debugging execution-and-repair loops) behind the same stopping verifier and need to prevent scaffold-induced false-accept inflation from silently starving hard tasks.
- You manage a **shared attempt or dollar budget across a multi-task backlog** and want to eliminate the `~40%` unspent-budget waste of uniform per-task caps (`pass@k`-style fixed caps) without pouring budget into zero-yield sinks.

**Do NOT use when:**
- Every candidate submission can be scored by an **exact, zero-false-accept ($\alpha = 0$) automated oracle** and you are scaling parallel multi-hour discovery budgets ($B = 50\text{--}100$): partition compute into flat $10$-agent peer teams via `parallel-small-team-tts-scaling` (`arXiv:2611.09798`).
- You are auditing **group-relative RLVR / GRPO reward verifiers** prior to policy weight updates rather than inference-time stopping gates: run the model-free selection-error and gap-sign probe audit in `verifier-gap-sign-pre-rl-audit` (`arXiv:2611.21538`).
- Attempts within an outer retry sequence **condition on prior attempt trajectories or failure critiques** so attempt order is non-exchangeable (e.g., tournament-critique retries in `abstaining-guardrail-best-of-n`, `arXiv:2611.20983`): you can still use unconditional log-and-replay to measure $(\hat{\eta}, \hat{\alpha})$, but verify attempt-order exchangeability via Step 3's within-pair permutation test before applying the closed-form i.i.d. forfeiture formula.

## Core Insight

In stop-and-ship agent teams, a verifier with sensitivity $\eta_t = \Pr(v\text{ accepts} \mid \text{correct})$ and false-accept rate $\alpha_t = \Pr(v\text{ accepts} \mid \text{incorrect})$ does **not** alter the expected correct shipments per attempt spent on task $t$—by Wald's equation (`Lemma 3.1`), $\mathbb{E}[Y_t]/\mathbb{E}[N_t] = p_t \eta_t = r_t$ for **every** $\alpha_t$ and persistence cap $K$. Instead, false accepts accelerate the task close rate $q_t = r_t + (1 - p_t)\alpha_t$, prematurely terminating tasks and shifting budget away from them. Relative to an equal-sensitivity reference verifier with $\alpha = 0$, task $t$ forfeits an exact closed-form fraction of its expected effort (`Proposition 3.2`):
$$W_t^{(K)} = 1 - \frac{\mathcal{E}(q_t, K)}{\mathcal{E}(r_t, K)}, \qquad \mathcal{E}(x, K) = \frac{1 - (1 - x)^K}{x}, \qquad \lim_{K \to \infty} W_t^{(K)} = 1 - \frac{r_t}{q_t} = 1 - \mathrm{Prec}_t$$
Crucially, **$W_t^{(K)}$ is strictly decreasing in solve probability $p_t$ at every persistence cap $K \ge 2$ (`Proposition 3.3`)**: teams forfeit the largest share of effort—and ship their lowest-precision outputs—on the **hardest tasks** they understand least.

Applying the `Assay` log-and-replay protocol (`arXiv:2612.10099`) to **`4,080` unconditional attempts** (`4` agents crossing `deepseek-v4-pro-0813` and `claude-sonnet-5` with `direct` vs. `self-debugging` scaffolds $\times$ `102` `ScienceAgentBench` tasks from `30` repositories $\times$ $M = 10$ fresh attempts at `temperature = 0.7`, `34%` overall gold solve rate) across `5` verifiers revealed five operational laws:
1. **High false-accept floors & `OR`-composition collapse (`Table 1A`)**: Free execution ($v_1$: $\hat{\eta} = 1.00, \hat{\alpha} = 0.72$, margin $\hat{J} = \hat{\eta} - \hat{\alpha} = 0.28$) and schema checks ($v_2$: $\hat{\eta} = 1.00, \hat{\alpha} = 0.71, \hat{J} = 0.29$) accepted `>70%` of wrong programs, while same-family ($v_3$: $\hat{\eta} = 0.83, \hat{\alpha} = 0.47, \hat{J} = 0.36$) and cross-family ($v_4$: $\hat{\eta} = 0.83, \hat{\alpha} = 0.43, \hat{J} = 0.40$) LLM judges (`~$0.005`/call, `~3,211–3,246` tokens) still accepted **`43%–47%` of wrong attempts** (`26%–28%` on the `38` executable-graded non-figure tasks where $\hat{\eta} = 0.55\text{--}0.58$, `55%–62%` on the `64` figure tasks, `Table A1`). Taking a permissive disjunction ($v_5 = v_2 \vee v_4$) collapsed discrimination straight back to $v_2$ ($\hat{\eta} = 1.00, \hat{\alpha} = 0.72, \hat{J} = 0.28$).
2. **Verifier error rates do NOT transfer across agent scaffolds (`Table 1B`, `Appendix A.8`)**: Holding backbone and judge fixed, **every judge accepted `self-debugging` wrong attempts `+0.07` to `+0.17` more often than `direct` wrong attempts** (`DeepSeek/DeepSeek +0.17 [0.11, 0.24]`, `Claude/DeepSeek +0.09 [0.04, 0.14]`, `DeepSeek/Claude +0.08 [0.04, 0.12]`, `Claude/Claude +0.07 [0.03, 0.11]`; `+0.08` to `+0.12` on the `38` non-figure tasks) while $\Delta\hat{\eta}$ stayed within `[-0.03, +0.03]`. Shift-share decomposition proved this is a **selection-composition shift**: internal repair raised the share of wrong attempts that wrote schema-valid output files from **`0.51 -> 0.84` (`+0.33`, `DeepSeek`)** and **`0.71 -> 0.92` (`+0.21`, `Claude`)**. Furthermore, showing rendered figure images to multimodal `Claude-Sonnet-5` (`2,123` paired figure attempts) cut $\hat{\alpha}$ from **`0.74 -> 0.60`** and lifted margin by **`+0.16 [0.08, 0.25]`** (flipping `21%` of verdicts vs. `6%` re-test noise), whereas `1`-per-side same-family vs. cross-family lineage under identical input `F` showed **no detectable own-family leniency (`+0.011 [-0.060, 0.071]`)** or precision gap (`-0.012 [-0.030, 0.007]`).
3. **Severe regressive forfeiture & finite-cap bias (`§5.4`, `Tables A2–A3`)**: At $K = 10$ (`404` complete pairs), overall forfeited effort reached **`0.44 [0.35, 0.53]` ($v_3$), `0.40 [0.33, 0.48]` ($v_4$), and `0.66 [0.58, 0.73]` ($v_1$)**—matching exact finite-sample predictions within **`+0.002 [-0.020, 0.024]`** (`slope = 0.99`), while the $K \to \infty$ approximation $1 - \mathrm{Prec}_t$ **overstated forfeiture by `0.28`, `0.19`, and `0.13`** at $K = 3, 5, 10$ and a naive pair-pooled plug-in test falsely rejected **`47%–99%`** of valid synthetic logs (`Appendix A.5`). Across difficulty quintiles, forfeiture fell steeply from **`0.56 [0.48, 0.66]` (`v_3`), `0.50 [0.43, 0.58]` (`v_4`), and `0.83 [0.78, 0.87]` (`v_1`) on the hardest fifth** down to **`0.11`, `0.10`, and `0.23` on the easiest fifth** (slopes `-0.60`, `-0.57`, `-0.72`).
4. **Stop-and-ship vs. `Best-of-n` and shared-budget recycling (`Tables 2–3, A4–A5`)**: At matched `3.5` expected attempts/pair, `Best-of-n` always-ship gained no significant yield (`+0.022 [-0.011, 0.063]`) while **losing `-0.076 [-0.109, -0.043]` precision** (`0.373` vs. `0.449`), and thresholded `Best-of-n` **lost `-0.024 [-0.035, -0.013]` yield** (`0.327` vs. `0.351`). Under a shared `1,224`-attempt budget (`3`/pair across `408` pairs, `Table 3A`), fixed `Uniform` caps stranded **`494 / 1,224` (`40.4%`) attempts unspent** (`132` correct shipments, losing `27 [15, 42]` correct shipments to false accepts), inverse-accept `Adaptive` caps **lost `-15 [-26, -4]` shipments** (`117`), and recycling open tasks to closure via round-robin `Rotation` (**`141`, `+9 [4, 14]`**) or label-free accept-rate `Index` (**`143`, `+11 [5, 18]`** on $v_3$; **`+18 [8, 26]`** on $v_4$) recovered almost the entire `Oracle` ceiling (`145`), with `42–48 / 102` tasks shipped correctly when all `4` agents shared each task (`Table 3B`, `Table A5`, where false accepts still cost `14–24` [`26%–35%`] lost correct shipments). *(Manuscript verification notes: LaTeXML omitted the author/affiliation block from `2612.10099_html.txt`, verified in `2612.10099_pdf.txt` p. 1 as Ömer Bıçakcıoğlu, Mehmet M. Dalkilic, and Hasan Kurban; `Appendix A.6` notes that the released repository reserves `v_3` for a non-stopping inter-attempt agreement signal, numbering paper verifiers `v_3, v_4, v_5` as `v_4, v_5, v_6` in code; `Table 1` prints `3,217` tokens for `v_5` vs. `3,211` for `v_4` because `v_5` includes `3` attempts where `v_4` returned no score.)*

## Step-by-Step Procedure

### Step 1: Collect an Unconditional Fixed-$M$ Replay Log Across Deployed Scaffolds

Before locking a stopping verifier or retry policy on a new domain or agent scaffold:
1. **Run $M$ independent attempts per `(agent, task)` pair without stopping on accept**: On a representative calibration backlog ($T \ge 50\text{--}100$ tasks clustered by source repository/domain), execute $M \ge 10$ fresh attempts per `(backbone, scaffold)` pair at operational sampling diversity (e.g., `temperature = 0.7`, zero cross-attempt failure memory if testing exchangeable retries), logging per-attempt token/dollar cost.
2. **Grade every attempt once with an independent gold oracle and once per candidate verifier on full deliverables**: Score ground-truth correctness $c_{a,t,j} \in \{0, 1\}$ strictly outside the runtime verifiers. Feed every candidate verifier $v \in \mathcal{V}$ the **exact produced artifact files in their native modality**—including rendered plots/screenshots for VLM judges—never lossy text summaries, CSV column truncations, or file-hash placeholders (`Appendix A.8`: hiding rendered figures inflated `Claude` false accepts from `0.60` to `0.74`).

### Step 2: Estimate Per-Scaffold $(\hat{\eta}_{a,v}, \hat{\alpha}_{a,v})$ and Screen Verifiers by Youden's $J$

1. **Compute sensitivity, false-accept rate, and Youden's $J$ per `(agent, verifier)` pair**:
   $$\hat{\eta}_{a,v} = \operatorname{mean}(d^v_{a,t,j} \mid c_{a,t,j} = 1), \qquad \hat{\alpha}_{a,v} = \operatorname{mean}(d^v_{a,t,j} \mid c_{a,t,j} = 0), \qquad \hat{J}_{a,v} = \hat{\eta}_{a,v} - \hat{\alpha}_{a,v}$$
   Use cluster-bootstrapped `95%` confidence intervals over task repositories/sources rather than i.i.d. attempt-level intervals.
2. **Never carry $\hat{\alpha}$ across scaffolds, and never `OR`-compose permissive checks with strict judges**: Re-measure $\hat{\alpha}_{a,v}$ whenever you enable internal self-debugging, test-repair, or reflection loops (which filter out crash/missing-file failures and deliver a much higher share of plausible-looking wrong outputs to the judge). Compose cheap execution/schema checks with LLM judges **conjunctively (`AND`: $v_{\mathrm{schema}} \wedge v_{\mathrm{judge}}$)** as a zero-token pre-filter—never disjunctively (`OR`: $v_{\mathrm{schema}} \vee v_{\mathrm{judge}}$), which inherits the `~0.71–0.72` false-accept rate of the permissive check while still paying judge tokens.
3. **Rank difficulty observability by $\hat{J}_{a,v} = \hat{\eta}_{a,v} - \hat{\alpha}_{a,v}$, not raw verifier accuracy**: By Rogan–Gladen inversion (`Proposition A.4`), the variance of any label-free task-difficulty estimate scales as $(\eta - \alpha)^{-2}$; discard or recalibrate any verifier whose `95%` CI for $\hat{J}_{a,v}$ approaches zero.

### Step 3: Audit Finite-Cap Effort Forfeiture Within Cross-Agent Difficulty Strata

1. **Stratify difficulty out-of-fold (`leave-one-agent-out`)**: Partition `(agent, task)` pairs into $S = 5$ difficulty strata using *other* agents' mean gold solve rate $\tilde{p}_{a,t} = \overline{c_{a',t,\cdot}}$ ($a' \neq a$)—or a split-half attempt stratifier when evaluating a single agent—so noisy finite-$M$ outcomes are never binned on the same attempts being replayed.
2. **Replay finite-cap stop-and-ship against the equal-sensitivity reference verifier**: For your target persistence cap $K \le M$, compute actual attempts consumed $n_{a,t} = \tau_K(d^v_{a,t}) = \min(K, \min\{j : d^v_{a,t,j} = 1\})$ and reference attempts $n^{\mathrm{ref}}_{a,t} = \tau_K(d^v_{a,t} \wedge c_{a,t})$, yielding measured stratum forfeiture:
   $$\hat{W}_s^{(K)} = 1 - \frac{\sum_{(a,t) \in s} n_{a,t}}{\sum_{(a,t) \in s} n^{\mathrm{ref}}_{a,t}}$$
3. **Validate exchangeability with the exact within-pair finite-sample permutation test**: Compute each pair's exact order-free expectation $\bar{n}_{a,t} = \sum_{i=0}^{K-1} \binom{M - m}{i} / \binom{M}{i}$ (for $m$ accepting attempts out of $M$) and test the mean gap $D = \operatorname{mean}_{v,s}(\hat{W}_s^{(K)} - \bar{W}_s^{(K)})$ against `>= 300` within-pair attempt-order permutations. **Never** use the $K \to \infty$ formula $1 - \mathrm{Prec}_t$ at finite $K$ (`0.13–0.28` upward bias) and **never** plug stratum-pooled $(\hat{p}, \hat{\eta}, \hat{\alpha})$ into $W^{(K)}$ (`47%–99%` false rejection under pair heterogeneity).
4. **Route hardest-stratum accepts to mandatory escalation or tightened thresholds**: Wherever $\hat{W}_1^{(K)} \ge 0.40$ or estimated shipment precision $\mathrm{Prec}_t = r_t / q_t$ drops below your quality floor, raise the judge acceptance threshold on low-$\hat{q}$ tasks (e.g., threshold `90` cut $\hat{\alpha}$ to `0.021` and forfeiture to `0.025`, `Appendix A.8`) or route accepted artifacts from low-close-rate tasks to human review / deterministic integration tests.

### Step 4: Recycle Shared Team Budgets to Closure (`Rotation` or Label-Free `Index`)

When serving a backlog of $T$ tasks under total attempt or dollar budget $B$ with persistence cap $K$:
1. **Eliminate hard sub-budget uniform caps and inverse-acceptance (`Adaptive`) caps**: Do **not** cap tasks at $B / T$ without recycling unused attempts (`Uniform` strands `40.4%` of budget when tasks close early on true or false accepts), and do **not** allocate extra attempts in inverse proportion to accept rate (`1 / \hat{q}_t$), which starves solvable tasks to fund low-yield sinks.
2. **Single-agent or independent-pair queues — deploy `Rotation` or online `Index`**:
   - **`Rotation` (zero-prior default)**: Serve all open tasks round-robin up to persistence cap $K$ until either every task closes/hits $K$ or total budget $B$ is exhausted (`+9 [4, 14]` correct shipments over `Uniform`, within `2` of `Index`).
   - **Label-free `Index` (tight budgets $B \le 2T$ where tasks cannot all run to closure)**: When verifier error rates $(\eta, \alpha)$ are approximately stable across tasks and $\eta > \alpha$, rank open units in **descending empirical close rate** $\hat{q}$ (e.g., online posterior $\hat{q}_a m_0 / (m_0 + u)$ with prior weight $m_0 = 10$ and $u$ observed rejections on the current task), which monotonically tracks true yield rate $r_t = p_t \eta_t$ without requiring ground-truth labels (`+13 [4, 19]` at $B = 2T$, `+11 [5, 18]` at $B = 3T$).
3. **Multi-agent shared-task teams (`1` shipment per task across $A$ diverse agents)**: Interleave diverse `(backbone, scaffold)` agents round-robin (`Rotation`) across open tasks so the first accept by any agent closes the task and returns remaining budget to unsolved tasks (`45–48 / 102` tasks solved correctly in `611–637` attempts vs. `1,224` budget).

### Step 5: Report the Budgeted `(Yield, Precision, Coverage)` Triad and Gate Policy Changes

1. **Always report three numbers against $(B, K)$**: Replace single-number fixed-attempt `pass@k` tables with:
   - **Yield**: count or share of tasks shipping a genuinely correct artifact;
   - **Shipment Precision**: share of shipped (verifier-accepted) artifacts that are actually correct;
   - **Coverage**: share of backlog tasks that ship an accepted artifact before reaching cap $K$ or exhausting $B$ (alongside actual attempts/dollars spent).
2. **Gate any verifier, threshold, or allocation-policy update**: Treat offline replay selection of judge prompts, thresholds, multimodal input views, or budget schedulers as candidate proposals; before promoting a change into production, pass it through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (verifying zero regression beyond baseline noise margin $\delta$ across $\ge 3$ baseline runs on protected benchmarks and strict zero tolerance on negative security testbeds).

## Environment Caveats

- **History-conditioned vs. independent retries**: Closed-form forfeiture (`Eq. 1`) assumes exchangeable attempts given `(p, \eta, \alpha)` (`Assumption 2.1`). When an outer agent loop feeds prior attempt tracebacks or judge rationales into attempt $j + 1$, Step 3's permutation test (`D` and correctness trend test over attempt index) detects whether non-exchangeable drift invalidates the closed-form prediction (`>= 98%` power when $\alpha$ drifts by $\ge 0.5\alpha$), while empirical replay (`\hat{W}^{(K)}`) remains valid on logged stateful sequences.
- **Same-family vs. cross-family judge scope**: On `ScienceAgentBench` (`1` model per family: `DeepSeek-V4-Pro` and `Claude-Sonnet-5`), same-family judges were **not** more lenient on wrong work (`+0.011 [-0.060, 0.071]`), whereas **input modality** (`Claude` seeing PNG figures vs. text-only `DeepSeek` accepting `70%` of wrong figure tasks from code/filenames alone) shifted $\hat{\alpha}$ by `14` pp. Prioritize giving the judge full multimodal artifact visibility over swapping model lineage alone, while keeping cross-family panels for adversarial/red-team evaluations (`"DON'T: Report red-team failure rates scored by a single judge model"` in [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md)).
- **Shared-task multi-agent allocation**: When multiple agents share a single-shipment task (`Table 3B`, `Appendix A.1`), the fractional-knapsack optimality proof for greedy `Index` no longer holds (`\sum_a r_{a,t} n_{a,t} \le 1`), and simple round-robin `Rotation` across open tasks matches or slightly edges label-free `Index` (`45` vs. `41` on $v_3$; `48` vs. `45` on $v_4$).

## Failure Modes

- **Carrying judge calibration from direct generators to self-debugging agents**: Assuming a judge's `26%–43%` false-accept rate holds after adding an internal execution-repair loop misses a **`+7` to `+17` pp false-accept jump**, underestimating forfeited effort on hard tasks.
- **Disjunctive verifier composition ($v_{\mathrm{schema}} \vee v_{\mathrm{judge}}$)**: Accepting whenever *either* a schema validator *or* an LLM judge passes (`v_5`) burns `3,217` judge tokens/attempt while collapsing false-accept performance to the schema check's **`72%` false-accept rate**.
- **Using $1 - \mathrm{Prec}_t$ ($K = \infty$) or pair-pooled plug-in tests at finite caps**: At $K \in \{3, 5, 10\}$, the infinite-cap limit overstates forfeited effort by **`13–28` pp**, while pooling $(\hat{p}, \hat{\eta}, \hat{\alpha})$ across heterogeneous tasks before applying `Eq. 1` triggers **`47%–99%` false rejections** due to Jensen/convexity bias in $\mathcal{E}(\cdot, K)$.
- **Inverse-acceptance `Adaptive` budget boosts (`cap \propto 1 / \hat{q}`)**: Giving more attempts to tasks that rarely pass the verifier **reduces total correct shipments (`132 -> 117`, `-15 [-26, -4]`)** while burning `174` extra attempts on unsolvable tasks.

## Cross-References

- **Rules**:
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Trust single-score LLM-as-judge evaluations"`, `"DON'T: Report red-team failure rates scored by a single judge model"`, `"DO: Expose OpenTelemetry trajectory spans to analytics-agent graders and combine functional boundary synthesis with security probing"`, and `"DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting"`
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Scale test-time compute on verifiable long-horizon tasks via parallel small flat teams rather than solo Best-of-N, one giant team, or manager orchestration"`, `"DO: Replace scalar voting on label-free executed data artifacts with contract-validated pairwise knockout tournaments, abstaining code+artifact guardrails, and tier-matched (N, r) retry allocation"`, and `"DO: Use heterogeneous, cross-family rosters for deliberation and joint verification"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"` and `"DO: Invest in standalone verifiers before planning components"`
- **Spec Templates**:
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Per-scaffold verifier $(\hat{\eta}, \hat{\alpha}, \hat{J})$ calibration and `(Yield, Precision, Coverage)` reporting
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Shared-budget stop-and-ship task recycling (`Rotation` / `Index`)
- **Related Skills**:
  - `abstaining-guardrail-best-of-n` — Pairwise tournament + abstaining code/artifact guardrails when parallel `Best-of-N` dataframe pools are required (`GRACE`, `arXiv:2611.20983`)
  - `parallel-small-team-tts-scaling` — Flat `10`-agent peer teams when an exact ($\alpha = 0$) verifier is available (`arXiv:2611.09798`)
  - `verifier-gap-sign-pre-rl-audit` — Pre-RL selection-error and optimistic-gap auditing for process reward models (`arXiv:2611.21538`)
  - [`certified-task-verifier-harness`](../certified-task-verifier-harness/SKILL.md) — Five-gate verifier soundness certification (`Veritas`, `arXiv:2611.13336`)
  - [`paired-serving-substrate-mas-benchmarking`](../paired-serving-substrate-mas-benchmarking/SKILL.md) — Whole-job Effective Quality accounting under shared serving budgets (`MASSys`, `arXiv:2611.28671`)
- **Research Briefs**:
  - `../../research-briefs/verifier-survey-no-free-checker.md` — Fundamental coverage–cost–soundness tradeoffs across formal, simulation, and learned verifiers (`arXiv:2609.09250`)
  - [`../../research-briefs/pace-multi-agent-compute-parity-synthesis.md`](../../research-briefs/pace-multi-agent-compute-parity-synthesis.md) — `6D` compute-parity accounting and verifier false-positive limits (`arXiv:2611.17610`)
  - `../../research-briefs/harness-value-planning-vs-verification.md` — Standalone terminal verification false-pass vs. false-reject economics (`arXiv:2609.20474`)
  - `../../research-briefs/cheap-verifier-rl-rewards.md` — Verifier error tolerance in post-training vs. inference-time stopping (`arXiv:2609.33467`)

## Sources

- Bıçakcıoğlu, Ö., Dalkilic, M. M., & Kurban, H. (2026). *Effort Reallocation in Self-Verifying LLM Agent Teams*. `arXiv:2612.10099` (`src:2612-10099v1`). Code & Data: `https://github.com/KurbanIntelligenceLab/assay`.
