---
name: complementary-wake-sleep-harness-self-improvement
description: >
  Evolve frozen-model agent harnesses across streaming task batches without
  localized forgetting by separating fast wake-stage paired-flip admission of
  scoped on-demand skills and `+8 pp`-gated code edits from periodic and
  end-of-run slow sleep-stage ablation replay, regression narrowing, and
  re-evaluation-noise-gated promotion into the always-on core (`CLS-RSI`).
source: "arXiv:2612.35114"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Two-Speed Complementary Learning Systems Harness Self-Improvement (`CLS-RSI`)

## When to Use

Use this procedure when evolving a **frozen-model agent harness** $H$ (always-on core system prompt/rules, on-demand scoped skills with applicability conditions, and bounded tool/middleware code) over arriving task batches $B_1, \dots, B_S$ with verifiable binary task outcomes $s(H, x) \in \{0, 1\}$ (exact match, unit tests, deterministic graders) when:
- Aggregate mean improvements hide **localized negative flips** ($F_S^-(H', H) = \{x \in S : s(H, x) = 1, s(H', x) = 0\}$)—where `12` published `SearchQA`-evolved harnesses raise `HotpotQA` dev Exact Match (`EM`) by `+2.6` pp overall (`1,800` pairs) while losing `-3.1` pp on `yes/no` (`96` pairs) and `-9.1` pp on shifted `yes/no` (`132` pairs; `-4.3` pp on `672` shifted `HotpotQA`-evolved pairs where evidence lacks the answer, `Table 8` [`PDF`] / `Table 7` [`HTML`]), and `10 / 12` published optimizers drop below their initial harness on `DeepSearchQA` (by up to `-18` points) and `7 / 12` on `SWE-bench Verified` (`§1`, `§4.2`, `Figure 3a`).
- You need to separate **efficacy and locality** on recent failures and solved tasks (`fast wake stage`) from **generality** across unseen inputs outside a skill's load domain $\Omega_p$ (`slow sleep stage`) before promoting any rule into the always-on core prompt.

**Do NOT use when:**
- Outcomes rely on **noisy continuous or uncalibrated LLM-as-a-judge grades** without binary verifiers: elevated re-evaluation disagreement $\rho$ widens the sleep-stage noise margin $m(n) = \lceil z \sqrt{\rho n} \rceil$ and weakens paired-flip signal (`§5`; calibrate judges first with [`assurance-grade-llm-judge-calibration-reporting`](../assurance-grade-llm-judge-calibration-reporting/SKILL.md), `arXiv:2612.25066`).
- Your candidate generator evaluates **$K \ge 4$ competing whole-scaffold edits per step** on one shared validation batch without out-of-fold confirmation: pair `CLS-RSI`'s two-speed memory consolidation with [`cross-fitted-double-checked-rsi-acceptance`](../cross-fitted-double-checked-rsi-acceptance/SKILL.md) (`Double-CF`, `arXiv:2612.35155`) to eliminate Winner's Curse selection bias across $K$ parallel candidates, and pass every persistent self-modification through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).
- You run **single-instance (`B = 1`) or overly coarse (`4–20` step) training batches**: `B = 1` overfits isolated failures (`HotpotQA` drops to `58.67 < 59.00` initial) while overly coarse batches starve wake updates (`Terminal-Bench 2.0` drops to `63.33% < 66.67%` initial, `§4.4`, `Figure 4`).

## Core Insight

A benchmark mean $\mathrm{Acc}_S(H') - \mathrm{Acc}_S(H) = (|F_S^+| - |F_S^-|) / |S|$ (`Eq. 2`) records only net fixes minus regressions, and fast wake probes $P = B^- \cup B^+$ selected by the incumbent's own outcomes suffer **upward regression-to-the-mean bias** even for a null edit (`Eq. 5`):
$$\mathbb{E}[g_P] = \frac{\rho}{2}\left(\frac{|B^-|}{1 - p} - \frac{|B^+|}{p}\right) \approx 0.94\,\rho\,|P| \quad (\text{at } p = 0.8,\ |B^-| = |B^+|)$$
Meanwhile, promoting an on-demand skill $p$ (loaded on input domain $\Omega_p$ with probability $\pi = \Pr(x \in \Omega_p)$) into an always-on core rule changes expected accuracy across **all** inputs (`Eq. 7`):
$$\mathbb{E}_x \Delta(x) = \pi\,\mathbb{E}[\Delta \mid x \in \Omega_p] + (1 - \pi)\,\mathbb{E}[\Delta \mid x \notin \Omega_p]$$
Because wake probes credit text edits only inside $\Omega_p$, **only outcome-independent held-out development tasks $D^{\mathrm{dev}}$ can estimate the $(1 - \pi)$ off-domain interference term**, where paired net gain $g_S$ has zero mean under a null edit and variance $\rho n$ (`\sqrt{0.09 / 0.32} \approx 0.53\times` the unpaired standard deviation at calibrated re-run disagreement $\rho = 0.09$ and $p = 0.8$, `§3.2`).

**`CLS-RSI`** (`arXiv:2612.35114`) instantiates Complementary Learning Systems (`hippocampal` fast scoped skill store + `neocortical` slow always-on core) across two speeds (`g_{\min} = 1`, `k = 3`, `z = 1`, `\rho = 0.09`), shifting adopted edits away from premature core-prompt rewrites (`70%–100%` core-prompt file changes under `Wake only` vs. `71%–89%` scoped skills under sleep schedules, with sleep executing `91 / 95` file removals and `92 / 106` memory changes, `§4.5`).

| Benchmark / Ablation (`arXiv:2612.35114`, `DeepSeek V4.1 Flash` target) | Initial Harness | Strongest Published Baseline (`12` methods) | `CLS-RSI` (`Wake + Periodic Sleep`, `k = 3`) | Paired `Fix / Break` Rate or Key Ablation Comparison |
|:---|:---:|:---:|:---:|:---|
| **Source (`3` tasks): `SearchQA` / `HotpotQA` / `Terminal-Bench 2.0` (`Table 1`)** | `76.43` / `59.00` / `66.67%` (`67.37` avg) | `ADAS 84.86` / `ADAS 67.67` / `EvoPrompt 76.67%` (`GEPA 73.77` tier avg) | **`84.21` / `67.67` / `83.33%` (`78.40` avg, `+4.63`)** | `SearchQA`: `9.6% / 1.8%` (`134` fixed, `25` broken of `1,400`); `HotpotQA`: `13.7% / 5.0%` (`Fig. 3b`); `TB 2.0`: `25/30` vs. `20/30` (`Fig. 7`) |
| **Near-Domain Transfer (`4` frozen): `NQ` / `TriviaQA` / `MuSiQue` / `SWE-bench` (`Table 1`)** | `59.33` / `74.33` / `65.83` / `80.00%` (`69.87` avg) | `RRSI 68.67` / `GEPA 86.33` / `OPRO 78.33` / `SkillOpt & EvoPrompt 86.67%` (`SkillOpt 76.79` avg) | **`72.33` / `84.33` / `80.83` / `85.00%` (`80.62` avg, `+3.83`)** | `NQ`: `14.3% / 1.3%`; `TriviaQA`: `10.3% / 0.3%` (`31` fixed, `1` broken); `MuSiQue`: `17.5% / 2.5%`; `7/12` baselines `< 80.00%` on `SWE` |
| **Out-of-Domain Transfer (`2` frozen): `OfficeQA Pro` / `DeepSearchQA` (`Table 1`)** | `27.91` / `52.00` (`39.96` avg) | `ModularRSI & RRSI 53.49` / `Evo-Harness 58.00` (`Evo-Harness 53.42` avg) | **`62.26` (`+8.77`) / `74.00` (`+16.00`) (`68.13` avg, `+14.71`)** | **`9`-benchmark avg: `77.11` vs. `68.35` (`RRSI`, `+8.76`)**; **only** method above initial on all `9` (`10/12` baselines `< 52.00` on `DSQA`) |
| **Wake vs. Sleep Schedule Ablation (`SearchQA` / `HotpotQA` / `TB 2.0` / `SWE`, `Table 2`)** | `76.43` / `59.00` / `66.67` / `80.00` | `Wake only`: `80.43` / `58.67` / `73.33` / `84.00`; `Sleep only`: `83.71` / `55.33` / `63.33` / `81.50` | `84.21` / **`67.67`** / **`83.33`** / **`85.00`** | `Wake + end-of-run sleep`: **`84.93`** / `60.33` / `76.67` / `83.00`; single-component (`Fig. 3c`): `Code` `83.77%` vs. `Skills` `70.16%` on `SWE` |
| **Worker Sweep on `TB 2.0` (`Table 3`) & `Claude Code` Harness Evolution (`Table 4`)** | `TB 2.0`: `66.67%`; Local `Claude Code`: `68.40` (`SQA`), `70.00` (`TB`), `73.33` (`SWE`) | `Claude Code` best-of-`12` $\Delta$: `+11.14` (`SQA`), `+13.33` (`TB`), `+6.67` (`SWE`), `+9.30` (`OQA`) | `Workers`: `DeepSeek V4 Pro` & `GPT 5.6 Sol` **`83.33%`**, `GLM 5.3` `76.67%`, `Kimi K3.1 Pro` `73.33%` | `Claude Code` `CLS-RSI` $\Delta$ (`Fix/Break %`): **`+13.65`** (`15.1/1.6` `SQA`), `+6.67` (`10.0/3.3` `TB`), `+11.61` (`12.6/1.4` `NQ`), `+17.00` (`17.8/1.1` `TQA`), **`+6.67`** (`6.7/0.0` `SWE`), **`+13.21`** (`15.1/1.9` `OQA`) |

*(Manuscript verification note: All prose, `Algorithm 1`, `Eqs. 1–7`, and table values match verbatim between the `1,904`-line LaTeXML HTML and `22`-page [`1,463`-line] PDF. In LaTeXML HTML [`line 766`], the QA token-budget table [`PDF Table 5`, `p. 12`] is misrendered under a `Figure 6:` caption, shifting subsequent labels by `-1` [`HTML Tables 5–8` = `PDF Tables 6–9`, `HTML Figures 7–8` = `PDF Figures 6–7`] and leaving `\WF@startfloating` literal [`lines 82, 419, 485, 1661`] while omitting the title/author/code block [`https://github.com/Azhou0/CLS-RSI`, `PDF p. 1`]. `PDF Figures 3–6` [`pp. 8, 10–12`] supply exact vector chart values for `Fix / Break %`, single-component ablations, batch-size sweeps [`B \in \{1, 2, 4, 8, 20\}` / `\{1, 2, 4, 8, 15\}` / `\{1, 2, 4, 8, 11\}`], and cached input shares [`53%–86%` QA, `95%–97%` long-horizon].)*

## Step-by-Step Procedure

### Step 1: Partition Tasks Strictly and Calibrate Baseline Re-Evaluation Disagreement `\rho`

Before running evolution on source benchmark $D$:
1. **Isolate `D^{\mathrm{dev}}` and `D^{\mathrm{te}}` from the worker model (`§3.1`, `Figure 2A`)**: Split tasks into streaming training batches $D^{\mathrm{tr}} = (B_1, \dots, B_S)$ (default batch size **`B = 4` for QA** and **`B = 8` for coding/CLI** such as `Terminal-Bench 2.0`'s `44` train / `15` dev / `30` test split, `6` wake batches per pass), a held-out gating split $D^{\mathrm{dev}}$ **never shown to the worker model** (used exclusively for paired-flip sleep gating), and a frozen test split $D^{\mathrm{te}}$ + unseen transfer benchmarks.
2. **Calibrate re-evaluation disagreement `\rho` (`§3.2`, `Table 6` [`PDF`])**: Run the unchanged initial harness $H_0$ twice (or $\ge 3$ times per `"DO: Pass every self-modification through one acceptance gate"`) on a calibration slice to measure per-task run-to-run binary disagreement rate $\rho$ (`\rho = 0.09` for `DeepSeek V4.1 Flash`, corresponding to `~3%` flips in each direction on QA).

### Step 2: Run Fast Wake-Stage Scoped Proposals and Load-Credited Paired-Flip Admission

After executing incumbent $H$ on training batch $B_t$ to record failures $B_t^-$ and sampled successes $B_t^+$ (`§3.2`, `Algorithm 1 lines 2–7`):
1. **Propose scoped skills, prompt rules, or bounded mechanical code edits**: Feed scored failed and solved trajectories from $B_t$ to the worker model (`DeepSeek V4 Pro` or `GPT 5.6 Sol`). Require every proposed on-demand skill $p$ to declare an **explicit applicability condition** ($\Omega_p$, loaded only when the target model judges it to hold) and reserve tool/middleware code edits for mechanical failures (e.g., turn exhaustion).
2. **Evaluate candidate `H'` on paired probe set `P = B_t^- \cup B_t^+` against stored incumbent outcomes**:
   - **Load-scoped text credit**: For text/skill edits, count positive flips $\tilde{F}_P^+$ and negative flips $\tilde{F}_P^-$ **only on probe tasks where an edited skill was actually loaded**; for code edits (which act globally on every task), count **all** probes in $P$.
   - **Enforce paired net-flip admission + `+8 pp` code hurdle (`Eq. 4`)**: Admit $H \leftarrow H'$ iff:
     $$g(H', H) = |\tilde{F}_P^+| - |\tilde{F}_P^-| \ge g_{\min} \quad (g_{\min} = 1)$$
     **and**, whenever $H'$ modifies harness code, $H'$ raises the probe success rate on $P$ by **at least `+8` percentage points** over the text-only candidate (or over incumbent $H$ for code-only proposals). Any regression on a solved probe $x \in B_t^+$ directly penalizes $|\tilde{F}_P^-|$.

### Step 3: Run Periodic Slow Sleep-Stage Ablation Replay and Noise-Tolerant Gating Every `k = 3` Batches

Whenever $t$ is a multiple of $k = 3$ wake batches (or $t = S$, `§3.3`, `Algorithm 1 lines 8–15`):
1. **Verify skill necessity via leave-one-skill-out replay (`Replication`)**: For up to **`4` new skills $p$** admitted during the current window, replay up to **`|R_p| \le 8` recent attempts** that loaded $p$ with $p$ removed ($H \setminus p$). **Drop $p$** unless removing it loses at least one task net:
   $$|F_{R_p}^-(H \setminus p, H)| - |F_{R_p}^+(H \setminus p, H)| \ge 1$$
   (or the worker explicitly merges/retains $p$ during window distillation).
2. **Distill the window and gate on `D^{\mathrm{dev}}` + window tasks (`Eq. 6`)**: Let the worker inspect the full window to merge duplicate skills, prune unused files, distill contrasting failure/success procedures, and add **at most `1` code edit** at the dominant failure location. Score proposal $H'$ on $D^{\mathrm{dev}}$ and window tasks ($n_c$ tasks per source benchmark $c$, net paired gain $g_c$, total $g = \sum_c g_c$, mean tokens/task $\kappa$), and accept $H \leftarrow H'$ iff:
   $$g_c \ge -m(n_c)\ \forall c, \qquad m(n) = \left\lceil z\sqrt{\rho\,n} \right\rceil \quad (z = 1)$$
   $$\text{and} \quad \Big(g \ge g_s \ \ \text{or}\ \ \big(g \ge 0 \ \land\ \kappa(H') \le \kappa(H)\big)\Big)$$
   where $g_s = 1$ if $H'$ adds a skill or code (`0` otherwise), and any code addition must add **$\ge 1$ task net beyond the text edits**. Keep $z = 1$ without multiplicity widening so repeated periodic gates remain strict (`§3.3`).

### Step 4: Audit, Narrow, and Consolidate Proven Skills Into the Always-On Core at End of Run

After the final batch (`Algorithm 1 line 17`, `§3.3`, `Appendix D.1`):
1. **Audit and narrow regressions**: Replay $D^{\mathrm{dev}}$ and training episodes; drop unmissed skills (`91 / 95` total file removals occur during sleep) and tighten the applicability/exclusion boundaries of any skill implicated in negative flips (e.g., `core rule r1` in `Figure 7` explicitly states both where it applies—single-file algorithm/interpreter with supplied test commands—and where it does **not**: multi-toolchain builds, non-text media, secret scrubbing, or written-answer tasks).
2. **Gate core consolidation on off-domain safety and token economy (`Eqs. 6–7`)**: Consider rewriting a scoped skill $p$ into an always-on core prompt rule **only** if $p$ was loaded on **$\ge 3$ solved tasks** and helped at least as often as it harmed ($\text{helped} - \text{harmed} \ge 0$). Accept the new core iff it satisfies $g_c \ge -\lceil \sqrt{\rho n_c} \rceil$ across all held-out dev slices **and** achieves $g \ge 0$ or $\kappa(H') \le \kappa(H)$—leaving skills that fail consolidation safely scoped on-demand—and pass the final snapshot $H_S$ through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (including strict zero-tolerance negative security testbeds).

## Environment Caveats

- **Batch-size plasticity–specificity trade-off (`§4.4`, `Figure 4`)**: Intermediate batch sizes (`B = 4` on `SearchQA` [`N_{\mathrm{tr}} = 400`, `100` wake steps] and `HotpotQA` [`N_{\mathrm{tr}} = 150`, `38` wake steps]; `B = 8` on `Terminal-Bench 2.0` [`N_{\mathrm{tr}} = 44`, `6` wake steps]) peak on both source and frozen transfer accuracy (`84.21`, `67.67`, `83.33%`) at moderate evolution token budgets (`1.66M`, `2.03M`, `527M`). Shrinking to `B = 1` inflates evolution tokens (`2.39M`, `2.94M`, `641M`) and overfits single failures (`HotpotQA 58.67`), while coarsening to `B = 20 / 15 / 11` starves wake updates (`TB 2.0` `63.33%`).
- **Task-class component sensitivity (`§4.3`, `Figure 3c`)**: On QA, `Skills`-only (`80.83 / 64.33`) and `Core prompt`-only (`81.17 / 62.00`) outperform `Code`-only (`79.00 / 61.00`), whereas on frozen `SWE-bench Verified` transfer, `Code`-only (`83.77%`) and `Core prompt`-only (`82.20%`) substantially outperform `Skills`-only (`70.16%`). Keep all three surfaces editable unless host constraints restrict code edits (as in the `Claude Code` configuration of `Table 4`, where wake edits skills and sleep edits the rules file).
- **Prefix-caching dominance & long-horizon timeout edge cases (`§4.5`, `Appendix C–D.2`)**: `SearchQA` evolution costs `1.31M` input + `0.35M` output (`1.66M` total) tokens—roughly `1/4` of a single test pass—and prefix caching covers `95%–97%` of frozen input tokens on `SWE-bench` (`767k` input/task), `OfficeQA Pro` (`1.85M`), and `DeepSearchQA` (`1.37M`), and `53%–86%` on QA (`4.56k` macro-avg total tokens/task vs. `4.07k` `12`-baseline mean and `9.91k` `ACE`, `Table 9` [`PDF`]). Watch long-horizon media/CLI tasks: verification-heavy core rules caused `extract-moves-from-video` (solved in `41 min` by $H_0$) to hit the `100`-turn / `1 h` cap across all `3` `Terminal-Bench` seeds (`Appendix D.2`).

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Gating harness edits on aggregate mean score alone** | Mean rises while solved slices regress up to `-9.1` pp (`Table 8` [`PDF`]) and `7–10 / 12` evolved harnesses fall below $H_0$ on `SWE-bench` / `DeepSearchQA` | Track per-task paired negative flips $F_S^-(H', H)$ on solved probes $B^+$ during wake and enforce held-out $D^{\mathrm{dev}}$ noise margins during sleep (Steps 2–3) |
| **Writing wake-stage lessons directly into the always-on core prompt** | `Wake only` directs `70%–100%` of file edits into the core prompt (`Fig. 6` [`PDF`]), causing global interference (`HotpotQA` `58.67` vs. `67.67` w/ periodic sleep) | Restrict wake text edits to on-demand skills with explicit applicability $\Omega_p$, promoting to core only after sleep-stage held-out verification (Steps 2, 4) |
| **Trusting wake probe gains without held-out sleep re-testing** | Incumbent-conditioned probe selection $P = B^- \cup B^+$ creates `~0.94 \rho |P|` upward regression-to-the-mean bias (`Eq. 5`), admitting null or overfit skills | Replay `|R_p| \le 8` episodes without $p$ every $k = 3$ batches to drop unmissed skills and re-test on outcome-independent $D^{\mathrm{dev}}$ (Step 3) |
| **Admitting global code edits at the `+1`-flip text threshold** | Tool/middleware code runs on `100%` of tasks rather than inside $\Omega_p$, amplifying off-target regressions | Require code edits to beat text-only candidates by `>= +8 pp` on wake probes and `>= +1` net task beyond text edits in sleep (Steps 2–3) |
| **Unbounded skill accumulation without sleep pruning** | Prompt/skill routing bloats token cost (`ACE` `9.91k` vs. `2.37k` initial, `Table 9` [`PDF`]) and triggers overlapping skill collisions | Run periodic sleep audits (`k = 3`) + end-of-run consolidation (`91 / 95` file removals) and accept core rewrites only if $g \ge 0$ or $\kappa(H') \le \kappa(H)$ (Steps 3–4) |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DON'T: Accept modifications based on aggregate metrics alone"`, `"DON'T: Register self-generated capabilities on their discovery gain"`, and `"DO: Measure acceptance-gate errors in both directions"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Decompose skills to subtask level"` and `"DO: Couple sparse topic-basin attractor indexing with dense chunk retrieval via detached KL feedback and softplus fusion"` (`Nomi-Mem` CLS memory)
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Two-speed wake/sleep harness schedules, paired-flip locality accounting, and core-consolidation gates
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Scoped applicability conditions ($\Omega_p$), ablation-replay pruning, and skill-to-rule consolidation
- **Related Skills**:
  - [`cross-fitted-double-checked-rsi-acceptance`](../cross-fitted-double-checked-rsi-acceptance/SKILL.md) — Two-half cross-fitted candidate selection (`Double-CF`, `arXiv:2612.35155`) eliminating Winner's Curse bias when choosing among $K$ candidate edits
  - [`behavioral-rubric-guided-harness-evolution`](../behavioral-rubric-guided-harness-evolution/SKILL.md) — Implementation-agnostic `(behavior, context, boundary)` rubrics and hierarchical provenance memory (`RHE`, `arXiv:2612.33053`)
  - [`coupled-mechanism-recursive-deterioration-audit`](../coupled-mechanism-recursive-deterioration-audit/SKILL.md) — `2 × 2` factorial and one-round Jacobian auditing of coupled RSI feedback loops (`RSD`, `arXiv:2612.31822`)
  - [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Baseline-calibrated noise floor $\delta$ (`RRSI`, `arXiv:2609.24972`)
  - [`rolling-verified-stream-self-improvement`](../rolling-verified-stream-self-improvement/SKILL.md) — Rolling out-of-source paired verification and resetting dependency-closure rollback (`RoVeRSI`, `arXiv:2612.25282`)
  - [`single-backbone-mdl-and-semantic-harness-verification`](../single-backbone-mdl-and-semantic-harness-verification/SKILL.md) — Conditional-MDL and zero-rollout `LOHO` hunk pruning for small-suite harness RSI (`arXiv:2612.19209`)
  - [`knowledge-compounding-loop`](../knowledge-compounding-loop/SKILL.md) — Consolidating raw traces into persistent knowledge that survives skill rollbacks (`WikiSkill`, `arXiv:2608.27454`)
- **Research Briefs**:
  - [`../../research-briefs/reliable-self-evolution-two-gate.md`](../../research-briefs/reliable-self-evolution-two-gate.md) — Two-Gate theory bounding retained-task flip budgets alongside admission thresholds (`arXiv:2609.08175`)

## Sources

- Zhou, Z., Xie, F., Liu, Z., Wang, K., & Liu, Y. (2026). *CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents*. `arXiv:2612.35114` (`src:2612-35114`). Code: `https://github.com/Azhou0/CLS-RSI`.
