---
name: verifiable-advancement-experiential-rl
description: "Train a single shared-weight LLM agent policy via GRPO to both act in multi-turn interactive environments and distill compact cross-episode <remark> bottlenecks, rewarding action tokens by binary task success and experience tokens by deterministic Verifiable Advancement Signal deltas (v^{n+1} - v^n) normalized strictly per transition index. Derived from VEL (arXiv:2612.18128)."
source: "arXiv:2612.18128"
license: "CC BY 4.0"
---

# Verifiable-Advancement Experiential RL (`VEL`)

Train one shared-weight open-weight LLM policy (`GRPO`, KL disabled) to improve recursively across $N$ sequential episodes on an environment instance by distilling its own prior attempt $\tau^n$ into a compact natural-language `<remark>...</remark>` bottleneck $e^n$ (`VEL`, `arXiv:2612.18128`). Rather than feeding full prior trajectories into context (`LaMer`), relying on LLM-as-a-judge retrospectives, or assigning the terminal episode reward uniformly across play and reflection tokens (`RetroAgent`), `VEL` decouples token credit using **deterministic environment state progress deltas (`EGAR` = $v^{n+1} - v^n$)** normalized **strictly within each transition index $n \to n+1$**.

---

## When to Use

Use this skill when:
- An open-weight interactive agent (`4B–14B`) can make **$N \ge 2$ sequential attempts** (`e.g., N = 3` in training, scaling to `N = 5–7+` at test time) on resettable multi-turn environments (`code/CLI sandboxes`, `web shopping/navigation`, `scientific/simulation labs`, `grid/logic games`) or sequential tasks from related environment families.
- Binary task completion $R(\tau^n) \in \{0, 1\}$ is sparse on early attempts, **but** the environment exposes deterministic intermediate state telemetry (cumulative step rewards, shortest-path/graph distance to goal, matched subgoal/attribute milestones, or peak native simulator progress scores) from which a `[0, 1]` progress scalar $v^n = \mathcal{V}(x, \tau^n)$ can be computed with **zero LLM judge calls**.
- Carrying full multi-turn trajectories across episodes bloats prompt context and pollutes subsequent attempts with dead-end tool outputs (`68.0%` vs. `88.3%` `p@3` under compact `<remark>` carryover).

**Do NOT use this skill when**:
- **Only a single episode ($N = 1$) is permitted at deployment with no cross-attempt memory** -> Use within-episode multiplicative step credit redistribution ([`execution-grounded-advantage-reweighting`](../execution-grounded-advantage-reweighting/SKILL.md), `EGPO`, `arXiv:2612.12533`) or counterfactual tool-observation data sampling ([`observation-attributed-tool-data-sampling`](../observation-attributed-tool-data-sampling/SKILL.md), `AOVO`, `arXiv:2611.28558`).
- **Model weights are frozen (closed API models)** -> Use dual-stage solver-role-calibrated correction skill distillation ([`role-calibrated-correction-skill-distillation`](../role-calibrated-correction-skill-distillation/SKILL.md), `SC2SE`, `arXiv:2612.03069`) when programmatic claim verifiers exist.
- **No external environment verifier or deterministic state telemetry exists (pure unverified math/text derivations)** -> Use neutral full-solution Markovian refinement and TV-weighted adjacent-pair `OPSD` ([`markovian-refinement-test-time-scaling`](../markovian-refinement-test-time-scaling/SKILL.md), `TT-RSI`, `arXiv:2611.30965`).
- **You are internalizing static offline experience prompts into weights so no prompt/experience is needed at test time** -> Use error-reference top-layer gradient alignment ([`e2l-gradient-aligned-experience-distillation`](../../research-briefs/e2l-gradient-aligned-experience-distillation.md), `E2L`, `arXiv:2611.32390`).

---

## Core Insight

Multi-episode experiential RL (`LaMer`, `RetroAgent`) fails along three predictable axes that `VEL` (`arXiv:2612.18128`) isolates quantitatively:

1. **Raw trajectory carryover drowns signal in noise**: Passing full prior trajectories $\tau^{n-1}$ into attempt $n$ (`LaMer`-style) cuts `MineSweeper` `p@3` by **`-20.3` pp (`88.3% -> 68.0%`, halving `p@1 -> p@3` gain from `+40.6` pp to `+20.3` pp, `Table 6`)**. Forcing the policy to compress $\tau^n$ into a concise `<remark>` bottleneck $e^n$—and passing **only $e^n$** (with $\tau^n$ discarded) into attempt $n + 1$—forces the policy to separate actionable state facts and root-cause failure rules from exploration clutter.
2. **Binary or undifferenced experience rewards blind credit assignment**: Rewarding $e^n$ only when $\tau^{n+1}$ achieves full binary success (`w/o VAS`: `73.4%`, **`-14.9` pp**) ignores partial advancement on hard multi-step tasks, while rewarding $v^{n+1}$ without subtracting $v^n$ (`w/o Difference Term`: `72.7%`, **`-15.6` pp**) rewards redundant remarks emitted after already-strong attempts (`Table 3`). Scoring $r_{\mathrm{EGAR}}^n = v^{n+1} - v^n \in [-1, 1]$ directly measures the **causal marginal advancement** unlocked by $e^n$.
3. **Pooling experience advantages across transition indices collapses training (`-34.4` pp)**: As attempts progress ($0 \to 1$ vs. $1 \to 2$), early-solving trajectories exit and baseline progress $v^n$ rises, shifting both mean and variance of $v^{n+1} - v^n$ across transition steps. Computing one pooled `GRPO` baseline across all transitions (`w/o Transition-Wise Adv.`) **collapses `MineSweeper` `p@3` from `88.3%` to `53.9%` (`-34.4` pp, cutting `p@1 -> p@3` gain from `+40.6` pp to `+11.7` pp—barely above `48.4%` with experiential RL completely disabled, `Table 3`)**.

---

## Step-by-Step Procedure

### Step 1: Structure Experience-Bottleneck Multi-Episode Rollouts

For each training task $x$, sample a group of $G$ independent multi-attempt trials (`e.g., G = 8` trials of up to $N = 3$ attempts, matching the `24`-trajectory budget of single-episode `G = 24` `GRPO`) using a single shared policy $\pi_\theta$ (non-thinking mode recommended to avoid token explosion across $N$ episodes):

1. **Attempt $0$**: Reset the environment to $s_0(x)$ and roll out $\tau_g^0 \sim \pi_\theta(\cdot \mid x, \varnothing)$ up to the per-attempt turn limit.
2. **Early Success Termination**: If $\tau_g^n$ solves the task ($R(\tau_g^n) = 1$) or $n = N - 1$, **terminate trial $g$ immediately**—do not synthesize a post-success remark or run redundant solved episodes.
3. **Bottleneck Distillation ($e_g^n$)**: Whenever $R(\tau_g^n) = 0$ and $n < N - 1$, prompt the **same policy $\pi_\theta$** with $(x, e_g^{n-1}, \tau_g^n)$ (showing the task, prior remark if $n > 0$, full attempt trace $\tau_g^n$, and deterministic terminal feedback such as invalid actions or terminal environment score) to output a compact summary inside `<remark>...</remark>` (`e.g., <= 150–250 words` covering confirmed facts/milestones, exact failure trigger, and concrete next-attempt plan).
   - **Cross-Task Variant**: When attempt $n + 1$ will execute on a *different* task instance $x'$ from the same domain rather than a reset of $x$, explicitly instruct the distillation prompt to **strip instance-specific object IDs, coordinates, room layouts, and literal answers**, retaining only transferable operational heuristics.
4. **Experience-Only Reset ($n + 1$)**: Reset the environment cleanly to $s_0(x)$ and execute $\tau_g^{n+1} \sim \pi_\theta(\cdot \mid x, e_g^n)$ conditioned **solely on $(x, e_g^n)$**—discarding all raw action/observation turns of $\tau_g^0, \dots, \tau_g^n$.

### Step 2: Construct a Deterministic `[0, 1]` Verifiable Advancement Signal (`VAS`)

Design a zero-LLM deterministic mapping $v^n = \mathcal{V}(x, \tau^n) \in [0, 1]$ from observable environment states so $v^n = 1$ at full task completion and intermediate partial progress maps monotonically into $[0, 1]$ across one of four canonical environment templates:

| Environment Signal Type | Canonical `VAS` Construction $\mathcal{V}(x, \tau^n) \in [0, 1]$ | Verified Instantiation (`arXiv:2612.18128`, `Appendix B.1`) |
|:------------------------|:-----------------------------------------------------------------|:------------------------------------------------------------|
| **1. Dense Step Rewards** | Affine min–max normalization of cumulative episode step reward $q^n \in [r_{\min}, r_{\max}]$: $(q^n - r_{\min}) / (r_{\max} - r_{\min})$. | `MineSweeper`: valid reveals/flags minus mine/invalid penalties $q_{\mathrm{MS}}^n \in [-7, 22] \implies (q_{\mathrm{MS}}^n + 7)/29$. |
| **2. Goal-State Distance** | Clipped shortest-path or edit-distance reduction $\operatorname{clip}((d_0 - d_{\mathrm{end}}^n)/D_{\max}, 0, 1)$, **resetting irreversible deadlocks to $d_{\mathrm{end}}^n = d_0$** so trapped states earn `0` progress. | `Sokoban`: exact BFS box-to-target distance reduction $\operatorname{clip}((d_0 - d_{\mathrm{end}}^n)/21, 0, 1)$ with deadlock detection. |
| **3. Subgoal / Attribute Milestones** | Fraction of unique required workflow stages and target-constraint matches satisfied: $q^n / M_x$. | `WebShop`: unique milestone count (`search`, `item click`, matched product attributes/price, `buy`) divided by $M_x \in \{3, 4\}$. |
| **4. Native Simulator Progress** | Peak normalized score reached across all steps of the attempt: $\max_{t \in \tau^n} s_t^n / S_{\max}$ (preventing late exploratory missteps from erasing verified intermediate discoveries). | `ScienceWorld`: $\max_t s_t^n / 100$ (note: keep `VAS` anchored to **peak** score $\max_t s_t^n$ even if the agent's terminal UI observation prints the final-step score). |

> **Anti-tampering boundary**: Compute $\mathcal{V}(x, \tau^n)$ strictly inside the trusted host/environment runner over attested backend states (`see` [`badcoevo-interface-coevolution-backdoor-defensive-lessons`](../../research-briefs/badcoevo-interface-coevolution-backdoor-defensive-lessons.md), `arXiv:2612.08466`)—never expose `VAS` code or hidden goal coordinates in the agent's prompt.

### Step 3: Decouple Play Tokens from Experience Tokens via `EGAR`

Partition every trial $\mathcal{T}_g = (\tau_g^0, e_g^0, \tau_g^1, \dots, \tau_g^{N_g - 1})$ into two disjoint token sets with separate supervision targets:

1. **Action-Execution Tokens ($\mathcal{Y}_{\mathrm{act}, g}^n$, all assistant turns inside $\tau_g^n$)**:
   - Reward strictly by binary episode outcome:
     $$r_{\mathrm{act}, g}^n = R(\tau_g^n) \in \{0, 1\}$$
   - Keeping play rewards strictly binary prevents the acting policy from reward-hacking intermediate `VAS` states at the expense of actual task completion.
2. **Experience-Distillation Tokens ($\mathcal{Y}_{\mathrm{exp}, g}^n$, tokens generating $e_g^n$)**:
   - Reward strictly by the **Experience-Guided Advancement Reward (`EGAR`)**:
     $$r_{\mathrm{EGAR}, g}^n = v_g^{n+1} - v_g^n \in [-1, 1]$$
   - Positive `EGAR` credits remarks that advance the next episode closer to completion; negative `EGAR` penalizes remarks that mislead the policy into deadlocks or regressions (`EGAR > 0` effective experience ratio climbs from `< 40%` to `~75%` over `120` RL steps, `Figure 3`).

### Step 4: Normalize Experience Advantages Strictly per Transition Index ($n \to n+1$)

1. **Action-Token Group Advantage ($A_{\mathrm{act}, g}^n$)**:
   - Pool all active play trajectories $\{\tau_g^n\}_{g=1, \dots, G;\, 0 \le n < N_g}$ executed for prompt $x$ and standardize $r_{\mathrm{act}, g}^n$:
     $$A_{\mathrm{act}, g}^n = \frac{r_{\mathrm{act}, g}^n - \mu_{\mathrm{act}}(x)}{\sigma_{\mathrm{act}}(x) + \epsilon}$$
2. **Transition-Indexed Experience Advantage ($A_{\mathrm{exp}, g}^n$ — Mandatory Invariant)**:
   - For **each transition step $n \in \{0, \dots, N - 2\}$ separately**, define the active transition subgroup $\mathcal{G}_n(x) = \{g \in \{1, \dots, G\} : N_g > n + 1\}$ containing **only** trials that failed attempt $n$, emitted $e_g^n$, and executed $\tau_g^{n+1}$ (excluding trials that already solved the task at $\le n$).
   - If $|\mathcal{G}_n(x)| \ge 2$ and $\sigma_{\mathrm{EGAR}}^n(x) > 0$, standardize **strictly within $\mathcal{G}_n(x)$**:
     $$A_{\mathrm{exp}, g}^n = \frac{r_{\mathrm{EGAR}, g}^n - \mu_{\mathrm{EGAR}}^n(x)}{\sigma_{\mathrm{EGAR}}^n(x) + \epsilon}, \quad \mu_{\mathrm{EGAR}}^n(x) = \frac{1}{|\mathcal{G}_n(x)|}\sum_{j \in \mathcal{G}_n(x)} r_{\mathrm{EGAR}, j}^n$$
   - Zero out $A_{\mathrm{exp}, g}^n = 0$ if $|\mathcal{G}_n(x)| < 2$ or all active members tie ($\sigma_{\mathrm{EGAR}}^n = 0$). **Never** compute $\mu_{\mathrm{EGAR}}, \sigma_{\mathrm{EGAR}}$ jointly across $n = 0$ and $n = 1$.
3. **Joint Masked `GRPO` Update**:
   - Optimize the shared parameters $\theta$ (`LR = 1e-6`, clip $\epsilon = 0.2$, KL coefficient `0.0`, experiential loss weight $\lambda = 1.0$; robust across $\lambda \in [0.25, 2.0]$):
     $$\mathcal{J}_{\mathrm{VEL}}(\theta) = \mathcal{J}_{\mathrm{GRPO}}^{\mathrm{act}}(\theta; A_{\mathrm{act}}) + \lambda\,\mathcal{J}_{\mathrm{GRPO}}^{\mathrm{exp}}(\theta; A_{\mathrm{exp}})$$

### Step 5: Audit Multi-Horizon Scaling & Gate Checkpoint Promotion

1. **Report trajectory-matched `p@1 -> p@N` progression and `Gain = p@N - p@1`**: Compare against trajectory-budget-matched single-episode RL (`G_single = G * N`, e.g., `G = 24` vs. `G = 8 × 3`) evaluated under identical test-time experience carryover, plus a retry-matched stateless `pass@N` control, and report verifier/VAS acceptance telemetry across `>= 3` seeds where budget permits (see [`weight-updating-rsi-meta-analysis`](../../research-briefs/weight-updating-rsi-meta-analysis.md), `arXiv:2612.14864`).
2. **Gate checkpoint retention**: Pass the trained checkpoint (and any persistent cross-task experience bank) through ["DO: Pass every self-modification through one acceptance gate"](../../rules/recursive-improvement.md) on held-out tasks, previously-solved cases, and the strict negative security testbed ([`self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md)).

---

## Quantitative Evidence (`arXiv:2612.18128`)

- **4-Benchmark Multi-Attempt Gains Over Trajectory-Matched RL (`Table 1`, `Qwen3-4B`, `120`–`150` steps)**:
  - **`MineSweeper`** (`p@1 -> p@2 -> p@3`, `Gain`): `VEL` **`47.7% -> 78.9% -> 88.3%` (`+40.6` pp)** vs. `LaMer` `44.1% -> 69.5% -> 74.4%` (`+30.3` pp), `RetroAgent` `43.8% -> 53.9% -> 58.6%` (`+14.8` pp), `GiGPO` `52.0% -> 53.9% -> 55.1%` (`+3.1` pp), `GRPO` `50.8% -> 54.7% -> 51.6%` (`+0.8` pp). Extending test horizon to $H = 7$ (`Figure 4`) widened `VEL`'s lead over `RetroAgent` to **`+60.4` pp**.
  - **`Sokoban`**: `VEL` **`39.8% -> 47.7% -> 55.5%` (`+15.7` pp)** vs. `LaMer` `35.9% -> 46.9% -> 51.6%` (`+15.7` pp, **`+3.9` pp higher `p@3`**) and `GiGPO` `39.1% -> 42.6% -> 44.1%` (`+5.0` pp).
  - **`WebShop`**: `VEL` **`70.3% -> 87.5% -> 94.5%` (`+24.2` pp)** vs. `LaMer` `64.8% -> 84.4% -> 89.1%` (`+24.3` pp, **`+5.4` pp higher `p@3`**) and `RetroAgent` `64.1% -> 74.2% -> 77.3%` (`+13.2` pp).
  - **`ScienceWorld`**: `VEL` **`55.5% -> 72.7% -> 76.6%` (`+21.1` pp)** vs. `LaMer` `49.2% -> 65.6% -> 68.8%` (`+19.6` pp, **`+7.8` pp higher `p@3`**) and `RetroAgent` `46.9% -> 54.7% -> 56.2%` (`+9.3` pp).
  - Across all `4` environments, `VEL` achieved **`49.3%` mean relative `p@1 -> p@3` gain** (vs. `42.1%` `LaMer`, `20.4%` `RetroAgent`).
- **Zero-Shot OOD & Beyond-Training-Horizon Transfer (`MineSweeper -> ALFWorld`, `Table 2`)**:
  - Without any `ALFWorld` fine-tuning, the `MineSweeper`-trained `VEL` checkpoint scaled monotonically across **`N = 5` same-task attempts** (beyond its $N = 3$ training horizon): **`14.3% -> 27.9% -> 35.7% -> 43.6% -> 47.9%` (`+33.6` pp total; `+12.2` pp from `p@3 -> p@5`)** vs. `GRPO` `11.4% -> 39.3%` (`+27.9` pp) and `RetroAgent` `13.6% -> 35.0%` (`+21.4` pp).
  - On **cross-task sequential transfer** (`6` `ALFWorld` categories $\times$ `13` distinct task instances sharing an accumulating experience stream), `VEL` reached **`37.18%`** vs. `GRPO` `29.49%` (**`+7.69` pp**) and `RetroAgent` `26.92%` (**`+10.26` pp**).

---

## Environment Caveats

- **Resettable vs. irreversible live environments**: Same-task `VEL` ($x$ retried from $s_0(x)$) assumes episodes can reset cleanly (`sandboxes`, `simulators`, `read-only search/shopping`, `transactional DB rollbacks`). For non-resettable production tasks, train offline in resettable sandboxes and deploy the **cross-task sequential mode** (`Step 1.3` literal-stripped remarks carried across distinct live tasks).
- **Subgroup shrinkage at deep training horizons $N$**: Because solved trials terminate early (`Step 1.2`), $|\mathcal{G}_n(x)|$ shrinks as $n$ increases. Keep training horizon compact (`N = 3`, $G = 8$) so `0 -> 1` and `1 -> 2` maintain healthy non-degenerate subgroups; the learned Markovian `<remark>` operator generalizes zero-shot to longer horizons ($N = 5–7$) at inference time (`Table 2`, `Figure 4`).
- **Peak-score vs. final-step UI discrepancy (`ScienceWorld`)**: In environments where late exploratory actions can lower the displayed step score (`Appendix B.1` vs. `Appendix D.4`), compute `VAS` from **peak verified progress** ($\max_t s_t^n$) so valid intermediate discoveries are not penalized, or surface both `{peak_score}` and `{final_score}` in the distillation prompt.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom / Quantitative Cost | Mitigation |
|:-------------|:----------------------------|:-----------|
| **Cross-Transition Advantage Pooling** | Normalizing `EGAR` jointly across $n = 0$ and $n = 1$ collapses `MineSweeper` `p@3` by **`-34.4` pp (`88.3% -> 53.9%`)** (`Table 3`). | Compute $\mu_{\mathrm{EGAR}}^n, \sigma_{\mathrm{EGAR}}^n$ strictly within each active transition subgroup $\mathcal{G}_n(x)$. |
| **Full-Trajectory Context Pollution** | Passing raw prior trajectories $\tau^{n-1}$ alongside or instead of `<remark>` drops `p@3` by **`-20.3` pp (`88.3% -> 68.0%`)** (`Table 6`). | Enforce an **experience-only bottleneck**: discard $\tau^{n-1}$ after generating $e^{n-1}$. |
| **Undifferenced or Binary Experience Rewards** | Using $v^{n+1}$ alone (`72.7%`, **`-15.6` pp**) or binary $R(\tau^{n+1}) - R(\tau^n)$ (`73.4%`, **`-14.9` pp**) stalls distillation learning (`Table 3`). | Use dense deterministic `VAS` differences $r_{\mathrm{EGAR}}^n = v^{n+1} - v^n \in [-1, 1]$. |
| **Deadlock Over-Crediting in Distance `VAS`** | Assigning partial shortest-path credit when a box/state is irreversibly deadlocked rewards faster self-trapping. | Run deterministic deadlock/unsolvability checks in $\mathcal{V}(x, \tau^n)$ and clamp deadlocked states to $d_{\mathrm{end}}^n = d_0$ (`0` progress). |
| **Cross-Task Instance-Literal Leakage** | Same-task remarks naming `cabinet 4` or `(row 2, col 5)` mislead subsequent distinct tasks $x'$. | Switch to the literal-stripping cross-task distillation prompt (`Appendix D.5.1`) and regex-audit cross-task remarks for instance IDs. |

---

## Cross-References

- **Related Skills**:
  - [`execution-grounded-advantage-reweighting`](../execution-grounded-advantage-reweighting/SKILL.md) (`EGPO`, `arXiv:2612.12533`) — Multiplicative *within-episode* step credit redistribution for single-attempt multi-API `GRPO` (`VEL` instead assigns binary rewards to play tokens and dense deterministic progress deltas across *inter-episode* `<remark>` transitions).
  - [`role-calibrated-correction-skill-distillation`](../role-calibrated-correction-skill-distillation/SKILL.md) (`SC2SE`, `arXiv:2612.03069`) — Weight-free test-time skill-library evolution from programmatic claim verification (`>= 32`-call math budgets).
  - [`markovian-refinement-test-time-scaling`](../markovian-refinement-test-time-scaling/SKILL.md) (`TT-RSI`, `arXiv:2611.30965`) — Verifier-free neutral full-derivation Markovian carryover (`In-Context`/`In-Weight RSI`) when no deterministic `VAS` exists.
  - [`process-supervised-prompt-optimizer-training`](../process-supervised-prompt-optimizer-training/SKILL.md) (`ProPO`, `arXiv:2612.18356`) — Judge-supervised additive 3D `GRPO` for training prompt-rewriting policies when deterministic state progress is unavailable.
  - [`frontiersd-error-frontier-self-distillation`](../../research-briefs/frontiersd-error-frontier-self-distillation.md) (`arXiv:2611.40408`) — Hindsight `OPSD` localized to within-episode error frontiers (eliminating test-time guidance, whereas `VEL` trains explicit test-time cross-episode self-distillation).
- **Related Rules & Specs**:
  - [`recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Warm-start unfamiliar tool-ecosystem RL with compositional SFT and reweight group outcome advantages multiplicatively by within-group reference rarity"`, `"DO: Scale unlabeled inference-time compute via neutral full-solution Markovian refinement and adjacent-pair distillation rather than consensus pseudo-labeling"`, and `"DO: Pass every self-modification through one acceptance gate"`.
  - [`skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Calibrate correction-distilled skills to the solver role both before and after library merging while keeping stepwise verifiers skill-blind"`.
  - [`self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Multi-episode RL credit assignment and acceptance gating.

---

## Sources

- **Primary Paper**: Zhengzhou Cai, Yuxin Chen, Siyue Hao, Ziang Ye, Zihan Wang, Zhiyuan Yao, Fan Wu, Qi Gu, Xiang Wang, An Zhang, *VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents*, `arXiv:2612.18128v1` (December 2026).
- **Praxis Source ID**: `src:2612-18128v1`
