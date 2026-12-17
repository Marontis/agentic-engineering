# RoboRSIBench: Benchmarking Recursive Self-Improvement and Skill-DAG Transfer in Embodied Agents

> Source: `src:2612-25122v1` — Hu et al. (`Shanghai Jiao Tong University` & `Shanghai AI Laboratory`), "RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents" (arXiv:2612.25122, Dec 2026)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## Classification: Research Brief (Contextual Knowledge)

This paper is classified as a **research brief** because it introduces an **NVIDIA Isaac Sim embodied RSI benchmark (`30` manipulation tasks arranged in `3`-tier prerequisite DAGs across `3` domains)** and a **host-authoritative, OS-sandboxed (`Landlock` + `seccomp` + hidden bare `Git` lineage) Playground–Exam evaluation protocol** rather than a single transferable agent skill. Its empirical audit of two representative embodied self-improvement paradigms—code-evolving `EmbodiedEvo` and memory-guided VLA planner `RPent` (`LingBot` `50`-waypoint chunks)—exposes **severe Peak-to-Last Playground retention collapse (`87.0 -> 16.0` in `Supermarket`)**, **autonomous `done`-declaration coupling**, and **simultaneous positive compositional transfer (`STR = 2.65`, `60%–80%` on `Supermarket C1` beating Direct Practice `40%`) alongside geometric negative transfer (`20% -> 0%` on `Kitchen B3`, `80% -> 20%` on `Lab B1`)**, informing [recursive-improvement.md](../rules/recursive-improvement.md) and [agent-evaluation-quality.md](../rules/agent-evaluation-quality.md).

---

## Benchmark Architecture: Continuous Physics, Skill DAGs & Host-Locked Git Lineage

`RoboRSIBench` addresses four gaps in static-episode robotic self-improvement testbeds:

### 1. Three Domains $\times$ Three-Tier Prerequisite DAGs (`30` Tasks, `34` Dependency Edges)

Each scene contains **`5` Level A (`Foundational`)**, **`3` Level B (`Extended`)**, and **`2` Level C (`Compositional`)** tasks linked by explicit prerequisite edges:
- **`Kitchen` (`10` tasks, `12` DAG edges)**: Mobile dual-arm `ALOHA AgileX` performing cabinet/drawer manipulation, spatial sorting, condiment pouring, and multi-stage meal preparation.
- **`Biological Laboratory` (`10` tasks, `11` DAG edges)**: Fixed single- and multi-arm `UR5e` cells with parallel grippers, pipette tools, and a dexterous hand operating thermal mixers, PCR cyclers, and centrifuges under **strict physical reaction deadlines** (e.g., `1 s` extraction window after thermal-mixer completion in `Lab C1`; `5 s` cycler-to-centrifuge transfer window in `Lab C2`).
- **`Supermarket` (`10` tasks, `11` DAG edges)**: Fixed and mobile `ALOHA AgileX` platforms with barcode scanners handling shelf restocking, checkout scanning, bagging, and fragile/heavy item ordering.

### 2. Continuous Deliberation-Coupled Physics & Stateful Non-Monotonic Progress

- **Single-Clock Real-Time Stepping**: Unlike pause-on-inference simulators, the host driver advances Isaac Sim physics, fluid pouring, object slip, and reaction timers **continuously while the LLM/VLM deliberates**.
- **Strict Control-Step Accounting**: Idle holds during deliberation, rejected/IK-infeasible commands, episode resets, and `30`-physics-step post-command settling frames are **not** deducted from the **`6,000`-control-step Playground budget** or **`2,000`-control-step Exam budget** (`66.7 s` at `30 Hz` / `80 s` at `25 Hz`), preventing agents from conserving step budgets via slow inference. Exhausting the Playground budget triggers a **`300 s` read-only consolidation grace period** (simulator closed) to finalize disk artifacts.
- **Non-Monotonic Progress ($r_k \in [0, 100]$) & Autonomous `done` Coupling**: Physical progress $r_k$ reflects live world state—dropping immediately back to `0` if a placed object slips, topples, or spills—and is visible only upon settle/reset in the Playground and **completely hidden during the Exam**. Final binary Exam success requires **both** terminal physical validity $c_T = 1$ **and** an accepted autonomous `done` declaration from the agent:

  $$y = \mathbf{I}\{\text{accepted declaration is done}\} \cdot c_T$$

### 3. OS-Sandboxed Playground–Exam Isolation & Branched Git Lineage

- **Kernel-Enforced Workspace Boundary**: Agent processes run under Linux `Landlock` + `seccomp` confinement restricting writes strictly to their persistent skill/memory workspace, blocking simulator memory inspection, reward scripts, and hidden bare `Git` repositories.
- **No-Leakage BranchedDAG Evaluation**: After each Playground session, the host commits the agent's disk workspace into a **hidden bare `Git` lineage tree**. Blind `5`-seed Exam trials fork read-only workspaces from the pre-exam commit, and downstream DAG prerequisite chains (`Anc(t)` in topological order) fork from clean pre-exam commits so Exam rollouts never leak experience into subsequent tasks. *(Note: in `EmbodiedEvo`, live Python interpreter globals persist across resets within one Playground session, whereas only disk-persisted files survive into the locked Exam commit.)*

---

## Empirical Findings: `EmbodiedEvo` vs. `RPent`

`Hu et al.` evaluate two weight-free RSI architectures across all `15` Level A tasks and `75` blind Exam trials per regime (`15` Level B/C targets $\times$ `5` matched held-out seeds across **No Practice**, **Direct Practice** on target $t$, and **DAG Transfer** practicing only strict ancestors $\mathrm{Anc}(t)$):

### 1. Peak-to-Last Playground Retention Collapse (`Table 7`, `15` Level A Tasks)

| Agent Architecture | Mean `First` Progress | Mean `Peak` Progress | Mean `Last` Progress | Tasks Improved (`Peak > First`) | Tasks Regressed (`Last < Peak`) | Worst Domain Collapse (`Peak -> Last`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`EmbodiedEvo`** (code-centric Python skill evolution) | `44.7` | **`88.0`** (`10/15` hit `100`) | **`59.3`** (`-28.7` vs. Peak) | `9 / 15` | **`6 / 15`** | **`Supermarket A1–A5`: `87.0 -> 16.0`** (regressed on **`5/5`** tasks after overwriting working scripts on new seeds!) |
| **`RPent`** (memory-guided planner + frozen `LingBot` VLA) | `42.7` | **`83.7`** (`10/15` hit `100`) | **`75.9`** (`-7.8` vs. Peak) | `9 / 15` | **`3 / 15`** | `Lab A2`: `60.0 -> 0.0` |

Without an incumbent-preserving multi-seed regression gate, `EmbodiedEvo` repeatedly hit `100` progress on one Playground seed and then **overwrote its working control module** while chasing failures on a subsequent seed (or relied on in-memory Python state never serialized to disk), losing `-71.0` progress points across `Supermarket` Level A before the Exam even began.

### 2. Direct Practice vs. Prerequisite-Only DAG Transfer (`Tables 8–10`)

- **Direct Practice Gains & Regressions (`Table 8`, `5` `Supermarket` Level B/C Targets)**: Practicing directly on target task $t$ lifted mean Exam SR from `8.0% -> 24.0%` (`+16.0` pp) for `EmbodiedEvo` (`B2` `0% -> 80%`, `C1` `20% -> 40%`, **but regressed `B1` `20% -> 0%`**) and from `12.0% -> 20.0%` (`+8.0` pp) for `RPent` (`B1` `0% -> 40%`, `B3` `0% -> 20%`, **but regressed `C1` `60% -> 40%`**), while `C2` remained at `0%` for both.
- **Compositional DAG Transfer Outperforming Direct Practice (`Tables 9–10`, All `15` Level B/C Targets)**: Practicing **only** prerequisite ancestors $\mathrm{Anc}(t)$ (zero target exposure) lifted `15`-task macro-mean Exam SR by **`+5.3` pp for both agents** (`EmbodiedEvo`: **`10.7% -> 16.0%`**, progress `25.9 -> 34.2` [`+8.3` pts]; `RPent`: **`18.7% -> 24.0%`**, progress `32.5 -> 36.2` [`+3.7` pts]):
  - On compositional `Supermarket C1`, **DAG Transfer beat Direct Practice for both agents** (`EmbodiedEvo` **`60%` vs. `40%`** [No Practice `20%`]; `RPent` **`80%` vs. `40%`** [No Practice `60%`]).
  - On `Supermarket B3`, `EmbodiedEvo` achieved a progress **Skill Transfer Rate $\mathrm{STR} = \Delta_T / \Delta_D = 42.4 / 16.0 = 2.65$** (`4.0` No Practice $\to$ `20.0` Direct $\to$ `46.4` DAG Transfer, though binary SR remained `0/5`).
- **Severe Geometric Negative Transfer & Long-Horizon Ceiling**: When downstream geometry, fixture layout, or contact constraints reversed ancestor motion assumptions, unguarded skill inheritance caused sharp regressions:
  - **`Kitchen B3` dropped to `0%` SR for both agents** (`EmbodiedEvo`: `61.2` progress / `20%` SR $\to$ **`36.0` / `0%`**; `RPent`: `54.4` / `20%` $\to$ **`27.6` / `0%`**).
  - **`Lab B1` plunged from `89.3` progress / `80%` SR to `52.7` / `20%` SR** on `EmbodiedEvo` (dragging `EmbodiedEvo`'s entire `Biological Laboratory` scene SR down from `16.0%` to `4.0%`), while **`8 of 15` Level B/C targets remained at `0%` SR across every regime** (including time-critical `Lab C1` and `Lab C2` when deliberation latency missed the `1 s` and `5 s` reaction windows).

---

## Why Not a Skill?

`RoboRSIBench` is an `Isaac Sim` simulation benchmark and host-side `Landlock`/`seccomp`/bare-`Git` evaluation harness rather than a general-purpose skill procedure for an agent to load at runtime. Its transferable engineering principles—checkpointing peak multi-seed disk-verified artifacts instead of shipping `Last`-attempt Playground overwrites, gating ancestor skill inheritance on geometric/kinematic compatibility, accounting for real-time physics progression during LLM deliberation, and decoupling live interpreter memory from committed disk artifacts—belong as always-active guardrails in [recursive-improvement.md](../rules/recursive-improvement.md) and [agent-evaluation-quality.md](../rules/agent-evaluation-quality.md).

---

## Connections to Praxis

- **Embodied RSI & Incumbent Gating ([recursive-improvement.md](../rules/recursive-improvement.md))**: Complements [recursive-self-improvement-physical-ai](recursive-self-improvement-physical-ai.md), [thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness](thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md), and [reciprocal-p2h-h2p-coevolution](../skills/reciprocal-p2h-h2p-coevolution/SKILL.md) (`RoboEvo^2`) by showing why un-gated code self-editing in continuous physics suffers catastrophic `87.0 -> 16.0` Peak-to-Last collapse unless every Playground rewrite passes `"DO: Pass every self-modification through one acceptance gate"` across multiple seeds in a clean sub-interpreter.
- **Role-Parameterized Anchor Binding ([relational-anchor-consolidation-and-reverse-grounding](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md))**: Explains why raw script inheritance across skill DAGs triggers `-60` pp negative transfer (`Lab B1` `80% -> 20%`): reusable skills must parameterize scene geometry and boundary counter-indications rather than hardcoding upstream coordinates.
