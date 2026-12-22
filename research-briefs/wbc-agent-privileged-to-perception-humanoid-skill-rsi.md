<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# WBC-Agent: Scaling Open-Ended Humanoid Skill Self-Improvement via Masked Body-Part Programs, Dependency Regression Gates & Agentic Perception Grounding

> **Source**: *WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control* — Siheng Zhao, Toan Nguyen, Ting-Hsuan Chen, Louison Lu, Daniel Seita, & Yue Wang (arXiv:2612.32725) (`src:2612-32725`)  
> **Category**: `cs.RO` (2026-12-20)  
> **Triage**: **Research Brief** (`1,372`-agent-hour open-ended humanoid RSI stack over frozen `ScaleBFM` on `Unitree G1` + `100`-task `WBC-Bench`, decoupling privileged-state skill-program discovery from closed-loop `Agentic Grounding` and `ACT` `Program-to-Policy Distillation`; contributes embodied privileged-to-perception RSI rules to [`recursive-improvement.md`](../rules/recursive-improvement.md))  
> **Project**: `https://wbc-agent.github.io`

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8/10`) — concrete `4`-agent system (`Exploration Agent` + `Skill Development Agent` on `Claude Opus 5.5`; `Grounding Agent` + `Execution Agent` on `GPT-6.1 Sol`) targeting `ScaleBFM`'s link-masked root-relative Cartesian preview interface $(\mathcal{B}_t, \mathcal{G}_t) = p(o_{\le t}, g; \mathcal{L})$ (`Eq. 1`), dual-simulator `MuJoCo` physics + `Isaac Sim` rendering, `Fast-FoundationStereo` infrared stereo depth, and `ResNet-18` `ACT` visuomotor distillation.
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `WBC-Agent` is an **end-to-end robotics stack** coupled to `Unitree G1` + pretrained `ScaleBFM` whole-body control and `MuJoCo`/`Isaac Sim` co-simulation. Its generalizable agentic-engineering components—dependency-analyzed regression gating (`"DO: Pass every self-modification through one acceptance gate"`), multi-seed embodied skill checkpointing ([`roborsibench-embodied-skill-dag-transfer-benchmark.md`](roborsibench-embodied-skill-dag-transfer-benchmark.md)), and asynchronous program synthesis off the real-time control loop—span multiple distinct lifecycle stages rather than a single drop-in subtask.
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`32 / 100 < 60`). Capturing `WBC-Agent` as a Research Brief + Rule entry distills its four quantitative architectural principles: **masked partial-body goal interfaces over dense motion references, dependency-traced regression gates paired with diagnostic perturbation ledgers, and decoupling privileged-state program synthesis from sim-and-real-matched `Agentic Grounding` vs. visuomotor distillation**.

---

## Core Concept

Direct LLM control of legged humanoids fails even when simulation physics is artificially paused during inference (`8.8%` [`21 / 240`] success at `1,200.0 s` and `$3.513`/episode for `Claude Opus 5.5 max, pause`, dropping to `3.3%` [`8 / 240`] under real-time physics, `Table I`), while synthesizing dense full-body joint references (`SONIC`) forces coding agents to solve high-dimensional balance and contact coordination in Python (`78%` corner pass rate at `$19.2` and `35M` tokens/skill; `28%` at `$22.4` and `41M` tokens for `3`-point targets, `Figure 6`).

**`WBC-Agent`** (`arXiv:2612.32725`) decouples **timescale**, **control abstraction**, and **privileged discovery vs. perceptual deployment** across four specialized agents over a frozen whole-body behavior foundation model (`ScaleBFM`):

1. **Executable Skill Programs Over Masked Partial-Body Goals (`§III-A`, `Figure 6`)**:
   - Instead of calling an LLM at control rate or specifying dense full-body trajectories, the `Skill Development Agent` writes zero-LLM-runtime Python skill programs $(\mathcal{B}_t, \mathcal{G}_t) = p(o_{\le t}, g; \mathcal{L})$ that constrain **only task-relevant body links** $\mathcal{B}_t$ with root-relative Cartesian pose goals $\mathcal{G}_t$ (dynamically switching link masks mid-skill when needed, e.g., pelvis-only takeoff $\to$ pelvis+ankle touchdown raising stair-hopping `80% -> 99%`, `§IV-E`), leaving `ScaleBFM` to regulate full-body balance continuously.
2. **Library-Conditioned Open-Ended Exploration, Dependency Regression Gates & Diagnostic Perturbation Ledgers (`§III-B`, `Figure 7`)**:
   - The `Exploration Agent` inspects $\mathcal{L}_n$ (interfaces, pass records, and **known perturbation limitations**) plus web search to synthesize new challenges $\tau_n = (g_n, \mathcal{E}_n, C_n)$—acquiring missing skills, repairing fragile conditions, or composing multi-stage tasks—while the `Skill Development Agent` iteratively refines $p_n^{(k)}$ using privileged simulator state, per-step tracking logs, and rendered keyframes.
   - An **independent verification stage** re-executes candidates against $C_n$, attaches regression tests, and uses **static code-dependency analysis** to accept library edits **iff every affected downstream test matches or exceeds its recorded pass count** (`0` broken skills vs. `12` cumulative broken skills across `6` rounds without the gate, `Figure 7`).
   - Crucially, **perturbation stress tests** (observation noise, action delays, dynamics variations, external pushes) run as **diagnostic metadata rather than hard retention blockers**: failure modes are logged as `known limitations` in $\mathcal{L}_{n+1}$ so the `Exploration Agent` schedules targeted repair challenges without throwing away newly discovered behaviors.
3. **Two Deployment Routes From Privileged Programs to Perceptual Hardware (`§III-C`, `Figure 3`, `Table II`)**:
   - **Route A — `Agentic Grounding` (Closed-Loop Observation-Interface Replacement)**: A `Grounding Agent` (`GPT-6.1 Sol`) iteratively replaces privileged simulator state reads behind a shared typed observation adapter (`AnyDrawerObs`: `Grounding DINO` open-vocab detection, `SAM` promptable segmentation, proprioception + FK, agent-trained contact classifiers from simulated rollouts, and **`Fast-FoundationStereo` stereo-image depth estimation used identically in both `Isaac Sim` and on the physical `Unitree G1`'s infrared stereo pair**), allowing the verified skill program logic to run unchanged (`0` lines changed in `AnyDrawerOpener(obs).step(obs)`). At runtime, an `Execution Agent` composes grounded programs and optional VLA/WAM policies across stages.
   - **Route B — `Program-to-Policy Distillation`**: Uses privileged skill programs + `ScaleBFM` as zero-human-cost behavioral teachers (`1,000` simulated RGB + proprioception rollouts/skill) to train `ResNet-18` `Action Chunking with Transformers` (`ACT`, `1 s` chunks + temporal ensembling) visuomotor student policies.

---

## Key Findings

### 1. `1,372`-Hour Capability Scaling & `~92x` Online Reasoning Speedup (`Table I`, `Figure 1`)

Over `1,372` agent-hours of autonomous exploration, `WBC-Agent` grew its verified repertoire to **`188` skills (`168` individual + `20` long-horizon compositions**: `37` locomotion, `59` whole-body, `33` tabletop, `39` articulated, `20` long-horizon), scaling `WBC-Bench` success (`60` held-out tasks $\times$ `4` seeds = `240` episodes out of `100` benchmark tasks [`36` long-horizon]) monotonically from **`15%` (`175 h`) to `67%` (`161 / 240` at `1,372 h`)**:

| Method / Category (`WBC-Bench`, `240` episodes, `Table I`) | Task Success | Mean LLM Time / Episode | Mean LLM Cost (`USD`) | Planning Steps |
|:---|:---:|:---:|:---:|:---:|
| `Haiku 5.5` (`medium`, real-time sim) | `0%` (`0 / 240`) | `19.2 s` | `$0.002` | `4.5` |
| `Opus 5.5` (`medium` / `max`, real-time sim) | `3.3%` (`8 / 240`) / `3.3%` (`8 / 240`) | `50.3 s` / `61.1 s` | `$0.118` / `$0.143` | `8.4` / `9.1` |
| `Opus 5.5` (`medium, pause` / `max, pause`) | `6.7%` (`16 / 240`) / `8.8%` (`21 / 240`) | `116.2 s` / `1,200.0 s` | `$0.286` / `$3.513` | `16.5` / `19.6` |
| **`WBC-Agent` Overall (Grounded, Real-Time Sim)** | **`67%` (`161 / 240`)** | **`13.0 s`** (`~92x` faster than `Opus max, pause`) | **`$0.033`** (`106x` cheaper) | **`3.4`** |
| └─ Breakdown: `Locomotion` / `Articulated` / `Tabletop` / `Whole-body` / `Cross-category` | **`96%` (`46/48`)** / **`78%` (`25/32`)** / **`60%` (`24/40`)** / **`56%` (`45/80`)** / **`52%` (`21/40`)** | `9.1 / 6.5 / 17.4 / 13.8 / 17.1 s` | `$0.022 / $0.016 / $0.046 / $0.034 / $0.041` | `2.8 / 1.6 / 4.2 / 3.6 / 4.4` |

### 2. Interface Cost, Regression Gating, `Agentic Grounding` vs. Distillation & Emergent Skills (`Table II`, `Figures 6–7`, `§IV-C–E`)

- **Masked Partial-Body Interface Efficiency (`Figure 6`, `5` skills)**: `ScaleBFM` masked body-part goals hit **`100%` corner-case pass rate at `$9.1`/skill (`18M` tokens, `66 min`)**, cutting cost by **`52.6%`–`59.4%`** while gaining **`+22` to `+72` pp** over dense `SONIC` (`78%`, `$19.2`, `35M` tokens, `107 min`) and `3`-point `SONIC` (`28%`, `$22.4`, `41M` tokens, `132 min`).
- **`Agentic Grounding` (`87.5%`) vs. `ACT` Distillation (`77.3%`, `Table II`, `64` episodes/skill)**:
  - Coarse/medium manipulation transferred cleanly via both routes (`box_pickup`: `100%` `[64/64]` across Privileged, Grounded, and Distilled; `open_drawer`: `100%` Privileged, `95.3%` `[61/64]` Grounded, `100%` `[64/64]` Distilled; `place_bottle`: `98.4%` `[63/64]` $\to$ `82.8%` `[53/64]` Grounded vs. `76.6%` `[49/64]` Distilled).
  - On **small-target precision (`press_button`)**, `Agentic Grounding` retained **`71.9%` (`46 / 64`)** vs. **`32.8%` (`21 / 64`)** for `1,000`-demo `ACT` distillation (**`+39.1` pp advantage**).
  - Running `Fast-FoundationStereo` identically in sim and on the `Unitree G1` head IR stereo pair cut 95th-percentile floor-plane depth residuals `1–2 m` ahead from **`31 mm` (native depth) to `10–15 mm`** and raised recovered floor coverage from **`23%–26%` to `38%`**.
- **Four Emergent Self-Improvement Behaviors (`§IV-E`)**: (1) *Active perception* composing crouch + reset when standing view occluded a ledge (**`50% -> 100%`**); (2) *Interaction-driven load adaptation* inferring box mass from early-lift hand height-tracking error and carrying heavy loads lower (**`38% -> 94%`**); (3) *Dynamic mid-skill `ScaleBFM` mask switching* on stair hopping (**`80% -> 99%`**); and (4) *Proprioceptive `6-DoF` camera self-calibration* aligning FK-posed arm meshes against image silhouettes under mount randomization (**`13% -> 94%`**).

---

## HTML-vs-PDF & Manuscript Audit Notes

1. **Corrupted LaTeXML Figure Cross-References (`HTML lines 364, 410, 416, 456, 469, 474` vs. `PDF pp. 6–7`)**: In `html.txt`, inline references to `Fig. 5` (`Scene variants`) and `Fig. 6` (`ScaleBFM vs. SONIC ablation`) both mis-render as **`Fig. 7`**, while references to `Fig. 1` expand to the full paper title (`Fig. WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control`). The compiled `10`-page `pdf.txt` (`pp. 6–7`) resolves every figure reference accurately.
2. **Vector-Only Category Counts & Token/Time Budgets in PDF (`Figures 1, 4, 6`, `PDF pp. 1, 5, 7`)**: Only the PDF vector graphics report the exact `5`-category skill breakdown (`188 = 37 + 59 + 33 + 39 + 20`, exploration checkpoints `175 / 345 / 527 / 854 / 1372 h`, and `"about 92× less LLM time"` in `Fig. 1`), per-category `WBC-Bench` total/long-horizon counts (`26 [5] + 20 [4] + 16 [3] + 18 [4] + 20 [20] = 100 [36]` in `Fig. 4`), and per-skill token/minute budgets (`18M` tok / `66 min` vs. `35M` / `107 min` vs. `41M` / `132 min` in `Fig. 6`).
3. **Preliminary Hardware Evaluation Scope (`§I`, `§IV-C`)**: While `WBC-Bench` simulation covers `60` tasks (`240` episodes) and `Table II` runs `64` episodes $\times$ `4` skills, physical `Unitree G1` demonstrations (`4` individual skills + `2` long-horizon tasks: bar-crawl box delivery and pedal-bin bottle disposal) are qualitative feasibility demonstrations without multi-trial hardware success-rate tables.

---

## Relevance to Praxis

- **Three-Stage Embodied Skill RSI Architecture (`recursive-improvement.md`)**: Establishes a clean engineering separation for embodied and cyber-physical coding agents: (1) synthesize zero-LLM-runtime programs over **sparse masked goal interfaces** using privileged simulator diagnostics + **code-dependency-traced regression gates** (logging perturbation failures as repair backlog metadata rather than blocking initial retention), (2) bridge sim-to-real via **observation-adapter `Agentic Grounding`** using identical perception models (`Fast-FoundationStereo`) across simulator RGB and physical stereo cameras (`87.5%` vs. `77.3%` distillation, `+39.1` pp on small targets), and (3) reserve end-to-end visuomotor distillation (`ACT`/VLA) for coarse, latency-critical routines where `1,000` teacher rollouts saturate (`100%` `box_pickup`/`open_drawer`).

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Checkpoint multi-seed disk-verified skill incumbents and guard prerequisite-DAG skill inheritance against geometric negative transfer in continuous-physics embodied RSI"`, `"DO: Gate autonomous meta-proposer method texts for embodiment-agnostic generality, enforce unobservable body clearances in the motion layer, and verify meta-updates over independent inner runs"`, and `"DO: Pair embodied VLA action chunks with RGB-D world-model variable-prefix review, online forecast-drift interrupts, and arm-only IK wrist refinement"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Cross-verify safety-critical robot program rules against live physical sensors, test development and deployment perturbations separately, and gate VLA demonstration rollouts on trajectory safety"`
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Dependency-analyzed skill regression gates, diagnostic perturbation limitation ledgers, and privileged-to-perception grounding pipelines
- **Related Skills**:
  - [`execution-driven-environment-repair`](../skills/execution-driven-environment-repair/SKILL.md) — Iterative execution-feedback repair of environment/observation adapters (`WEFT`, `arXiv:2609.36887`)
  - [`reciprocal-p2h-h2p-coevolution`](../skills/reciprocal-p2h-h2p-coevolution/SKILL.md) — Reciprocal policy-to-harness and harness-to-policy embodied co-evolution (`RoboEvo^2`, `arXiv:2611.34675`)
- **Research Briefs**:
  - [`roborsibench-embodied-skill-dag-transfer-benchmark.md`](roborsibench-embodied-skill-dag-transfer-benchmark.md) — Continuous-physics embodied RSI benchmark and skill-DAG transfer failure modes (`RoboRSIBench`, `arXiv:2612.25122`)
  - [`thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md`](thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md) — Predictive RGB-D VLA review and dual-loop harness refinement on humanoids (`Thinker-RSI`)
  - [`grounded-robot-harness-rsi-level-audit.md`](grounded-robot-harness-rsi-level-audit.md) — Embodiment-agnostic meta-improver gates and motion-layer clearance floors (`GroundedRSI`)
  - [`cap-safe-agent-generated-robot-program-robustness.md`](cap-safe-agent-generated-robot-program-robustness.md) — Separate development vs. deployment perturbation verification for robot code (`CaP-Safe`)

## Sources

- Zhao, S., Nguyen, T., Chen, T.-H., Lu, L., Seita, D., & Wang, Y. (2026). *WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control*. `arXiv:2612.32725` (`src:2612-32725`). Project: `https://wbc-agent.github.io`.
