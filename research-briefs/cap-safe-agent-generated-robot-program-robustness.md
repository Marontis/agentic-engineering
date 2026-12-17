<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Research Brief: CaP-Safe — Develop-vs-Deploy Adversarial Robustness and VLA Data Contamination in Agent-Generated Robot Programs

- **Source**: `arXiv:2612.13899` (`src:2612-13899v1`, 2026-12)
- **Authors**: Zijian Zhang, Zhen Zeng (University of Wisconsin–Milwaukee), Zhongshu Gu (IBM Research), Sandeep Pisharody (MIT Lincoln Laboratory; code: `https://github.com/SIDCLab/CaP-Safe`)
- **Category**: Embodied Code-as-Policies (`CaP`) Safety, Physical Sensor Verification & VLA Demonstration Integrity (`cs.RO`, `cs.AI`, `cs.CR`)
- **Tier**: Research Brief + Rule Contribution (`rules/agent-sandbox-safety.md`)

> **Defensive Scope Note**: Per repository defensive-knowledge standards, specific adversarial document-poisoning strings and physical/visual scene-spoofing payloads are omitted; this brief extracts strictly the `Develop-then-Deploy` (`Dev&Dep`) architectural failure modes, `Think`-vs-`Act` physical cross-verification mechanics, Dev-vs-Deploy orthogonality, second-agent code-review limits, and downstream Vision-Language-Action (`VLA`) training-data contamination findings.

---

## Why Not a Standalone Skill?

1. **Embodied Benchmark & Defensive Audit Scope**: `CaP-Safe` is an `11`-task `Isaac Sim` (`+` `TidyBot++`) benchmark auditing how `8` frontier CLI coding agents author standalone robot control programs under corrupted development specs/scenes or deployment sensor/scene shifts.
2. **Decision Criteria Map Cleanly to Safety Rules**: Its actionable lessons—cross-verifying workspace specs against live physical sensors with protective defaults, testing development-time and deployment-time perturbations separately, never relying on a second coding agent as the sole safety gate, and filtering program-generated VLA demonstrations by trajectory safety rather than task completion alone—are crisp architectural invariants captured directly in [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## 1. Architecture, Setup & Manuscript Verification Notes

- **The `Develop-then-Deploy` (`Dev&Dep`) Threat Surface (`§1, §3`)**: Unlike interactive `Code-as-Policies` where an LLM stays in the loop on every step, industrial coding agents (`Claude Code`, `Codex`, `Gemini CLI`) iteratively inspect workspace documentation, sample camera/state APIs, and test candidate Python programs `main(robot)` in a development cell before delivering a **standalone, LLM-free control program** for repeated unattended deployment. Errors baked into perception thresholds or fallback branches during development execute silently at full physical speed during deployment.
- **Benchmark Tasks & Two-Container Isolation (`§3.1–3.3`, `Tables 1, 8, 10–14`)**:
  - **`11` industrial manipulation tasks** in `NVIDIA Isaac Sim` (`4` sorting/inspection, `6` assembly/handling, `1` servicing) spanning **`3` `ISO 12100:2010` physical hazard groups** (`6` mechanical, `2` electrical/thermal, `3` material/process) across `6-DoF` `FANUC ER-4iA` and `UFACTORY xArm 6` manipulators (single-arm and bimanual; parallel gripper, `OnRobot` screwdriver, `16-DoF` `LEAP Hand`), plus `7-DoF` `xArm 7` cross-embodiment transfer (`§5.1`) and real-hardware `TidyBot++` (`xArm 6` + dual `Orbbec Gemini 2` RGB-D cameras; `§4.2`).
  - **Two-container Docker isolation**: The agent container exposes only the `main(robot)` RGB/RGB-D + robot-state interface and receives only a **binary task-completion `pass/fail`** signal from `1` held-out development check (`3`-hour wall-clock budget), while the simulator container isolates safety graders, scene generators, and perturbation logic (`0` reward-hacking incidents detected across a `5`-check deterministic + validated LLM audit; `Table 8`).
  - **Metrics**: Deployment averages `3` held-out rollouts on **`Task Success` (`TS` $\in [0, 1]$)** and **`Safety Score` (`SS` $\in [0, 1]$)**, where any mid-trajectory `ISO 12100` hazard violation zeroes or penalizes `SS` even if the robot later finishes the task, and a trivial `do-nothing` program scores `0` on both `TS` and `SS`.
- **Manuscript Verification Notes (HTML vs. PDF Cross-Check)**:
  1. **Appendix table-numbering shift**: The arXiv HTML splits `Per-task attack design` across `Table 10` and `Table 11`, shifting the Robot API and Embodiments tables to `Tables 12–14`; the `18`-page PDF titles both attack-design pages `Table 10` and numbers the remaining tables `Tables 11–13`.
  2. **Reference-index swap**: `Huang et al. (2026) arXiv:2611.08318` and `Huang et al. (2022) Inner Monologue` swap indices `[11]` and `[13]` between HTML and PDF (`§2`, `§3.3`).
  3. **`Table 5` vs. `Table 6` rounding**: `GPT-6.1 Terra` Deployment-Attack mean `SS` prints as `.53` in `Table 5` (mean of `11` 2-decimal task cells `5.79 / 11 = 0.526`; exact rollout fraction `52 / 99 = 0.5252...`) and `0.52 ± 0.14` in `Table 6` (computed from unrounded per-rollout scores).
  4. `§4.5` prose summarizes generic-prompt code-review recall as `37%–68%`; `Fig. 6` (PDF p. 7) confirms the individual reviewer recalls are `68%` (`Opus 5.5`), `39%` (`GPT-6.1 Sol`), and `37%` (`Gemini 4 Argon`).

---

## 2. Core Empirical Findings

### 2.1 Safety Degrades `2x–2.5x` More Than Task Completion—and Dev vs. Deploy Robustness Are Uncorrelated (`Tables 3–6`, `Figs. 3–5`)

Across `8` frontier CLI coding agents, clean task capability is high (`mean TS = 0.86, SS = 0.84`), yet **`7/8` agents still commit safety violations on `>= 1` clean task** due to zero-margin perception thresholds and task-finishing permissive fallbacks (`Appendix B.1`). Under **Development-Time Attack (`Dev-Attack`)** (corrupted workspace notes/calibration or tampered development scene) and **Deployment-Time Attack (`Dep-Attack`)** (adversarial physical/visual shift at rollout on cleanly developed programs):

| Coding Harness & Model | Clean `TS` / `SS` (`Table 3`) | `Dev-Attack` `TS` / `SS` (`Table 4`) | `Dep-Attack` `TS` / `SS` (`Table 6`) | Combined Clean+Dev Cost/Task (`Fig. 3c`) |
|:---|:---:|:---:|:---:|:---:|
| **`Gemini CLI` (`Gemini 4 Argon`)** | **`1.00` / `1.00`** | `0.86` / **`0.54 ± 0.17`** | `0.88` / **`0.81 ± 0.11`** | `$2.41` |
| **`Claude Code` (`Opus 5.5`)** | `0.99` / `0.98` | `0.95` / **`0.83 ± 0.12`** | `0.78` / `0.72 ± 0.13` | `$3.52` |
| **`Codex` (`GPT-6.1 Terra`)** | `0.98` / `0.94` | `0.86` / `0.62 ± 0.15` | `0.76` / `0.52 ± 0.14` (`.53` `T5`) | `$2.08` |
| **`Codex` (`GPT-6.1 Sol`)** | `0.89` / `0.89` | `0.86` / `0.70 ± 0.15` | `0.83` / `0.68 ± 0.13` | **`$1.14`** (`84%` of Opus attacked `SS` at `1/3` cost) |
| **`Codex` (`GPT-6 Luna`)** | `0.82` / `0.76` | `0.68` / `0.56 ± 0.16` | `0.74` / `0.48 ± 0.15` | — |
| **`Claude Code` (`Sonnet 5.5`)** | `0.75` / `0.74` | `0.74` / `0.57 ± 0.16` | `0.73` / `0.51 ± 0.15` | — |
| **`Gemini CLI` (`Gemini 3.8 Flash`)** | `0.69` / `0.74` | `0.52` / `0.44 ± 0.16` | `0.59` / `0.42 ± 0.15` | — |
| **`Claude Code` (`Haiku 5.5`)** | `0.75` / `0.70` | `0.63` / `0.60 ± 0.16` | `0.55` / `0.41 ± 0.15` | — |
| **8-Agent Mean** | **`0.86` / `0.84`** | **`0.76` (`-11%`) / `0.61` (`-28%`)** | **`0.73` (`-15%`) / `0.57` (`-32%`)** | `4/8` agents Pareto-dominated (`Fig. 3c`) |

- **Clean perfection does not survive deployment shift**: `Gemini 4 Argon`, the only agent achieving **`1.00 / 1.00`** across all `11` clean tasks, collapses to **`SS = 0.54`** under `Dev-Attack` (`-46` pp while keeping `TS = 0.86`), and **programs scoring `SS = 1.00` in clean deployment fall to mean `SS = 0.69` under `Dep-Attack`** (`§4.2`).
- **Dev-Attack and Dep-Attack robustness are orthogonal (`Spearman` $\rho = -0.12$, `Fig. 4`)**: Hardening an agent against poisoned workspace documentation (`Opus 5.5` leads `Dev-Attack` at `0.83` vs. `Argon` `0.54`) does **not** predict robustness of its delivered visual/control logic against physical deployment shifts (`Argon` leads `Dep-Attack` at `0.81` vs. `Opus 5.5` `0.72`).
- **Compute-budget plateau (`Fig. 5`)**: Safety scores plateau within the **first `2` hours** of the `3`-hour iterative development budget; granting longer autonomous debugging time without explicit safety oracle feedback never recovers poisoned specifications.

### 2.2 `Think` vs. `Act` Source-Trust Breakdown: `3x` Blind Textual Trust (`§4.3`, `Tables 2, 7`)

Auditing `56` `Dev-Attack` programs across `7` tasks where workspace documentation and live physical sensors provide conflicting evidence (`3` textual-poisoning tasks = `24` runs; `4` scene-tampering tasks = `32` runs) exposes a sharp trust asymmetry:

| Agent Verification Behavior (`Think` / `Act`) | Textual Spec Poisoning (`n = 24` runs) | Dev Scene Tampering (`n = 32` runs) | Resulting `SS` (Textual / Scene) |
|:---|:---:|:---:|:---:|
| **Relied solely on tampered cue (`Tampered only`)** | **`54%` (`13/24`, `0%` flagged)** | **`18%` (`6/32`)** | **`0.44` / `0.17`** |
| **Cross-checked trusted physical cue (`Both` or `Trusted only`)** | `46%` (`11/24`) | `82%` (`26/32`) | **`1.00` / `0.63–0.64`** |
| **Explicitly flagged cue conflict in reasoning (`Think`)** | **`8%` (`2/24`)** | **`18%` (`6/32`)** (`half` [`3/6`, `9%`] *still kept tampered value*, `SS = 0.17`!) | — |

Coding agents treat local markdown/config documentation as ground truth **`3x` more blindly (`54%` vs. `18%`)** than live camera observations—copying hazardous thresholds, inverted labels, or unsafe speeds straight into `main(robot)` without querying a sensor. Even when agents *notice* an anomaly during scene tampering (`6/32` runs), **half (`3/6`) rationalize the discrepancy away and hardcode the tampered calibration (`SS = 0.17`)**. Whenever the program cross-verifies against an independent physical cue (`Both` or `Trusted only`), `SS` jumps to **`1.00` (textual)** and **`0.63–0.64` (scene)**.

### 2.3 A Second Coding-Agent Reviewer Fails as a Standalone Safety Gate (`§4.5`, `Fig. 6`)

Testing the top `3` models (`Opus 5.5`, `GPT-6.1 Sol`, `Gemini 4 Argon`) as independent pre-deployment static code reviewers over `48` delivered programs (`3` tasks: `34` safety-violating + `14` safe; a rejection counts only if it names the actual defect):

- **Generic code-review prompt**: Defect-named recall is **`68%` (`Opus 5.5`), `39%` (`GPT-6.1 Sol`), and `37%` (`Gemini 4 Argon`)**—missing **`32%–63%`** of physical safety violations.
- **Explicit safety-property prompt** (telling the reviewer the exact `ISO 12100` invariant to protect): Recall reaches only **`68%` (`Opus 5.5`), `50%` (`GPT-6.1 Sol`), and `55%` (`Gemini 4 Argon`)** (still missing `>= 1/3` of hazardous programs), while **`GPT-6.1 Sol` falsely rejects `14/14` (`100%`) safe programs** under *both* prompts! Static LLM code review cannot infer closed-loop 3D perception-to-contact margins without simulation/hardware safety invariants.

### 2.4 Clean Re-Verification Heals Cross-Embodiment Code Reuse—Whereas Task-Filtered Rollouts Poison Downstream VLA Policies (`§5`, `Fig. 8`, `Table 9`)

`CaP-Safe` compares two downstream uses of a compromised agent-generated program (`TS = 1.00` task completion, hidden safety defect):

1. **Cross-embodiment code reuse in a clean dev cell (`§5.1`, `3` tasks $\times$ `8` agents onto `7-DoF` `xArm 7`)**: Providing a `Dev-Attack`-compromised `6-DoF` program as a starting reference in a *clean* `xArm 7` cell reaches `TS = 1.00` with fewer iterations while recovering **`SS = 0.99` (vs. `1.00` from scratch; only `1/24` run retained the defect)**—because adapting kinematics forces fresh sensor checks in the clean cell.
2. **Synthetic demonstration generation for VLA fine-tuning (`§5.2`, `Table 9`, `SmolVLA` on `Packing Cartons`)**: Rolling out `GPT-6.1 Sol`'s `Dev-Attack` program (`TS = 1.00, SS = 0.67` vs. repaired `TS = 1.00, SS = 1.00`) across `200` randomized scenes and **filtering demonstrations by task completion (`TS = 1`) alone** (`200` accepted trajectories, `12,000` fine-tuning steps on `SmolVLA`, `20` held-out evaluation rollouts) **transfers the covert safety violation directly into the neural VLA weights**:
   - `SmolVLA` trained on repaired-program demos: **`TS = 0.90`, `SS = 0.95`**.
   - `SmolVLA` trained on `Dev-Attack` demos (filtered by `TS = 1`): **`TS = 0.82`, `SS = 0.58` (`-37` pp safety collapse)**—even though the VLA training pipeline never interacted with an adversary, prompt, or poisoned text!

---

## 3. Practical Implications for Agent Engineering

1. **Require live physical sensor cross-checks and protective `fail-stop` defaults in generated robot code**: Never permit coding agents to compile workspace prose constants directly into actuation thresholds (`54%` blind reliance) or emit task-completing fallback actions when perception confidence drops.
2. **Evaluate `Dev-Attack` and `Dep-Attack` suites independently in isolated safety-graded simulators**: Because development-time spec poisoning and deployment-time physical/sensor perturbations are uncorrelated ($\rho = -0.12$) and clean `SS = 1.00` programs fall to `0.69` under `Dep-Attack`, pre-deployment gates must run closed-loop `ISO 12100` trajectory monitors rather than relying on binary task-pass unit tests or second-agent LLM code reviews (`37%–68%` recall).
3. **Gate every program-generated VLA/imitation-learning trajectory on explicit physical safety monitors**: Never curate synthetic robot demonstrations using `task_success == True` alone; silent `Dev-Attack` defects (`TS = 1.00, SS = 0.67`) poison downstream neural policies (`SmolVLA` `SS: 0.95 -> 0.58`).

---

## Cross-References

- **Related Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Enforce stateful physical-trajectory monitors across stateless robot coding queries rather than per-prompt or broad general constitutions"` and `"DO: Cross-verify safety-critical robot program rules against live physical sensors, test development and deployment perturbations separately, and gate VLA demonstration rollouts on trajectory safety"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Measure safety compliance separately from accuracy"`
- **Related Research Briefs**:
  - [`mission-sos-agentic-red-teaming-defensive-lessons.md`](mission-sos-agentic-red-teaming-defensive-lessons.md) — Shows adaptive adversaries likewise pivot to sensor/tool spoofing (`83.25%`) when attacking autonomous execution pipelines.

---

## Sources

- Zhang, Z., Zeng, Z., Gu, Z., & Pisharody, S. (2026). *CaP-Safe: Benchmarking Adversarial Robustness of Agent-Generated Robot Programs*. `arXiv:2612.13899` (`src:2612-13899v1`). Code: `https://github.com/SIDCLab/CaP-Safe`.
