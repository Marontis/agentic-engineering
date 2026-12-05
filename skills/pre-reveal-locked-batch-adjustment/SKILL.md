---
name: pre-reveal-locked-batch-adjustment
description: >
  Iteratively refine pre-treatment covariate-adjustment programs with an LLM agent
  during sequential randomized experiments without inflating false positives or
  discarding sample size on a held-out search split, by locking pooled outcome
  models prior to each batch reveal and admitting candidates via marginal
  factual-loss reduction.
source: "arXiv:2611.39123"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Pre-Reveal Locked Batch Adjustment for Iterative Experiment Analysis

## When to Use

Use this procedure when deploying an iterative LLM data-analysis, causal-inference, A/B-testing, or clinical-biostatistics agent over multi-table schemas or event logs where:
- **Observed outcomes serve both as the search reward and as the reported statistical evidence**: The agent refines executable pre-treatment feature/covariate-adjustment programs across rounds to sharpen an Average Treatment Effect (`ATE`) estimate and its confidence interval, so naive repeated querying of complete outcomes (`same-data search`) induces adaptive $p$-hacking.
- **Sample size is too valuable to forfeit on a dedicated feature-selection split**: Standard sample splitting (`separate-data search`) discards early experimental cohorts from the final `ATE` estimator, widening confidence intervals beyond even unadjusted estimation when rich relational schemas exist.
- **Treatment assignment probabilities $e_i = \Pr(A_i = 1) \in (0, 1)$ are known by design** (randomized online product experiments, marketplace trials, randomized agent-benchmark interventions, or multi-site clinical cohorts) and unit entry cutoffs $c_i$ precede outcome measurement.

**Do NOT use when:**
- You are selecting **which candidate agent, prompt, or ML pipeline to promote** across many rounds on a fixed static benchmark (where no randomized treatment-vs-control contrast is being estimated on incoming cohorts): use [`decision-only-sequential-acceptance`](../decision-only-sequential-acceptance/SKILL.md) (`Reuse`, `arXiv:2609.33180`) for full-split decision-only FWER control or [`online-fer-statistical-acceptance`](../online-fer-statistical-acceptance/SKILL.md) (`TRUST`, `arXiv:2611.10787`) for subsampled overlap-adjusted betting e-values, paired with `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).
- Treatment assignment is **observational with unknown confounding** rather than randomized with known $e_i$: locking pre-reveal nuisance models preserves conditional centering under known $e_i$, whereas unmeasured confounding biases `AIPW` regardless of search timing.
- A trivial deterministic `1`–`2`-way pre-period baseline (`CUPED`) already captures `100%` of variance reduction without multi-hop relational joins: benchmark against deterministic baselines first (`"DO: Benchmark code-evolving and optimizer loops against non-LLM trivial structural competitors, fit stacked heads at the deployment gap, and keep LLM structure search low-dimensional"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)), or place the `CUPED` feature inside the initial pool $\mathcal{P}_1$ as a warm-start member.

## Core Insight

Standard recursive self-improvement assumes verifier outcomes can be queried repeatedly without degrading final evidence. In randomized experiments (`Lock Before Reveal` / `LBR`, `arXiv:2611.39123`), giving `11` LLMs `10` rounds to refine adjustment programs on complete null-effect experiments (`\tau = 0`, `4` tasks $\times$ `60` draws = `240` experiments per LLM, `2,640` runs total) **more than doubled the nominal `5%` false-positive rate to `9.6%–12.5%` (`11.1%` pooled, `95%` CI `10.0%–12.4%`)**. Conversely, reserving batches `1–3` for search and estimating from batches `4–10` (`separate-data search`) preserved validity (`94.8%–95.0%` cross-fitted coverage) but **widened confidence intervals by `+1.6%` to `+7.0%` (`1.035` `12`-LLM mean relative to no adjustment)** because sacrificing `30%` of experimental observations cost more precision than the discovered covariates recovered.

`Lock Before Reveal` resolves both failure modes via one causal timing boundary (`Proposition 1`): **fix and lock the incumbent feature pool $\mathcal{P}_t$ and its fitted treated/control outcome models $(\hat{\mu}_{1,t}^{(\mathcal{P}_t)}, \hat{\mu}_{0,t}^{(\mathcal{P}_t)})$ using strictly pre-reveal history $\mathcal{F}_{t-1}$ before revealing batch $B_t$'s treatment assignments $A_i$ and outcomes $Y_i$**. Once $B_t$ is revealed, its locked Augmented Inverse Probability Weighting (`AIPW`) scores $\psi_{i,t}(\mathcal{P}_t)$ permanently enter the running `ATE` estimate, and the *same* freshly revealed outcomes compute each candidate's **marginal factual-loss reduction** $R_t(p_{t,j})$ over $\mathcal{P}_t$ to build $\mathcal{P}_{t+1}$ for future batches. Because $(A_i, Y_i)_{i \in B_t}$ can influence $\mathcal{P}_{t+1}$ but never $\mathcal{P}_t$, the centered batch errors form a martingale difference sequence ($\mathbb{E}[\bar{\psi}_{B_t}(\mathcal{P}_t) \mid \mathcal{G}_{t-1}] = \bar{\tau}_{B_t}$) under *any* LLM proposal policy. Across `10` `RelBench` / `RelBench v2` tasks (`74K` to `41.3M` rows, `3` to `15` tables, `30` seeds/task) and `12` LLMs from `8` families (`Table 1`, `Table 5`):
- **Null-effect calibration (`Figure 2`, `Appendix B` `Table 3`)**: False positives returned to **`5.4%–7.9%` (`6.8%` pooled, `95%` CI `5.9%–7.8%`)**, matching no-search Round-1 programs (`7.5%`), whereas re-scoring the exact `LBR`-proposed programs on the full dataset and reporting the most significant one restored `8.8%–12.1%` false positives. Over `2,000` fresh randomization draws (`200` $\times$ `10` tasks), `LBR` achieved **`94.9%` (`[93.8, 95.8]`, `GPT-5.6 Luna`) and `95.0%` (`[94.0, 95.9]`, `Qwen3.5-9B`)** nominal-`95%` coverage (and `288/300` and `291/300` under heterogeneous effects $\tau_i = 1 + 0.5h_i$).
- **`100%`-sample precision gains (`Tables 1–2`, `Figure 5`)**: Every `LBR` agent passed the task-level coverage check (`>= 26/30` on all `120` model $\times$ task cells, `93.5%` mean coverage) while shrinking interval widths to **`0.830–0.874` (`0.846` `12`-LLM mean: `12.6%–17.0%` narrower than unadjusted, `17.4%–19.2%` [`18.3%` mean] narrower than `separate-data search`, and `3%–6%` narrower than Round-1 schema proposals at `0.888`)**—reaching **`0.556–0.590` (`up to 44.4%` narrower; `0.564` on `GPT-5.6 Luna`)** on `RateBeer` and **`0.683` (`31.7%` narrower, or `0.593` [`40.7%` narrower] when warm-started with `CUPED`)** on `H&M`, outperforming hand-specified `CUPED` (`0.874` across the `8` tasks where defined) and `DFS` (`0.945`). Removing the marginal causal reward bloated the pool from **`95` to `179` feature columns** (`Table 2`) and stalled unseen-batch loss reduction after Round `6` (`Figure 6`).

*(Manuscript verification notes across `_html.txt` and `_pdf.txt`: [1] The diagram graphic in `Figure 3` [`PDF` p. 4] depicts the single-program paired-reward variant `(q_t, p_t)` of `Appendix F` [`Eq. 5`] while `Figure 3`'s caption and `Section 4` describe the main pooled agent `(\mathcal{P}_t, \{p_{t,j}\})` of `Algorithm 1` [`Eq. 4`]; [2] LaTeXML omits all five prompt boxes in `Appendix G` of `_html.txt` [lines `958–961`], which are intact in `_pdf.txt` [pp. `16–18`]; [3] `Table 1` evaluates `12` LLMs whereas the zero-effect study in `Figure 2` evaluates `11` LLMs, omitting `GPT-5.6 Luna`.)*

## Step-by-Step Procedure

### Step 1: Partition Units Outcome-Blindly and Constrain Pre-Cutoff Feature Compilation

1. **Separate pilot records from outcome-blind sequential batches**: Place pre-experiment or pilot randomized units in $\mathcal{R}_0$ (used only to fit initial nuisance models, never in the `ATE` sum) and partition incoming experimental units into $T$ sequential batches $B_1, \ldots, B_T$ (e.g., $T = 10$ batches of $n_b \approx 45\text{--}300$ units) using an **outcome-blind** arrival or random schedule fixed before inspecting any $Y_i$.
2. **Restrict LLM proposals to a typed pre-cutoff relational DSL (never raw SQL)**: Have the LLM emit structured feature blocks (`1–8` blocks per program: `1–3` schema-declared foreign-key hops, whitelisted predicates, `count | sum | mean | max | min | std`, optional `recency weighted` or `trend` transforms, and `ratio | product` compositions) over explicit relative windows `[lo, hi]` with **`hi <= 0` strictly prior to each unit's treatment-entry cutoff $c_i$**. Validate schema hops deterministically, compile to SQL in trusted host code, enforce a hard query timeout (e.g., `1,800 s`), and discard invalid/timed-out programs with structured parser/validator feedback before fitting models.
3. **Initialize the append-only pool $\mathcal{P}_1$**: Propose `1` initial program $p_1$ from the task and database schema alone (before seeing any outcomes). When a domain pre-period outcome metric (`CUPED`) exists, include it alongside $p_1$ in $\mathcal{P}_1$ (`0.846 -> 0.834` mean width in `Table 2`).

### Step 2: Propose Complementary Candidates and Lock All Models Before Reveal

In each round $t = 1, \ldots, T$:
1. **Sample $k$ parallel candidates ($t \ge 2$, default $k = 4$)**: Prompt the LLM with the schema, current admitted pool $\mathcal{P}_t$, compact rejected/invalid history, and per-candidate marginal feedback (`sign/magnitude of R`, `admitted?`, and top-weighted blocks in the pooled model), instructing it to target relations, windows, or transforms absent from $\mathcal{P}_t$. Do **not** expose raw batch outcomes, running `ATE` estimates, standard errors, or $p$-values during precision search (though `Proposition 1` remains unbiased even if running estimates are shown).
2. **Pre-compute and freeze all nuisance models strictly on $\mathcal{R}_{t-1}$ (`Lock`)**:
   - Deduplicate feature columns across $\mathcal{P}_t$ into $X_i^{(\mathcal{P}_t)}$ (and likewise for each candidate-augmented pool $\mathcal{P}_t \cup \{p_{t,j}\}$).
   - Winsorize feature columns (`0.1%` and `99.9%` quantiles) and set prediction clipping bounds (`[min Y, max Y]`) using **only** pre-reveal data in $\mathcal{R}_{t-1}$ ($\mathcal{F}_{t-1}$)—never quantiles or ranges from $B_t$.
   - Fit separate treated and control ridge regressions ($\lambda = 1$), $\hat{\mu}_{1,t}^{(\mathcal{P})}$ and $\hat{\mu}_{0,t}^{(\mathcal{P})}$, on $\mathcal{R}_{t-1}$ for $\mathcal{P} = \mathcal{P}_t$ and for every $\mathcal{P} = \mathcal{P}_t \cup \{p_{t,j}\}$. Freeze all compiled programs, preprocessing bounds, and regression weights before reading $B_t$.

### Step 3: Reveal Batch $B_t$ and Permanently Append Locked `AIPW` Scores

Reveal $(A_i, Y_i)$ for $i \in B_t$, evaluate unit `AIPW` scores once under the locked incumbent pool $\mathcal{P}_t$, and record them into an **append-only** ledger that can never be retroactively re-scored:
$$\psi_{i,t}(\mathcal{P}_t) = \hat{\mu}_{1,t}^{(\mathcal{P}_t)}\!\bigl(X_i^{(\mathcal{P}_t)}\bigr) - \hat{\mu}_{0,t}^{(\mathcal{P}_t)}\!\bigl(X_i^{(\mathcal{P}_t)}\bigr) + \frac{A_i\bigl\{Y_i - \hat{\mu}_{1,t}^{(\mathcal{P}_t)}\bigl(X_i^{(\mathcal{P}_t)}\bigr)\bigr\}}{e_i} - \frac{(1 - A_i)\bigl\{Y_i - \hat{\mu}_{0,t}^{(\mathcal{P}_t)}\bigl(X_i^{(\mathcal{P}_t)}\bigr)\bigr\}}{1 - e_i}$$

### Step 4: Score Marginal Causal Reward on $B_t$ and Update the Future Pool

1. **Evaluate factual prediction loss on the newly revealed batch**: For $\mathcal{P}_t$ and each locked $\mathcal{P}_t \cup \{p_{t,j}\}$, compute factual MSE on $B_t$ ($n_t = |B_t|$):
   $$L_t(\mathcal{P}) = \frac{1}{n_t}\sum_{i \in B_t}\Bigl[A_i\bigl\{Y_i - \hat{\mu}_{1,t}^{(\mathcal{P})}\bigl(X_i^{(\mathcal{P})}\bigr)\bigr\}^2 + (1 - A_i)\bigl\{Y_i - \hat{\mu}_{0,t}^{(\mathcal{P})}\bigl(X_i^{(\mathcal{P})}\bigr)\bigr\}^2\Bigr]$$
2. **Admit strictly variance-reducing candidates ($R_t > 0$)**: Compute each candidate's scale-free marginal reward ($\epsilon = 10^{-6}$):
   $$R_t(p_{t,j}) = 1 - \frac{L_t(\mathcal{P}_t \cup \{p_{t,j}\}) + \epsilon}{L_t(\mathcal{P}_t) + \epsilon}$$
   Update $\mathcal{P}_{t+1} \leftarrow \mathcal{P}_t \cup \{p_{t,j} : R_t(p_{t,j}) > 0\}$ and $\mathcal{R}_t \leftarrow \mathcal{R}_{t-1} \cup B_t$. Keep all previously admitted programs in the pool (never evicting earlier gains, which beats single-program replacement `0.846` vs. `0.872` `12`-LLM mean).

### Step 5: Aggregate Anytime-Fixed Inference and Gate Cross-Experiment Reuse

1. **Compute the experiment `ATE` and conservative standard error**: At round $T$ (or any pre-specified round), aggregate all $N = \sum_{t=1}^T n_t$ locked scores with within-batch sample variances $s_t^2$:
   $$\hat{\tau} = \frac{1}{N}\sum_{t=1}^T \sum_{i \in B_t} \psi_{i,t}(\mathcal{P}_t), \qquad \widehat{\mathrm{SE}}^2 = \frac{1}{N^2}\sum_{t=1}^T n_t s_t^2, \qquad \hat{\tau} \pm z_{1-\alpha/2}\widehat{\mathrm{SE}}$$
2. **Gate persistent cross-experiment promotion**: Within the current experiment, $\mathcal{P}_t$ updates affect only future batches' variance reduction under `Proposition 1`. If you promote the final discovered program pool $\mathcal{P}_{T+1}$ into a permanent production experimentation library or default template for future studies, pass $\mathcal{P}_{T+1}$ through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (verifying non-regression within baseline noise $\delta$ on held-out cohorts and strict zero-leakage temporal preflight checks).

## Environment Caveats

- **Require non-empty pilot/initial training records ($\mathcal{R}_0$)**: Round `1` fits $(\hat{\mu}_{1,1}^{(\mathcal{P}_1)}, \hat{\mu}_{0,1}^{(\mathcal{P}_1)})$ before $B_1$ is revealed. If no historical randomized pilot $\mathcal{R}_0$ exists yet, score $B_1$ unadjusted ($\hat{\mu}_{1,1} \equiv \hat{\mu}_{0,1} \equiv 0$) and start ridge fitting at Round `2` once $\mathcal{R}_1 = B_1$ is released.
- **Finite-sample batch-size floor & zero-signal schemas**: Asymptotic normality relies on batch sizes large enough for within-batch variance $s_t^2$ to stabilize (`n_b = 45` on `F1`, `160` on `Avito`, `183` on `Event`, `300` elsewhere gave `92.3%–94.3%` `30`-seed mean coverage and `94.9%–95.0%` `2,000`-draw coverage). On schemas whose pre-treatment history carries near-zero predictive signal (`Event user-attendance` and `Trial site-success` in `Table 5`), finite-sample ridge estimation adds a minor `+0.6%` to `+1.2%` interval-width overhead (`1.006–1.012`) while preserving valid coverage.
- **Fixed stopping horizon vs. outcome-adaptive early stopping**: `Equation 2` is valid at $T$ or any round fixed *in advance*; peeking at running `ATE` $p$-values to decide *when to stop collecting batches* introduces optional-stopping inflation unless paired with time-uniform confidence sequences (`Ramdas et al., 2023`).

## Failure Modes

- **Retroactively re-scoring earlier batches with $\mathcal{P}_{T+1}$**: Re-applying the final pool or best discovered program to batches whose outcomes helped select it destroys martingale centering, immediately rebounding null false positives from `5.4%–7.9%` back to **`8.8%–12.1%`** (`§5.2`). Locked batch scores must be strictly append-only.
- **Post-cutoff temporal leakage (`hi > 0`)**: Allowing relational joins or aggregations to read events recorded at or after unit $i$'s entry time $c_i$ conditions on post-treatment colliders/mediators and biases $\hat{\tau}$ even under exact randomization. Clamp every SQL join timestamp to `< c_i` in the deterministic compiler.
- **Computing winsorization or clipping bounds on $B_t$**: Using target-batch quantiles or outcome ranges before locking couples units inside $B_t$ and violates `ℱ_{t-1}` measurability; compute all bounds exclusively from $\mathcal{R}_{t-1}$.
- **Admitting every candidate without the marginal causal reward**: Dropping the $R_t(p_{t,j}) > 0$ filter nearly doubles pool dimensionality (`179` vs. `95` columns in `Table 2`) and stalls out-of-sample loss improvement after Round `6` (`Figure 6`).

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Return only accept/reject decisions to the proposer when the acceptance set is reused across rounds"`, `"DO: Bound online False Evolution Proportion via overlap-adjusted betting e-values during subsampled benchmark search"`, and `"DO: Benchmark code-evolving and optimizer loops against non-LLM trivial structural competitors, fit stacked heads at the deployment gap, and keep LLM structure search low-dimensional"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Let agents modify their own evaluation harness"` and `"DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"` (compiling typed DSL blocks into pre-cutoff SQL in host code rather than letting LLMs write free-form SQL)
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Sequential data-reuse controls and frozen evaluation boundaries
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Statistical calibration and pre-reveal locking for online A/B evaluation agents
- **Related Skills**:
  - [`decision-only-sequential-acceptance`](../decision-only-sequential-acceptance/SKILL.md) — FWER-controlled candidate promotion over a fixed reused benchmark via binary accept/reject feedback (`Reuse`, `arXiv:2609.33180`)
  - [`online-fer-statistical-acceptance`](../online-fer-statistical-acceptance/SKILL.md) — Overlap-adjusted betting e-values for subsampled validation pools during harness search (`TRUST`, `arXiv:2611.10787`)
  - [`self-evolution-stopping-rule`](../self-evolution-stopping-rule/SKILL.md) — Sequential restart e-detectors for halting stagnant self-evolution loops (`arXiv:2610.04756`)
  - [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Keeping evaluators and data splits outside the agent's editable surface (`RRSI`, `arXiv:2609.24972`)
  - [`abstaining-guardrail-best-of-n`](../abstaining-guardrail-best-of-n/SKILL.md) — Deterministic contract validation for analytical/dataframe code generation (`GRACE`, `arXiv:2611.20983`)
- **Research Briefs**:
  - [`../../research-briefs/ts-rsi-trivial-competitor-program-vs-structure-search.md`](../../research-briefs/ts-rsi-trivial-competitor-program-vs-structure-search.md) — Benchmarking LLM feature/program search against trivial structural baselines (`CUPED` warm-start analogue, `arXiv:2611.36174`)
  - [`../../research-briefs/cytocoscientist-within-task-biological-rsi.md`](../../research-briefs/cytocoscientist-within-task-biological-rsi.md) — Methodological admissibility checks against leakage and pseudoreplication in iterative scientific analysis (`arXiv:2611.37495`)
  - [`../../research-briefs/what-improves-who-drives-it-reliable-rsi-roadmap.md`](../../research-briefs/what-improves-who-drives-it-reliable-rsi-roadmap.md) — Separating environment-grounded verifiable rewards (`F2`) from held-out statistical evidence (`arXiv:2611.37168`)

## Sources

- He, L., Wu, Q., Liu, J., Xu, L., Yu, P. S., & Wipf, D. (2026). *Recursively Self-Improving LLM Agents with Causality-Driven Exploration*. `arXiv:2611.39123` (`src:2611-39123v1`).
