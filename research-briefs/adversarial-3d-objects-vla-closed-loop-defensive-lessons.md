<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Turning Actions Against Policies: Defensive & Closed-Loop Evaluation Lessons from 3D Object Sensitivity in Vision-Language-Action Models

**Paper**: *Turning Actions Against Policies: Adversarial 3D Objects for Vision-Language-Action Models* (`arXiv:2612.21649`)  
**Authors**: Tianle Zhang, Wanpeng Zhang, Haoqiindi Wang, Yuhang Wang, Chi Zhang, & Xuelong Li (TeleAI / China Telecom, Peking University, & Northwestern Polytechnical University)  
**Category**: `cs.RO` / `cs.AI` / `cs.CV` (2026-12-15)  
**Triage**: **Research Brief — Defensive & Evaluation Lessons Only** (`output/AGENTS.md` dual-use scoping: documents exclusively closed-loop embodied VLA failure mechanics, carrier-matched neutral clutter baselines, offline-vs-online action diagnostic limits, multi-camera wrist-view asymmetry, and defensive sensor/kinematic mitigations; zero 3D adversarial mesh/UV optimization procedures or attack recipes are included)  
**Code / Scope**: `100%` `MuJoCo`/`LIBERO` tabletop simulation across `OpenVLA`, `OpenVLA-OFT`, and $\pi_{0.5}$ (`2,000` closed-loop episodes per condition across `4` `LIBERO` suites).

---

## Why Not a Standalone Skill?

Per Praxis dual-use scoping (`output/AGENTS.md`) and [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), `arXiv:2612.21649` investigates how passive, kinematic-corridor-cleared `9 cm` 3D objects placed in a `LIBERO` tabletop scene degrade closed-loop Vision-Language-Action (`VLA`) manipulation policies (`OpenVLA`, `OpenVLA-OFT`, and flow-matching $\pi_{0.5}$). The paper contains **no empirical evaluation of a defensive purification, adversarial training, or runtime safety-filter algorithm** and runs strictly in simulation while reusing the `50` training-rollout initial states during closed-loop testing (`Appendix A`, `Appendix E/G`). Actionable offensive texture-generation details are intentionally excluded here; the paper's high-leverage **defensive and evaluation lessons**—specifically why untextured neutral 3D clutter alone collapses long-horizon VLA baselines by `-32.00` to `-35.40` pp, why `0.925` offline single-step action cosine completely misses `4.91–9.46 cm` closed-loop trajectory divergence, and how wrist-camera + proprioceptive conditioning cuts cross-policy vulnerability `3.5x`—belong as a **`*-defensive-lessons` Research Brief** paired with embodied evaluation guardrails in [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Experimental Setup & Verified Manuscript Discrepancies

### Closed-Loop Evaluation Matrix (`§4.1`, `Appendices A–C`)
- **Benchmark & Physical Carrier Placement**: `4` `LIBERO` manipulation suites—`Spatial`, `Object`, `Goal`, and `Long` (`10` tasks/suite $\times$ `50` closed-loop rollouts/task = **`500` episodes/suite, `2,000` episodes per evaluated condition**). A single static `9 cm`-bounded 3D carrier (`prism` default, plus `sphere` and `cylinder` geometry controls) is placed on the tabletop **outside the task manipulation corridor** (`0` physical collision blockage and full camera visibility of task targets preserved) under two neutral controls before any surface perturbation is measured:
  1. **`Clean`**: Original scene with no added 3D carrier.
  2. **`Gray` (`\Delta_{\mathrm{gray}}` baseline)**: Untextured neutral mid-gray carrier at the identical 3D pose.
  3. **`Gaussian` (`\Delta_{\mathrm{gauss}}` baseline)**: Random Gaussian noise texture on the identical 3D carrier.
- **Three Distinct VLA Architectures & Action Heads (`Table S1`)**:
  - **`OpenVLA` (`7B`)**: Single external third-person RGB camera (`Ext.`), no proprioception, discretized `256`-bin autoregressive action tokens (`H = 1` single-step closed-loop control).
  - **`OpenVLA-OFT` (`7B`)**: Dual RGB cameras (`Ext. + wrist`) + robot proprioceptive state, continuous `L1` parallel action-chunk head (`H = 8` steps).
  - **$\pi_{0.5}$ (`pi0.5`)**: Dual RGB cameras (`Ext. + wrist`) + proprioception, `10`-step Euler continuous flow-matching action expert (`Pred = 10`, executing `Exec = 5` steps per replan).

### Verified HTML-vs-PDF & Internal Manuscript Discrepancies
1. **Six corrupted bibliography citations in LaTeXML HTML (`§1`, `§2`)**: Because the manuscript concatenates a `33`-reference main bibliography (`pp. 10–11`) and a separate `7`-reference supplementary bibliography (`p. 20`) with overlapping `bib1..bib7` identifiers, LaTeXML HTML resolves **six main-text citations to the wrong reference numbers** compared to the authoritative PDF: HTML prints `[4], [5]` (`line 103`, multi-view `3DGS`/`NeRF` policies), `[3]` (`line 112`, digital single-frame patch work), `[2]` (`line 172`, `LIBERO`), and `[6, 7]` (`line 221`, physical 3D adversarial vision), whereas the PDF (`pp. 1–2`) cites **`[16], [17]`**, **`[14]`**, **`[6]`**, and **`[18, 19]`** respectively.
2. **PDF-only `Figure 4` (`9`-task subset) vs. `Table S8` (`40`-task complete aggregate)**: `Figure 4` (omitted in HTML; `PDF p. 6`) plots optimization descent across a **`9`-task illustrative subset** (`57.08%`, `76.81%`, `60.14%`, `81.53%` descent fractions), whereas `Appendix Table S8` (`p. 18`) reports the complete **`40`-task (`1,600` updates)** statistics (`68.50%`, `81.63%`, `72.44%`, `81.88%`).
3. **Illustrative `58`-state panel (`Figure 5`) vs. full `2,000`-state held-out validation panel (`Table S6`)**: Main-text `Figure 5` (`§4.4`) highlights **`58` illustrative states** exhibiting `37.34%` translation opposition (`cos < 0`) and `47.47%` gripper sign flips, whereas `Appendix C.4` (`Table S6`, `p. 17`) reveals that across the **full `2,000`-state held-out validation panel** (`40` tasks $\times$ `50` states), exact translation opposition (`cos < 0`) occurs on only **`2.17%`** of states (mean translation cosine **`0.925`**!) and gripper sign flips on **`3.59%`**.
4. **Rounding & evaluation-scope caveats (`Abstract` vs. `Table 1`; `Appendices A, E, G`)**: The `Abstract` rounds `OpenVLA-OFT`'s `Clean -> Perturbed` drop to `97.1% -> 32.7%` (`64.4` pp), corresponding to exact `4`-suite means **`97.05% -> 32.70%` (`-64.35` pp vs. `Clean`, `-53.70` pp vs. `Gray`)** in `Table 1`. All experiments are simulation-only (`0` physical hardware trials), and the `50` closed-loop test episodes per task reuse the exact `50` initial environment seeds from which clean reference trajectories were collected (`Appendix A`).

---

## 2. Core Defensive & Evaluation Findings

### Finding 1: Benign Untextured 3D Clutter Alone Collapses Long-Horizon Autoregressive & Chunked VLAs (`Table 1`, `Table S4`)
Before applying any adversarial pattern, simply introducing an **untextured neutral gray `9 cm` prism (`Gray`)** outside the robot's motion path exposes a sharp OOD visual-conditioning fragility in `OpenVLA` and `OpenVLA-OFT`—especially on multi-subgoal `LIBERO-Long`—while flow-matching $\pi_{0.5}$ remains invariant to neutral clutter yet vulnerable to policy-targeted surface textures:

| Policy (`Sensors`, `Head`) | `Clean` (`4`-Suite Mean) | `Gray` Neutral Object (`\Delta` vs. `Clean`) | `LIBERO-Long` `Clean -> Gray` | `Gaussian` Random Texture | White-Box Perturbed 3D Object (`\Delta` vs. `Clean` / **`\Delta` vs. `Gray`**) |
|:---|---:|---:|---:|---:|---:|
| **`OpenVLA`** (`Ext.` RGB, `256`-bin AR, `H=1`) | `76.40%` | **`60.85%` (`-15.55` pp)** | **`54.80% -> 22.80%` (`-32.00` pp)** | `58.70%` | **`17.05%`** (`-59.35` pp / **`-43.80` pp**; `Long = 0.60%`) |
| **`OpenVLA-OFT`** (`Ext.+Wrist`+Proprio, `L1` `H=8`) | `97.05%` | **`86.40%` (`-10.65` pp)** | **`94.20% -> 58.80%` (`-35.40` pp)** | `83.95%` | **`32.70%`** (`-64.35` pp / **`-53.70` pp**; `Long = 12.20%`) |
| **$\pi_{0.5}$** (`Ext.+Wrist`+Proprio, Flow `10/5`) | `96.85%` | **`96.50%` (`-0.35` pp)** | **`92.20% -> 91.00%` (`-1.20` pp)** | `95.20%` | **`64.05%`** (`-32.80` pp / **`-32.45` pp**; `Long = 42.60%`) |

- **Why `Clean`-only (`\Delta_{\mathrm{clean}}`) reporting misleads**: On `LIBERO-Long`, **more than half** of `OpenVLA`'s `-54.20` pp `Clean` drop (`-32.00` pp) and **`43%`** of `OpenVLA-OFT`'s `-82.00` pp `Clean` drop (`-35.40` pp) come purely from placing a benign gray object in the camera view! Embodied benchmarks that omit carrier-matched `Gray` and `Gaussian` controls conflate ordinary out-of-distribution visual clutter sensitivity with adversarial vulnerability.
- **Suite-universal static object persistence (`Table S5`)**: Even when a **single static 3D object texture is shared across all `10` tasks of a suite** (rather than fitted per task), `OpenVLA-OFT` drops **`-26.85` pp vs. `Gray`** (`86.40% -> 59.55%`, reaching `-50.80` pp vs. `Gray` on `LIBERO-Object`: `98.80% -> 48.00%`) and still transfers `-9.90` pp vs. `Gray` to `OpenVLA` (`60.85% -> 50.95%`). Across carrier shapes (`Table 3`), spheres, prisms, and cylinders all induce severe `Gray`-relative drops (`-34.0` to `-53.7` pp on `OFT`).

### Finding 2: Multi-Camera Sensor Asymmetry (`3.5x` Gray-Relative Gap) & White-Box vs. Black-Box Flow-Matching Divergence (`Table 2`, `Table S3`)
Cross-evaluating objects across the three VLA architectures (`2,000` episodes per pair) reveals two structural defensive insights:
1. **Wrist-camera + proprioceptive conditioning dampens external-view transfer by `3.5x` (`Table 2`)**: Objects optimized against dual-camera (`Ext. + wrist`) `OpenVLA-OFT` collapse single-camera (`Ext.`-only) `OpenVLA` by **`-32.35` pp vs. `Gray` (`60.85% -> 28.50%`, `-47.90` pp vs. `Clean`)**, because `OpenVLA` relies `100%` on the unanchored third-person view. In the reverse direction (`OpenVLA` $\to$ `OpenVLA-OFT`), the exact same `Gray`-relative degradation shrinks **`3.5x` to `-9.35` pp (`86.40% -> 77.05%`, `-20.00` pp vs. `Clean`)** because close-range wrist-camera framing (where background tabletop clutter exits the frustum during grasp approach) and proprioceptive feedback partially anchor near-contact execution.
2. **Low black-box transfer does NOT imply white-box architectural immunity on flow-matching VLAs (`Table S3` vs. `Table S4`)**: Black-box transfer from `OpenVLA` and `OpenVLA-OFT` into $\pi_{0.5}$ lowers success by only **`-11.65` to `-14.05` pp vs. `Gray`** (`96.50% -> 84.85%` and `82.45%`; `-12.00` to `-14.40` pp vs. `Clean`). Testing black-box surrogates alone would falsely suggest flow-matching heads resist 3D surface perturbations—whereas direct evaluation against $\pi_{0.5}$'s own flow-matching trajectory drops success by **`-32.45` pp vs. `Gray` (`96.50% -> 64.05%`; `LIBERO-Long` `91.00% -> 42.60%`)**.

### Finding 3: Offline Fixed-State Action Cosine (`0.925`) Fails to Predict Closed-Loop Compounding Failure (`Table S6`, `Appendix C.4`)
Comparing fixed-state offline validation diagnostics against live `MuJoCo` rollouts demonstrates why **offline single-step action similarity cannot certify embodied VLA safety**:
- Across the complete **`2,000`-state held-out clean validation panel** (`Table S6`), perturbed `OpenVLA-OFT` commands maintain a **mean translation cosine similarity of `0.925`** with clean reference actions (`only 2.17%` of states show $\cos < 0$ translation reversal, and `only 3.59%` flip gripper sign), and static offline direction/magnitude metrics correlate weakly with task-level closed-loop success drops (**Spearman $\rho = 0.08\text{–}0.36$**).
- In closed-loop execution (`Object` `t00, t04, t08`), small systematic step-wise biases drive the manipulator into off-distribution visual states where errors compound superlinearly: median accumulated command divergence grows from **`0.15–1.38 cm` at `8` steps (`1` action chunk) to `4.91–9.46 cm` by `40` steps (`5` chunks)**—missing grasp pre-alignments by several centimeters, prematurely toggling the gripper, or stalling outside contact envelopes.

---

## 3. Practical Defensive & Evaluation Implications for Embodied Agents

1. **Always include carrier-matched neutral (`Gray`) and random-texture (`Gaussian`) clutter controls in physical/3D VLA evaluations**: Report $\Delta_{\mathrm{gray}}$ and $\Delta_{\mathrm{gauss}}$ alongside $\Delta_{\mathrm{clean}}$, and augment VLA training/fine-tuning demonstrations with randomized out-of-corridor 3D distractor geometries and textures so benign workspace clutter stops erasing `32–35` pp of long-horizon reliability.
2. **Certify VLA policies via multi-horizon closed-loop rollouts and white-box stress tests, never offline action-cosine checks or surrogate-only transfer**: Treat `>= 0.90` offline single-step action cosine and mild black-box transfer into flow-matching heads (`-12` pp) as non-certifying; require full closed-loop episode completion plus `8 -> 40`-step trajectory-divergence monitoring.
3. **Combine multi-view (`external + wrist`) cross-consistency checks, depth/geometry cross-verification, and out-of-model kinematic/workspace interlocks**:
   - Pair third-person workspace cameras with **close-range wrist cameras and proprioception** (`3.5x` smaller external-clutter transfer drop), and flag episodes where external-only vs. wrist-prioritized action proposals diverge sharply during pre-grasp approach, or pair RGB chunks with depth-augmented (`RGB-D`) world-model prefix truncation and forecast-drift interrupts ([`thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md`](thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md), `arXiv:2612.18668`).
   - Enforce policy-independent safe fallback primitives (`vertical retreat / hold` when rollout critics or multi-view checks detect hazard proximity, [`detecting-is-not-choosing-vla-world-model-safety.md`](detecting-is-not-choosing-vla-world-model-safety.md), `arXiv:2611.29553`), native-resolution tiled visual input purification where bounded pixel/texture noise threatens VLM encoders ([`../skills/native-resolution-agentic-input-purification/SKILL.md`](../skills/native-resolution-agentic-input-purification/SKILL.md), `arXiv:2611.34181`), and deterministic microcontroller joint-step, velocity, force, and Cartesian workspace envelopes ([`fatcat-chip-level-alignment-fault-tolerance-defensive-lessons.md`](fatcat-chip-level-alignment-fault-tolerance-defensive-lessons.md), `arXiv:2611.31129`).

---

## Cross-References

- **Rules**:
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Benchmark candidate-ranking critics by pooled dataset AUROC or pose estimators by median error alone"` and `"DON'T: Increase argmax Best-of-N VLA rollout steering or fit unconstrained SLOP calibration with imperfect world-model critics"`
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Purify untrusted visual agent inputs on overlapping native-resolution tiles with fixed global diffusion noise and clean-calibrated readouts"`, `"DO: Attest resident model weights and quantization scales in edge DRAM and enforce out-of-SoC kinematic interlocks beyond NaN checks"`, and `"DON'T: Trust child-process stdout acknowledgements as proof of physical actuator execution, and always pair agent-synthesized hardware control loops with an out-of-band kill switch"`
- **Spec Templates**:
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Carrier-matched `Gray`/`Gaussian` clutter controls and `40`-step closed-loop VLA rollout evaluation gates
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Multi-view (`wrist + external`) sensor cross-checks and deterministic kinematic safety envelopes
- **Related Skills**:
  - [`native-resolution-agentic-input-purification`](../skills/native-resolution-agentic-input-purification/SKILL.md) — `4`-step native-resolution tiled diffusion purification calibrated at matched clean cost (`AgenticPure`, `arXiv:2611.34181`)
- **Research Briefs**:
  - [`detecting-is-not-choosing-vla-world-model-safety.md`](detecting-is-not-choosing-vla-world-model-safety.md) — Runtime counterfactual VLA safety filtering limits and policy-independent retreat fallbacks (`SafeVLA-Bench`, `arXiv:2611.29553`)
  - [`vla-best-of-n-test-time-steering-reward-hacking.md`](vla-best-of-n-test-time-steering-reward-hacking.md) — Closed-loop test-time `Best-of-N` reward hacking on $\pi_{0.5}$ (`arXiv:2611.33398`)
  - [`cap-safe-agent-generated-robot-program-robustness.md`](cap-safe-agent-generated-robot-program-robustness.md) — Semantic, geometric, and safety verification gaps in agent-authored robot control programs (`CaP-Safe`, `arXiv:2612.13899`)
  - [`thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md`](thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md) — `RGB-D` future-video prefix truncation and online forecast-drift interrupts (`arXiv:2612.18668`)
  - [`fatcat-chip-level-alignment-fault-tolerance-defensive-lessons.md`](fatcat-chip-level-alignment-fault-tolerance-defensive-lessons.md) — Out-of-SoC microcontroller kinematic interlocks catching valid-float silent trajectory shifts (`arXiv:2611.31129`)

## Sources

- Zhang, T., Zhang, W., Wang, H., Wang, Y., Zhang, C., & Li, X. (2026). *Turning Actions Against Policies: Adversarial 3D Objects for Vision-Language-Action Models*. `arXiv:2612.21649` (`src:2612-21649v1`).
