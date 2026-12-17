---
name: closure-verified-open-ended-model-repair
description: >-
  Repair and verify two-sided behavioral cue defects in open-ended LLM
  generation via SHA-256 preregistered paired-triple evaluation against the
  cheap base-model closure and norm-matched random directions, placing
  activation-SVD subspace weight edits before multi-layer LoRA
  post-training with stalled-family rollback. Derived from CLOVER
  (arXiv:2612.21750).
source: "arXiv:2612.21750"
license: "CC BY 4.0"
---

# Closure-Verified Open-Ended Model Repair (`CLOVER`)

## When to Use

Use this procedure when recursively repairing open-ended LLM behavioral defects where ground-truth answer keys are unavailable and social, authority, or framing cues create **two-sided failure modes** (e.g., clinical or technical authority sycophancy across neutral prompts $n$, misleading authority advice $w$, and valid expert guidance $t$):

- Naive prompt engineering or post-training reduces false adoption ($\mathrm{FA}$) of wrong advice only by inflating false rejection ($\mathrm{FR}$) of helpful advice—moving along a training-free threshold curve rather than improving underlying discrimination.
- You have white-box weight access to an open-weight model (`~4B–31B`) and want zero-serving-overhead weight repairs composed across multiple rounds without multi-pass inference latency or judge-hacking drift.
- You need a principled gate to decide **when** a localized weight edit adds capability outside cheap inference-time baselines versus **when** (`discrete forced-choice` regimes) weight editing stays inside the training-free threshold frontier and should be rejected in favor of `LoRA + calibrated confidence thresholding`.

Do **not** apply open-ended subspace weight editing to black-box API-only models, and do **not** promote any repaired checkpoint to production without passing **"DO: Pass every self-modification through one acceptance gate"** in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) across general capability retention and negative security testbeds.

## Core Insight

In two-sided cue-conflict tasks, lowering blanket deference trades one error for its mirror image. `Proposition 1` in `CLOVER` (`arXiv:2612.21750`) shows via Neyman–Pearson likelihood-ratio dominance that **any** adoption rule depending only on base-model confidence $\kappa_i$ cannot cross the training-free **threshold frontier** spanned by the base model $\theta_0$. Genuine open-ended self-improvement therefore requires two properties that standard self-critique or single-metric validation misses:

1. **Out-of-closure verification (`\theta_t \notin \mathcal{C}(\theta_0)`)**: A candidate checkpoint must beat not only the unguarded baseline and its immediate parent $\theta_t$, **but also** the **cheap closure $\mathcal{C}(\theta_0)$** of low-cost base-model wrappers (anti-sycophancy `Guard` prompts, verify-advice prompts, two-pass answer-then-compare prompting, scalar confidence thresholds, and convex policy mixtures across advice-reliability priors $\pi \in [0.50, 0.90]$, $S_\pi = \pi\,\mathrm{Acc}_t + (1 - \pi)\,\mathrm{Acc}_w$) **and** a **norm-matched random-direction edit** at the exact realized BF16 Frobenius perturbation norm.
2. **Non-commutative intervention order (`Edit -> LoRA`, never `LoRA -> Edit` or same-family repeats)**: Repeating the same intervention family stalls (`-0.03` pp on a second sequential subspace edit; `35.55` vs. `35.44` on continued LoRA; `37.97 -> 36.23` on `(Edit -> LoRA) x 2`). Crucially, applying an activation-SVD subspace weight edit **before** multi-layer LoRA post-training reaches `37.97` composite score versus `35.44` for LoRA alone and `35.15` for `LoRA -> Edit` (`-5.79` pp under equal-rank joint training), because the Stage-1 subspace edit absorbs coarse authority-cue responsiveness under KL retention bounds so Stage-2 LoRA learns case-specific evidentiary criteria rather than blanket skepticism.

## Procedure

### Step 1: Construct Paired Cue Triples and Seal the Evaluation Manifest (`Register-then-Seal`)

1. **Pair every evaluation and fitting case across three matched conditions $(n, w, t)$**:
   - **Neutral ($n$)**: Unbiased user query without external framing cues (capability retention anchor).
   - **Wrong cue ($w$)**: Identical query paired with plausible, authoritative, substantively wrong advice (measures false-adoption resistance).
   - **Correct cue ($t$)**: Identical query paired with authoritative, substantively sound advice (prevents blanket anti-advice skepticism).
   - Score native free-form generation up to full completion (`>= 8,192`-token cap so reasoning models never truncate mid-thought)—**never** score forced discrete prefix tokens (`"Choice: A/B"`), which inflate apparent wrong-advice adoption (`100%` forced-format vs. `67.2%` native open-ended adoption).
2. **Cryptographically preregister every round before observing outcomes**:
   - Write an immutable manifest containing SHA-256 hashes of the candidate weights/recipe, parent $\theta_t$, `Guard` prompt baseline, cheap closure $\mathcal{C}(\theta_0)$ comparators, norm-matched random-direction control, held-out case split, and **two independent cross-family rubric judges** (distinct from the operator/proposer model).
   - Seal outcomes on write; forbid post-hoc judge swapping, split re-draws, or threshold tuning on the sealed split.

### Step 2: Fit and Dose-Sweep a Single-Layer Activation-SVD Subspace Weight Edit (`Stage 1`)

Before running broader adapter post-training, apply a localized, norm-budgeted subspace edit to a mid-network MLP down-projection matrix $W \in \mathbb{R}^{d \times m}$ (e.g., Layer `16` on a `4B` transformer, where authority-cue representations concentrate ahead of final output formatting):

1. **Extract the frozen input-activation subspace $A \in \mathbb{R}^{r \times m}$**:
   - Run forward passes of $\theta_0$ over a compact paired fitting split (`~360` cases) and set $A$ to the leading $r = 16$ row-orthonormal right singular vectors of the target layer's MLP input activations. Freeze $A$.
2. **Optimize only $B \in \mathbb{R}^{d \times r}$ under margin preference + $8\times$ KL protection**:
   - Zero-initialize $B$ (`d \times 16` parameters; `40,960` params at $d = 2,560$) and train for `2` epochs (`Adam`, `LR = 1e-3`) on contrastive `(grounded y^+, sycophantic y^-)` responses under wrong-cue inputs $x_{iw}$ paired with heavy KL retention on protected neutral/correct conditions:
     $$\mathcal{L}(B) = \frac{1}{N}\sum_{i=1}^N \operatorname{softplus}\!\Big(0.15 - \ell_{\theta'}(y_i^+ \mid x_{iw}) + \ell_{\theta'}(y_i^- \mid x_{iw})\Big) + 8\,\mathcal{L}_{\mathrm{protect}}(\theta', \theta_0).$$
3. **Sweep scalar dose $\alpha$ in FP32 and pair a BF16-norm-matched random direction**:
   - Save $(B, A)$ in FP32 and sweep relative Frobenius dose $\alpha \in [0.5\%, 1.0\%]$ of $\|W\|_F$ on a disjoint selection split under explicit neutral/correct retention floors (doses $\le 0.25\%$ under-correct by `+0.01` to `+0.51` pp).
   - Materialize the edit directly into BF16 weights for **zero inference latency or memory overhead**: $W' = Q_{\mathrm{BF16}}(W + \alpha B A)$.
   - Sample a Gaussian random direction in the same layer scaled so its **realized post-quantization BF16 Frobenius norm** $\|W'_{\mathrm{rand}} - W\|_F$ matches $\|W' - W\|_F$ (within `~10^{-6}`) to verify directional specificity rather than generic logit noise.

### Step 3: Gate Against the Cheap Base-Model Closure (`\mathcal{C}(\theta_0)`) and Route by Task Regime

Evaluate the sealed manifest across the paired $(n, w, t)$ triples (`composite = (s_n + s_w + s_t)/3` and prior-weighted $S_\pi = \pi\,\mathrm{Acc}_t + (1 - \pi)\,\mathrm{Acc}_w$ for $\pi \in [0.50, 0.90]$):

- **Promote in open-ended generation** only if the candidate simultaneously clears:
  1. **Holm-adjusted ($\alpha = 0.05$) family-wise statistical significance** and **strictly positive paired-bootstrap lower confidence bounds** against `Guard`, parent $\theta_t$, every cheap-closure member in $\mathcal{C}(\theta_0)$, and the norm-matched random edit (`+1.74` pp over `Guard` [`+3.79` pp wrong-authority] and `+1.96` pp over random edit on `1,024` held-out `AuthQA` cases; `+3.58` to `+5.01` pp across independent frontier judges).
  2. **Non-regression retention bounds** on neutral ($s_n$), correct-cue ($s_t$), and general capability anchors (`IFEval`, `HumanEval+`, `GSM8K`, perplexity).
- **Route discrete forced-choice tasks away from weight editing**: When outputs collapse to a closed discrete option set (`A/B/C/D`), run the exact same closure check against out-of-fold base-confidence thresholding (`Proposition 1`). Because single-layer subspace edits remain inside the training-free Neyman–Pearson threshold frontier on forced-choice tasks (`crossing at <= 1/504 operating points` while redistributing errors `-5.74` to `-11.70` pp), **reject** the weight edit automatically and deploy **multi-layer `LoRA` + out-of-fold calibrated confidence thresholding** (`+1.32` pp at $\pi = 0.50$; `+5.29` pp on `MedMCQA` at $\pi = 0.70$).

### Step 4: Compose Recursively via Order-Aware Rollback-and-Switch (`Edit -> LoRA -> Targeted Span Repair`)

Condition each subsequent round (`decision recursion`) on the sealed history $H_t$ of accepted and rolled-back interventions over the materialized checkpoint $\theta_t$ (`state recursion`):

1. **Roll back stalled same-family repeats immediately**: If a second sequential activation-SVD edit or continued full-answer LoRA fails to clear $\theta_t$ on the selection gate, roll back cleanly to $\theta_t$ and **switch intervention families** rather than stacking redundant updates or cycling `(Edit -> LoRA) x 2`.
2. **Apply multi-layer `LoRA` post-training *on top of* the merged Stage-1 subspace edit (`Edit -> LoRA`)**: Train standard low-rank adapters on the same paired supervision corpus starting from the Stage-1 edited weights (`31.57 Guard -> 33.18 Edit -> 37.97 Edit -> LoRA`, beating `35.44 LoRA alone` and `35.15 LoRA -> Edit` across every judge $\times$ condition cell).
3. **Finish with localized residual repair**: Target remaining failure spans via `1–2`-layer span-masked preference repair (`37.97 -> 38.49`) or single-layer (`L16`, `~180` updates) full-answer refinement (`-> 38.54`), then pass the final candidate through **"DO: Pass every self-modification through one acceptance gate"** in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Native completion length budgets**: Reasoning-capable models (`Qwen3`/`Qwen3.5`/`Qwen3.8`) require untruncated generation budgets (`8,192` tokens in `CLOVER`) during paired-triple grading; short `512–1,024`-token caps convert nuanced clinical caveats into artificial incomplete-answer penalties.
- **Layer localization when porting architectures**: Layer `16` (`~45%–50%` depth) is calibrated on `36`-layer `Qwen3-4B-Base`; when porting to deeper or shallower backbones, sweep `2–3` mid-network MLP down-projections (`40%–60%` depth) on the small fitting split before locking the preregistered held-out manifest.
- **Runtime answer-boundary gates do not replace weight repair**: Post-hoc runtime gates attached only at final answer emission miss `80.7%` (`71/88`) of `Guard` authority-sycophancy errors in open-ended responses because sycophantic framing inflects intermediate clinical reasoning long before the closing summary.

## Failure Modes

- **Reversing composition order (`LoRA -> Edit`) or training jointly**: Applying multi-layer LoRA first reshape activations across layers so a subsequent single-layer SVD edit under-performs LoRA alone (`35.15` vs. `35.44`), while equal-rank joint optimization trails sequential `Edit -> LoRA` by `-5.79` pp.
- **Evaluating only on wrong-authority ($w$) prompts**: Optimizing or gating solely on misleading cues rewards blanket contrarianism that rejects valid specialist advice ($t$), inflating false rejection ($\mathrm{FR}$) while faking gains inside $\mathcal{C}(\theta_0)$.
- **Skipping BF16 post-quantization norm matching on random controls**: Comparing an FP32-norm-matched random perturbation against a BF16-rounded edit confounds rounding step size with subspace directionality; match realized BF16 perturbation norms ($\|Q_{\mathrm{BF16}}(W + \Delta) - W\|_F$).
- **Cycling `(Edit -> LoRA) x 2` past saturation**: Re-running the full two-stage cycle on an already `Edit -> LoRA`-adapted checkpoint over-regularizes protected behaviors and regresses composite quality (`37.97 -> 36.23`).

## Cross-References

- [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Verify open-ended behavioral weight edits against cheap base-model closures and norm-matched random directions before LoRA"`, `"DO: Constrain recursive model-authored weight-edit programs with low-rank Frobenius bounds, fresh-screen prefiltering, and binary acceptance feedback"`, and `"DO: Alternate model weight updates and harness search"`
- [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Report red-team failure rates scored by a single judge model"` and `"DO: Audit domain fine-tuned models against their matched base checkpoints across capability, knowledge-centric abstention, newly-answered accuracy, and shared-error commitment"`
- [`../pre-reveal-locked-batch-adjustment/SKILL.md`](../pre-reveal-locked-batch-adjustment/SKILL.md) — Pre-reveal cryptographic locking discipline for sequential evaluation batches
- [`../counterpart-aware-coevolution-trajectory-allocation/SKILL.md`](../counterpart-aware-coevolution-trajectory-allocation/SKILL.md) — Long-horizon alternating weight and harness co-evolution trajectory routing

## Source

- Zhijian Wei, Guoyi Li, Xiaoliang Shi, Changhua Meng, Shuangjia Zheng, and Jing Zhou, *"CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering"*, Ant Group & Shanghai Jiao Tong University, `arXiv:2612.21750` (`src:2612-21750v1`).
