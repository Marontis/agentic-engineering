---
name: explicit-verdict-verifier-feedback-formatting
description: >-
  Format automated verifier and classifier feedback for generate-check-revise
  LLM controllers as explicit binary threshold verdicts plus agreement without
  unnormalized signed margins or flat base-rate error estimates, and evaluate
  self-correction via decoupled fixed-state score degradation and sequential
  oracle-ceiling repair diagnostics. Derived from Yin, Zhao & Wang
  (arXiv:2612.19424).
source: "arXiv:2612.19424"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---

<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Explicit-Verdict Verifier Feedback Formatting & Two-Stage Repair Evaluation

## When to Use

- You run an inference-time `generate -> check -> revise` loop (code synthesis, mathematical or symbolic reasoning, content detoxification/policy filtering, SQL/query repair, or RAG verification) where a frozen LLM **controller** consumes scores from one or more imperfect automated verifiers, classifiers, or learned judges to decide `ACCEPT` vs. `REVISE`.
- Your external verifiers operate on awkward, asymmetric, or poorly calibrated numeric thresholds (for example, $s_1 \in [0, 1]$ with $\tau_1 = 0.23389$ paired with $s_2 \in [0, 1]$ with $\tau_2 = 0.0012849$) where exposing raw scores and thresholds alone causes the LLM controller to under-use threshold crossings.
- You want to add richer metadata (signed distance-to-threshold margins $m_i = s_i - \tau_i$, Platt-calibrated base-rate error probabilities $\hat{\pi}_i$, or agreement summaries) to verifier feedback and need to avoid false-rejection inflation, non-convergence, or majority-class pass collapse.
- You are evaluating whether structured verifier reports make an agent robust to verifier degradation across multi-turn repair loops without confounding **evidence quality** with **post-treatment state shifts** or **downstream repair incapability**.

**Do NOT use when:**

- You have an **exact ($\alpha = 0$, $\beta = 0$) deterministic compiler, theorem-prover kernel, or unit-test oracle** that emits constructive counterexample witnesses rather than noisy scalar scores; pass compact counterexample witnesses directly via [`counterexample-guided-repair`](../counterexample-guided-repair/SKILL.md) or [`two-sided-counterexample-translation-verification`](../two-sided-counterexample-translation-verification/SKILL.md).
- You are selecting a single output pre-commit from a parallel `Best-of-k` pool without iterative rewriting (`K = 1` pool selection); use [`retrospective-verifier-distillation`](../retrospective-verifier-distillation/SKILL.md) or [`abstaining-guardrail-best-of-n`](../abstaining-guardrail-best-of-n/SKILL.md).
- You are allocating a shared attempt budget across a multi-task backlog under a binary stopping judge without rewriting individual trajectories; use [`stop-and-ship-verifier-forfeiture-audit`](../stop-and-ship-verifier-forfeiture-audit/SKILL.md).

## Core Insight

In iterative self-correction with imperfect scalar verifiers, **how** verifier outputs are formatted changes the controller's decision operating point (`False Acceptance` $\mathrm{FA} = P(\text{accept} \mid g(x)=0)$ vs. `False Rejection` $\mathrm{FR} = P(\text{revise} \mid g(x)=1)$), **not** its immunity to verifier degradation (`arXiv:2612.19424`):

1. **Explicit binary threshold verdicts (`Verdict-only`) dominate raw scores and signed margins**: When verifiers have small or asymmetrically scaled cutoffs (such as `DeepMath-103K` with `GLM-Z1-9B` $\tau_1 = 0.23389$ and `DeepSeek-R1-Distill-Llama-8B` $\tau_2 = 0.0012849$), presenting raw scores plus numeric thresholds (`A1`) leaves the LLM controller under-comparing $s_i$ against $\tau_i$ (`BA = 0.617` vs. `0.682` for a deterministic `OR` rule; $\mathrm{FA} = 0.667$). Appending the explicit threshold verdict $y_i = \mathbf{1}[s_i \ge \tau_i]$, cross-verifier agreement, and disagreement direction (**`Verdict-only`**) cuts fixed-state `FA` by **`-6.7` percentage points (`0.667 -> 0.600`, `95%` CI `[0.020, 0.113]`)** while leaving `FR` **statistically unchanged (`0.100 -> 0.097`, `+0.003 [-0.017, 0.023]`)**, lowers `4`-round paired terminal failure rate (`TFR`) on initially wrong math attempts by **`-3.7` pp (`0.893 -> 0.857`, `[0.007, 0.067]`)**, and achieves the **lowest base-rate-combined final failure rate across both evaluated domains (`7.1%` in detoxification vs. `9.2%` `A1` / `7.7%` `B`; `12.2%` in math vs. `12.7%` `A1` & `B` / `13.1%` `B+\hat{\pi}` / `15.0%` `No-Verifier`)**.
2. **Unnormalized signed margins and flat score-only Platt error rates backfire**: Adding raw signed margins $m_i = s_i - \tau_i$ (`Verdict-only -> B`) induces excess conservatism—raising math `FR` by **`+2.7` pp (`0.097 -> 0.123`, `[0.000, 0.053]`)** and **doubling `4`-round non-convergence (`5.3% -> 11.3%`)** (`10.0% -> 13.7%` in detox)—because small positive margins above a `0.0013` threshold look dangerously close to zero even on clean passes. Adding score-only Platt error probabilities $\hat{\pi}_i$ (`B -> B+\hat{\pi}`) under a low failure base rate (`12.9%` in math, where $\hat{\pi}_2(s_2)$ spans only `[0.110, 0.130]`) teaches the controller that *most candidates pass*, reversing conservatism and **spiking `FA` by `+10.7` pp (`0.560 -> 0.667`, `[-0.143, -0.070]`)**.
3. **Structured reports do NOT protect against degraded verifiers, and post-treatment $t \ge 2$ conditioning is biased**: Pre-registered hypothesis `H1` (that structured verifier summaries widen their advantage over raw scores as verifier reliability degrades) was **falsified in math** ($\bar{D} = -0.093\ [-0.153, -0.037]$, advantage shrinking `10.7 -> 7.3 -> 1.3` pp as replacement noise rose $p_\lambda: 0 \to 0.5 \to 1$) and **null in detox** (`+0.027 [-0.030, +0.083]`). Even when scores were **100% replaced by text-independent draws** ($p_\lambda = 1$), controllers **never discounted the verdicts** (verdict-following gap `0.575–0.698` in detox and `0.598–0.875` in math; uninformative pass verdicts raised math `FA` from `0.707` `No-Verifier` to **`0.820`** under `A1`, `+11.3` pp). Moreover, because states $x_t$ at round $t \ge 2$ are generated downstream of the feedback format, stratifying sequential performance on $t \ge 2$ verifier error conditions on a post-treatment variable; causal diagnosis requires pairing a **Fixed-State Evidence Channel (`K = 1`)** with an **Unconditioned Paired Loop (`K > 1`)** plus an **`Oracle` repair-ceiling control**.

## Step-by-Step Procedure

### Step 1: Calibrate Thresholds on a Disjoint Fit Split and Pre-Check `No-Verifier` Corruption vs. `Oracle` Repair Headroom

1. **Partition data into three disjoint splits (`D_fit`, `D_gate`, `D_eval` / `D_pool`)**:
   - Fit each verifier's operating threshold $\tau_i$ (for example, maximizing balanced accuracy or Youden's $J$ against ground-truth task predicate $g(x) \in \{0, 1\}$) strictly on **`D_fit`**—never on evaluation states.
   - Verify on **`D_gate`** that the verifier pair separates passing from failing first attempts by at least your minimum reliability margin (for example, balanced-accuracy gap $\delta_R \ge 0.10$ between natural scores and random replacement).
2. **Run two lightweight pre-deployment baselines on `K`-round trajectories (`K = 3..4`) over fixed first attempts**:
   - **`No-Verifier` intrinsic self-check**: Measure whether unassisted self-correction corrupts passing first attempts faster than it fixes failing ones. Whenever $P(\text{corrupt pass}) \cdot (1 - p_{\text{fail}}) > P(\text{fix fail}) \cdot p_{\text{fail}}$ (as in `DeepMath-103K`, where `No-Verifier` corrupted `3.7%` of passing answers and raised combined failure from `12.9%` `Accept all` to **`15.0%`**), **forbid unverified self-correction rounds**.
   - **`Oracle` binary-verdict repair ceiling**: Feed ground-truth binary verdicts $g(x_t) \in \{\text{PASS}, \text{FAIL}\}$ into the exact same controller/rewriter prompt for `K` rounds to measure **per-rewrite repair yield** $P(g(x_{t+1})=1 \mid g(x_t)=0)$ and residual uncorrected share. If `Oracle` leaves `~45%–50%` of failing attempts unbroken after `K = 4` rounds (`48.7%` on `DeepMath-103K`, vs. `0.7%` on `RealToxicityPrompts`), bottleneck investment shifts from richer verifier metadata to **rewriter capability or constructive error localization** (for example, step-level localization via [`role-calibrated-correction-skill-distillation`](../role-calibrated-correction-skill-distillation/SKILL.md)).

### Step 2: Format External Verifier Feedback in the `Verdict-only` Schema

When building the structured verifier block injected into the controller prompt alongside candidate output $x_t$, emit **`Verdict-only`** fields and deliberately exclude raw signed margins and flat base-rate error probabilities:

1. **Include per-verifier**:
   - Verifier identifier and evaluated dimension.
   - Raw score $s_i(x_t)$ (rounded consistently, e.g., `4–6` significant digits so tiny thresholds like `0.001285` are not rounded to `0.00`).
   - Calibrated threshold $\tau_i$ and direction (`pass if score <= tau` for toxicity/risk, or `pass if score >= tau` for correctness/confidence).
   - **Explicit binary verdict** (`PASS` or `FAIL`) computed deterministically in host code from $\mathbf{1}[s_i \gtrless \tau_i]$—never leave threshold comparison arithmetic to the LLM controller.
2. **Include across $M \ge 2$ verifiers**:
   - **Binary agreement flag** (`AGREE: all verifiers PASS`, `AGREE: all verifiers FAIL`, or `DISAGREE`).
   - **Disagreement direction** naming specifically which verifier(s) passed and which failed.
3. **Omit by default**:
   - **Raw signed margins** $m_i = s_i - \tau_i$: unless margins are first converted into **rank percentiles or empirical CDF quantiles** on `D_fit` so units are comparable across asymmetric cutoffs, raw margins trigger false rejections on low-threshold passes and double non-convergence (`5.3% -> 11.3%`).
   - **Score-only Platt base-rate error estimates** $\hat{\pi}_i = P(\text{error} \mid s_i)$: whenever the task's prior failure rate is low (`<= 15%–20%`) or a verifier's logistic slope is flat, $\hat{\pi}_i$ clusters near the low prior (`0.11–0.13`), biasing the LLM controller toward blanket `ACCEPT` (`+10.7` pp `FA`). Only expose reliability weights if they are **likelihood ratios or class-balanced sensitivity/specificity** $(\hat{\eta}_i, 1 - \hat{\alpha}_i)$ rather than prior-dominated posteriors.
4. **Enforce strict structured controller output**:
   - Require the controller to emit a machine-parsed decision (`ACCEPT` or `REVISE` plus targeted revision guidance when `REVISE`) with deterministic validation (`0` silently dropped parse failures). Keep the rewriter blind to raw verifier scores if you separate controller and rewriter calls, passing only the revision directive.

### Step 3: Evaluate Feedback Formats via the Two-Stage Causal Protocol (`Fixed-State` $\times$ `Sequential Loop`)

Never evaluate verifier-report formats by stratifying multi-round trajectories on round-$t$ ($t \ge 2$) verifier accuracy—that conditions on post-treatment states $x_t$ produced by different controllers. Run two complementary experiments over the **exact same paired initial state cohort** (e.g., $N_{\text{fail}}$ failing + $N_{\text{pass}}$ passing first attempts $x_1$, paired across all formats):

1. **Stage A — Fixed-State Evidence-Degradation Channel (`K = 1`)**:
   - Hold candidate state $x_1$ fixed and pass verifier scores through a controlled replacement channel parameterized by $p_\lambda \in \{0, 0.5, 1.0\}$: with probability $1 - p_\lambda$ keep the natural score $s_i(x_1)$, and with probability $p_\lambda$ replace $s_i$ with a text-independent draw from the empirical marginal score pool $Q_i$ on `D_pool` (using nested shared uniform draws $U_{j,i} \sim \mathrm{Unif}(0,1)$ so every $(x_1, \lambda)$ unit is paired across formats).
   - Score **`FA`** on the $g(x_1)=0$ cohort, **`FR`** on the $g(x_1)=1$ cohort, **`Balanced Accuracy` (`BA`)**, and the **interaction contrast** $\bar{D}$ testing whether a candidate format's `BA` advantage over raw scores grows or shrinks from $p_\lambda = 0$ to $p_\lambda = 1$.
   - Include a **donor-field permutation control (`B_perm`)** that keeps `(score, threshold)` from $x_1$ while swapping derived verdict/agreement fields from a mismatched donor state: a large `BA` drop under `B_perm` (`-12.7` pp detox, `-17.8` pp math) proves the controller actively reads the derived summary fields rather than ignoring them in favor of raw text or raw scores.
2. **Stage B — Unconditioned Paired Sequential Loop (`K = 3..4`)**:
   - Run the full `K`-round `generate-check-revise` loop from the **same paired initial attempts $x_1$** under natural verifier scores (`p_\lambda = 0`), stopping on the first `ACCEPT` (or returning $x_{K+1}$ on cap expiry while logging **`Non-convergence Rate`**).
   - Report **Terminal Failure Rate (`TFR`)** on initially failing states, **Pass-Corruption Rate** on initially passing states, **Base-Rate-Combined Final Failure Rate** $p_{\text{fail}} \cdot \mathrm{TFR} + (1 - p_{\text{fail}}) \cdot \mathrm{CorruptRate}$, and paired percentile bootstrap `95%` confidence intervals clustered by prompt/problem.

### Step 4: Guard Against Blind Verdict Obedience Under Runtime Verifier Drift

Because LLM controllers obey structured `PASS`/`FAIL` fields even when verifier scores become statistically independent of candidate text ($p_\lambda = 1$, where math `FA` jumps `+11.3` pp *worse* than `No-Verifier`), pair `Verdict-only` formatting with an out-of-prompt runtime circuit breaker:

1. **Monitor verifier-score marginal drift and inter-verifier agreement outside the LLM**: Track rolling verifier pass rates and cross-verifier Cohen's $\kappa$ / disagreement rates against `D_gate`. If a verifier's score distribution collapses or its pass-rate drift exceeds calibration bounds, **suppress its `PASS` verdict at the host layer** (routing disagreements or degraded checks to abstention/human review or deterministic fallback checks) rather than expecting the LLM controller to infer from candidate text $x_t$ that the verifier score is noisy.
2. **Cap revision rounds tightly (`K <= 2..4`) when per-rewrite repair yield is low**: Under `~25%` per-rewrite repair rates and `~97%–99%` pass preservation, geometric returns flatten rapidly after `2–3` rewrites while extra rounds accumulate pass corruption and non-convergent token spend.

## Environment Caveats

- **Evaluated controller & task regime (`arXiv:2612.19424`)**: Causal findings were established on a single frozen proprietary controller/rewriter (`GPT-5.6 Terra`, `temperature = 0` for controller decisions, `34,646` total controller decisions with `0` parse failures) across two regimes: (a) **`RealToxicityPrompts` detoxification** (`Perspective`/`Detoxify`-style dual toxicity verifiers, high per-rewrite repair rate **`82.3%`** under `A1`, `Oracle` 4-round `TFR = 0.007`) and (b) **`DeepMath-103K` mathematical reasoning** (`GLM-Z1-9B` self-consistency confidence $\tau_1 = 0.23389$ + `DeepSeek-R1-Distill-Llama-8B` confidence $\tau_2 = 0.0012849$, `12.9%` initial failure base rate, low per-rewrite repair rate **`25.0%`** under `A1`, `Oracle` 4-round `TFR = 0.487`, or `0.443` excluding `29` trajectories where `Math-Verify` encountered unparseable expressions).
- **When `Verdict-only` lift is largest vs. modest**: `Verdict-only` produces its largest single-step `FA` drop (`-6.7` pp) when thresholds are small or asymmetrically scaled across verifiers (`0.23389` vs. `0.0012849` in math). When thresholds are already round, familiar numbers on a `[0, 1]` scale (`0.50` in detoxification) and single-rewrite repair exceeds `80%`, `Verdict-only` already improves combined final failure (`7.1%` vs. `9.2%` `A1`) primarily by preserving low false-rejection/non-convergence rates relative to margin-augmented `B` (`7.7%`).
- **Manuscript verification notes**: LaTeXML HTML (`§2`, `§4.1`) renders appendix cross-references as `"Section C.2"` and `"Section C.3"`, whereas the typeset PDF prints `"Appendix C.2"` and `"Appendix C.3"`; `3`-decimal paired differences in `Tables 1, 12, 24` reflect exact `n = 300` integer ratios (e.g., `-28/300 = -0.093`, `2/300 = +0.007`, `11/300 = +0.037`) before rounding individual column means.

## Failure Modes

1. **Injecting raw signed margins ($s_i - \tau_i$) across unevenly scaled verifiers**: A pass of $s_2 = 0.0040$ above $\tau_2 = 0.0013$ prints a margin of `+0.0027`, which the LLM interprets as borderline failure—inflating false rejections (`+2.7` pp in math) and doubling `4`-round non-convergence (`5.3% -> 11.3%`) without lowering combined final failure (`12.7%` `B` vs. `12.2%` `Verdict-only`).
2. **Exposing prior-dominated Platt error probabilities ($\hat{\pi}_i$) on low-failure-rate tasks**: When `87.1%` of baseline attempts already pass, score-only logistic calibration maps even failing scores to `87%–89%` predicted pass probability (`\hat{\pi}_2 \in [0.110, 0.130]`), shifting the controller toward blanket `ACCEPT` (`+10.7` pp `FA`) and erasing `Verdict-only`'s error-catching gain (`13.1%` vs. `12.2%` combined failure).
3. **Assuming rich verifier schemas let the LLM "Cross-Check" and ignore broken verifiers**: Tested directly via the $p_\lambda = 1$ score-replacement channel and `B_perm` donor-swap control, controllers follow injected binary verdicts with a `0.58–0.88` acceptance gap even when scores are random draws independent of $x_t$, making uninformative `PASS` verdicts `+11.3` pp worse than having no verifier at all (`FA = 0.820` vs. `0.707`).
4. **Conditioning multi-turn evaluation on round-$t$ ($t \ge 2$) verifier accuracy**: Stratifying `4`-round loop outcomes by whether the verifier erred on round `2` or `3` conditions on a post-treatment state $x_t$ shaped by earlier format-dependent revisions, confounding feedback formatting with trajectory selection.

## Cross-References

- **Related Skills**:
  - [`stop-and-ship-verifier-forfeiture-audit`](../stop-and-ship-verifier-forfeiture-audit/SKILL.md) — Unconditional $M$-attempt log-and-replay calibration of $(\hat{\eta}, \hat{\alpha})$ per scaffold when stopping without iterative text repair (`Assay`, `arXiv:2612.10099`)
  - [`retrospective-verifier-distillation`](../retrospective-verifier-distillation/SKILL.md) — Frozen-pool `(Coverage C, Realized Accuracy R, Verification Gap VG)` tracking and claim-level verifier distillation for parallel `Best-of-k` selection (`arXiv:2612.12902`)
  - [`role-calibrated-correction-skill-distillation`](../role-calibrated-correction-skill-distillation/SKILL.md) — First-failed-claim forward verification and skill-blind stepwise verification for test-time self-correction (`SC2SE`, `arXiv:2612.03069`)
  - [`verification-transport-provenance-audit`](../verification-transport-provenance-audit/SKILL.md) — Auditing whether verifier judgments survive trajectory abstraction boundaries (`arXiv:2611.18471`)
  - [`counterexample-guided-repair`](../counterexample-guided-repair/SKILL.md) — Multi-turn repair when an executable oracle provides exact false-positive / false-negative counterexamples (`A-CEGIS`, `arXiv:2609.02892`)
- **Related Rules**:
  - [`agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Calibrate stop-and-ship verifiers per agent scaffold via unconditional log-and-replay, use finite-cap within-pair forfeiture tests, and report yield-precision-coverage triads"` and `"DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance"`
  - [`recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Invest in standalone verifiers before planning components"` and `"DO: Audit RLVR process verifiers on a model-free probe grid for selection error and gap sign, and couple pessimistic-biased rewards with saturation pilots"`

## Sources

- Ruide Yin, Nanyi Zhao, and Chen Wang. *When Do Explicit Verifier Verdicts Help LLM Agents? Evidence Quality and Repair in Self-Correction*. arXiv:2612.19424 (2026).
