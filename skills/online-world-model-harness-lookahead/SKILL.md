---
name: online-world-model-harness-lookahead
description: >
  Accelerate execution-driven agent harness self-improvement by summarizing
  rollout traces into natural-language behavioral states paired with outcome
  scores, rolling out multi-step virtual edit-transition paths with an
  online-updated LoRA world model and fixed proposer, ranking paths by
  horizon-weighted value to execute only the top path's first edit per round,
  and updating the world model on both accepted and rejected held-in
  transitions. Use when real environment rollouts dominate harness search cost
  and single-step surrogates miss multi-edit stepping stones.
---

> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

# Online World-Model Harness Lookahead

Execution-driven harness evolution (`MCTS`, beam search, or best-of-$K$ per round) spends most of its compute running candidate prompt, memory, and workflow edits across `50–100`-step interactive environments, only to discard `K - 1` (or all $K$) candidates at each round. Conversely, cheap **frozen zero-shot critics** fail to track how edits alter concrete agent behaviors on a target domain, while **single-step (`D = 1`) online surrogates** greedily discard foundational stepping-stone edits (such as structured state tracking or error logging) whose accuracy payoff only materializes when a subsequent edit exploits them.

This procedure (`HarnessWorld`, `arXiv:2612.15249`) models each harness checkpoint as a joint state $S_t = (H_t, B_t, O_t)$ combining harness source $H_t$, a natural-language **Behavior State (`B_t`)**, and **Outcome Scores (`O_t`)**. At each round it expands $K$ multi-step virtual lookahead paths of bounded horizon $D \in \{3, 4\}$ by alternating an online-adapted World Model $W_{\theta_t}$ with a fixed Proposer $P_\psi$, executes **only the first edit** of the highest horizon-weighted path on real tasks, updates $W_{\theta_t}$'s lightweight LoRA adapter on **both accepted and rejected** held-in transitions, and gates final deployment retention behind the frozen acceptance gate.

## When to Use

- Evolving multi-component agent harnesses (system prompts, tool-use protocols, memory schemas, recovery hooks) in stateful multi-turn environments (`AppWorld`, `ScienceWorld`, SWE/CLI sandboxes, browser/API suites) where executing every candidate on the full validation split is prohibitively expensive.
- Overcoming myopic single-step surrogate plateaus where prerequisite structural edits (`logging`, `schema parsing`, `subgoal checklists`) yield flat immediate reward before enabling downstream decision edits.
- Adapting a general open-weight LLM (`9B–27B`) into an accurate domain-specific edit-transition predictor across `T ~ 10` rounds using `< 10` real transition observations without retraining the proposer or executor.

Do **not** roll out virtual lookahead past horizon `D = 4` without measuring rollout-error compounding (`D = 5` degrades accuracy below `D = 3`), and do **not** include held-out validation or unseen test traces in World Model inputs or LoRA fine-tuning targets.

## Why It Works

Evaluated across `AppWorld` (`90` held-in `train`, `57` held-out `dev`, `168` unseen `test_normal` tasks, `50`-step cap, `TGC %`) and `ScienceWorld` (`120` held-in, `60` held-out tasks across `30` task types, `100`-step cap, `Mean Final Score`) over $T = 10$ rounds ($K = 4$ candidates/round, $R_{\mathrm{eval}} = 2$ rollouts/task on `2 × NVIDIA L40` GPUs with `Qwen3.8-27B` and `Qwen3.5-9B`; `arXiv:2612.15249`, `Tables 1–5, 7`, `Figures 3–4`):

- **Matches or beats exhaustive `Full Evaluation` while cutting task executions by `> 62%` and GPU-hours by `43%–44%`**:
  - On `AppWorld` (`Initial H_0`: `29.4%` held-in / `38.6%` held-out / `33.0%` overall), `HarnessWorld` reached **`58.9% / 71.1% / 63.6%`** in **`3,234` executions (`-62.5%`) and `90.7` GPU-h (`-44.2%`)**, surpassing `Full Evaluation` (`55.6% / 71.9% / 61.9%` at `8,634` executions and `162.6` GPU-h) by **`+1.7` pp overall** while saving `71.9` GPU-hours.
  - On `ScienceWorld` (`Initial H_0`: `39.8 / 34.5 / 38.0`), `HarnessWorld` reached **`51.8 / 45.1 / 49.5`** in **`3,960` executions (`-62.1%`) and `48.1` GPU-h (`-42.9%`)**, beating `Full Evaluation` (`49.4 / 46.9 / 48.6` at `10,440` executions and `84.2` GPU-h).
- **Both online LoRA adaptation and multi-step (`D = 4`) lookahead are load-bearing**: On `AppWorld`, `HarnessWorld` (`63.6%`) outperformed `Online WM (Single-Step, D = 1)` (`55.8%`, `77.3` GPU-h) by **`+7.8` pp overall (`+14.1` pp held-out: `71.1%` vs. `57.0%`)** for only `+13.4` GPU-h, and beat `Frozen WM (Multi-Step)` (`51.0%`), `In-Context Memory WM` (`50.0%`), `Frozen WM (Listwise)` (`45.6%`), `Frozen WM (Pointwise)` (`43.2%`), `Direct` (`41.8%`), `Self-Reflection` (`39.5%`), and `Random` (`36.4%`). On `ScienceWorld`, multi-step lookahead unlocked a `43.1 -> 49.5` jump at Round `7` vs. `42.3` for `Online WM (Single-Step)` and `44.1` for `Frozen WM (Multi-Step)`. Across `10` shared `AppWorld` candidate pools (`Table 2`), `HarnessWorld` achieved the lowest selection **`Regret = 3.78` pp** (vs. `4.11` `Frozen Multi-Step`, `4.28` `Online Single-Step`, `4.67` `In-Context`, `7.11` `Random`), highest **`Hit@1 = 60%`** (`6/10` pools vs. `40%–50%`), highest within-pool Spearman `rho = 0.22`, and lowest 1-step `MAE = 8.39` pp.
- **Explicit intermediate Behavior State (`B_t`) prevents `-13.9` pp collapse, and `D = 4` bounds rollout error**: Removing `B_t` entirely (`score-only` World Model, `Table 3`) collapsed `AppWorld` overall TGC from **`63.6%` to `49.7%` (`-13.9` pp overall**: `-15.6` pp held-in `58.9% -> 43.3%`, `-11.4` unrounded [`71.1% -> 59.6%`] held-out); dropping only `Input Behavior` (`54.4%`, `-9.2` pp) or `Output Behavior` (`56.8%`, `-6.8` pp) each degraded lookahead sharply because continuation proposals $P_\psi(\cdot \mid \widehat{S}_{t,d}^k)$ go blind without predicted behavioral failure modes. Sweeping depth (`Table 5`) rose monotonically from `D = 1` (`55.8%`) $\to$ `D = 2` (`56.8%`) $\to$ `D = 3` (`61.9%`) $\to$ **`D = 4` (`63.6%`)** before dropping to **`59.5%` at `D = 5`** due to compounding multi-step prediction error.
- **Transfers to `168` untouched unseen tasks across model scales (`Table 7`)**: On `AppWorld`'s strictly untouched `168`-task `test_normal` split, evolved harnesses gained **`+24.1` pp on `Qwen3.8-27B` (`34.8% -> 58.9%`**, vs. `41.1%` `Frozen Pointwise`) and **`+7.2` pp on `Qwen3.5-9B` (`11.0% -> 18.2%`**, vs. `16.4%` `Frozen Pointwise`).

## Procedure

### Step 1: Construct the Joint `(Harness, Behavior, Outcome)` State on Held-In Rollouts

Partition available development tasks into a **held-in evolution split (`D_in`)** and a **search-time held-out non-regression split (`D_val`)**, keeping a third **final unseen test split (`D_test`)** completely untouched until deployment gating.

After evaluating the initial harness $H_0$ (with $R_{\mathrm{eval}} \ge 2$ rollouts per task to stabilize stochastic tool execution), build the root state $S_0 = (H_0, B_0, O_0)$ strictly from **`D_in`** logs:
1. **Per-trace compression (`<= 512` tokens)**: Extract deterministic trace summaries capturing tool-call sequences, argument/schema errors, recovery attempts, loop/termination patterns, and failure stage.
2. **Corpus-level Behavior Descriptor (`B_t`, `<= 1,024` tokens, `temperature = 0`)**: Aggregate per-trace summaries into a structured natural-language behavioral profile describing systematic strengths, recurring failure mechanisms, and unhandled edge cases of $H_t$ on `D_in`.
3. **Outcome State (`O_t`)**: Record the held-in scalar mean score $s_t^{\mathrm{in}}$ (and sub-category breakdown if available). Never leak `D_val` or `D_test` traces or scores into $S_t$.

### Step 2: Expand `K` Bounded Multi-Step Virtual Lookahead Paths (`D = 3..4`)

At round $t \in \{0, \dots, T-1\}$ from incumbent state $S_t = (H_t, B_t, O_t)$:

1. **Sample diverse first-step candidate edits**: Query the frozen Proposer $P_\psi$ conditioned on $S_t$ to generate up to $K$ (`K = 4`) syntactically valid, structurally distinct first-step harness edits $\{\Delta H_{t,1}^1, \dots, \Delta H_{t,1}^{K_t}\}$ yielding candidate harnesses $H_{t,1}^k = \operatorname{Apply}(H_t, \Delta H_{t,1}^k)$.
2. **Roll out virtual continuations to depth $D_t = \min(D, T - t)$ with $D \in \{3, 4\}$**: For each branch $k$ and virtual depth $d = 1, \dots, D_t$:
   - **World Model transition prediction**: Feed $(H_{t,d-1}^k, B_{t,d-1}^k, O_{t,d-1}^k, \Delta H_{t,d}^k)$ into the current World Model $W_{\theta_t}$ (`temperature = 0`) to jointly predict the post-edit behavioral profile $\widehat{B}_{t,d}^k$ and held-in outcome $\widehat{O}_{t,d}^k$ (extracting predicted scalar score $\hat{s}_{t,d}^k$).
   - **Cycle and validity guard**: Track the branch's visited canonicalized harness set $\mathcal{V}_t^k$. If $\Delta H_{t,d}^k$ fails patch/AST validation, $H_{t,d}^k \in \mathcal{V}_t^k$ (edit cycle), or $W_{\theta_t}$ emits a malformed state, **halt virtual expansion early** on branch $k$ and **carry forward the last valid predicted score** ($\hat{s}_{t,d'}^k \leftarrow \hat{s}_{t,d-1}^k$ for remaining steps $d' \ge d$) so truncated branches neither crash search nor earn phantom optimism bonuses.
   - **Virtual continuation proposal (for $d < D_t$)**: Form virtual state $\widehat{S}_{t,d}^k = (H_{t,d}^k, \widehat{B}_{t,d}^k, \widehat{O}_{t,d}^k)$ and query Proposer $P_\psi(\cdot \mid \widehat{S}_{t,d}^k)$ for a single continuation edit $\Delta H_{t,d+1}^k$ addressing the predicted residual flaws in $\widehat{B}_{t,d}^k$.

### Step 3: Score Paths by Normalized Horizon-Weighted Value and Execute Only the First Edit

Score each virtual path $k \in \{1, \dots, K_t\}$ using front-loaded horizon weights $w = (0.7, 0.2, 0.1, 0.05)$ normalized over active horizon $D_t$:

$$V_t^k = \frac{\sum_{d=1}^{D_t} w_d \, \hat{s}_{t,d}^k}{\sum_{d=1}^{D_t} w_d}$$

Select the winning path $k^* = \arg\max_k V_t^k$ and execute **only its first-step candidate harness** $H'_t = H_{t,1}^{k^*}$ on real tasks ($R_{\mathrm{eval}} = 2$ rollouts/task on `D_in` and `D_val`), discarding the unexecuted virtual continuation edits $\Delta H_{t,2}^{k^*}, \dots, \Delta H_{t,D_t}^{k^*}$ (receding-horizon control).

Extract the **real** post-execution behavior state $B'_t$ and held-in outcome $O'_t$ from `D_in` rollouts of $H'_t$. Advance the search incumbent ($S_{t+1} \leftarrow (H'_t, B'_t, O'_t)$) only if $H'_t$ satisfies search-time two-split non-regression ($s'(D_{\mathrm{in}}) \ge s_t(D_{\mathrm{in}})$ and $s'(D_{\mathrm{val}}) \ge s_t(D_{\mathrm{val}}) - \delta_{\mathrm{val}}$, with strict improvement on at least one split); otherwise retain $S_{t+1} \leftarrow S_t$.

### Step 4: Update the World Model Online on Both Accepted and Rejected Held-In Transitions

Append the newly observed real held-in transition tuple

$$(u_t, v_t) = \big((H_t, B_t, O_t, \Delta H_t^{k^*}),\; (B'_t, O'_t)\big)$$

to the cumulative transition buffer $\mathcal{M}_{t+1} = \mathcal{M}_t \cup \{(u_t, v_t)\}$ **regardless of whether $H'_t$ was accepted or rejected**. Rejected edits carry essential negative-transition calibration teaching $W_\theta$ which seemingly plausible prompt/code mutations degrade behavior on the target environment.

Before round $t + 1$, fine-tune **only** the World Model's lightweight LoRA adapter (`rank r = 8, alpha = 16` on `q_proj, v_proj`, `lr = 2e-5`, `3` epochs over $\mathcal{M}_{t+1}$, keeping base weights shared with the Proposer, Behavior Descriptor, and Executor frozen).

Once the $T$-round search finishes, pass the final incumbent harness through **"DO: Pass every self-modification through one acceptance gate"** in [`recursive-improvement.md`](../../rules/recursive-improvement.md) on the untouched held-out test split `D_test`, previously-correct regression cases, and the strict zero-tolerance negative security testbed before committing it.

## Key Failure Modes & Guardrails

- **Score-only world modeling (`omitting B_t`)**: Predicting scalar accuracy $\hat{s}$ without intermediate natural-language behavior $\widehat{B}_{t,d}^k$ blinds the Proposer during depth-$2..4$ continuations and drops overall performance by `-13.9` pp (`63.6% -> 49.7%` on `AppWorld`). Always predict and condition on `(B, O)` jointly.
- **Unbounded virtual rollout horizon (`D >= 5`)**: Hallucinated behavioral fixes compound across ungrounded rollout steps; pushing depth from `D = 4` to `D = 5` drops `AppWorld` accuracy by `-4.1` pp (`63.6% -> 59.5%`) while adding GPU overhead. Cap virtual lookahead at `D = 3` (`~7` rounds or noisy tasks) or `D = 4` (`>= 10` rounds).
- **Training the World Model only on accepted improvements or leaking `D_val`/`D_test`**: Filtering rejected transitions out of $\mathcal{M}_t$ induces severe positive-optimism bias, while training $W_\theta$ on `D_val` traces contaminates search-time non-regression checks and inflates apparent generalization. Train $W_\theta$ strictly on `D_in` `(accepted + rejected)` transitions, and keep `D_test` untouched for the final acceptance gate.
- **Substituting static in-context transition logs for parametric LoRA updates**: Stuffing past `(H, \Delta H, B', O')` tuples into a frozen prompt (`In-Context Memory WM`) saturates long-context attention over multi-file diffs and trails online LoRA updates by `-13.6` pp on `AppWorld` (`50.0%` vs. `63.6%`).

## Source & Related Artifacts

- **Primary Source**: *HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses* (Jiakang Yu, Yun Chen, Jian Yang, Pinyan Lu, Guanhua Chen, `arXiv:2612.15249`).
- **Related Rules**:
  - [`recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Maintain explicit, persistent world models of causal hypotheses during scaffold optimization"`, and `"DO: Optimize full multi-file agent harnesses via execution-driven MCTS and gate memory harness evolution across disjoint splits and readers"`
- **Related Skills**:
  - [`belief-calibrated-scaffold-optimization`](../belief-calibrated-scaffold-optimization/SKILL.md) — Persistent prompt-level causal hypothesis world model (`BCO`, `arXiv:2609.01861`)
  - [`mcts-full-harness-optimization`](../mcts-full-harness-optimization/SKILL.md) — Execution-driven MCTS over multi-file agent harnesses (`HarnessFlow`, `arXiv:2611.06254`)
  - [`causally-ordered-layered-harness-evolution`](../causally-ordered-layered-harness-evolution/SKILL.md) — Locked 3-layer evaluation floor + bottom-up 4-layer causal execution diagnosis (`SearchEvo`, `arXiv:2612.15230`)
  - [`task-conditioned-model-harness-weaving`](../task-conditioned-model-harness-weaving/SKILL.md) — Continual task-conditioned executor routing and typed harness component composition (`HarnessWeaver`, `arXiv:2612.16328`)
