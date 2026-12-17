# Thinker-RSI: Predictive World-Model Action Review, Whole-Body IK Endpoint Refinement, and Dual-Loop Humanoid Harnessing

> **Source**: [arXiv:2612.18668](https://arxiv.org/abs/2612.18668) — *Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot* (Thinker Team, UBTECH: Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao, Daqin Luo, Zihao Mao, Baiyu Pan, Xiao Ren, Jiyuan Wang, Yiming Wang, Xiongwei Zhao, Yu Zheng; `arXiv:2612.18668`, December 2026; `CC BY-NC-SA 4.0`)
> **Praxis Source ID**: `src:2612-18668v1`
> **Project Page**: `https://thinkercosmos.ubtrobot.com/thinker-rsi/`
> **Artifact Type**: Research Brief (Three-Layer Humanoid System Architecture, Action-Conditioned Video Review & Sim/Real Loco-Manipulation Audit)

---

## Why Not a Skill?

`Thinker-RSI` is an industrial full-stack technical report coupling proprietary cloud reasoning (`GPT-6-Astra` at `S2`), proprietary embodied policies and action-conditioned world models (`Thinker-VLA`, `Thinker-WM`, `WholeBodyVLA`, `ARDY`, `GMR`, `SAM 3` at `S1`), and `50 Hz` whole-body tracking + analytical/optimization IK (`SONIC` at `S0`) across UBTECH's `Walker C1` bipedal and `Cruzr S2` wheeled-legged humanoids:

1. **Stack-coupled system architecture rather than a standalone natural-language procedure**: Its two strongest engineering mechanisms—RGB-D action-conditioned future-video prefix review (`A2V`) and arm-only IK wrist refinement over whole-body squat/locomotion references—depend on trained multi-view `Thinker-WM` video predictors and embodiment-specific `SONIC` / dual-arm kinematic solvers.
2. **Confounded / small-subset RSI evaluation protocols**: Its autonomous `Harness RSI + Policy RSI` ablation (`60% -> 90%`, `Table 2`) is evaluated on only `2` of `10` `RoboDojo` tasks (`20` trials), its `RoboColiseum` `Harness RSI` table (`Table 4`) retains `max(original, retry)` per episode, its `DexJoCo` `HMR + Drift-Aware Review` recovery (`Table 6`) reruns the exact `21` failed episodes from which checks were mined, and its real-robot `Tables 12 & 14` compare human-assisted *"first and last development iterations"*. For generalizable robot harness–policy co-evolution, Praxis already provides [`reciprocal-p2h-h2p-coevolution`](../skills/reciprocal-p2h-h2p-coevolution/SKILL.md) (`RoboEvo^2`, `arXiv:2611.34675`).
3. **High diagnostic value for embodied agent engineering**: Its controlled pre-RSI comparisons isolate the exact contribution of **RGB-D vs. RGB world-model prefix review** (`25% -> 33% -> 45%` on `100`-trial `RoboDojo`), **forecast-vs-realized drift-triggered review** (`33.3% -> 61.9%` recovery on `DexJoCo`), **arm-only vs. whole-body IK refinement** (`36.33 cm -> 3.41 cm` executed wrist error and `1.84 cm` vs. `7.71 cm` pelvis error), and **multi-stage humanoid loco-manipulation handoff decay** (`90% -> 90% -> 70% -> 20%`, with `~50%` of real bipedal failures caused by lower-body instability).

---

## System Architecture (`S2` / `S1` / `S0` + Dual-Loop RSI)

`Thinker-RSI` organizes humanoid control across three runtime timescales and two cross-episode outer loops:

1. **System 2 (`S2` — `GPT-6-Astra` Deliberative Agent Harness)**: Decomposes instructions, calls structured perception/memory tools (`Historical Memory Reuse` `HMR` retrieving task-relevant visual frames, verification checks, and recovery guidance), chooses between scripted `Code-as-Policy` primitives and learned `S1` policies, and **reviews candidate `S1` action chunks before and during physical execution** by choosing both proposal prefix length $k_t \le K$ and committed execution horizon $\ell_t \le k_t$.
2. **System 1 (`S1` — Embodied Proposal & Action-Conditioned World Model)**:
   - Manipulation policies (`Thinker-VLA` / $\pi_{0.5}$ / `WholeBodyVLA`) propose $K$-step multi-arm/hand action chunks $\hat{a}_{t:t+K-1}$.
   - `Thinker-WM` (`World-Action Model` / `A2V`) renders multi-view predicted future frames (or **RGB-D** depth-augmented rollouts) conditioned on the proposed prefix $\hat{a}_{t:t+k_t-1}$, allowing `S2` to reject collisions, missed grasps, or early gripper closures *before* physical commitment and dynamically shorten $\ell_t$ near contact transitions while lengthening $\ell_t$ during free-space transport.
   - Whole-body motion generator `ARDY` + retargeter `GMR` synthesize bipedal squat/reach reference trajectories, refined at the wrist via **arm-only IK** (`keeping lower-body balance references untouched`).
3. **System 0 (`S0` — `50 Hz` Whole-Body Tracking & Safety Execution)**: Executes `SONIC` whole-body RL tracking, dual-arm IK, and low-level joint/balance limits while streaming realized images back to `S2` for **forecast-vs-execution drift checks**.
4. **Dual-Loop Outer Self-Improvement**:
   - **Harness RSI (`HMR` memory consolidation)**: Extracts layout-invariant precondition/review rules from episode traces, admitting a rule into `HMR` only after it spans **`>= 2` distinct layouts** with **strictly more supporting than contradicting outcomes**.
   - **Policy RSI (selective data curation + dual-gate promotion)**: Fine-tunes `Thinker-VLA` / `Thinker-WM` on harness-recovered trajectories and promotes a new checkpoint **only if both standalone component metrics and closed-loop end-to-end task success improve simultaneously**.

---

## Quantitative Findings Across Simulation and Real Humanoids

### 1. Action-Conditioned World-Model Prefix Review (`A2V`) Across Three Manipulation Suites

| Benchmark (`Trials`) | `S1 + S0` (`VLA` Only) | `S2 + S0` (`GPT-6-Astra` Primitives) | `S2 + S1 + S0` (`VLA` Proposal Review) | `+ WAM (RGB)` (`A2V` Review) | `+ WAM (RGB-D)` (`Depth A2V` Review) |
|:---------------------|:----------------------:|:------------------------------------:|:--------------------------------------:|:----------------------------:|:------------------------------------:|
| **`RoboDojo`** (`10` tasks $\times$ `10` = `100`, `Table 1`) | `25/100` (`25%`) | `13/100` (`13%`, `0.69M` tok, `42.00` calls) | `29/100` (`29%`, `1.18M` tok, `32.79` calls) | `33/100` (`33%`, `1.15M` tok, `23.52` calls) | **`45/100` (`45%`, `1.38M` tok, `25.40` calls)** |
| **`RoboColiseum`** (`5` tasks $\times$ `10` = `50`, `Table 3`) | `9/50` (`18%`, `29.8%` proc) | `0/50` (`0%`, `14.7%` proc) | `7/50` (`14%`, `28.0%` proc, `0.58M` tok, `18.57` calls) | **`16/50` (`32%`, `44.13%` proc, `0.92M` tok, `21.06` calls)** | *Not evaluated* |
| **`DexJoCo`** (`6` tasks $\times$ `10` = `60` dexterous hand, `Table 5`) | `30/60` (`50.0%`) | `23/60` (`38.3%`) | `33/60` (`55.0%`, `0.86M` tok, `23.2` calls) | **`39/60` (`65.0%`, `2.15M` tok, `30.9` calls)** | *Not evaluated* |

- **Why depth (`RGB-D`) matters in predictive action review**: On `100`-trial `RoboDojo` (`Table 1`), reviewing raw VLA action proposals without visual rollout (`29%`) or with RGB-only future video (`33%`) missed depth-axis grasp-height and pouring-alignment errors (`pour_balls_into_vase`: `2/10` RGB vs. `7/10` RGB-D; `stack_bowls`: `3/10` VLA review vs. `6/10` RGB-D), whereas **RGB-D `A2V` review lifted success `+20` pp over standalone VLA (`25% -> 45%`) while cutting `S2` calls `22.5%` (`32.79 -> 25.40`)** via longer committed horizons $\ell_t$ on verified safe segments.
- **Hard manipulation ceilings remain**: On `RoboColiseum` (`Table 3`), while `+WAM (RGB)` lifted stage-weighted process score **`+16.13` pp (`28.0% -> 44.13%`)** and overall task success `14% -> 32%` (`pack_fruit_basket` `3/10 -> 7/10`, `place_bread_into_toaster` `1/10 -> 5/10`), `clean_the_desktop` and `scoop_popcorn` remained at **`0/10` binary completion across all `4` configurations** (`scoop_popcorn` process score rising `15% -> 30%` under max-retained `Harness RSI` retries in `Table 4`, lifting overall process score `44.13% -> 48.53%` while binary success stayed `16/50`).
- **Dual-loop RSI subset (`Table 2`) & Drift-Aware Review (`Table 6`)**:
  - On the `2`-task `RoboDojo` subset (`stack_bowls` + `pour_balls_into_vase`, `20` trials on disjoint evaluation layouts, `Table 2`), `+WAM (RGB-D)` scored **`12/20` (`60%`, `1.40M` tokens, `27.42` calls)**, `+Harness RSI` reached **`16/20` (`80%`, `1.01M` tokens, `20.00` calls)**, and **`+Harness RSI + Policy RSI` reached `18/20` (`90%`, `0.58M` tokens [`-58.6%`], `21.00` calls [`-23.4%`])**, internalizing repeated `S2` interventions into `S1` so token spend fell nearly `60%`.
  - On the `21` failed `DexJoCo` episodes (`Table 6`), rerunning with fixed-weight `HMR` checks alone recovered **`7/21` (`33.3%`)**, whereas pairing `HMR` with **Drift-Aware Review** (triggering immediate `S2` re-inspection whenever realized wrist/object states diverged from `Thinker-WM`'s predicted frames) recovered **`13/21` (`61.9%`; lifting `Fold Glasses` failures `1/5 -> 5/5`)**.

### 2. Whole-Body Squat Refinement & Multi-Stage Humanoid Loco-Manipulation (`Walker C1` & `Cruzr S2`)

- **Arm-Only IK vs. Whole-Body IK Reference-to-Execution Gap (`Table 7`, `SONIC–MuJoCo` `Walker C1` across `6` squat depths $\times$ `5` perturbations)**:
  - Raw `Generation only` (`ARDY + GMR` motion retargeting) suffered **`34.79 cm` wrist reference error, `36.33 cm` executed wrist error, `49.12°` wrist rotation error, `17.73°` pelvis yaw error, and `16.86 cm` 3-second hold drift**.
  - Adding **Arm-Only IK refinement** collapsed wrist reference error to **`0.01 cm`**, executed wrist error to **`3.41 cm`** (`10.7x` reduction; `15.82°` rotation error), and 3-s hold drift to **`0.22 cm`**—while achieving **`3.8x` lower pelvis yaw error (`1.74°` vs. `6.66°`) and `4.2x` lower pelvis descent error (`1.84 cm` vs. `7.71 cm`) than `Whole-body IK` (`3.56 cm` executed wrist error, `0.30 cm` drift)** because modifying lower-body references via full-body IK fought `SONIC`'s bipedal balance dynamics.
  - Notably, a **`3.40 cm` dynamic tracking gap (`0.01 cm` kinematic reference vs. `3.41 cm` executed `SONIC` wrist pose)** persists even under exact arm IK, proving kinematic reference checks cannot substitute for closed-loop physical execution feedback.
- **`SIMPLE` Benchmark (`Table 8`) & Cumulative 4-Stage Real `Walker C1` Handoff Decay (`Table 9`)**:
  - On `SIMPLE` (`Table 8`), `Thinker-RSI (WBC)` reached **`73.3%` mean success**.
  - On physical bipedal `Walker C1` cumulative loco-manipulation (`Table 9`, `10` trials/stage): Stage `(a)` tabletop pick-and-place succeeded **`9/10` (`90%`)**; Stage `(b)` `+ turn & approach floor basket` held **`9/10` (`90%`)**; Stage `(c)` `+ deep squat, grasp & stand` reached **`7/10` (`70%`)**; and Stage `(d)` `+ return, table re-alignment & sweep` **dropped to `2/10` (`20%`)** as centimeter-level bipedal odometry/stance drift accumulated past tabletop manipulation tolerances.
- **Real-World Hybrid Control & Failure Attribution (`Tables 11–14`)**:
  - Across `50` physical `Walker C1` trials spanning `3` tasks (`T1` bimanual tabletop sorting, `T2` shelf-to-table loco-manipulation, `T3` squat-grasp-transport-sweep, `Table 11`), `S1 + S0` alone succeeded **`3/50` (`6%`)**, whereas **`S2 + S1 + S0` succeeded `22/50` (`44%`: `12` first-try completions + `10` autonomous in-episode recoveries)**.
  - Real bipedal failure breakdown (`§5.3`): **lower-body balance/stance instability accounted for `~50%` of all failures**, prolonged `S1` policy execution without termination (`20%`), agent-directed arm/environment collisions (`15%`), and system/communication faults (`10%`).
  - On the more stable wheeled-legged **`Cruzr S2`** (`20` real trials, `Table 14`), task success reached **`17/20` (`85%`)**. Comparing first-to-last human-assisted development iterations reduced per-episode telemetry on `Walker C1` (`Table 12`: `T1` `100k -> 20k` tokens / `82 -> 17` calls / `30 -> 5 min`; `T2` `400k -> 90k` / `230 -> 101` / `50 -> 9 min`; `T3` `1,000k -> 130k` / `350 -> 99` / `85 -> 20 min`) and `Cruzr S2` (`Table 14`: `10.0M -> 0.40M` tokens [`-96%`], `355 -> 60` calls [`-83%`], `60 -> 7 min` [`-88%`]).

---

## Methodological Caveats & Manuscript Discrepancies

1. **Abstract `60% -> 90%` scope inflation**: The abstract states *"On RoboDojo tasks, dual-loop RSI improves the success rate from 60% to 90%"* without disclosing that this figure comes strictly from a **`2`-task, `20`-trial subset (`Table 2`: `stack_bowls` and `pour_balls_into_vase`)**, whereas the full `10`-task, `100`-trial `RoboDojo` suite (`Table 1`) was evaluated only pre-RSI (`45%` max).
2. **Non-isolated / non-autonomous RSI evaluations in `Tables 4, 6, 8, 12, 14`**:
   - `Table 4` (`RoboColiseum` `+Harness RSI`) reports `max(original, retry)` across episodes (`retaining 16/50` binary success and lifting process score `44.13% -> 48.53%`), conflating memory improvement with `pass@2` retry luck.
   - `Table 6` (`DexJoCo` `13/21 = 61.9%` recovery) evaluates `HMR + Drift-Aware Review` on the **exact `21` failed episodes** inspected to construct the memory entries rather than an unseen layout split.
   - `Table 8` (`SIMPLE`) converts published baseline percentage scores into `/10` trial counts via ceiling rounding $\lceil p / 10 \rceil$.
   - `Tables 12 & 14` report rounded *"first vs. last development iteration"* engineering telemetry (with human code/harness refinements in the loop) rather than autonomous unattended outer-loop generations.
3. **HTML-vs-PDF & version artifacts**:
   - Praxis intake header comes from `v1` abstract metadata (including a stray `{Thinker-RSI` brace), while the cached full manuscript body is `arXiv:2612.18668v3` (`15 Dec 2026`).
   - LaTeXML HTML lines `59–72` leak raw unexpanded macros (`\companyname`, `\doctype`, `\reptitle`, `\productname`), `Table 8` line `1518` duplicates merged row labels `S2 + S1 + S0` / `Thinker-RSI (WBC)`, and HTML numbers references `[1]–[36]` alphabetically whereas the PDF numbers `[1]–[36]` in citation-appearance order.

---

## Deconfliction Against Existing Praxis Embodied & World-Model Artifacts

- **[`reciprocal-p2h-h2p-coevolution`](../skills/reciprocal-p2h-h2p-coevolution/SKILL.md) (`RoboEvo^2`, `arXiv:2611.34675`)**: Provides the rigorous, multi-round autonomous skill for co-evolving a `3`-route coding harness (`Code`, `Code+ICL`, `Code+Policy`) with trainable VLA/WAM weights (`CPD` + asymmetric proximity + `EWC`, `11.0% -> 84.1%` standalone / `90.5%` hybrid on `800` unseen `LIBERO-PRO` episodes). `Thinker-RSI` instead contributes **inference-time RGB-D `A2V` variable-horizon prefix review**, **forecast-drift re-checks**, and **whole-body bipedal `ARDY+GMR + arm-only IK` tracking diagnostics**.
- **[`grounded-robot-harness-rsi-level-audit`](grounded-robot-harness-rsi-level-audit.md) (`GroundedRSI`, `arXiv:2611.39595`) & [`embodied-harness-dual-agent-manipulation-self-improvement`](embodied-harness-dual-agent-manipulation-self-improvement.md) (`Embodied-Harness`, `arXiv:2611.27689`)**: Both audit fixed-arm tabletop VLM/MCP harnesses (`L3–L5` meta-gates and dual-granularity working memory). `Thinker-RSI` extends physical failure accounting to **bipedal whole-body loco-manipulation**, showing lower-body balance (`~50%`) and post-walk re-alignment drift (`70% -> 20%`) overtake tabletop grasp planning.
- **[`planner-controller-decoupling`](planner-controller-decoupling.md) (`Instruct-to-Act`, `arXiv:2608.26788`) & [`hardwarersi-embodied-hardware-software-coevolution`](hardwarersi-embodied-hardware-software-coevolution.md) (`arXiv:2611.39816`)**: `Instruct-to-Act` links `S2` and `S1` via open-loop text instructions; `Thinker-RSI` closes a **pre-execution visual predictive review loop (`(k_t, \ell_t)` over RGB-D `A2V` rollouts)** between `S2` and `S1`.
- **[`detecting-is-not-choosing-vla-world-model-safety`](detecting-is-not-choosing-vla-world-model-safety.md) (`arXiv:2611.29553`) & [`vla-best-of-n-test-time-steering-reward-hacking`](vla-best-of-n-test-time-steering-reward-hacking.md) (`arXiv:2611.33398`)**: Explain why large-$N$ `argmax` VLA critic ranking (`N = 50–75`) reward-hacks imperfect dynamics; `Thinker-RSI` avoids large-$N$ `argmax` over scalar critics by using **adaptive prefix truncation $\ell_t \le k_t$ over depth-rendered `A2V` video** paired with **online forecast-vs-realized drift interrupts (`33.3% -> 61.9%` recovery)**.

---

## Engineering Takeaways

1. **Augment pre-execution VLA world-model review with depth (`RGB-D`), variable commit horizons $\ell_t \le k_t$, and online forecast-drift triggers**: RGB-only video review misses depth-axis contact and pouring failures (`33%` vs. `45%` RGB-D on `RoboDojo`), and static pre-commit checks recover barely half as many dexterous failures as continuous forecast-vs-realized drift re-review (`33.3%` vs. `61.9%`; `See`: [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md)).
2. **Refine whole-body humanoid manipulation endpoints with arm-only IK rather than unconstrained whole-body IK, and insert explicit re-anchoring stages after locomotion**: Keep bipedal lower-body balance trajectories under the whole-body RL controller (`1.84 cm` vs. `7.71 cm` pelvis descent error; `36.33 cm -> 3.41 cm` executed wrist error) and add visual base/wrist re-centering before post-transport manipulation (`70% -> 20%` stage-4 collapse without re-alignment).
3. **Require dual `(component + closed-loop)` promotion gates and cross-layout support (`>= 2` layouts, `support > contradict`)—evaluated on strictly held-out layouts without `max(original, retry)` pooling**: Never cite subset or retry-pooled recovery rates as standalone autonomous RSI gains (`See`: [`recursive-improvement.md`](../rules/recursive-improvement.md), [`rsi-compass-three-tier-research-self-improvement-benchmark`](rsi-compass-three-tier-research-self-improvement-benchmark.md), [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md), [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md)).
