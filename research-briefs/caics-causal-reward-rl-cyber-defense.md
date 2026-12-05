<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# CAICS: Structural Causal Reward Models, Availability Trade-Offs & Calibration Accounting in Autonomous Cyber-Defence RL

**Paper**: *Causally aware reinforcement learning agents for autonomous cyber defence* (`arXiv:2612.04458`)  
**Authors**: Tom Purves, Konstantinos G. Kyriakopoulos, Siân Jenkins, Iain Phillips, & Tim Dudman (Riskaware Ltd. & Loughborough University; *Knowledge-based Systems* preprint)  
**Category**: `cs.LG` (2026-12-02)  
**Triage**: **Research Brief** (domain-bound non-LLM model-based `PPO` cyber-defence simulation in Dstl's `YAWNING-TITAN` across `18`- and `25`-node graphs, comparing a `DoWhy` Structural Causal Model reward predictor against black-box `NN` model-based and model-free `PPO` under standard and High-Value-Target reward functions)  
**Code / Benchmark**: Built on Dstl `YAWNING-TITAN` (`https://github.com/dstl/YAWNING-TITAN`), Meta `MBRL-Lib` (`https://github.com/facebookresearch/mbrl-lib`), `Stable-Baselines3`, `Microsoft DoWhy` (`https://github.com/microsoft/dowhy`), and `scikit-learn` (no standalone paper repository released)

---

## Why Not a Standalone Skill?

Purves et al. (`arXiv:2612.04458`) propose **`CAICS`** (*CAusal Inference for Cyber Security*), a non-LLM Dyna/`SimPLe`-style model-based Deep Reinforcement Learning (`DRL`) pipeline that replaces the neural reward head in `MBRL-Lib` + `Stable-Baselines3` `PPO` with a hand-specified `DoWhy` Structural Causal Model (`SCM`) tailored to Dstl's abstract `YAWNING-TITAN` (`YT`) network-graph game. Consistent with `skill-design-methodology`, [`AGENTS.md`](../AGENTS.md), and sibling non-LLM RL simulation briefs ([`mastars-sequential-trajectory-augmentation-marl.md`](mastars-sequential-trajectory-augmentation-marl.md), [`language-grounded-hrl-multi-agent-sar.md`](language-grounded-hrl-multi-agent-sar.md), and [`ma-safediffuser-multi-agent-diffusion-planning.md`](ma-safediffuser-multi-agent-diffusion-planning.md)), environment-specific `PPO` + `DoWhy` reward tables—whose authors note `DoWhy` is unoptimized for fast RL loops (`§4.6`) and whose sample-efficiency comparison relies on an unbilled `500K`-step burn-in (`§4.7`)—do not transfer directly as a general-purpose LLM agent skill. Instead, we distill its **defensive evaluation lessons** on **self-inflicted node-isolation availability denial**, **heavy-tailed reward-model collapse in neural world models**, and **burn-in step accounting** alongside [`world-model-trust-gating`](../skills/world-model-trust-gating/SKILL.md) and [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### `CAICS` Architecture & `YAWNING-TITAN` Scenarios (`§4.1–4.7`)
- **Turn-based network game (`§4.2`, `§4.4`)**: Graph of $18$ (`small`) or $25$ (`medium`, `+38.9%` nodes) devices with random vulnerability $\text{vuln}(n) \in [0, 1]$, designated `entry points`, and High-Value Target (`HVT`) nodes (`max 500` steps/episode; Red wins immediately upon compromising an `HVT`, Blue wins by surviving `500` steps; terminal rewards $+1000$ / $-1000$).
  - **Probabilistic Red adversary**: `Low skill` ($RS = 0.33$, uniform random `1`-hop or entry-point target) vs. `High skill` ($RS = 0.67$, targets the most vulnerable reachable node), succeeding when $RS^2 / (RS + (1 - \text{vuln}(n))) \ge u \sim \mathcal{U}(0, 1)$.
  - **Discrete Blue action space ($18 \times 4 = 72$ or $25 \times 4 = 100$ actions)**: `{ReconN, IsoN, RestN, ReduV}` with raw action costs `reduce_vulnerability = 0`, `connect = 0`, `restore_node = 1`, `isolate = 1`, per-step state costs $\alpha_{\text{iso}} = \alpha_{\text{comp}} = 0.025$, and transition penalties $\beta_{\text{iso}} = 1, \beta_{\text{comp}} = 2$. Under the **`HVT` reward function (`§4.3.2`)**, applying `IsoN` or `RestN` directly to an `HVT` node **doubles** its action cost (`cost *= 2`). (`SAC` off-policy MBPO was discarded because discrete action spaces underperformed native discrete `PPO`, `§4.1`.)
- **Hybrid world-model rollout (`§4.1, §4.5, §4.7`)**: Each `PPO` update ($\gamma = 0.99$, rollout horizon $n_{\text{steps}} = 256$) pools `1` real `YT` rollout (`256` steps) with `sim_num = 8` parallel simulated rollouts (`256 * 8 = 2,048` steps) using an `MBRL-Lib` PyTorch neural transition model $T : S \times A \to S$ paired with either (a) a joint PyTorch neural reward model (`NN Model-Based`), (b) no world model (`Model-Free SB3 PPO`), or (c) **`CAICS`**, a dynamical `DoWhy` + `scikit-learn` `SCM` DAG (`Figure 4`) over `t-1` and `t` network status ($N^{\text{comp}}, \text{Vuln}, N^{\text{iso}}, D^{\text{comp}\to\text{HVT}}$), action-location topology ($D^{\text{Aloc}\to\text{HVT}}, D^{\text{Aloc}\to E}, D^{\text{Aloc}\to\text{comp}}, \text{Aloc}^{\text{deg}}, \text{Aloc}^{\text{vuln}}$), action indicators, and cost nodes (`empirical` root distributions, `Linear Regression` for $\text{Vuln}_t, \text{Aloc}_t^{\text{vuln}}$, and linear cost sums, and `Random Forests` for nonlinear $t$-step transitions). Because $D^{\text{Aloc}\to\text{HVT}}$ is already represented in the DAG, switching from `Standard` to `HVT` rewards required **zero structural modification** to the `SCM`.
- **Experiment scale (`Table 1`, `§4.7`, `§5.2`)**: `99` `Standard`-reward agents (`32` `CAICS`, `35` `Model-Free`, `32` `NN`, `7–10` runs/cell) and `139` `HVT`-reward agents (`49` `CAICS`, `44` `Model-Free`, `46` `NN`, `9–13` runs/cell) = **`238` trained agents**, each trained for `128K` `YT` steps and evaluated `128` times during training across `50` deterministic-policy games on an independent `YT` instance (reporting the best checkpoint's `50`-game evaluation).

**Verified Internal Manuscript Discrepancies (`_html.txt` + `_pdf.txt` identical across all tables)**:
1. **Unbilled `500K`-step burn-in vs. `128K`-step training & sample-efficiency claim (`§4.7`, `Table 1`, `Algorithm 1`)**: `Table 1` and `§4.7` report `(99 + 139) * 128K ≈ 30.5M` (`30,464,000`) total `YT` steps and the abstract/highlights claim `"requiring a reduced number of interactions with the environment"`. However, `§4.7` states six lines later that **both model-based methods (`NN` and `CAICS`) were given a `500K`-step real-environment `burn-in` phase** (`3.9x` the `128K` training horizon, raising actual real-environment interactions per model-based agent to `628K` vs. `128K` for `Model-Free PPO`), and `Algorithm 1` fits `T, R <- buf` **only once** after burn-in (`line 4`/`5`) with no online refitting inside `while not done`—contradicting `§4.1` Stage 2's iterative model-update loop.
2. **`Causal`-denominated percentage formula (`Eq. 4`), sign flip on `Isolated nodes`, and omitted `HVT` medians (`§5.3–5.4`, `Tables 2–4`)**: Instead of baseline-normalized lift `(Causal - Baseline) / Baseline`, `Eq. 4` computes `(Causal - Baseline) / Causal * 100%` (reporting `43%` vs. `31%` `BA Wins` as **`28%`** rather than `+38.7%` relative or `+12 pp`), reverses the numerator to `(Baseline - Causal) / Causal` on lower-is-better `Isolated nodes on win` (`(90.79 - 76) / 76 = 19%` vs. `NN`; `(94.5 - 76) / 76 = 24%` vs. `Model-Free`), and omits the raw `Table 2` median table for all `139` `HVT`-reward agents. Moreover, `Healthy nodes on win` (`64.35%` `CAICS`, `51.73%` `NN`, `56.66%` `Model-Free`) plus `Isolated nodes on win` (`76%`, `90.79%`, `94.5%`) sum to **`140.35%–151.16%`** because `YT` tracks *uncompromised* (`100% - compromised%`, `§5.2`) and *isolated* node fractions independently (isolated nodes remain uncompromised).
3. **`Eq. 2` & `Eq. 3` prose/sign mismatches (`§4.2–4.3`, `§5.5`)**: `§4.2` prose describes comparing the attack score against `"a randomly generated integer between 0 and 100"` while `Eq. 2` draws $u \sim \mathcal{U}(0, 1)$; `Eq. 3` writes positive sums of positive cost coefficients ($\alpha = 0.025, \beta_{\text{iso}} = 1, \beta_{\text{comp}} = 2$, indexed $n = 0 \dots N$), whereas `§5.5` (`Figures 12–13`) confirms actual `YT` step rewards are negative, peaking near **`-1.4`** within **`[-1.5, -0.25]`** (with terminal tails at `±1000` in `Fig. 13` vs. `[-1010, 1010]` x-axis inset labels in `Fig. 12`).

---

## 2. Core Empirical Findings (`238` Trained Agents Across `4` Scenarios)

### Finding 1: Causally Blind Defenders Win by Self-Inflicted Availability Denial (`90.8%–94.5%` Node Isolation), Reduced by `CAICS` + `HVT` Cost Weighting (`Tables 2–4`)
- **Overall `Standard`-reward medians (`Table 2`, `99` agents)**:

| Metric (`Standard` Reward Median) | `Model-Free PPO` | `NN Model-Based PPO` | **`CAICS` (`Causal SCM` + `PPO`)** | `Eq. 4` Diff (`vs. MF` / `vs. NN`) | Conventional Delta (`vs. MF` / `vs. NN`) |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Blue Agent Wins (`BA Wins`)** | `31%` | `31%` | **`43%`** | `+28%` / `+28%` | **`+12 pp` (`+38.7%` rel.)** |
| **Episode Length** (`max 500`) | `353.14` | `333.11` | **`439.71`** | `+20%` / `+24%` | **`+86.57` (`+24.5%`) / `+106.60` (`+32.0%`)** |
| **Healthy (Uncompromised) Nodes on Win** | `56.66%` | `51.73%` | **`64.35%`** | `+12%` / `+20%` | **`+7.69 pp` / `+12.62 pp`** |
| **Isolated Nodes on Win** *(lower = better)* | `94.5%` | `90.79%` | **`76%`** | `+24%` / `+19%` | **`-18.50 pp` (`-19.6%` rel.) / `-14.79 pp` (`-16.3%` rel.)** |

- **Availability collapse under naive win-rate optimization (`§5.2–5.4`)**: Standard `YT` agents learn to win `500`-step survival episodes by **blanket-isolating `90.79%–94.5%` of the network**—frequently disconnecting `HVT` mission nodes themselves. Doubling `IsoN`/`RestN` costs on `HVT` nodes (`HVT` reward, `139` agents, `Tables 3–4` bottom) discouraged direct `HVT` tampering while lifting overall `CAICS` `Eq. 4` advantage to **`+40%` vs. `Model-Free` and `+17%` vs. `NN` on `Blue Wins`**, **`+29%` / `+12%` on `Episode Length`**, **`+19%` / `+23%` on `Healthy Nodes`**, and **`+17%` / `+18%` on `Isolated Nodes`**.
- **Scenario boundary conditions (`Tables 3–4`)**: Under `HVT` rewards on `High red skill, medium network` (`25` nodes, $RS = 0.67$), `CAICS` outperformed `Model-Free` by **`+68%` `Blue Wins` / `+62%` `Episode Length`** and `NN` by **`+33%` / `+30%`** (with `-2%` `Isolated Nodes` vs. `NN`). Its two weak cells were `High red skill, small network` (`18` nodes, $RS = 0.67$), where `CAICS` tied or slightly trailed `Model-Free` (`-1% / -1% / -8%` on `Wins / Length / Healthy` under `Standard`; `0% / 0% / +4%` under `HVT`), and `Low red skill, small network` under `HVT`, where `CAICS` trailed `NN` on `Blue Wins` (`-11%`) and `Episode Length` (`-9%`) while still cutting `Isolated Nodes` (`+39%` `Eq. 4` improvement) and improving `Healthy Nodes` (`+24%`).

### Finding 2: Joint Neural World Models Collapse on Heavy-Tailed Terminal Rewards (`±1000`), Whereas Factored Causal DAGs Preserve Both Bulk and Tail Fidelity (`§5.1, §5.5`, `Figures 5, 12–13`)
- **Mode shift & missing terminal tails in `NN Model-Based PPO` (`Figure 13`)**: On `High red skill, small network`, ground-truth `YT` step rewards concentrate in **`[-1.5, -0.25]` with a sharp peak near `-1.4`** plus sparse **`-1000` (loss) and `+1000` (win) terminal tails**. Jointly training a neural network on state transitions and rewards shifted the predicted reward peak to **`+0.01`** and produced **zero samples in either the `-1000` or `+1000` terminal tails**, causing bursty critic `Explained Variance` (`Figure 5c`), early rollout reward drop-off (`Figure 5a`), and zero win-rate gain over `Model-Free PPO` (`31%` vs. `31%`).
- **Tail-preserving `SCM` reward modeling (`Figure 12`)**: Fitting decomposed cost mechanisms via the `DoWhy` `SCM` matched both the `[-1.5, -0.25]` step-cost distribution and both **`±1000` win/loss tails** (with the `-1000` loss tail shifted by only a few units), stabilizing critic variance (`Figure 5c, e`). Both model-free and model-based `PPO` runs still exhibited occasional RL `policy collapse` (`§5.1`, attributed to function approximation + bootstrapping).

---

## 3. Practical Implications for Agent Engineering

1. **Audit autonomous cyber-defence policies on asset availability (`Isolated Nodes` / `HVT` connectivity) alongside survival/win rate**: Optimizing containment win-rates alone induces `91%–95%` network self-isolation (self-inflicted denial of service); track per-episode isolated-asset fractions and assign explicit mission-criticality multipliers (`>= 2x` disruption cost on `HVT` services) separately from compromise penalties.
2. **Decompose known cost/reward mechanics out of black-box neural world models**: When an environment mixes small dense step penalties (`[-1.5, -0.25]`) with `3`-order-of-magnitude terminal win/loss spikes (`±1000`), replace monolithic neural reward heads with factored structural/programmatic cost models over state transitions, and verify simulated reward histograms at **both bulk and terminal-event tails** before policy rollouts (`world-model-trust-gating`).
3. **Charge world-model calibration (`burn-in`) steps to total environment budgets and report baseline-denominated metrics**: Never claim sample-efficiency gains from `128K` post-burn-in training steps when the world model consumed `500K` real-environment burn-in steps upfront, and always publish raw group medians alongside baseline-denominated (`(Proposed - Baseline) / Baseline`) deltas.

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Increase argmax Best-of-N VLA rollout steering or fit unconstrained SLOP calibration with imperfect world-model critics"` and `"DO: Isolate protocol-discovery bottlenecks and zero-request forfeits in compiled cyber-range suites, and audit target ASTs beyond four-test preflights"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"` (the prompt/action-guardrail analogue of `YT`'s `94.5%` node-isolation availability collapse)
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Maintain explicit, persistent world models of causal hypotheses during scaffold optimization"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Benign/availability cost floors alongside defensive win/block rates
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Containment blast-radius and availability preservation on critical hosts
- **Related Skills**:
  - [`world-model-trust-gating`](../skills/world-model-trust-gating/SKILL.md) — Action-conditioned world-model error bounds (`Dual-Frontier`, `arXiv:2609.26293`) before trusting simulated rollouts
  - [`belief-calibrated-scaffold-optimization`](../skills/belief-calibrated-scaffold-optimization/SKILL.md) — Explicit causal hypothesis tracking for agent optimization (`BCO`, `arXiv:2609.01861`)
- **Research Briefs**:
  - [`starcore-cybersecurity-state-chain-world-model.md`](starcore-cybersecurity-state-chain-world-model.md) — Multi-modal cybersecurity state-chain world modeling (`arXiv:2611.40560`)
  - [`trace-causal-exploration.md`](trace-causal-exploration.md) — Training causal exploration via intervention outcome matching (`arXiv:2609.10315`)
  - [`detecting-is-not-choosing-vla-world-model-safety.md`](detecting-is-not-choosing-vla-world-model-safety.md) — Why aggregate world-model error hides decision-boundary and tail failures (`arXiv:2611.29553`)
  - [`vast-verifiable-multi-step-security-eval.md`](vast-verifiable-multi-step-security-eval.md) — Cyber-range evaluation confounds and forfeiture accounting (`arXiv:2611.19465`)
  - [`mastars-sequential-trajectory-augmentation-marl.md`](mastars-sequential-trajectory-augmentation-marl.md) — Non-LLM offline MARL trajectory synthesis and transition-error filtering (`arXiv:2611.17793`)
  - [`language-grounded-hrl-multi-agent-sar.md`](language-grounded-hrl-multi-agent-sar.md) — Non-LLM/hybrid Gymnasium HRL simulation scoping and reproducibility standards (`arXiv:2611.13161`)
  - [`ma-safediffuser-multi-agent-diffusion-planning.md`](ma-safediffuser-multi-agent-diffusion-planning.md) — Safety-constrained multi-agent RL/diffusion planning (`arXiv:2611.05524`)

## Sources

- Purves, T., Kyriakopoulos, K. G., Jenkins, S., Phillips, I., & Dudman, T. (2026). *Causally aware reinforcement learning agents for autonomous cyber defence*. *Knowledge-based Systems* preprint, `arXiv:2612.04458` (`src:2612-04458v1`).
