---
name: reflection-anchored-process-reward-selective-repair
description: >
  Train multi-turn artifact-generating tool agents to self-trigger selective,
  difficulty-adaptive post-hoc repairs without an inference-time verifier by
  combining recency-raw / history-captioned artifact memory, critique-stripped
  evaluator-accepted SFT repair splicing, and reflection-count-averaged
  floored relative-improvement process rewards in GRPO (`ReFactor`).
source: "arXiv:2612.30972"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Reflection-Anchored Relative-Improvement Process Rewards for Selective Post-Hoc Artifact Repair

## When to Use

Use this post-training and closed-loop inference procedure (`ReFactor`, `arXiv:2612.30972`) for **multi-turn multimodal or code-rendering tool agents** (narrative video/audio synthesis, UI/diagram/slide rendering, 3D scene assembly, or multi-step visual report pipelines) when:
- Each tool call produces a **stochastic intermediate artifact** $v_t$ (image, clip, rendered canvas, or preview) whose defects (prompt mismatch, identity/layout drift, broken transitions) are observable **only post-execution**, causing one-shot planners (`MultimediaAgent`) and fixed-stage retry pipelines (`StoryAgent`) to fail on multi-event tasks.
- You cannot afford an external VLM/LLM judge loop at inference time (`0` external defect-judge or scorer calls at deployment), so the policy itself must inspect the latest artifact and decide **when** spending a step from a fixed episode budget ($T = 12$) on post-hoc repair outweighs advancing to remaining subtasks.
- Outcome-only RL (`GRPO`) suffers from **downstream credit obscuration**—where an unrelated stochastic failure at step $t + 2$ washes out credit for a valid repair at step $t$ on long (`3–4`-event) trajectories—while unnormalized sum-of-step process rewards incentivize redundant reflection spam.

**Do NOT use when:**
- Every tool step already admits a **fast, deterministic programmatic commit oracle** (typechecker, compiler, SQL/API postcondition, or Lean kernel) at inference time: enforce deterministic session-stateful commit gates directly in the harness (`0.000` False-Commitment Rate in `ACP`, `arXiv:2612.16953`, or [`obligation-tiered-handoff-verification`](../obligation-tiered-handoff-verification/SKILL.md)) rather than spending `32`-GPU SFT + `16`-GPU RL to internalize heuristic reflection.
- Your process scorer $Q(\cdot)$ carries **zero residual information** beyond the final outcome reward ($\widehat{\Delta}_{\mathrm{p}}^{\mathrm{resid}} \le 0$ in Step 3's pre-RL diagnostic, `Theorem 1`) or suffers from uncalibrated optimistic length/style bias (run [`verifier-gap-sign-pre-rl-audit`](../verifier-gap-sign-pre-rl-audit/SKILL.md) first).
- Fine-grained cross-scene verification requires simultaneous raw pixel comparison across distant non-adjacent steps (`t = 1` vs. `t = 4`) that VLM captions drop (`Appendix L`): widen the raw visual window $K > 1$ if backbone context permits.

## Core Insight

Teaching an artifact-generating agent *how* to repair defects via SFT does not teach it *when* repair is worth the step cost: on `423`-prompt `StoryEval` (`Tables 3–5`), SFT with spliced repairs barely moves overall completion over base-trajectory SFT (`52.9 -> 54.4`) and wastes `0.32` reflections/episode on `Easy` prompts (`53%` repair success) while under-reflecting (`0.46`, `43%` success) on `Hard` multi-event prompts. Conversely, outcome-only `GRPO` (`54.4 -> 60.0`) leaves `Hard` prompts lagging (`42.8`) because downstream generation noise dilutes step-level repair gradients.

**`ReFactor`** (`arXiv:2612.30972`) solves both credit assignment and reflection-count inflation through three coupled mechanisms:
1. **Two-Tier Visual Memory + Critique-Stripped `Improvement-or-Nothing` SFT Splicing (`§§4.2–4.3`, `Appendix I.2`)**: Keeps the newest $K = 1$ artifact raw while compressing earlier artifacts (`i <= t - 1`) into VLM captions (retaining failed $v_t$ in history rather than overwriting). For SFT (`~21K` executed teacher trajectories after dropping the bottom `10%` unrecoverable rollouts), an external evaluator flags recoverable mid-trajectory defects and runs an $M = 3 \times N = 4$ (`<= 12`-call) repair search **accumulating all failed round critiques $\mathcal{P}_m$** so later rounds avoid failed strategies—splicing **only** evaluator-accepted repairs (`39.3%` accepted in $\bar{m} = 1.48$ rounds; `60.7%` dropped) and **stripping all external critiques $\rho$** from student training inputs.
2. **Floored Relative-Improvement Process Reward Averaged Over Self-Triggered Reflection Steps (`§4.4`, `Appendix K`, `Eqs. 5–6`)**:
   $$r_{\mathrm{proc}}^{(t)} = \mathrm{clip}\!\left(\frac{Q(v_t')}{Q(v_t)} - 1,\ -0.2,\ 0.2\right), \qquad R(\tau) = r_{\mathrm{out}} + \frac{\beta}{\max(|\mathcal{T}_{\mathrm{refl}}|, 1)} \sum_{t \in \mathcal{T}_{\mathrm{refl}}} r_{\mathrm{proc}}^{(t)}$$
   with modality-specific scorers $Q(\cdot)$ rescaled to `(0, 0.2]` and floored at $Q_{\min} = 0.05$ (`[0.05, 0.2]`), $r_{\mathrm{out}} = \alpha r_{\mathrm{narr}} + (1 - \alpha) r_{\mathrm{vis}}$ ($\alpha = 0.9$), and $\beta = 0.2$.
   - **Cross-modal scale invariance (`Proposition 1`)**: Multiplicative scorer constants cancel in $Q(v_t')/Q(v_t) - 1$ (first-order equivalent to log-quality potential $\Phi(v) = \log Q(v)$), making image-keyframe repairs and video-clip repairs directly commensurate.
   - **Strict marginal-average gate (`Proposition 2`)**: Unlike unnormalized summation $\sum r_{\mathrm{proc}}^{(t)}$ (which rewards *any* $r_{k+1} > 0$ and inflates reflection count), averaging over $k = |\mathcal{T}_{\mathrm{refl}}|$ guarantees $\bar{r}_{k+1} > \bar{r}_k \iff r_{k+1} > \bar{r}_k$. Without any difficulty label, `GRPO` automatically **cuts `Easy` reflections by `-59.4%` (`0.32 -> 0.13`)** while **raising `Hard` reflections by `+33%` (`0.46 -> 0.61`)** and lifting repair success `+25` / `+21` pp!
   - **Local `GRPO` SNR gain (`Theorem 1`)**: Whenever $\Delta_{\mathrm{p}} / \Delta_{\mathrm{o}} > \widehat{\beta}_{\mathrm{p}|\mathrm{o}} = \mathrm{Cov}(r_{\mathrm{out}}, r_{\mathrm{proc}}) / \mathrm{Var}(r_{\mathrm{out}})$ (`verified on 80.8% of retained validation prompts`, `Figure 3`), small $\beta > 0$ strictly increases within-group `GRPO` advantage SNR.

| System / Cumulative Ablation (`arXiv:2612.30972`, `423` `StoryEval` prompts, $T = 12$) | `StoryEval` `Easy` | `StoryEval` `Hard` | `StoryEval` `Avg.` (`95%` Paired CI vs. Best Baseline) | `VideoScore2.0` (`VQ / TA / PC / Overall`) | Reflection & Cost Dynamics (`Tables 4–7`, `App. E`) |
|:---|:---:|:---:|:---:|:---:|:---|
| **Direct Generator (`HunyuanVideo1.5`, `1` call)** | `41.6` | `12.3` | `24.9` | `3.538 / 2.932 / 2.928 / 3.133` | Single-pass T2V; misses multi-event causal transitions |
| **Training-Free Closed-Source (`Gemini-3-Flash`, `Tables 1, 7, 10`)**: `ReAct` $\to$ `StoryAgent` $\to$ **`ReFactor Arc.`** | `66.6` $\to$ `66.4` $\to$ **`72.6`** | `30.3` $\to$ `21.3` $\to$ **`47.6`** (`+57.1%`) | `48.5` $\to$ `43.6` $\to$ **`62.8`** (`+29.5%`; **`+14.3 [11.2, 17.4]`**) | `3.567 / 3.482 / 2.946 / 3.332` | Zero-training swap to `LTX2.3` (`Table 7`): **`63.8` Avg.** vs. `58.6` `StoryAgent` (`Hard: 41.3 -> 51.6`, `+24.9%`) & `34.8` direct |
| **Open-Source Baselines (`Table 1`)**: `ReAct-9B/27B` $\to$ `StoryAgent-27B` $\to$ `MultimediaAgent-9B` | `51.9/52.3` $\to$ `67.3` $\to$ `72.4` | `18.0/16.4` $\to$ `37.0` $\to$ `37.0` | `33.6/34.3` $\to$ `53.1` $\to$ `54.5` | `Base ReAct-9B`: `3.297 / 3.147 / 2.711 / 3.052` | `StoryAgent-27B`: `4.00` gen calls (`0.075` calls/pt); `MultimediaAgent-9B` (trained on identical `21K` pre-repair base): `4.16` calls (`0.076` calls/pt) |
| **Ablation 2–4 (`Qwen3.5-9B`, `Table 3`)**: `+ Refl/Mem` (`50.2`) $\to$ `+ Base SFT` (`52.9`) $\to$ **`+ Repair-Spliced SFT`** | `62.3` $\to$ `72.7` $\to$ **`76.7`** | `33.1` $\to$ `36.4` $\to$ **`38.1`** | `50.2` $\to$ `52.9` $\to$ **`54.4`** (`+61.9%` over `33.6`) | `3.591 / 3.510 / 3.058 / 3.387` | `4.61` gen calls (`0.085` calls/pt); `Easy` refl `0.32` (`70%` `0`-refl, `53%` succ), `Hard` refl `0.46` (`58%` `0`-refl, `43%` succ) |
| **Ablation 5 (`Table 3`)**: **`+ GRPO (Outcome Only, \beta = 0.0)`** | `80.1` | `42.8` | `60.0` (`+78.6%` over `33.6`) | `3.652 / 3.526 / 2.993 / 3.390` | Delayed outcome reward leaves `Hard` prompts `-5.9` pts behind full process-anchored RL |
| **Full `ReFactor` (`Qwen3.5-9B`, `\alpha = 0.9, \beta = 0.2`, `Tables 1–6, 9–10`)** | **`81.3`** | **`48.7`** (`+31.6%` vs. `37.0`; `+13.8%` vs. `\beta=0`) | **`64.8`** (`+18.9%` rel.; **`+10.3 [7.4, 13.2]`** vs. `MultimediaAgent`) | **`3.764 / 3.522 / 3.109 / 3.465`** (`+10.6%` vs. direct) | **`4.53` gen calls (`0.070` calls/pt, lowest)**; `Easy` refl **`0.13` (`90%` `0`-refl, `78%` succ)**; `Hard` refl **`0.61` (`42%` `0`-refl, `64%` succ)**; `\beta = 0.5` drops to `63.2`; human pref `63%` vs. `19%` coherence (`r = 0.9785` auto–human) |

*(Manuscript verification note: All `10` tables [`Tables 1–10`], `Algorithms 1–2`, and formal proofs [`Propositions 1–2`, `Theorem 1`] match verbatim between `LaTeXML HTML` [`2,107` lines] and the `26`-page PDF [`1,563` lines]. `PDF Figure 3b` [`p. 8`] supplies the per-event-count positive residual-signal breakdown [`62.5%` on 2-event, `100.0%` on 3-event, `80.0%` on 4-event, `80.8%` overall across retained validation prompts with $|\widehat{\Delta}_{\mathrm{o}}| \ge 0.02$] omitted from HTML text, and `Table 6` rounds `VideoScore` to `2` decimals [`3.47` at $\alpha = 0.9$ vs. `3.52` at $\alpha = 0.7$], corresponding to `3.465` in `Tables 2–3`.)*

## Step-by-Step Procedure

### Step 1: Structure Closed-Loop Tool State With Two-Tier Artifact Memory and Non-Overwriting Post-Hoc Reflection

Configure the ReAct agent interface $s_t = (x, \mathcal{H}_t, \mathcal{M}(\mathcal{V}_t))$ (`§§4.1–4.2`, `Appendix J`):
1. **Maintain recency-raw / history-captioned artifact memory `\mathcal{M}(\mathcal{V}_t)`**:
   - Keep the most recent $K = 1$ (or small bounded $K$) generated artifact $v_t$ as a **raw multimodal/visual input** so the policy directly inspects fine-grained defects (missing action transitions, subject drift, layout collisions).
   - Compress all earlier artifacts $v_1, \dots, v_{t-1}$ into compact VLM/summarizer descriptions $\operatorname{C}(v_i)$ so multi-turn episodes stay within a `16k` context budget.
2. **Append repairs without overwriting failed artifacts**:
   - Model reflection as an ordinary post-hoc ReAct decision $(z_t^{\mathrm{refl}}, a_t^{\mathrm{refl}})$ emitted *after* observing $v_t$, or terminate via `Finish(v)` returning an existing artifact in $\mathcal{V}_t$ without spending another tool call (`Algorithm 2`).
   - Keep the defective artifact $v_t$ in $\mathcal{V}$ (compressed to $\operatorname{C}(v_t)$ once $v_t'$ arrives) so the agent retains grounded evidence of what already failed under the fixed step budget $T$ (`T = 12`).

### Step 2: Cold-Start Tool & Repair Competence via Critique-Accumulating, Critique-Stripped SFT Splicing

Construct cold-start trajectories grounded in **real tool executions** (`§4.3`, `Appendix I`, `Algorithm 1`):
1. **Roll out a teacher in the live tool environment and filter unrecoverable tails**:
   - Execute teacher trajectories (`N_max = 10`, `T = 0.7`) against the actual stochastic generators (never imagined/mocked tool outputs) and **discard the bottom `10%`** by final-artifact quality (`VideoScore2.0`) so SFT does not train on unrecoverable multi-step collapses.
2. **Run $M \times N$ (`3 \times 4 = 12`) failure-accumulating repair search at defective intermediate steps**:
   - Flag recoverable intermediate defects $(y_t = 1, \rho_t) = \mathrm{Eval}(x, s_t, v_t)$ across canonical failure modes (e.g., identity drift, unnatural motion, prompt mismatch, cross-scene inconsistency) and initialize $\mathcal{P}_0 = \{\rho_t\}$.
   - Across $m = 1 \dots M$ (`3`) rounds of $N$ (`4`) parallel executed revisions, stop immediately upon the first accepted artifact ($\hat{y} = 0$). If all $N$ fail, **append all failed `(artifact, critique)` pairs to $\mathcal{P}_m$** (`Eq. 10`) so round $m + 1$ steers away from failed revision strategies (`70.8%` of successes occur in Round 1, `86.7%` by Round 2, $\bar{m} = 1.48$).
   - Enforce **`improvement-or-nothing`**: if all `12` attempts fail (`60.7%` of flagged defects, `82%` of which stem from hard generator ceilings), **drop the injection point** rather than splicing a non-improving retry.
3. **Strip external evaluator critiques before student SFT**:
   - Splice $\hat{\tau} = (\dots, s_t, \hat{z}_t^{\mathrm{refl}}, \hat{a}_t, \hat{v}_t, s_{t+1}', \dots)$ exposing **only** the agent's self-contained reflective trace $\hat{z}_t^{\mathrm{refl}}$ and revised tool call $\hat{a}_t$ (never $\rho_t$ or $\mathcal{P}_m$), and **mask SFT loss on tool-execution outputs** (`1` epoch, `lr = 5e-5`, batch `128`).

### Step 3: Verify Process-Scorer Residual Informativeness Before Launching RL

Before spending multi-GPU `GRPO` rollouts, audit that your local artifact scorer $Q(\cdot)$ satisfies `Theorem 1`'s residual-signal condition (`Appendix K.4`, `Eqs. 15–16`):
1. **Run the `30`-prompt residual-signal diagnostic**:
   - Sample `~30` multi-step validation prompts ($G = 4$ rollouts containing $\ge 1$ reflection), estimate $\widehat{\beta}_{\mathrm{p}|\mathrm{o}}(x) = \widehat{\mathrm{Cov}}(r_{\mathrm{out}}, P(\tau)) / \widehat{\mathrm{Var}}(r_{\mathrm{out}})$, and compute $\widehat{\Delta}_{\mathrm{p}}^{\mathrm{resid}}(x) = \widehat{\Delta}_{\mathrm{p}}(x) - \widehat{\beta}_{\mathrm{p}|\mathrm{o}}(x)\widehat{\Delta}_{\mathrm{o}}(x)$ on prompts with $|\widehat{\Delta}_{\mathrm{o}}| \ge 0.02$.
   - Confirm positive residual signal on a clear majority of multi-step prompts (`80.8%` overall; `100.0%` on `3`-event and `80.0%` on `4`-event prompts in `Figure 3b`) and use **cross-family evaluators** between RL training (`Gemini-3.1-Pro`) and held-out testing (`GPT-5.4` `3x` all-pass vote, Fleiss' $\kappa = 0.86$, `r = 0.9785` with human completion) to prevent same-judge reward hacking.

### Step 4: Optimize Selective Reflection via `GRPO` With Floored Relative-Improvement Averaging

Fine-tune the SFT checkpoint with on-policy `GRPO` (`§3.2`, `§4.4`, `Appendix B`, `Appendix L`):
1. **Compute floored, clipped relative improvement at every policy-triggered reflection step**:
   - Rescale each modality's artifact quality scorer $Q(\cdot)$ into `(0, 0.2]` and apply a positive floor $Q_{\min} = 0.05$ (`effective range [0.05, 0.2]`) so low-denominator ratios cannot explode.
   - Score each pair $(v_t, v_t')$ via $r_{\mathrm{proc}}^{(t)} = \mathrm{clip}\!\bigl(Q(v_t')/Q(v_t) - 1, -0.2, 0.2\bigr)$ (`Eq. 5`).
2. **Average—never sum—process rewards across reflection count and weight conservatively (`\beta = 0.2`)**:
   - Compute $R(\tau) = \alpha r_{\mathrm{narr}} + (1 - \alpha) r_{\mathrm{vis}} + \frac{\beta}{\max(|\mathcal{T}_{\mathrm{refl}}|, 1)} \sum_{t \in \mathcal{T}_{\mathrm{refl}}} r_{\mathrm{proc}}^{(t)}$ with primary task completion dominant ($\alpha = 0.9$) and moderate process weight ($\beta = 0.2$; setting $\beta = 0.5$ over-rewards local polish at the expense of narrative completion, dropping `StoryEval` `64.8 -> 63.2` in `Table 6`).
   - Optimize with `GRPO` (`G = 8`, `T = 12`, `temp = 0.5`, `lr = 1e-6`, KL $\lambda = 0.01$, clip $\epsilon = 0.2$), verify post-RL **reflection bifurcation** (easy-task reflection frequency falling while hard-task frequency and both groups' repair success rates rise, `Table 4`), and gate final checkpoint promotion through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Training compute & distributed tool-worker cost (`Appendix L`)**: Because both SFT data construction (`~21K` teacher trajectories + up to `12` executed repair calls per flagged defect) and on-policy `GRPO` (`G = 8` rollouts/prompt $\times$ `T <= 12` steps) execute real generative tools rather than text-only mocks, `ReFactor` required `32` GPUs for `~8 h` (SFT) plus `16` policy GPUs for `~30 h` paired with a separate distributed tool-execution worker pool (RL). When tool execution is non-GPU or API-billed, cache deterministic pre-repair prefixes during SFT repair search.
- **Single-frame raw visual buffer (`K = 1`) trade-off (`Appendix L`, `Appendix M`)**: Keeping only $K = 1$ raw visual artifact bounds multimodal token cost within `16k` context, but forces long-range (`Scene 1` vs. `Scene 4`) appearance consistency to rely on VLM caption fidelity; increase $K$ to `2–3` on long-context backbones when subtle cross-scene visual identity is critical.
- **Backend portability of the closed-loop architecture (`Appendix C`, `Table 7`)**: The two-tier visual memory + post-hoc reflection architecture transfers zero-shot across underlying generation tools without retraining (`HunyuanVideo1.5 -> LTX2.3` under `Gemini-3-Flash`: `63.8` vs. `58.6` `StoryAgent` and `34.8` direct `LTX2.3`, lifting `Hard` prompts `+24.9%`), whereas SFT/RL policy weights are tuned against a concrete tool JSON schema.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Summing process rewards (`\sum r_{\mathrm{proc}}^{(t)}`) instead of averaging** | Policy triggers redundant low-value reflections on already-adequate easy artifacts because *any* $r_{k+1} > 0$ increases total return (`Proposition 2(iii)`) | Divide by $\max(|\mathcal{T}_{\mathrm{refl}}|, 1)$ so an extra reflection raises $P(\tau)$ iff $r_{k+1} > \bar{r}_k$ (Step 4) |
| **Unfloored or additive cross-modal quality deltas (`Q(v_t') - Q(v_t)`)** | Near-zero $Q(v_t)$ causes unbounded ratio spikes, while raw additive differences bias repairs toward whichever tool modality has wider numeric variance (`Proposition 1`) | Rescale scorers to `(0, 0.2]`, floor at $Q_{\min} = 0.05$, and clip relative gain $Q(v_t')/Q(v_t) - 1$ to `[-0.2, 0.2]` (Step 4) |
| **Over-weighting the process reward (`\beta >= 0.5`)** | Agent over-optimizes single-clip perceptual polish while missing multi-event completion under step cap $T = 12$ (`StoryEval` drops `64.8 -> 63.2`, `Easy` `81.3 -> 79.5`, `Table 6`) | Keep outcome completion dominant ($\alpha = 0.9$) and set $\beta \approx 0.2$ after checking `Theorem 1` residual signal (Steps 3–4) |
| **Leaking external evaluator critiques (`\rho_t`) or failed repairs into SFT** | Student stalls at inference time waiting for external critique text or imitates non-improving retries on unrecoverable tool limitations (`60.7%` of defects) | Drop unrecovered defects (`improvement-or-nothing`), filter bottom-`10%` base rollouts, and strip all $\rho_t, \mathcal{P}_m$ from student SFT inputs (Step 2) |
| **Overwriting failed artifact `v_t` or keeping text-only tool history** | Agent repeats the exact failed tool arguments or misses fine-grained visual defects (`Base ReAct-9B` scores `33.6` vs. `50.2` training-free with visual memory + reflection, `Table 3`) | Retain newest $K = 1$ artifact raw, caption earlier artifacts (`i <= t - 1`), and preserve failed $v_t$ in trajectory history (Step 1) |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Decouple cross-episode experience-distillation RL rewards from binary play outcomes via transition-indexed verifiable progress deltas and experience-only bottlenecks"`, `"DO: Supervise RL-trained prompt optimizers with instance-level rubrics and additive closed-loop process-logic rewards balanced by inverse EMA dispersion"`, and `"DO: Anchor progressive curriculum hardening with diagnostic weakness expansion, strip rework hints from adapter tuples, and compile routine proxy trajectories deterministically"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Invest in feedback quality over optimizer complexity"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Trust single-score LLM-as-judge evaluations"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Process-anchored `GRPO` credit assignment, critique-stripped SFT repair splicing, and cross-family train-vs-test evaluator separation
  - [`../../specs/mobile-and-generative-ui.spec.md`](../../specs/mobile-and-generative-ui.spec.md) — Two-tier raw-recent / captioned-history visual memory for multi-step generative media and UI agents
- **Related Skills**:
  - [`verifiable-advancement-experiential-rl`](../verifiable-advancement-experiential-rl/SKILL.md) — Cross-episode `<remark>` bottleneck `GRPO` with transition-indexed `[0, 1]` progress deltas (`VEL`, `arXiv:2612.18128`)
  - [`observation-attributed-tool-data-sampling`](../observation-attributed-tool-data-sampling/SKILL.md) — Counterfactual observation attribution for visual tool-use `GRPO` (`AOVO`, `arXiv:2611.28558`)
  - [`process-supervised-prompt-optimizer-training`](../process-supervised-prompt-optimizer-training/SKILL.md) — Additive `(outcome + instance-rubric + process-logic)` `GRPO` (`ProPO`, `arXiv:2612.18356`)
  - [`verifier-gap-sign-pre-rl-audit`](../verifier-gap-sign-pre-rl-audit/SKILL.md) — Auditing RL reward verifiers for optimistic gap sign before `GRPO` (`arXiv:2611.21538`)
  - [`role-calibrated-correction-skill-distillation`](../role-calibrated-correction-skill-distillation/SKILL.md) — Distilling stepwise self-correction trajectories (`SC2SE`, `arXiv:2612.03069`)
  - [`program-level-kv-reuse-agentic-reflection`](../program-level-kv-reuse-agentic-reflection/SKILL.md) — Serving-layer KV reuse across iterative reflection turns (`TurboReflect`, `arXiv:2612.27680`)
- **Research Briefs**:
  - [`../../research-briefs/auraworld-self-evolving-code-to-world-harness.md`](../../research-briefs/auraworld-self-evolving-code-to-world-harness.md) — Critique-driven `k <= 3` video repair with rework-hint stripping (`AuraWorld`, `arXiv:2612.26709`)
  - [`../../research-briefs/mode-optimized-reasoning-adaptive-effort.md`](../../research-briefs/mode-optimized-reasoning-adaptive-effort.md) — Difficulty-adaptive reasoning effort allocation via two-stage SFT + RL

## Sources

- Chan, H., Zhu, M., Liu, S., Wu, X., Wang, J., Cai, Y., Chen, J., & Zhao, M. (2026). *ReFactor: Reflection-Augmented Agentic Video Generation*. `arXiv:2612.30972` (`src:2612-30972`).
