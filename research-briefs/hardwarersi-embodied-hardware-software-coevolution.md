<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# HardwareRSI: Closed-Loop Recursive Self-Improvement Across Robot Mechanisms, Sensors & Control Software

**Paper**: *Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware* (`arXiv:2611.39816`)  
**Authors**: Yida Yang, Ao Zhou, Wei He, & Guang Chen (Physical Intelligence Lab, Tongji University; Shanghai Innovation Institute; Robotscale AI)  
**Category**: `cs.RO` (2026-11-29)  
**Triage**: **Research Brief** (`36`-task `HardwareRSI-Bench` robotic manipulation benchmark + single-model `CadQuery`/`MuJoCo`/`Embodify` hardware-and-software co-evolution study + physical `AgileX NERO` sleeve validation)  
**Code / Benchmark**: Built on `Embodify` (`17` `MCP` tools), `CadQuery` (`v2.8.0`), `robosuite`, and `MuJoCo` (no public benchmark repository URL is stated in the v1 manuscript)

---

## Why Not a Standalone Skill?

`HardwareRSI` (`arXiv:2611.39816`) extends embodied recursive self-improvement from software-only control scripts and skills $S_k$ to the physical morphology and sensor configuration $D_k$ through which the robot acts and observes. However, under [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), the concrete mechanism—synthesizing `CadQuery` `.py` part geometries (`STL` meshes with `2 mm` minimum wall thickness and `1 m` maximum span) and `MuJoCo` `assembly.json` mounting trees from a robotics catalog (`suction cups`, `borescopes`, `linear actuators`, `multi-turn servos`, `spring-loaded slides`)—is domain-bound to robotic manipulation hardware co-design rather than transferable across `3+` general software-agent project types. Furthermore, the experimental evaluation tests a single frontier model (`GPT-6 Astra` at `high` reasoning effort in `Codex CLI`, `1` session per task, zero multi-seed variance) without quantitative component ablations (`w/o preview_design`, `w/o sensor repositioning`, or matched software-only RSI budgets beyond initial-hardware $D_0$ trials) and mounts candidate designs directly without a held-out statistical non-regression gate (`19` design versions were needed on `Confined spaces` to cover `3` family tasks, and `0` single design solved all `3` `Dual contacts` tasks). General environment/tool repair and bounded harness evolution are already covered as portable procedures in [`execution-driven-environment-repair`](../skills/execution-driven-environment-repair/SKILL.md) (`WEFT`), [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) (`RRSI`), and [`reciprocal-p2h-h2p-coevolution`](../skills/reciprocal-p2h-h2p-coevolution/SKILL.md) (`RoboEvo^2`), so `HardwareRSI` belongs as a **Research Brief** paired with an embodied hardware/observability rule in [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

In `HardwareRSI`, a single language-model agent $\pi$ (`GPT-6 Astra` at `high` reasoning effort in `Codex CLI`) operates and redesigns a manipulator across up to $R = 30$ attempts per single-task session ($N = 5,000$ control steps of `50 ms` = `250 s` horizon per attempt; only robot-motion commands consume control steps; object-placement tasks require the entire object at rest on target for `0.5 s`):

- **Initial hardware ($D_0$) & editable design space ($\mathcal{D}$)**: Simulation starts with a fixed-base `7`-DoF `Franka Panda` arm, a `Franka Hand` (`2` short fingers, `80 mm` stroke), `1` wrist camera, and `1` fixed overview camera. Through `CadQuery` part scripts (`printable plastic` or `rubber`) and `assembly.json` mounting specifications, the agent can attach parts/devices anywhere on the arm or prior additions, or replace/remove the hand, fingers, or wrist camera. Parts may carry free joints, spring-loaded joints, linear actuators, or servos (including multi-turn/continuous mode), drawing from a catalog of grippers, suction cups, cameras, borescopes, and force, tactile, and range sensors.
- **Information boundary & execution feedback ($E_k$)**: Through `17` `Embodify` tools exposed via `Model Context Protocol` (`MCP`), each motion returns multi-camera RGB images, joint/actuator/sensor readings, and explicit motion-stop diagnostics (stall short of target, joint position/torque limit, singular configuration, or excessive contact force). At attempt end, the evaluator reports only binary completion $c(\tau) \in \{0, 1\}$ and step count $|\tau|$—never internal simulator evaluation state (avoiding [`criteria-exposure-verifier-overfitting.md`](criteria-exposure-verifier-overfitting.md)).
- **Lexicographic ceiling vs. epistemic hardware updates (`Eqs. 1–2`)**: Attempts are ranked lexicographically by $(c(\tau), -|\tau|)$. Revising software $S$ optimizes within a fixed hardware ceiling $V_T(D) = \max_S (c(\tau), -|\tau|)$, whereas proposing $(D_{k+1}, S_{k+1}) = \pi(E_0, \dots, E_k)$ both raises $V_T(D_{k+1})$ and alters which contacts and camera views are observable in $E_{k+1}$.
- **Zero-attempt `preview_design` preflight vs. `load_design`**: Before spending an attempt, `preview_design` compiles each `CadQuery` part in isolation (verifying a closed, connected solid with thickness $\ge 2\text{ mm}$ and length $\le 1\text{ m}$ before `STL` export), assembles the robot in `MuJoCo` to verify mounting relationships, component overlap, rated actuator force/torque/payload limits, collision geometry, and flat-surface suction sealing, and renders camera previews from proposed poses. Calling `load_design` (with a mandatory change-rationale note) mounts $D_{k+1}$ and starts a new attempt. Design files, logs, and notes persist across attempts and context compaction; in multi-task family sessions (`m = 3` tasks sharing `mR = 90` attempts), content-addressed hardware versions track per-task completions so the agent can revert to earlier designs.

**Manuscript Verification Notes (`_html.txt` vs. `_pdf.txt` cross-checked)**:
1. **Identical quantitative tables & prose across HTML and PDF**: Every numeric figure in `Abstract`, `§I–V`, and `Table I` matches identically between `2611.39816_html.txt` and `2611.39816_pdf.txt` (`36` tasks = `4` five-task families + `4` four-task families; `3 + 30 = 33` completed).
2. **LaTeXML figure-reference expansion defect in HTML**: In `2611.39816_html.txt` (`lines 60–63, 71–73, 242–243, 518–519`), every `\ref` to `Fig. 1` was expanded by LaTeXML into the full paper title (`"Fig. Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware (b)"`), whereas `2611.39816_pdf.txt` (`pages 2, 4, 5, 7`) renders `Fig. 1`, `Fig. 1(b)`, and `Fig. 1(c)` properly.
3. **PDF-only vector diagram dimensions (`Figs. 1, 2, 4`)**: `2611.39816_pdf.txt` preserves concrete CAD/scene measurements omitted from HTML body prose, including the `250 mm` deep bin (`v1`: `stem.py` `.circle(.012).extrude(.290)` for a `290 mm` rod; `v2`: wrist camera `pos[0] 0.05 -> -0.05`; `v3`: `shaft.py, tip.py`; `v4`: `"material": "rubber"`), physical sleeve scripts (`left.py, right.py`), and `Fig. 4`'s `8` per-family failure-to-design callouts (e.g., screw `150 mm` down a `30 mm` slit vs. `40 mm` finger reach $\to$ `180 mm` fingers `160 mm` forward; `180 mm` forward gripper mount; `40 mm` sideways suction cup; `6 × 3 mm` thick `100 mm` fingers; `1 mm` over-press $\to$ sprung slide).
4. **Overlapping H3 step-reduction counts (`19 + 11 > 28`) & absent software-only baseline**: Among `29` tasks solved at least twice, `28` reduced step count—occurring with unchanged hardware on `19` tasks and after a hardware change on `11` tasks (`19 + 11 = 30 > 28` because individual tasks exhibited both patterns sequentially, `§IV-B`). No separate `30`-attempt software-only RSI baseline was run; on `28/30` redesigned tasks the agent diagnosed a limitation on $D_0$ first, while on `2/30` tasks it proposed $D_1$ before isolating a specific failure on $D_0$.

---

## 2. Core Empirical Findings

### Finding 1: Closed-Loop Hardware Redesign Unlocks `30` Tasks Where Original Morphology Solves Only `3/36` (`H1`, `Table I`)

Across `HardwareRSI-Bench` (`36` simulated industrial/warehouse/lab tasks, `R = 30` attempts/task; median `6` attempts/session overall, median **`4` attempts** to first success among solved tasks):

| Task Family (`Table I`) | Tasks | Solved w/ Original $D_0$ | Solved w/ Any Design | Median Step Reduction (`H3`) | Shared Family Design (`H2`, `3` tasks / `90` attempts) |
|:---|:---:|:---:|:---:|:---:|:---:|
| `Confined spaces` (openings narrower than hand) | `5` | `0` | **`5`** | `13%` | `yes (v19)` (by attempt `45`) |
| `Insertion` (sub-mm clearance / hidden holes) | `5` | `1` | **`5`** | `16%` | `yes (v1)` (by attempt `10`) |
| `Dual contacts` (hold one contact, act with another) | `5` | `0` | **`4`** | `18%` | **`no`** |
| `Restricted view` (marks invisible to $D_0$ cameras) | `5` | `1` | **`5`** | **`62%`** | `yes (v2)` (by attempt `14`) |
| `Flush and edge` (zero under-object finger clearance) | `4` | `0` | **`4`** | `25%` | `–` |
| `Large and round` (`> 80 mm` span or rolling against flat pads) | `4` | `1` | **`4`** | `19%` | `–` |
| `Force control` (prescribed force window; $D_0$ lacks force sensor) | `4` | `0` | **`2`** | `27%` | `–` |
| `Rotation` (multi-turn revolutions beyond wrist limits) | `4` | `0` | **`4`** | `31%` | `–` |
| **All Families** | **`36`** | **`3` (`8.3%`)** | **`33` (`91.7%`)** | **`22%`** | **`3 / 4` families** |

- **Constraint-matched mechanism & sensor selection**: On **`30/30`** tasks solved after redesign, the agent logged a specific limitation before proposing $D_1$ (`28/30` directly from $D_0$ execution traces). **`23/30` (`76.7%`)** redesigned solutions incorporated an active, compliant, or perceptual device rather than passive plastic geometry alone: **every** redesigned `Restricted view` task (`4/4`) mounted a **lit borescope**, **every** `Dual contacts` task (`4/4`) added a **linear actuator**, **every** `Rotation` task (`4/4`) mounted a **multi-turn/continuous servo**, and **both** solved `Force control` tasks (`2/2`) used a **passive spring-loaded slide** (highlighting that closed-loop force-window control remained the hardest bottleneck at **`2/4 = 50%`** completion).

### Finding 2: Epistemic Sensor Redesign Drives Multi-Generation Hardware Co-Evolution (`21/30` Tasks)

On **`21 of 30` (`70.0%`)** tasks solved after redesign, operating $D_1$ exposed a previously hidden physical constraint that guided $D_2 \dots D_k$:
- **Sensor relocation unlocks mechanism diagnosis (`Fig. 1b`)**: In the `250 mm` deep-bin bracket retrieval task, $D_0$ stalled on the bin rim; $D_1$ (`290 mm` rod + suction cup) reached the bottom, but the rim occluded the wrist camera; moving the wrist camera (`pos[0]: 0.05 -> -0.05`) in $D_2$ failed the grasp *yet revealed that the bracket's flat face was too narrow to seal*, driving the switch to long fingers ($D_3$) and high-friction rubber tips ($D_4$, success).
- **Iterative kinematic + perceptual refinement**: In the `5`-turn crank task, $D_1$ (multi-turn servo + offset socket) drove the robot wrist to its joint limit; $D_2$ rotated the servo sideways; $D_3$ added a camera to inspect socket-to-crank engagement; and $D_4$ (square socket) completed all `5` revolutions.

### Finding 3: Multi-Task Generalization (`H2`) Exposes Cross-Task Hardware Interference Without Regression Gating

- **Within-family sharing (`3/4` families)**: Under a shared `90`-attempt budget where control scripts could vary per task while **one** hardware design had to pass all `3` tasks, `Insertion` converged on `v1` by attempt **`10`** and `Restricted view` on `v2` by attempt **`14`**. However, `Confined spaces` cycled through **`18` partial designs** solving different task subsets before **`v19`** solved all `3` at attempt **`45`**, and **`Dual contacts` failed (`0` single design solved all `3` tasks)**.
- **Cross-family sequential assembly**: On a `4`-stage electronic module assembly task spanning `4` distinct families in one workspace without tool changes between stages, the **`8th` hardware design** completed all `4` stages on **attempt `12`**.

### Finding 4: Post-Success Co-Optimization Cuts Execution Steps by Median `22%` (`H3`) & Transfers to Physical PLA Sleeves (`§IV-C`)

- **Amortizing runtime motion into static geometry (`Fig. 5`)**: Among **`29`** tasks completed $\ge 2$ times, **`28/29` (`96.6%`)** achieved shorter subsequent runs (**`22%` median control-step reduction**; up to **`62%`** median in `Restricted view`), via control refinement on unchanged hardware (`19` tasks, e.g., `tray-carrying` **`462 -> 174`** steps, `-62.3%`) and/or further hardware revisions (`11` tasks, e.g., `crank` locating sleeve **`3,551 -> 1,101`** steps, `-69.0%`). In `plate-handling`, the agent measured a **`76°`** flipper angle reached via motion in $D_2$ and built that exact `76°` resting angle into $D_3$, cutting execution from **`305` to `205` steps (`-32.8%`)**.
- **Physical `AgileX NERO` validation (`Fig. 1c`)**: Controlling a `7`-DoF `AgileX NERO` arm + `Pika` gripper (`~90 mm` span) + wrist `Intel RealSense D405` depth camera on a wide box lift, `GPT-6 Astra` observed corner-grasp slip on Attempt 1, synthesized `CadQuery` finger-widening sleeves (`left.py, right.py`), lifted the box flat in **`15.6 s`** once `PLA`-printed sleeves were mounted, and refined control with the same sleeves to **`9.0 s` (`-42.3%` lift time)**.

---

## 3. Practical Implications for Agent Engineering

1. **Separate software-bug retries from structural hardware/interface ceiling diagnosis**: When motion or tool telemetry reports repeated geometric stalls, joint/torque limits, or occluded camera views, continuing pure control-code RSI (`S_k` only) wastes attempt budgets below a fixed physical ceiling $V_T(D_0)$ (`3/36` tasks solved on $D_0$ vs. `33/36` with $D_k$).
2. **Gate physical or environment-mutating proposals behind a zero-attempt structural/simulation preflight (`preview_design`)**: Checking manifold solid closure, `>= 2 mm` wall thickness, `<= 1 m` bounds, `MuJoCo` collision/payload ratings, and synthetic camera views *before* `load_design` prevents broken CAD scripts from burning episode budgets or damaging physical actuators (and on real hardware, always pair synthesized control scripts with an independent kill switch per [`controlanything-on-demand-generative-ui.md`](controlanything-on-demand-generative-ui.md)).
3. **Treat sensor/observability placement as a first-class RSI action**: When execution fails behind an occlusion or uninstrumented contact (`D_1` deep bin, `Restricted view` `62%` step cut), modifying *where or what the agent senses* (`camera pose`, `borescope`) unlocks causal failure attribution that blind trajectory retries cannot infer.
4. **Enforce multi-task non-regression gating when promoting shared hardware/tool designs**: Because `Confined spaces` required `19` versions (`45` attempts) to avoid trading off sibling tasks and `Dual contacts` admitted no single shared design, never overwrite an incumbent shared design on single-task discovery alone—track content-addressed versions per task and gate persistent promotion via `"DO: Pass every self-modification through one acceptance gate"` in [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md).

---

## Cross-References

- **Rules**:
  - [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Audit outcome observability, rollout scarcity, and structural preconditions before porting iterative multimodal improvement mechanisms, and subtract stateless retry baselines"`, `"DON'T: Conflate reasoning effort with algorithmic ability"`, and `"DO: Alternate model weight updates and harness search"`
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Trust child-process stdout acknowledgements as proof of physical actuator execution, and always pair agent-synthesized hardware control loops with an out-of-band kill switch"` and `"DO: Gate irreversible actions on verified three-valued knowledge with minimum-cost deadline-feasible sensing covers while bounding optimistic reversible tries"`
- **Spec Templates**:
  - [`../specs/self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Bounded editable hardware/sensor scope, zero-attempt structural preflight checks, and multi-task acceptance gating
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Actuator torque/payload limits and out-of-band physical safety interlocks
- **Related Skills**:
  - [`reciprocal-p2h-h2p-coevolution`](../skills/reciprocal-p2h-h2p-coevolution/SKILL.md) — Reciprocal coding-harness and VLA policy co-evolution on fixed robot morphology (`RoboEvo^2`, `arXiv:2611.34675`)
  - [`asymmetric-knowledge-contingent-execution`](../skills/asymmetric-knowledge-contingent-execution/SKILL.md) — Explicit sensing actions to resolve unobservable physical preconditions (`AKR / Thoth`, `arXiv:2611.30179`)
  - [`execution-driven-environment-repair`](../skills/execution-driven-environment-repair/SKILL.md) — Execution-feedback-driven environment/tooling repair (`WEFT`, `arXiv:2609.36887`)
  - [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Non-regressing evolution inside a bounded editable set (`RRSI`, `arXiv:2609.24972`)
- **Research Briefs**:
  - [`embodied-harness-dual-agent-manipulation-self-improvement.md`](embodied-harness-dual-agent-manipulation-self-improvement.md) — Software-only `GPT-6 Astra` manipulation harness (`Embodied-Harness`, `arXiv:2611.27689`)
  - [`roboace-adversarial-curriculum-execution-coevolution.md`](roboace-adversarial-curriculum-execution-coevolution.md) — Alternating curriculum and execution software harnesses with zero-rollout world checks (`RoboACE`, `arXiv:2611.13034`)
  - [`recursive-self-improvement-physical-ai.md`](recursive-self-improvement-physical-ai.md) — `R0–R3` validation protocol for physical AI self-improvement (`arXiv:2610.29677`)
  - [`physevolve-executable-world-self-evolution.md`](physevolve-executable-world-self-evolution.md) — `MuJoCo`-grounded counterfactual physical validation (`PhysEvolve`, `arXiv:2610.34921`)
  - [`controlanything-on-demand-generative-ui.md`](controlanything-on-demand-generative-ui.md) — Agent-synthesized physical hardware bridges and out-of-band kill switches (`arXiv:2611.08321`)
  - [`criteria-exposure-verifier-overfitting.md`](criteria-exposure-verifier-overfitting.md) — Why hiding internal simulator grading predicates is mandatory in embodied RSI (`arXiv:2611.08318`)

## Sources

- Yang, Y., Zhou, A., He, W., & Chen, G. (2026). *Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware*. `arXiv:2611.39816` (`src:2611-39816v1`).
