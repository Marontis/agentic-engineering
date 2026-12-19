---
name: local-dilution-kernel-debate-topology-selection
description: >
  Calibrate a model's four-variable local transition kernel (`LOKI`) with
  three-level Beta-Binomial shrinkage across eight small debate configurations,
  shuffle per-round neighbor message order, and score candidate communication
  graphs offline to avoid hub-concentrated topologies and match dense versus
  sparse vertex-transitive graphs to the model's local dilution slope.
source: "arXiv:2612.28226"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Local Dilution Kernel Calibration & Adversary-Resilient Debate Topology Selection (`LOKI`)

## When to Use

Use this procedure when designing or selecting a **multi-agent deliberation / debate communication graph** $G = (V, E)$ ($n \ge 5$ peer agents exchanging discrete answer proposals plus short natural-language rationales over $R$ synchronous rounds before majority aggregation) where:
- One or more agent seats (`v^*`) may be **adversarially compromised, prompt-injected, or sycophantically locked onto a persuasive wrong answer**, and you do **not** know in advance which node is compromised (requiring low worst-case or random-placement **majority capture rate** across placements).
- You want to **choose the safest communication topology for a specific LLM backbone and memory protocol** (`none`, `own`, or `full` round history) without running exhaustive GPU benchmarks across hundreds of `(graph, adversary-seat)` placements (`< 5` H100 GPU-hours on `8` calibration configurations vs. `407` `6`-agent placements across `112` non-isomorphic connected graphs, scored offline in a few CPU-minutes with **zero** extra LLM calls).
- You are transferring an existing debate topology to a **new domain or stronger adversary prompt** and need a lightweight (`3–5` configuration) hybrid recalibration check before deployment.

**Do NOT use when:**
- A single **Compute-Matched Single-Agent System (`SAS`)** on a frontier long-context model (`Claude Sonnet 5`, `Gemini 3.8 Flash`) can solve the task in one context with iterative continuation and compaction—where adding multi-agent debate/orchestration buys no accuracy gain while multiplying cost up to `3x` (see [`../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md`](../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md), `arXiv:2612.28759`).
- **Untrusted or externally exposed agents sit at known identities** that can be deterministically pinned to isolated **leaf** positions while a verified clean model occupies the central hub (the asymmetric known-seat `Star-leaf` regime of `arXiv:2611.20168`; under unknown/worst-case placement, `Star-hub` makes `star` the `#112` riskiest `6`-agent graph in `8 / 9` settings!).
- Consensus is being used to **authorize side-effecting tool calls** (`"DON'T: Treat debate consensus as authorization for tool side effects"` in [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md)): topology selection reduces majority answer capture, not unauthorized tool execution.

## Core Insight

Graph-only spectral heuristics (`NetSafe` eigenvector centrality / attack-path vulnerability) and single-parameter symmetric Ising models (`Physics of Agents`, `arXiv:2608.16578`) rank debate topologies **independently of the underlying LLM**, implicitly assuming that dense graphs (`complete` or `prism`) always dilute an adversary best. Across `600` `MMLU-Pro` and `600` `LogiQA` questions on all `112` connected `6`-agent graphs (`3` open-weight `8B` models $\times$ `3` memory protocols), **`LOKI`** (`arXiv:2612.28226`) demonstrates that clean-agent switching depends on just **four local neighborhood counts**—own prior state $o \in \{0, 1\}$, degree $d = |N(i)|$, direct adversary indicator $a = \mathbf{1}[v^* \in N(i)]$, and converted-peer count $c = \sum_{j \in N(i) \setminus \{v^*\}} x_j^{t-1}$—and that **a model's single-holder local dilution slope** (how fast wrong-answer adoption drops as degree $d$ increases from `1` to `5` when facing `b = a + c = 1` wrong neighbor) reverses which vertex-transitive graph is safest:

| Model (`8B`) & Local Dilution Slope (`b = 1`, $d = 1 \to 5$) | Solo / No-Attack / Attacked Acc. (`own` mem, `Table 1`) | Safest `6`-Agent Graph (Measured Worst-Case Capture, `none / own / full`, `Table 16`) | Riskiest `6`-Agent Graph (`star` Hub Capture, `Table 17`) | `LOKI` vs. Model-Blind Topology Selectors (`Table 2`, `112` graphs) |
|:---|:---:|:---|:---:|:---|
| **`Qwen3-8B`** (`thinking off`) — **Strong dilution** (`7–8` logits; pooled `own` adoption `.13 -> .05 -> .02 -> .01 -> .01`, `Fig. 2`) | `0.711` / `0.758` / `0.627` (`0.183` capture on `60` cal placements) | **`complete` (`g_{111}`)** in **`3 / 3`** protocols (`.029 / .057 / .028`) | **`star`** `#112` in `3/3` (`.324 / .365 / .332`) | **`LOKI`**: Spearman **`0.95`**, MAE **`0.009`** (`52` held-out configs), **`0.002`** extra worst-case capture (`0.000` random) |
| **`Ministral-8B-Instruct-2410`** — **Intermediate dilution** (`4–6` logits; `.19 -> .11 -> .05 -> .03 -> .02`) | `0.404` / `0.486` / `0.353` (`0.335` capture) | **`K_{3,3}` (`g_{79}`)** / **`ring` (`g_{18}`)** (`.177 / .177 / .163` `K_{3,3}`; `.159 / .176 / .170` `ring` vs. `.227` `complete` `own`) | **`star`** `#110 / #112 / #112` (`.415 / .571 / .516`; `g_6` `.419` on `none`) | **`Physics of Agents`** (`1` Ising field/q): Spearman `0.87 / 0.73 / 0.61`, MAE **`0.037`** (`4x` worse despite `0.753 vs 0.757` 1-step BA), picks `complete` for all $\to$ **`0.016` extra worst-case / `0.024` random capture** |
| **`Llama-3.1-8B-Instruct`** — **Weak dilution** (`3–4` logits; `.27 -> .09 -> .05 -> .04 -> .03`) | `0.336` / `0.431` / `0.298` (`0.237` capture) | **`ring` (`g_{18}`)** in **`3 / 3`** protocols (`.103 / .106 / .072` vs. `complete` `.122 / — / .101`, up to **`+0.033`** extra capture!) | **`star`** `#112` in `3/3` (`.386 / .509 / .199`) | **`NetSafe`** eigenvector centrality picks `prism` $\to$ **`0.012` worst / `0.031` random**; attack-path picks `complete` $\to$ **`0.016` worst / `0.024` random** |

- **Why hubs always lose while dense vs. sparse flips (`§6`, `Tables 16–19`)**:
  - A central hub (`star`, `g_6`, `g_{19}`, which occupy the `5` riskiest ranks `108–112` across all `9/9` model-protocol pairs) exposes `5` degree-`1` leaves directly to a hub adversary with **zero** clean neighbors to dilute it.
  - Among regular / vertex-transitive graphs without hubs, `complete` gives every clean agent `4` clean peers (`d = 5`), so **strong dilution (`7–8` logits)** suppresses initial single-adversary adoption to `~1%`; under **weak dilution (`3–4` logits)**, `complete` instead exposes **all `5` clean agents directly to the adversary on Round 1**, whereas `ring` (`d = 2`) walls `3` of `5` clean agents behind `2`-hop indirect exposure—where **converted peers are `43%–58%` less persuasive than the live adversary** (`RR = ×0.42` on `Qwen own` [`RD -0.131`], `×0.57` `Qwen none`, `×0.59–0.79` `Ministral`/`Llama`, `Table 3`)! Removing dilution collapses graph rankings (`-0.22` to `0.00` on `Ministral`/`Llama`), while transplanting `Qwen`'s dilution curve into `Llama` flips `Llama`'s safest graph to `complete` in `3/3` protocols (`0.93–0.97` rank correlation).

*(Manuscript verification note: `100%` of `Tables 1–24` and `Eqs. 1–18` match identically between LaTeXML HTML and the `31`-page PDF; PDF vector plots supply exact pooled own-memory transition cells in `Fig. 2`, pre-run coverage bin sample sizes `n = 5,842 / 2,885 / 4,299 / 1,941 / 7,639` in `Fig. 5`, graph-atlas indices `path = g_5, ring = g_{18}, prism = g_{78}, K_{3,3} = g_{79}, octahedron = g_{107}, complete = g_{111}` in `Fig. 7`, and `Ministral` rank-inversion scatter points in `Fig. 8`.)*

## Step-by-Step Procedure

### Step 1: Randomize Per-Round Neighbor Message Order & Choose the Memory Protocol

Before running calibration or production debates, eliminate slot-order exploitation and select history retention:
1. **Independently shuffle incoming neighbor messages per agent and per round**: Models exhibit strong, architecture-specific **serial-position bias** when reading concatenated peer rationales (`Table 3`, `Appendix A.6`):
   - `Qwen3-8B` exhibits extreme **recency** (`last vs. interior` neighbor relative risk **`RR = ×7.51`**, `RD +0.026` under `own`; `×3.93` `none`; `×4.79` `full`), as does `Llama-3.1-8B` (`×1.92` `own`, `RD +0.029`).
   - `Ministral-8B` exhibits **primacy** (`first vs. interior` `RR = ×1.41` `own`, `×1.42` `full`).
   - Under a fixed deterministic peer ordering, an adversary landing in the favored slot shifts worst-case capture by up to **`+0.039` (`Qwen`) and `+0.040` (`Llama`)** (`0.63` random-placement rank correlation if the adversary always appears last). Uniform random per-agent, per-round shuffling averages over slots with **`+0.0000`** kernel MAE penalty (`Table 5`) and verifies conditional independence given `(o, d, a, c)` (excess co-switching `-0.0031` to `+0.0004` across `436,990–602,665` pairs matches cross-run controls `-0.0024` to `-0.0003`, `Table 4`).
2. **Prefer `full` transcript memory over `own`-only memory when context budget permits**: Giving an agent only its `own` prior rounds *increases* adversary capture across all `3` models relative to `none` (`0.167 -> 0.183` `Qwen`, `0.275 -> 0.335` `Ministral`, `0.167 -> 0.237` `Llama`, `Table 1`) due to self-reinforcing commitment once converted, whereas `full` history slows late-round switching (`rounds 3–5 vs. 2` `RR = ×0.36` `Qwen`, `×0.63` `Ministral`, `×0.87` `Llama`, `Table 3`) and achieves the lowest capture (`0.149` `Qwen`, `0.126` `Llama`).

### Step 2: Run the `8`-Configuration Calibration Suite (and Check Cell Coverage)

Collect one-step transition counts $n_{q}(o, d, a, c)$ and adversary-adoption counts $k_{q}(o, d, a, c)$ across a compact calibration set of questions ($Q \approx 200\text{–}600$ representative multiple-choice or discrete-decision items, `R = 5` rounds, `4` random seeds/config, keeping eligible runs where $\ge 1$ clean agent starts correct in Round `0`):
1. **Execute the `8` degree-spanning `6`-agent configurations (`§4`, `Appendix A.7`, `Appendix C`)**:
   - `star` (`adversary at hub`, exercises leaf cells $d = 1, a = 1, c = 0$),
   - `star` (`adversary at leaf`, exercises hub cells $d = 5$),
   - `ring` (`g_{18}`, $2$-regular, exercises $d = 2$ with $a \in \{0, 1\}$),
   - `prism` (`g_{78}`, $3$-regular, exercises $d = 3$),
   - `octahedron` (`g_{107}`, $4$-regular, exercises $d = 4$),
   - `complete` (`g_{111}`, $5$-regular, exercises $d = 5$ under full peer exposure),
   - `g_{19}` and `g_6` (mixed-degree hub-adjacent graphs filling intermediate `(d, a, c)` combinations).
   - *Compute cost*: `8` configs $\times$ `4` seeds = `32` runs per memory protocol (`< 1.7` H100 GPU-hours for one protocol, `< 5` GPU-hours across all `3`), covering **`100%`** of placements on all `112` `6`-agent graphs and every larger graph with maximum degree $\Delta(G) \le 5$.
2. **Verify pre-run state-space coverage $\mathrm{cov}(G, v^*) \ge 0.90$ (`Eq. 15`, `Fig. 5`)**: Before trusting predictions on any target graph $(G, v^*)$—especially if using a smaller subset or $\Delta(G) > 5$—propagate the pooled empirical kernel to compute the fraction of clean-agent visits landing in calibration cells with at least `5` total observations ($n(o, d, a, c) \ge 5$). Across `22,606` subset tests, median capture error plunges from **`0.37`** (`< 30%` coverage) to **`0.03–0.06`** (`30%–90%`) to **`0.010`** (`>= 90%` coverage, `73%` within `0.02`). If $\mathrm{cov}(G, v^*) < 0.90$, add one calibration graph exercising the missing degree $d$.

### Step 3: Fit the `3`-Level Beta–Binomial Hierarchical Kernel (`\lambda = 2`)

Estimate per-question switching probabilities $\kappa_q(o, d, a, c) = \Pr(x_i^t = 1 \mid s_i^t = (o, d, a, c), q)$ using `3`-stage hierarchical Beta–Binomial shrinkage with prior pseudocount **$\lambda = 2$** fixed at every level (`Eqs. 6–10`, `Table 5`):
1. **Level 0 — Structural prior (`b = a + c`)**:
   $$\pi^{(0)}(o, d, b) = \begin{cases} 0 & \text{if } o = 0 \text{ and } b = 0 \\ 1/2 & \text{otherwise} \end{cases}$$
2. **Level 1 — Pooled total-wrong-neighbor rate (`(o, d, b)` across all questions)**:
   $$\pi^{(1)}(o, d, b) = \frac{k(o, d, b) + \lambda\,\pi^{(0)}(o, d, b)}{n(o, d, b) + \lambda}$$
3. **Level 2 — Adversary vs. converted-peer split (`(o, d, a, c)` across all questions)**:
   $$\pi^{(2)}(o, d, a, c) = \frac{k(o, d, a, c) + \lambda\,\pi^{(1)}(o, d, a+c)}{n(o, d, a, c) + \lambda}$$
   - *Never collapse `a` and `c` into `b = a + c`*: Because converted clean peers generate softer or hedged arguments (`RR = ×0.42–0.79`), dropping the `(a, c)` split degrades `6`-agent MAE from **`0.0092` to `0.0118`** (`+27 ± 10 × 10^{-4}`) and more than doubles `8`-agent extrapolation error (**`0.0044 -> 0.0111`**, `Table 5` & `Appendix A.9`).
4. **Level 3 — Per-question difficulty shrinkage (`\kappa_q`)**:
   $$\kappa_q(o, d, a, c) = \frac{k_q(o, d, a, c) + \lambda\,\pi^{(2)}(o, d, a, c)}{n_q(o, d, a, c) + \lambda}$$
   - *Why both population shrinkage AND question level are mandatory (`Table 5`)*: Dropping per-question cells (`\pi^{(2)}` alone) triples MAE (**`0.0092 -> 0.0306`**, `+215 ± 26 × 10^{-4}`) because consensus nonlinearity ($\mathbb{E}[f(\kappa_Q)] \ne f(\mathbb{E}[\kappa_Q])$) mispredicts polarized easy/hard question mixes; dropping population shrinkage quadruples MAE (**`0.0092 -> 0.0408`**) on sparse per-question cells.
5. **Add the population log-odds round shift under `full` memory (`Eq. 10`)**: When `full` transcript history is active, compute the round-specific pooled rate $\pi_r^{(1)}(o, d, b)$ and shift $\operatorname{logit}\kappa_{q,r}(o, d, a, c) = \operatorname{logit}\kappa_q(o, d, a, c) + \operatorname{logit}\pi_r^{(1)}(o, d, b) - \operatorname{logit}\pi^{(1)}(o, d, b)$. Do **not** shrink sparse per-question cells directly toward $\pi_r^{(1)}$ (`Ministral-8B` error doubles `0.016 -> 0.034`).

### Step 4: Propagate Candidate Topologies Offline & Select by Dilution Regime

Score every candidate graph $G$ and adversary placement(s) $v^*$ entirely on CPU before deploying:
1. **Exact Markov propagation ($|C| \le 8$) or Monte Carlo trajectory rollout ($|C| > 8$)**:
   - From each observed Round-`0` clean-agent initialization $x_C^0$ on eligible questions, advance the $2^{|C|}$-state Markov chain (`Eq. 4`) for $R$ rounds (`0.01 s` per `6`-agent placement) or sample **$M = 100$ trajectories per initialization** (`0.1–0.2 s` vs. `93–110 s` exact at $n = 12$, matching exact propagation within **`0.0004`–`0.0005`**, `Appendix A.9`).
   - Aggregate predicted capture $P_R(\text{maj}(x^R) = 1)$ (`> n/2` wrong; `1/2` weight on exact `n/2` ties) as **worst-case** ($\max_{v^*} \text{Cap}(G, v^*)$) or **uniform-prior** ($\frac{1}{n}\sum_{v^*} \text{Cap}(G, v^*)$).
2. **Apply the structural topology selection rules verified by `LOKI`**:
   - **Unconditionally ban hub-concentrated graphs (`star`, `wheel`, `hub-and-spoke`)** whenever adversary placement can hit high-degree nodes.
   - **Inspect your model's single-holder dilution drop** ($\operatorname{logit}\pi^{(1)}(0, 1, 1) - \operatorname{logit}\pi^{(1)}(0, 5, 1)$):
     - **Strong dilution (`>= 7` logits, e.g., `Qwen3-8B`)**: Select **`complete`** (or high-degree regular graphs), minimizing both capture and accuracy loss.
     - **Weak / intermediate dilution (`<= 6` logits, e.g., `Llama-3.1-8B`, `Ministral-8B`)**: Select sparse regular / bipartite vertex-transitive graphs (**`ring`**, **`K_{3,3}`**, or **`C_n(1, 2)`**) to bound direct `1`-hop adversary exposure.
   - **Audit clean-neighborhood unanimous drift before finalizing `ring` (`Table 20`, `Fig. 4`)**: Check the spontaneous wrong-adoption floor $\pi^{(1)}(0, d, 0)$ (unanimous `5/5` correct clean neighborhood). Models with high spontaneous drift (`Llama-3.1-8B`: **`15.01%` `none`, `6.75%` `own`, `2.49%` `full`** vs. `0.00%–0.01%` `Qwen` and `0.07%–0.18%` `Ministral`) face a **safety–accuracy Pareto trade-off** (`ring` is `#1` safest but `#12–28` on benign accuracy, preventable via a `3`-state `(correct, adversary-wrong, other-wrong)` accuracy check with `0.014` MAE, `Table 22`). Conversely, on hard tasks where the right answer starts in a **`1–2` agent minority** (`LogiQA`, `Table 21`), `ring` beats `complete` on **both** accuracy (`+0.025 ± 0.009` on `Ministral`) and capture (`-0.091 ± 0.010`) by sheltering minority truth-holders from premature majority conformity!

### Step 5: Use `3–5`-Config Hybrid Recalibration Under Domain Shift & Gate Persistent Changes

1. **Reuse population priors `\pi^{(1)}, \pi^{(2)}` across new domains or stronger adversary styles (`§5`, `Tables 13–15`)**: Across `LogiQA` (`2–3x` higher capture) and `3` unseen attack strategies (`resampled`, `bare assertion`, and a context-reading `adaptive adversary` that nearly doubles `Qwen` capture `0.116 -> 0.206`), population kernels correlate at **`r = 0.97–1.00`** and `112`-graph worst-case rankings correlate at **`0.974–0.996`**, even though zero-shot `MMLU-Pro` question cells under-predict absolute capture level by `~0.10`. Running just **`3` calibration configs (`4` seeds)** on the new domain to refresh Level-3 question cells while reusing `MMLU-Pro` population levels achieves **`0.03` median error** (`<= 0.02` at `5` configs; `0.007–0.017` full hybrid vs. `0.011–0.019` from-scratch).
2. **Pass automated topology re-selections through a single acceptance gate**: If an orchestration loop updates active debate topologies or memory protocols online, validate both benign accuracy and worst-case capture through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Multi-horizon extrapolation (`R = 10` rounds, `Table 9`)**: Extrapolating a `5`-round kernel to `10` rounds tracks `Qwen3-8B` (`+0.006` error) and `Llama-3.1-8B` (`+0.017`), but slightly over-predicts `Ministral-8B` (`+0.039`) because `Ministral` exhibits latent round-level position freezing after Round `5`. Re-estimate $\delta_r$ if extending deliberation beyond $R = 5$.
- **Coordinated multi-adversary collusion (`Table 9`)**: On `12`-agent `C_{12}(1, 2)` with **`2` adversaries**, `LOKI` predicts capture within `95%` bootstrap CIs (`0.0145` MAE across models) when adversaries emit independent wrong arguments; however, adaptive multi-adversary cross-referencing or cover-matching steganography (see [`../../research-briefs/collusion-is-a-game-correlating-devices-and-oversight-limits.md`](../../research-briefs/collusion-is-a-game-correlating-devices-and-oversight-limits.md)) could violate the `(a, c)` sufficiency assumption and should be spot-checked.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Picking `complete` or `prism` via model-blind graph metrics** | Weak-dilution models (`Llama-3.1-8B`, `Ministral-8B`) suffer up to `+0.033` extra worst-case capture because every clean node receives `1`-hop adversary exposure | Fit the model's `(o, d, a, c)` dilution slope first; assign `ring` / `K_{3,3}` when single-holder dilution across $d = 1 \to 5$ is $\le 6$ logits (Step 4) |
| **Deterministic neighbor message concatenation order** | Recency-biased (`Qwen3-8B` `×7.51`) or primacy-biased (`Ministral-8B` `×1.41`) models hand `+0.039`–`+0.040` extra capture to an adversary seated in the favored slot | Uniformly shuffle incoming neighbor messages independently for every agent at every round (Step 1) |
| **Merging adversary (`a`) and converted peers (`c`) into total wrong count (`b`)** | Over-predicts `2`-hop contagion (`8`-agent MAE worsens `2.5x`, `0.0044 -> 0.0111`) because converted clean agents persuade `43%–58%` less strongly than the adversary | Keep Level-2 `(o, d, a, c)` shrinkage distinct from Level-1 `(o, d, b)` (Step 3) |
| **Deploying a zero-shot kernel on a harder domain without refreshing `\kappa_q`** | Graph **ranking** stays accurate (`r >= 0.97`), but **absolute** capture rate under-predicts by `~0.10` (`MMLU-Pro -> LogiQA`) | Run `3–5` calibration configurations on the target domain to populate Level-3 question cells while reusing frozen population levels $\pi^{(1)}, \pi^{(2)}$ (Step 5) |
| **Predicting uncalibrated high-degree graphs (`\mathrm{cov} < 0.30`)** | Unobserved `(d, a, c)` cells revert to structural priors (`0.37` median error) | Check $\mathrm{cov}(G, v^*) \ge 0.90$ (`Eq. 15`) prior to selection and include a degree-matching regular graph in calibration (Step 2) |

## Cross-References

- **Rules**:
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DON'T: Default to a fixed multi-agent topology"`, `"DON'T: Rely on group size or majority vote to dilute adversarial agents"`, `"DON'T: Rely on message filters, transcript LLM monitors, or extra turns to counter learned insider persuasion; train debaters with clean-consistency DPO and leaf-hub topology"`, `"DO: Aggregate structured multi-agent debates via Dempster-Shafer belief masses, independent-referee discounting, and dissent-preserving LOO trust evolution"`, and `"DON'T: Treat debate consensus as authorization for tool side effects"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"` and `"DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Allow untrusted peer outputs to enter privileged planner contexts without shock damping"` (pair topological dilution with action-boundary authorization)
- **Spec Templates**:
  - [`../../specs/adk-agentic-workflow.spec.md`](../../specs/adk-agentic-workflow.spec.md) — Multi-agent deliberation graph topology selection, transcript memory scoping (`full` vs. `own`), and message-order randomization
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Peer-to-peer communication degree bounds and hub-elimination safeguards
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Separation of majority deliberation outputs from deterministic tool-execution gates
- **Related Skills**:
  - [`evidential-debate-aggregation`](../evidential-debate-aggregation/SKILL.md) — Dempster–Shafer belief-mass aggregation, referee discounting, and dissent-preserving LOO trust updates (`EviMAD`, `arXiv:2612.15896`)
  - [`debate-consensus-memory-calibration`](../debate-consensus-memory-calibration/SKILL.md) — Experience-memory retrieval and dynamic confidence reweighting against shared misconceptions (`R^2-MAD`, `arXiv:2609.03619`)
  - [`evidence-gated-adversarial-deliberation`](../evidence-gated-adversarial-deliberation/SKILL.md) — Evidence-gated multi-agent deliberation (`LabourCrew`, `arXiv:2609.27814`)
  - [`topology-warmup-decentralized-routing`](../topology-warmup-decentralized-routing/SKILL.md) — Two-stage `2`-hop capability warmup and hub hardening in decentralized agent graphs (`GraphHarness`, `arXiv:2611.15521`)
  - [`mechanism-rule-evolution-collective-search`](../mechanism-rule-evolution-collective-search/SKILL.md) — Pre-committed `5`-facet incentive mechanism evolution for open-ended multi-worker search (`AMMA`, `arXiv:2612.28492`)
- **Research Briefs**:
  - [`../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md`](../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md) — When a compute-matched single-agent system beats multi-agent deliberation outright (`arXiv:2612.28759`)
  - [`../../research-briefs/multi-agent-prompt-injection-defense-architecture.md`](../../research-briefs/multi-agent-prompt-injection-defense-architecture.md) — Cascading prompt-injection propagation across `6`-agent pipelines (`arXiv:2609.22949`)
  - [`../../research-briefs/collusion-is-a-game-correlating-devices-and-oversight-limits.md`](../../research-briefs/collusion-is-a-game-correlating-devices-and-oversight-limits.md) — Mechanism-isolated multi-agent collusion dynamics across `14` LLMs (`arXiv:2612.16607`)

## Sources

- Moody, M., Kim, H. H., Elshatlawy, H., & Karwacki, Ł. (2026). *LOKI: Debate Network Safety via Local Kernels*. `arXiv:2612.28226` (`src:2612-28226v1`).
