<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# EVERA: Data-Free Unified Multimodal Self-Evolution via Externally Verified Teaching Gain, Log-Determinant Novelty & Validation-Gated Meta-Gradients

> **Source**: *EVERA: Data-Free Self-Evolution of Unified Multimodal Models through Verifiable Experience* — Junming Liu, Wentao Wang, Tianyi Tan, Binghang Lu, Yirong Chen, Changhong Mou, Ding Wang, & Guang Lin (arXiv:2612.35248) (`src:2612-35248`)  
> **Category**: `cs.AI` (2026-12-21)  
> **Triage**: **Research Brief** (architecture-coupled `3`-LoRA bilevel post-training pipeline over unified multimodal backbones pre-aligned with a `24`-slot `JEV` decision readout head and frozen pixel decoders, consuming `~1,316` `H100` GPU-hours on `LLaDA2.0-Uni`; contributes quantitative curriculum-scoring and validation-gating rules to [`recursive-improvement.md`](../rules/recursive-improvement.md))

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8.5/10`) — complete mathematical specification (`Propositions 1–3`, `Eqs. 1–19`) of a `4`-role / `3`-LoRA co-evolution loop (`Proposer P` + `generative Solver S` on shared language LoRA $\psi_P$, `visual Generator G` on image LoRA $\psi_G$, and `JEV Decision Solver J` on decision LoRA $\theta$), exact second-order Hessian-vector meta-gradients (`Eq. 8`), log-determinant feature-memory novelty (`Eq. 5`), and a `5`-condition Bonferroni-allocated (`\delta = 0.05`) validation gate (`Eqs. 9–10`, `Appendix C.1`).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4.5/10`) — `EVERA` is a **monolithic, architecture-specific post-training pipeline** rather than a drop-in agent harness subtask: it requires a unified multimodal backbone (`Qwen3.5-9B` + visual bridge + `Z-Image-Base`, discrete-diffusion `dQwen3.5-9B`, or early-fusion `LLaDA2.0-Uni`) whose `24`-slot `JEV` decision head has already been supervised-aligned for `5,124` steps on `655,806` `jev-distill-corpus-v3` target distributions (`Appendix C.3`), plus `24 × H100` GPUs (`54 h 50 min` = `~1,316` GPU-hours) to differentiate exact Hessian-vector products through finite-candidate `JEV` forward passes. Its generalizable harness subtasks—statistical acceptance gating with retention bounds ([`online-fer-statistical-acceptance`](../skills/online-fer-statistical-acceptance/SKILL.md), [`rolling-verified-stream-self-improvement`](../skills/rolling-verified-stream-self-improvement/SKILL.md)), lookahead candidate screening ([`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md)), and failure-guided synthetic task generation ([`capability-tree-failure-guided-tool-data-synthesis`](../skills/capability-tree-failure-guided-tool-data-synthesis/SKILL.md))—are already factored into standalone skills.
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`38.25 / 100 < 60`). Capturing `EVERA` as a Research Brief + Rule entry preserves its decisive empirical proof that **realized post-update reference-risk reduction (`Teaching Gain`) + log-determinant novelty + external verification** substantially outperforms uncertainty, majority-agreement, fixed-difficulty, and execution-only self-evolution (`R-Zero`, `Ask, Solve, Generate`, `J-Zero`, `Absolute Zero`, `MM-Zero`, `Tool-R0`).

---

## Core Concept

Data-free self-evolution methods typically score self-generated tasks and synthetic images with **local pre-update heuristics**—solver uncertainty, multi-sample self-consistency, fixed target success-rate bands, or raw code executability—without testing whether taking a gradient step on a generated batch actually lowers error on **independent reference problems**.

**`EVERA`** (`arXiv:2612.35248`) freezes the pretrained multimodal backbone, visual encoder, pixel decoder, and `JEV` readout head, and co-evolves **four roles across three rank-`64` LoRA adapters** exclusively from externally verified environment outcomes ($r_E \in [0, 1]$):

1. **Four Co-Evolving Roles & Deterministic Sandboxed Verification (`§3.1`, `Appendix A.1`)**:
   - **`Proposer` ($P$, LoRA $\psi_P$)** generates $m = 64$ task prompts and finite candidate action sets $\mathcal{C}(o)$ per round; **`visual Generator` ($G$, LoRA $\psi_G$)** synthesizes discrete image codes (`LLaDA2.0-Uni`, `8`-step `decoder-turbo`) or continuous Gaussian conditioning vectors ($\sigma = 0.05$, `28`-step `768 × 768` `Z-Image-Base` on `Qwen3.5-9B` / `dQwen3.5-9B`) whenever visual observations $o$ are requested.
   - **`JEV Decision Solver` ($J$, LoRA $\theta$)** ranks finite candidate actions $\mathcal{C}(o)$ (up to `16` options in the `24`-slot head, or `6` coordinate digits `0–9` in **one single forward pass** for GUI grounding) via softmax $\pi_\theta^J(a \mid o)$, eliminating action-sampling variance, while **`generative Solver` ($S$, sharing $\psi_P$)** independently generates free-form text, code, SQL, or GUI action sequences (up to `8,192` tokens).
   - **External environments** verify both $S$ and every $a \in \mathcal{C}(o)$ across `9` verification structures: fresh Playwright Chromium contexts (intercepted network requests aborted, `3 s` action timeout) for GUI targeting/state persistence, **twice-executed read-only in-memory SQLite** (blocking `ATTACH` and extension loading), visual-to-record extraction, and Python/symbolic assertions. Retain $i \in B_{\mathrm{valid}}$ iff $\mathcal{C}(o^{(i)})$ exhibits **$\ge 2$ distinct verified reward values**.
2. **Novelty-Weighted One-Step Reference-Risk `Teaching Gain` (`§3.2`, `Appendices A.2, A.4, B.1–B.2`)**:
   - Compute position-balanced set loss $\ell_B(\theta) = \frac{1}{m}\sum_{i \in B_{\mathrm{valid}}} \ell_{\mathrm{set}}(J_\theta, o^{(i)})$ (`Eq. 2`, dividing by full $m$ to penalize scarce valid proposals), take **one temporary functional SGD step** $\theta^+ = \theta - \alpha \nabla_\theta \ell_B(\theta)$ ($\alpha = 10^{-2}$, no momentum/weight decay/clipping), and measure realized **`Teaching Gain`** over independent reference mixture $\mathcal{A}_t = \zeta\,\mathrm{Uniform}(\mathcal{A}_0) + (1-\zeta)\mathrm{Uniform}(\mathcal{U}_{t+1})$ ($\zeta = 0.25$, expanded each round by a **frozen copy of the initial proposer** $P_0$):
     $$T(B, \theta) = R_{\mathcal{A}_t}(\theta) - R_{\mathcal{A}_t}(\theta^+), \qquad R_{\mathcal{A}}(\theta) = \mathbb{E}_{o \sim \mathcal{A}}\!\left[1 - \sum_{a \in \mathcal{C}(o)} \pi_\theta^J(a \mid o)\,r_E(o, a)\right]$$
   - Extract normalized frozen-backbone features $\phi(\tau_P)$ ($\|\phi\|_2 \le 1$, all adapters disabled) against $\kappa$-regularized historical second-moment memory $K_t = \kappa I + C_t$ ($\kappa = 0.1$) to score batch marginal log-determinant coverage $\nu_t(B) = \frac{\log\det(K_t + M_B) - \log\det K_t}{m \log(1 + 1/\kappa)} \in [0, 1]$ (`Proposition 3`), setting $w_B = \beta(1 + \eta\nu_t(B)) \in (0, 1]$ ($\beta = 0.5, \eta = 1.0$) in the composite curriculum reward ($\lambda_v = 0.5, \lambda_S = 1.0$):
     $$r_{B,s} = -R_{\mathcal{A}_t}(\theta) + w_B T(B, \theta) - \lambda_v(1 - v(B)) + \lambda_S u_S(B, s)$$
3. **Concurrent Policy + Exact Second-Order Meta-Gradient Updates & 5-Check Validation Gate (`§§3.3–3.4`, `Appendices A.3, C.1`)**:
   - Update $\psi_P$ and $\psi_G$ (`LR = 10^{-6}`) via unbiased score-function policy gradients (`Proposition 1`, replaying recorded stochastic mask/fill schedules for discrete diffusion) and update $\theta$ (`LR = 2 \times 10^{-5}`) via the exact Hessian-vector lookahead meta-gradient $\nabla_\theta \Phi = -\mathbb{E}_B[(1 - w_B)g_t(\theta) + w_B(I - \alpha H_B)^\top g_t(\theta^+)]$.
   - Gate every candidate triple $(\psi'_P, \psi'_G, \theta')$ on $K_{\mathrm{val}} = 8$ seed-paired fresh batches ($M = 512$ draws) under Bonferroni $\delta = 0.05$ ($\alpha' = 0.0125$/check): (i) Student-$t$ $\mathrm{LCB}(\mathbb{E}[\Delta r]) > 10^{-3}$, (ii) Clopper–Pearson $\mathrm{LCB}(\mathbb{E}[v(B')]) \ge 0.25$, (iii) Student-$t$ $\mathrm{LCB}(\mathbb{E}[T(B', \theta')]) > 0$, (iv) exact $\mathcal{A}_0$ enumeration $R_{\mathcal{A}_0}(\theta') \le R_{\mathcal{A}_0}(\theta_{\mathrm{init}}) + 0.02$, and (v) Chernoff–Hoeffding KL $\mathrm{UCB}_{\mathrm{KL}}(\bar{d}^+) \le 0.02$ across $N_S = 512$ $\mathcal{A}_0$ generative-solver tasks—rolling back **all three adapters and optimizer states** if any check fails or is inconclusive (`128 / 164` [`78.0%`] accepted, `36` rejected on `LLaDA2.0-Uni`).

---

## Key Findings

### 1. Outperforming Uncertainty, Self-Consistency, and Execution-Only Self-Evolution (`Tables 2, 4–5, 10`)

Under identical initialization, verifiers, and `128` accepted parameter updates on `LLaDA2.0-Uni` (`Table 2`):

| Method (`LLaDA2.0-Uni`, `128` updates) | `GSM8K` (`1,319`) | `MATH-500` (`500`) | `MathVista-mini` (`1,000`) | `GenEval` (`553`) | `ScreenSpot-v2` JEV (`1,272`) | `ScreenSpot-Pro` JEV (`1,581`) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Base** | `77.86` | `52.40` | `35.60` | `86.20` | `10.22` | `0.19` |
| `R-Zero` (uncertainty / majority vote) | `77.33` | `52.40` | `35.40` | `85.35` | `27.36` | `7.21` |
| `Ask, Solve, Generate` (self-consistency) | `77.56` | `52.80` | `35.70` | `86.64` | `34.83` | `11.83` |
| `J-Zero` (challenger–solver–judge) | `77.71` | `53.00` | `35.30` | `85.62` | `30.19` | `9.42` |
| `Absolute Zero` (execution self-play) | `76.95` | `54.00` | `36.50` | `84.95` | `28.62` | `8.16` |
| `MM-Zero` (program-rendered visual) | `77.41` | `53.20` | `36.60` | `86.41` | `36.40` | `13.09` |
| `Tool-R0` (zero-data tool RL) | `77.63` | `53.00` | `36.00` | `85.78` | `38.76` | `14.80` |
| **`EVERA` (Ours)** | **`80.59`** | **`55.60`** | **`44.20`** (`+7.60`, $p \le 0.0083$) | **`86.92`** | **`51.10`** (`+12.34`, $p \le 3.82 \times 10^{-6}$) | **`23.40`** (`+8.60`, $p \le 3.5 \times 10^{-8}$) |

- **Direct curriculum-selector isolation (`Table 5`, `Table 10`)**: Holding $P$ and $G$ frozen with matched $J$ update budgets, selecting batches by **`Teaching gain` lifted `5,000`-item held-out accuracy by `+5.42` pp (`20.30%` `SS-Pro`)**, beating **`Uniform random` (`+3.18` pp, `17.52%`)** by `+2.24` pp and **`Pre-update success` (`+1.64` pp, `15.43%`)** by **`+3.78` pp** (`3.3x` higher gain). Replacing $w_B T(B, \theta)$ with a **fixed target success-rate band (`Fixed difficulty reward`, `Table 10`)** dropped `SS-Pro` (`23.40 -> 21.38`) and `7`-suite `VQA` (`82.11 -> 79.13`, **`-2.98` pts**), while nearest-neighbor duplicate penalties (`79.86` VQA) and block-alternating updates (`81.24` VQA) trailed full joint log-det updates (`82.11`).
- **Component ablations (`Table 4`)**: Updating $J$ directly on $\ell_B(\theta)$ without the reference-risk meta-objective (`Ordinary J update`) collapsed `VQA` by **`-6.87` pts (`82.11 -> 75.24`)**, `SS-Pro` by `-4.42` pts (`23.40 -> 18.98`), validity from `38.52% -> 29.34%`, and distinct verification mechanisms from `9 -> 6`, while inflating initial-reference $\mathcal{A}_0$ risk from **`12.74% -> 18.02%`**. Dropping log-determinant novelty ($\eta = 0$) cut mechanisms `9 -> 7` and `VQA` `-4.97` pts (`77.14`); freezing $P$ (`77.93` VQA) or $G$ (`76.68` VQA) degraded visual transfer; and first-order meta-gradients saved `8.8%` wall-clock time at a modest `-0.57` pt `SS-Pro` / `+0.54` pt $\mathcal{A}_0$-risk cost.

### 2. Cross-Architecture Generalization & Held-Out Decision Transfer (`Tables 1, 3, 6–7, 12–15`)

- **Consistent gains across autoregressive (`Qwen3.5-9B`), discrete-diffusion (`dQwen3.5-9B`), and early-fusion (`LLaDA2.0-Uni`) backbones (`Table 1`, `Table 7`)**:
  - *Reasoning & Code*: `GSM8K` `+2.20 / +2.58 / +2.73`; `MATH-500` `+2.40 / +3.40 / +3.20`; `HumanEval` **`+4.88` (`69.51 -> 74.39`) / `+4.27` (`60.37 -> 64.63`) / `+2.44` (`65.85 -> 68.29`)**; `MBPP` `+3.20 / +3.40 / +3.40`.
  - *Vision-Language QA*: `MathVista-mini` `+4.50` (`66.70 -> 71.20`) / `+5.70` (`33.80 -> 39.50`) / **`+8.60` (`35.60 -> 44.20`, $p \le 0.0026$)**; `RealWorldQA` `+3.92 / +4.84 / +4.97`; `MMStar` `+3.00 / +4.20 / +4.60`.
  - *Image Synthesis (without aesthetic rewards)*: `GenEval` `+0.56 / +0.28 / +0.72` (`86.92` on `LLaDA2.0-Uni`), `CVTG-2K` `+0.81 / +0.46 / +0.78`, `UniGenBench-EN` `+0.54 / +0.27 / +0.55` (confirming downstream teaching-utility rewards refine visual rendering fidelity without collapsing `WISE` world knowledge `-0.20..+0.10`).
  - *Single-Pass `JEV` & LM GUI Grounding*: `ScreenSpot-v2` `JEV` **`+35.61 / +45.60 / +40.88`** (`LM`: `+7.47 / +22.48 / +61.01`; `JSON` on `Qwen3.5-9B`: `10.30 -> 74.69`, **`+64.39`**); `ScreenSpot-Pro` `JEV` **`+25.24 / +20.81 / +23.21`**. Blank (`4.17%`) and mismatched (`3.42%`) screenshot interventions vs. original screenshots (`23.72%`, `52.59%` covered hit rate on `713 / 1,581` queries, `Table 6`) confirm genuine visual grounding (including clicking `Price $199.50` and persisting browser profile changes in `Figure 4`).
- **Held-out discriminative `JEV` transfer (`Table 3`, `Qwen3.5-9B`)**: Across `49` held-out decision suites (`24` text, `7` visual, `18` reference-agreement sources), `EVERA` improved macro-averages by **`+1.15` (`77.64 -> 78.79`), `+1.84` (`80.35 -> 82.19`; `BLINK +3.29`, `RealWorldQA +3.55`, `Hallusion +2.94`), and `+1.34` (`77.97 -> 79.31`; `JevBench-Open +3.03`, `DecisionBench Hard Choice +4.11` / `Hard No-UL +3.91`)**, outperforming permutation-invariance controls `GPS` and `PA-GRPO`, whereas **`Frozen P/G` stalled completely (`77.62 / 80.34 / 77.93`)** because almost no $J$-only updates passed the `5`-check gate without fresh proposer/generator curricula.

---

## HTML-vs-PDF & Manuscript Audit Notes

1. **Severe LaTeXML HTML Truncation (`15,784` vs. `103,583` chars)**: `html.txt` terminates abruptly at `line 187` inside `§3.2` (immediately after `Eq. 5` and a blank `Table 1` header stub) due to LaTeXML compilation errors, omitting `§§3.3–6`, `Limitations`, `Ethical Considerations`, `Appendices A–H`, `Propositions 1–3`, and **all `28` data tables (`Tables 1–28`)**. Every statistic in this brief and its companion rule was verified directly from the complete `31`-page `pdf.txt` (`2,346` lines).
2. **`MathVista-mini` Resolution & Decoding Protocol Difference (`Appendix F`, `Table 19`)**: The authors transparently document that compute limits constrained matched `LLaDA2.0-Uni` self-evolution evaluations (`Base`, `EVERA`, and all `6` baselines in `Tables 1–2`) to `512 × 512` images with greedy block LM-head decoding and strict benchmark normalization (`29 / 1,000` Base outputs hitting the shared `8,192`-token context cap), yielding `35.60%` Base -> `44.20%` `EVERA` (vs. `68.1%` under the released `LLaDA2.0-Uni` `800 × 800` native evaluation protocol in `Table 19`). Always cite `35.60 -> 44.20 (+8.60)` as a **matched-protocol paired gain**, never against un-matched `800^2` leaderboard numbers.
3. **`24`-Slot `JEV` Head Option-Count Ceiling (`Appendix E.2`, `Tables 13–14, 25`)**: Public classification tasks exceeding `16` options (`Banking77`, `CLINC150`, `Language ID`) have `0.00%` coverage under the `24`-slot `JEV` readout (`24` of `27` listed public-text suites scored), and `AutoTrust` pressure tests (`Table 25`) show monotonic accuracy decay as candidate count $K$ grows from `2 -> 16` (`86.88% -> 70.00%` on `AR Base`; `81.75% -> 62.50%` on `Uni Base`).

---

## Relevance to Praxis

- **Replaces Pre-Update Curriculum Proxies With Realized Reference-Risk Reduction (`recursive-improvement.md`)**: Proves that in proposer–solver self-play, rewarding task/image generators by **post-trial-step error reduction on an anchored independent reference mixture** ($\zeta = 0.25$ initial anchor + frozen-$P_0$ verified exploration) weighted by log-determinant feature novelty prevents both co-cheating collapse (`False Frontiers`, `arXiv:2609.39102`) and fixed-difficulty stagnation (`-2.98` VQA drop).
- **Concrete 5-Check Statistical Acceptance Gate Blueprint**: Operationalizes `"DO: Pass every self-modification through one acceptance gate"` for multi-adapter RL/meta-learning loops by combining paired Student-$t$ LCBs on reward and teaching gain, exact Clopper–Pearson validity LCBs, exact initial-anchor enumeration, and finite-sample Chernoff–Hoeffding KL solver-retention UCBs under one per-round Bonferroni budget ($\delta = 0.05$).

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DON'T: Reward a task proposer with a solver trained on labels from the same source"`, `"DO: Tilt probe-guided self-evolution difficulty budgets by cross-round topic progress and relabel code-rendered visual tasks via image-grounded solver voting rather than text-only proposer answers"`, and `"DO: Screen candidate harness edits via online-updated multi-step behavior-and-score lookahead before real task execution"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — Read-only twice-executed in-memory SQLite (`ATTACH`/extensions blocked) and request-aborted fresh Chromium verification sandboxes (`Appendix A.1`)
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Reference-anchored teaching-gain curriculum scoring and Bonferroni-allocated multi-adapter rollback gates
- **Related Skills**:
  - [`stage-credited-skill-policy-coevolution`](../skills/stage-credited-skill-policy-coevolution/SKILL.md) — Persistent cross-sample multimodal skill–policy co-evolution (`Skill-pi`, `arXiv:2612.32245`)
  - [`source-disjoint-proposer-feedback`](../skills/source-disjoint-proposer-feedback/SKILL.md) — Preventing proposer–solver false-agreement co-cheating (`False Frontiers`, `arXiv:2609.39102`)
  - [`online-fer-statistical-acceptance`](../skills/online-fer-statistical-acceptance/SKILL.md) — Sequential statistical acceptance control in multi-round RSI (`TRUST`, `arXiv:2611.10787`)
  - [`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md) — Multi-step lookahead screening before committing updates (`HarnessWorld`, `arXiv:2612.15249`)
  - [`capability-tree-failure-guided-tool-data-synthesis`](../skills/capability-tree-failure-guided-tool-data-synthesis/SKILL.md) — Failure-diagnosed synthetic curriculum allocation (`EvoSynth`, `arXiv:2612.29131`)
- **Research Briefs**:
  - [`multi-solver-disagreement-rewards.md`](multi-solver-disagreement-rewards.md) — Contrast with agreement/disagreement-proxy curriculum rewards
  - [`coevo-policy-aware-context-evolution.md`](coevo-policy-aware-context-evolution.md) — Co-evolving task context alongside parametric adapters

## Sources

- Liu, J., Wang, W., Tan, T., Lu, B., Chen, Y., Mou, C., Wang, D., & Lin, G. (2026). *EVERA: Data-Free Self-Evolution of Unified Multimodal Models through Verifiable Experience*. `arXiv:2612.35248` (`src:2612-35248`).
