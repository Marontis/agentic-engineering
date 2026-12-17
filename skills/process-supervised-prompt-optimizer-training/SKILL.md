---
name: process-supervised-prompt-optimizer-training
description: "Train a lightweight open-weight prompt-rewriting policy (3B–8B LoRA + GRPO) using empirical contrastive failure trajectories, 3-category instance-level rubrics, and additive outcome + rubric + closed-loop process-logic rewards balanced by inverse EMA dispersion. Derived from ProPO (arXiv:2612.18356)."
source: "arXiv:2612.18356"
license: "CC BY 4.0"
---

# Process-Supervised Prompt Optimizer Training (`ProPO`)

Train a dedicated open-weight prompt-optimization policy (`3B–8B` parameters with LoRA) via Group Relative Policy Optimization (`GRPO`) so it can diagnose empirical target-model execution failures, select among bounded edit operators, and emit generalizable task prompts in a single inference pass (`ProPO`, `arXiv:2612.18356`). Rather than supervising the optimizer on downstream outcome accuracy alone—which rewards coincidental prompt perturbations crafted from flawed diagnoses—`ProPO` combines **downstream execution accuracy ($\mathcal{R}_{\text{out}}$)**, **3-category instance-level rubric satisfaction ($\mathcal{R}_{\text{rubric}}$)**, and **conjunctive closed-loop reasoning-chain coherence ($\mathcal{R}_{\text{proc}}$)** additively under inverse EMA standard-deviation weighting.

---

## When to Use

Use this skill when:
- You want to **amortize prompt optimization into a fast, reusable local `3B–8B` rewriter policy** (`LoRA` + `GRPO`) rather than running dozens of expensive frontier-LLM search rollouts per new task prompt.
- You have a labeled task corpus (`~500–1,000` training examples per task domain with `(input, ground_truth)` pairs) and an open-weight surrogate executor (`3B–8B`) plus a mid-tier open or API judge (`8B–32B`, e.g., `Qwen3-32B` or `GPT-4.1-mini`).
- Outcome-only RL prompt optimizers (`StablePrompt`, `PromptR1`, vanilla `GRPO`) suffer from **action collapse** (defaulting to generic example-stuffing or boilerplate rewrites) or **spurious optimization** (prompts whose output score rises on training batches despite hallucinated failure diagnoses or unexecuted edit plans).

**Do NOT use this skill when**:
- **Weights of the optimizer cannot be trained or you only have `~20–50` validation examples** -> Use training-free [`error-structured-prompt-optimization`](../error-structured-prompt-optimization/SKILL.md) (`ESPO`, `arXiv:2609.04197`) with full-split error clustering and bootstrap stability selection.
- **You are optimizing a single prompt online with a frontier API model and rich `MCP`/OpenTelemetry traces** -> Use [`iterative-instruction-refinement`](../iterative-instruction-refinement/SKILL.md) (`NPO`, `arXiv:2608.27266`) or single-lineage ReAct trace inspection ([`reapo-react-prompt-optimization-sufficiency-and-saturation`](../../research-briefs/reapo-react-prompt-optimization-sufficiency-and-saturation.md), `arXiv:2611.36061`).
- **You have zero ground-truth labels and only a small human SME review budget (`6–11` pattern insights)** -> Use 1-round trajectory-insight clustering ([`unlabeled-prompt-optimization-trajectory-insight-clustering`](../../research-briefs/unlabeled-prompt-optimization-trajectory-insight-clustering.md), `arXiv:2612.06387`) or seed a first draft via [`corpus-scale-prompt-distillation`](../corpus-scale-prompt-distillation/SKILL.md) (`CASD`, `arXiv:2609.26261`).
- **You are evolving frozen-weight multi-agent role prompts or bilevel surrogate rubrics without RL training** -> Use [`coordinator-executor-prompt-optimization`](../coordinator-executor-prompt-optimization/SKILL.md) (`CEPO`), [`intervention-guided-mas-prompt-optimization`](../intervention-guided-mas-prompt-optimization/SKILL.md) (`AgentGrad`), or [`dense-rubric-skill-evolution`](../dense-rubric-skill-evolution/SKILL.md) (`SkillLift`, `arXiv:2609.15396`).

---

## Core Insight

Outcome-only RL prompt optimization treats the prompt rewriter's internal diagnosis and edit plan as throwaway tokens: if a poorly reasoned rewrite happens to flip a batch of training answers, `GRPO` reinforces the broken diagnostic chain equally with valid root-cause repairs (`63.77%` macro-average across `6` benchmarks on `Qwen3-8B`). Fixing this requires three counter-intuitive design invariants verified by `ProPO` (`arXiv:2612.18356`):

1. **Rubrics must be synthesized *per problem instance*, never at the dataset level**: Dataset-wide rubrics (`66.61%`) and manually authored general rubrics (`65.73%`) collapse to generic advice that adds **zero or negative lift (`+0.07` and `-0.81` pp)** over having no rubric at all (`66.54%`), whereas `5–10` **instance-level** criteria anchored to each specific `(question, ground_truth)` pair lift macro-average accuracy to **`70.24%` (`+3.70` pp overall; `+8.89` pp on `AIME-2026`, `62.22% -> 71.11%`)**.
2. **Process-logic rewards must be combined *additively*, not as a multiplicative gate**: Gating outcome and rubric rewards multiplicatively by $\mathcal{R}_{\text{proc}} \in \{0, 1\}$ zeroes out semantically effective prompt edits whenever the optimizer's verbalized meta-explanation slips, **crashing `Subj` by `-13.15` pp (`93.45% -> 80.30%`) and 6-task macro-average by `-3.32` pp (`69.87% -> 66.55%`)**.
3. **Reward channels must be balanced by inverse EMA dispersion (`ema_std`), not fixed `1:1:1` weights**: As training progresses past step `40`, process-reward variance shrinks and fixed `1:1:1` equal weighting allows judge-facing style rewards to override objective execution accuracy (regressing validation from `59.79%` at step `40` to `57.46%` at step `60`), whereas dynamically weighting each dimension by $1 / \hat{\sigma}_{j,t}$ keeps outcome accuracy near `~50%` effective weight share and lifts validation to **`61.67%` (`+4.21` pp)**.

---

## Step-by-Step Procedure

### Step 1: Collect Contrastive Execution Pairs & Synthesize 3-Category Instance-Level Rubrics

Before RL training, ground every training instance $(q_i, y_i^*)$ in empirical executor behavior and fine-grained quality criteria:

1. **Harvest Contrastive Surrogate Rollouts $(e^+, e^-)$**:
   - Execute the initial task prompt $p_{\text{init}}$ on your surrogate executor $\mathcal{M}_{\text{surrogate}}$ across training inputs.
   - Pair empirically **successful** rollouts $e^+ = (x^+, y^+, \text{correct})$ with **failed** rollouts $e^- = (x^-, y^-, y^*, \text{incorrect})$ from the same task distribution. Never run prompt reflection on $p_{\text{init}}$ in a vacuum without contrastive $(e^+, e^-)$ execution evidence (`Subj` drops from `74.95%` to `66.55%`—below the `68.35%` baseline—when trajectory feedback is omitted).
2. **Generate `5–10` Instance-Specific Rubric Items $\mathcal{R}_i$ per `(q_i, y_i^*)`**:
   - Prompt an offline judge model (`32B` open-weight or mid-tier API model) with the exact `(question, ground_truth)` pair—never the dataset description alone—to emit `5–10` verifiable JSON criteria spanning **all three mandatory categories**:
     - `[Underlying essential logic]`: Domain principles, core definitions, or problem invariants required to solve $q_i$.
     - `[Key analytical steps]`: Required intermediate derivation stages, edge-case checks, or state transitions specific to $q_i$.
     - `[Strict error boundaries]`: Plausible misinterpretations, hallucinated shortcuts, or output-format violations that invalidate an answer to $q_i$.
   - Pre-audit your rubric judge against optimistic/rubric-artifact bias before RL (see [`verifier-gap-sign-pre-rl-audit`](../verifier-gap-sign-pre-rl-audit/SKILL.md) and [`recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DON'T: Rely on unperturbed rubric evaluators without counterfactual verification"`).

### Step 2: Cold-Start the Policy Format via Contrastive LoRA SFT

Raw base or instruct `3B–8B` models frequently violate structured diagnosis-to-prompt schemas during early RL exploration. Run a short (`~20 min` on `8×A100` for `~6,000` samples across tasks) cold-start LoRA SFT pass (`r = 8, alpha = 32`, `LR = 1e-4`, global batch `16`) teaching the policy $\pi_\theta$ to emit four sequential blocks conditioned on $(p_{\text{init}}, e^+, e^-)$:

1. **`Diagnosis` ($d$)**: Explicit root-cause explanation of why $p_{\text{init}}$ succeeded on $e^+$ yet failed on $e^-$.
2. **`Reflection` ($r$)**: Concrete remedial strategy addressing $d$ without breaking $e^+$.
3. **`Action` ($a$)**: Explicit selection of one or more bounded prompt-edit operators from `{ADD_FORMAT_CONSTRAINT, CLARIFY_INTENT, ADD_EXAMPLE, REMOVE_AMBIGUITY}` so the policy maintains balanced structural diversity rather than collapsing onto a single rewrite habit.
4. **`Optimized Prompt` ($p_{\text{opt}}$)**: Complete, standalone drop-in replacement prompt free of instance-specific answer leakage from $e^-$.

### Step 3: Score Group Rollouts Across Three Orthogonal Dimensions

During each `GRPO` step (`LR = 2e-6`, batch size `32`, group size $n = 6$ rollouts $\tau_1, \dots, \tau_n \sim \pi_{\theta_{\text{old}}}(\cdot \mid p_{\text{init}}, e^+, e^-)$ at `temperature = 1.0`, clip $\epsilon = 0.2$), evaluate each trajectory $\tau_k = (d_k, r_k, a_k, p_{\text{opt}, k})$ along three complementary signals:

1. **Downstream Outcome Reward ($\mathcal{R}_{\text{out}}(p_{\text{opt}, k}) \in [0, 1]$)**:
   - Execute $p_{\text{opt}, k}$ on $\mathcal{M}_{\text{surrogate}}$ (`temperature = 0.0` for deterministic evaluation) over the target evaluation mini-batch $\mathcal{B}_{\text{eval}}$ (`m` examples) and compute exact-match / verifier task accuracy:
     $$\mathcal{R}_{\text{out}}(p_{\text{opt}, k}) = \frac{1}{m} \sum_{i=1}^m \mathbb{I}\!\left(\mathcal{M}_{\text{surrogate}}(p_{\text{opt}, k}, q_i) = y_i^*\right)$$
2. **Instance-Level Rubric Reward ($\mathcal{R}_{\text{rubric}}(p_{\text{opt}, k}) \in [0, 1]$)**:
   - Score the surrogate responses $\hat{y}_i = \mathcal{M}_{\text{surrogate}}(p_{\text{opt}, k}, q_i)$ against each item's `5–10` instance-level criteria $\mathcal{R}_i = \{c_{i,1}, \dots, c_{i,|\mathcal{R}_i|}\}$ using $\mathcal{M}_{\text{judge}}$ (`temperature = 0.0`, binary satisfaction per criterion):
     $$\mathcal{R}_{\text{rubric}}(p_{\text{opt}, k}) = \frac{1}{m}\sum_{i=1}^m \frac{1}{|\mathcal{R}_i|}\sum_{l=1}^{|\mathcal{R}_i|} s(c_{i,l}, \hat{y}_i)$$
   - Because $\mathcal{M}_{\text{judge}}$ scores compact JSON criteria in parallel, $\mathcal{R}_{\text{rubric}} + \mathcal{R}_{\text{proc}}$ adds only **`~3.1%` (`~15 s` of `483 s`)** per-step wall-clock overhead relative to trajectory generation (`151 s`) and surrogate execution (`98 s`).
3. **Conjunctive Closed-Loop Process Reward ($\mathcal{R}_{\text{proc}}(\tau_k) \in \{0, 1\}$)**:
   - Have $\mathcal{M}_{\text{judge}}$ audit the internal causal consistency of $\tau_k = (d_k, r_k, a_k, p_{\text{opt}, k})$ against $(p_{\text{init}}, e^+, e^-)$ across three binary links—requiring **all three** to hold simultaneously (`conjunctive closed-loop gate`):
     - **Diagnostic Accuracy ($s_{\text{diag}} \in \{0, 1\}$)**: Does $d_k$ accurately identify the actual failure mechanism in $e^-$ rather than inventing a generic or non-existent flaw?
     - **Action Rationality ($s_{\text{act}} \in \{0, 1\}$)**: Do $(r_k, a_k)$ prescribe a logically targeted intervention for $d_k$?
     - **Execution Fidelity ($s_{\text{exec}} \in \{0, 1\}$)**: Does $p_{\text{opt}, k}$ faithfully implement $a_k$ and $r_k$ in the final prompt text without leaking literal answers from $e^-$?
   - Compute:
     $$\mathcal{R}_{\text{proc}}(\tau_k) = \mathbb{I}(s_{\text{diag}} = 1) \cdot \mathbb{I}(s_{\text{act}} = 1) \cdot \mathbb{I}(s_{\text{exec}} = 1)$$

### Step 4: Combine Rewards Additively with Inverse EMA-Std Balancing (`ema_std`)

1. **Never multiply $\mathcal{R}_{\text{out}}$ or $\mathcal{R}_{\text{rubric}}$ by $\mathcal{R}_{\text{proc}}$**: Combine the three channels **additively**:
   $$\mathcal{R}_{\text{total}}(\tau_k) = w_{\text{out}, t}\,\mathcal{R}_{\text{out}}(p_{\text{opt}, k}) + w_{\text{rubric}, t}\,\mathcal{R}_{\text{rubric}}(p_{\text{opt}, k}) + w_{\text{proc}, t}\,\mathcal{R}_{\text{proc}}(\tau_k)$$
2. **Prevent late-step reward dominance via `ema_std` dispersion balancing**:
   - If running `<= 30–40` RL steps, `1:1:1` additive weights perform well (`ProPO@20` reaches `66.58%` in `2.6 h`).
   - For full `60–80`-step training, track an exponential moving average of each reward channel's batch standard deviation $\hat{\sigma}_{j,t} = \beta \hat{\sigma}_{j,t-1} + (1 - \beta)\sigma_{j,t}$ ($j \in \{\text{out}, \text{rubric}, \text{proc}\}$) and normalize weights inversely to dispersion:
     $$w_{j,t} = \frac{(\hat{\sigma}_{j,t} + \epsilon)^{-1}}{\sum_{u \in \{\text{out}, \text{rubric}, \text{proc}\}} (\hat{\sigma}_{u,t} + \epsilon)^{-1}}$$
   - Verify in training telemetry that $w_{\text{out}, t}$ retains roughly **`~50%` effective weight share** (preventing low-variance late-stage process/rubric signals from drifting the policy away from task accuracy).
3. **Update $\pi_\theta$ via Group-Normalized `GRPO`**:
   - Compute within-group advantages $A_k = (\mathcal{R}_{\text{total}}(\tau_k) - \mu_{\mathcal{R}}) / (\sigma_{\mathcal{R}} + \epsilon)$ over the $n = 6$ candidates per prompt state and apply clipped surrogate updates with KL penalty $\beta_{\text{KL}} = 0.001$ (`~60–80` steps; monitor action-operator distribution across `{ADD_EXAMPLE, ADD_FORMAT_CONSTRAINT, CLARIFY_INTENT, REMOVE_AMBIGUITY}` to confirm zero operator collapse).

### Step 5: Gate Both the Trained Policy and Emitted Candidate Prompts

1. **Test on the actual deployment target model $\mathcal{M}_{\text{target}}$**: Because prompts optimized against a surrogate executor can shift behavior across model families or instruction tiers, always evaluate candidate prompts $p_{\text{opt}}$ directly on the deployment target $\mathcal{M}_{\text{target}}$.
2. **Pass every retained prompt or policy checkpoint through the single acceptance gate**: Treat $p_{\text{opt}}$ strictly as a candidate and gate promotion on non-regression across previously-correct cases, untouched held-out validation splits, and the strict zero-tolerance negative security/privacy testbed per ["DO: Pass every self-modification through one acceptance gate"](../../rules/recursive-improvement.md) and [`self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md).

---

## Quantitative Evidence (`arXiv:2612.18356`)

- **6-Benchmark Performance & `2.4x` Training Speedup (`Tables 1, 5`)**: On `Qwen3-8B` (`Qwen3-32B` judge, `80` steps in **`12 h`** vs. `14 h` `StablePrompt` and **`29 h`** `PromptR1`), `ProPO` reached **`70.24%` macro-average** (`IFBench` `40.59%`, `AIME-2026` `71.11%`, `LiveBench-Math` `63.93%`, `SST-5` `58.71%`, `Subj` **`93.87%` [`+25.70` pp over `68.17%` Zero-shot]**, `TREC` `93.20%`)—outperforming Zero-shot (`58.98%`, **`+11.26` pp**), `OPRO` (`60.41%`), `MIPROv2` (`60.22%`), `TextGrad` (`60.96%`), `GEPA` (`61.60%`), `StablePrompt` (`61.51%`), `PromptR1` (`62.22%`, **`+8.02` pp**), cold-start `SFT` (`61.18%`), and outcome-only `GRPO` (`63.77%`, **`+6.47` pp**). At just `20` RL steps (`2.6 h`), `ProPO@20` (`66.58%`) already surpassed `80`-step `PromptR1` (`62.22%`).
- **Reward & Sub-Component Ablations (`Tables 2–3`)**: Removing $\mathcal{R}_{\text{out}}$ dropped average accuracy from `70.24%` to `64.47%` (`-5.77` pp); removing $\mathcal{R}_{\text{rubric}}$ dropped it to `66.54%` (`-3.70` pp); removing $\mathcal{R}_{\text{proc}}$ dropped it to `67.35%` (`-2.89` pp; `AIME-2026` `71.11% -> 63.33%`). Inside $\mathcal{R}_{\text{proc}}$ (`Table 3`), ablating diagnostic accuracy $s_{\text{diag}}$ caused the steepest loss (`67.86%`, `-2.38` pp), followed by action rationality $s_{\text{act}}$ (`68.91%`, `-1.33` pp) and execution fidelity $s_{\text{exec}}$ (`69.92%`, `-0.32` pp; `-1.48` pp on `IFBench`).
- **Cross-Backbone (`3B–8B`) & Judge-Scale Robustness (`Tables 11–12`)**: The identical recipe lifted `Qwen3-4B` **`53.70% -> 68.83%` (`+15.13` pp)**, `Llama-3.1-8B` **`56.48% -> 71.05%` (`+14.57` pp; `75.56%` on `AIME-2026`)**, and `Llama-3.2-3B` **`50.34% -> 66.58%` (`+16.24` pp)** (`Table 12`). Swapping the judge (`Table 11`) scaled cleanly from `Qwen3-8B` (`67.29%`, still `+3.52` pp over outcome-only `GRPO`) to `Qwen3-32B` (`70.24%`) and `GPT-4.1-mini` (`70.67%`, `+0.43` pp over `Qwen3-32B`).

---

## Environment Caveats

- **Self-target vs. cross-target evaluation coupling**: In `ProPO`'s cross-backbone table (`Table 12`), changing the policy backbone (`Qwen3-8B`, `Qwen3-4B`, `Llama3.1-8B`, `Llama3.2-3B`) also shifts the unoptimized `Base` column (`58.98%`, `53.70%`, `56.48%`, `50.34%`), indicating each optimizer backbone was evaluated optimizing prompts for a matched-family executor (and `§3.3`/`§4.1` name base `Qwen3-8B` as $\mathcal{M}_{\text{surrogate}}$ whereas `Table 6` lists `Qwen3-8B-Instruct` for both Policy and Surrogate). When optimizing prompts for a *different* closed-API deployment model, run Step 5 validation directly on $\mathcal{M}_{\text{target}}$.
- **Wall-clock step profiling**: While evaluated judge scoring ($\mathcal{R}_{\text{rubric}} + \mathcal{R}_{\text{proc}}$) takes only `~15 s` (`3.1%`) of each `483 s` (`8.05 min`) RL step (`Table 10`), distributed `vLLM` engine wake/sleep switching, `DeepSpeed ZeRO-2` gradient synchronization, and cold-start data preparation account for the remaining `219 s` (`45.3%`) per step (`80 × 8.05 min = 10.73 h` active RL loop inside the `~12 h` end-to-end budget on `8×A100-80GB`).
- **Source manuscript encoding note**: In `arXiv:2612.18356v1`, LaTeXML HTML omits the embedded prompt-template boxes (`Figures 6–10`, `18–23`), while the PDF embeds those vector boxes with a `+1` ASCII-shifted ToUnicode CMap (e.g., JSON keys `r_diag`, `r_action`, `r_exec` in decoded `Figure 10` correspond to $s_{\text{diag}}, s_{\text{act}}, s_{\text{exec}}$ in `Eq. 7`).

---

## Failure Modes & Mitigations

| Failure Mode | Symptom / Quantitative Cost | Mitigation |
|:-------------|:----------------------------|:-----------|
| **Dataset-Level or Manual Rubric Collapse** | Replacing per-instance rubrics (`70.24%`) with dataset-level rubrics drops accuracy to **`66.61%` (`-3.63` pp)**, and manual rubrics degrade below no-rubric RL to **`65.73%` (`-4.51` pp)** (`Table 4`). | Generate `5–10` criteria per `(question, ground_truth)` pair covering `[Underlying essential logic]`, `[Key analytical steps]`, and `[Strict error boundaries]`. |
| **Multiplicative Process Gating Over-Penalization** | Multiplying outcome/rubric rewards by $\mathcal{R}_{\text{proc}}$ (`Alternative Integration`, `Fig. 17`) crashes `Subj` by **`-13.15` pp (`93.45% -> 80.30%`)** and 6-task average by **`-3.32` pp (`69.87% -> 66.55%`)**. | Keep $\mathcal{R}_{\text{total}} = w_{\text{out}}\mathcal{R}_{\text{out}} + w_{\text{rubric}}\mathcal{R}_{\text{rubric}} + w_{\text{proc}}\mathcal{R}_{\text{proc}}$ strictly **additive**; reserve conjunctive gating for the internal `3`-flag $\mathcal{R}_{\text{proc}}$ check itself. |
| **Ungrounded Prompt-Only Reflection** | Asking the optimizer to diagnose $p_{\text{init}}$ without empirical contrastive pairs $(e^+, e^-)$ drops `Subj` from **`74.95%` to `66.55%`** (below `68.35%` initial accuracy, `Fig. 4`). | Always condition reflection on concrete paired `(success, failure)` trajectories from $\mathcal{M}_{\text{surrogate}}$. |
| **Late-Stage Fixed-Weight Drift** | Under static `1:1:1` additive weights, validation accuracy peaks at step `40` (`59.79%`) and **regresses `-2.33` pp to `57.46%` at step `60`** as process variance narrows (`Table 9`). | Enable `ema_std` inverse-dispersion weighting (`61.67%` at step `60`, **`+4.21` pp** over equal weights) or apply sequential early stopping. |

---

## Cross-References

- **Related Skills**:
  - [`error-structured-prompt-optimization`](../error-structured-prompt-optimization/SKILL.md) (`ESPO`, `arXiv:2609.04197`) — Training-free full-error clustering and bootstrap stability selection for small (`~30`-item) validation sets.
  - [`iterative-instruction-refinement`](../iterative-instruction-refinement/SKILL.md) (`NPO`, `arXiv:2608.27266`) — Training-free single-lineage teacher prompt revision over rich execution traces.
  - [`dense-rubric-skill-evolution`](../dense-rubric-skill-evolution/SKILL.md) (`SkillLift`, `arXiv:2609.15396`) — Bilevel surrogate rubric calibration for frozen-weight skill search without RL weight updates.
  - [`verifiable-advancement-experiential-rl`](../verifiable-advancement-experiential-rl/SKILL.md) (`VEL`, `arXiv:2612.18128`) — Judge-free cross-episode experiential `GRPO` using deterministic environment progress deltas (`VAS` / `EGAR`) and transition-indexed normalization.
  - [`execution-grounded-advantage-reweighting`](../execution-grounded-advantage-reweighting/SKILL.md) (`EGPO`, `arXiv:2612.12533`) — Multiplicative within-trajectory step reweighting for multi-API `GRPO` (contrasting with `ProPO`'s episode-level additive multi-reward sum across prompt-rewriting rollouts).
  - [`verifier-gap-sign-pre-rl-audit`](../verifier-gap-sign-pre-rl-audit/SKILL.md) (`arXiv:2611.21538`) — Pre-RL audit against optimistic process/rubric verifiers.
- **Related Rules & Specs**:
  - [`recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Choose the prompt optimizer by data regime, then gate the result"`, `"DO: Use bilevel surrogate rubrics with rank-correlation calibration for prompt and skill evolution"`, `"DON'T: Rely on unperturbed rubric evaluators without counterfactual verification"`, and `"DO: Pass every self-modification through one acceptance gate"`.
  - [`agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Include Score-Only saturation baselines, OOD workflow suites, and multi-run bootstrap confidence intervals when evaluating prompt optimizers"`.
  - [`self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Acceptance gate and RL reward-shaping checklist.

---

## Sources

- **Primary Paper**: Zhixiang Liang, Yixiang Huang, Chenjing Cai, Hao Wu, Peihang Liu, Qi Liu, Qiqi Zhong, Jiuchong Gao, Jinghua Hao, Renqing He, *Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards* (`ProPO`), `arXiv:2612.18356v1` (December 2026).
- **Praxis Source ID**: `src:2612-18356v1`
