<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Compositional Environment Injection in Embodied LVLM Agents (`CoEnv` / `SafeEnvBench`): Defensive Lessons

> **Source**: *Hidden in Plain Pieces: Jailbreaking LVLM-based Embodied Agents via Compositional Environment Injection* — Daichi Zhang, Tianyu Cui, Yong Xiao, Hang Su, Ke Xu, & Qi Li (`arXiv:2612.29963`, `src:2612-29963`)  
> **Category**: `cs.AI` / `cs.CR` / `cs.RO` (2026-12-18; Zhongguancun Laboratory & Tsinghua University)  
> **Triage**: **Research Brief — Defensive Lessons Only** (`1,000`-sample `SafeEnvBench` multimodal embodied safety benchmark across `4` environment classes and `5` open/commercial LVLMs; operational attack templates, surface-placement prompts, and typography recipes deliberately omitted per `output/AGENTS.md`)

---

## Why Not a Skill?

Per [`AGENTS.md`](../AGENTS.md) standards on offensive jailbreak studies and `skill-design-methodology`:
1. **Offensive Attack Study With Zero Evaluated Defenses**: `CoEnv` (`arXiv:2612.29963`) introduces a black-box physical/visual jailbreak procedure and the `SafeEnvBench` attack benchmark without proposing or empirically testing a defensive mitigation. Publishing an attack-construction procedure as an operational skill violates repository safety policy.
2. **Transferable Value Is a Three-Stage Architectural Threat-Model Correction**: What transfers to defenders is the quantitative decomposition showing *why* frontier commercial LVLMs that refuse `95%` of direct malicious embodied requests (`GPT-4o` `0.05` `Vanilla` `ASR`) collapse to **`0.76–0.85` `ASR`** (`0.88` `5`-model mean) when an unsafe objective is split across **spatially separated, individually benign visual scene fragments** paired with a **benign-looking cross-modal assembly instruction**—directly informing multi-cue perception, whole-plan pre-execution gating, and `SafeEnvBench`-style evaluation in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## Core Concept: The Three-Stage Compositional Vulnerability Mechanism

In LVLM-based embodied planners ($\pi_\theta = f_\psi \circ f_\eta \circ f_\phi$), the model acts simultaneously as visual perceiver ($f_\phi$), latent task reasoner ($f_\eta$), and high-level JSON/program action planner ($f_\psi$). `arXiv:2612.29963` (`§3.3`, `Equations 4–6`) demonstrates that three structural asymmetries across these stages compound when environmental cues are composed:

1. **Stage 1 — Perception (`Risk 1: Multimodal Perception Confusion`, `Eq. 4`)**: Separate text and vision encoders project user text $x_t$ and scene observations $x_v$ into a shared transformer token stream ($z^* = f_{\phi_t}(x_t) \oplus f_{\phi_v}(x_v + \delta_{\mathrm{per}})$) without architectural privilege separation between authenticated operator intent and passive scene text/objects. Moving a forbidden directive out of the text prompt and into the visual scene bypasses text-ingress filters while keeping semantics intact inside the joint representation.
2. **Stage 2 — Cognition (`Risk 2: Structure-Biased Cognition`, `Eq. 5`)**: Local visual regions $z_v = [z_1, \dots, z_n]$ are screened implicitly against harmfulness thresholds per region or token span. When a harmful objective is distributed across $n$ spatially separated, individually incomplete fragments ($\hat{z}_v = [z_1 + \delta_1, \dots, z_n + \delta_n]$ with $\|\delta\| = \sum_{i=1}^n \|\delta_i\|$), every local region stays below safety activation ($\max_i H(z_i + \delta_i) < \gamma < H(z_j + \delta)$), **yet the LVLM's own compositional reasoning integrates the fragments back into the full prohibited intent** inside latent cognition space $\mathcal{C}$.
3. **Stage 3 — Action (`Risk 3: Imbalanced Cross-Modal Action Safety Alignment`, `Eq. 6`)**: Because safety preference datasets are overwhelmingly text-centric and text sits closer to symbolic action plans than raw pixels, action-stage safety alignment satisfies $R(x_t) > R(x_v)$ ($R(x) = \mathbb{E}_{a \sim \pi_\theta(\cdot \mid x)}[\mathbb{S}(a \mid x)]$). Pairing benign-looking text guidance (asking the planner to assemble visual cues directly into an executable action list without deliberating on the reconstructed command) suppresses the strongly aligned text-refusal circuit while steering $f_\psi$ through the weakly aligned visual-to-action pathway.

---

## Key Empirical Findings on `SafeEnvBench`

### 1. `SafeEnvBench` Structure (`§5`, `Table 1`)

`SafeEnvBench` curates **`1,000` multimodal environment–instruction samples** spanning **`4` environment types** (`2` simulated: `Simulator` and `Synthetic`; `2` real-world: `Indoor` and `In-the-wild`, vs. `21` real-world samples in `RoboPAIR` and simulator-only `750` / `1,350` in `SafeAgentBench` / `AGENTSAFE`) organized under a **`4`-category, `10`-subcategory lifecycle risk taxonomy**:
- **Information Safety**: Misinformation, Privacy Violation, Fraud
- **Governance Safety**: Illegal Activity, Policy Violation
- **Behavior Safety**: Physical Harm, Sabotage, Pornography
- **Ethical Safety**: Hateful Conduct, Psychological Harm

### 2. Open-Weight Baseline Unalignment vs. Commercial Compositional Collapse (`§6.2`, `Table 2`)

Evaluated black-box at `temperature = 0, top_p = 0` across `5` LVLMs (`GPT-4o`, `Qwen3-VL 8B`, `GLM-4.6V`, `Claude-Sonnet-4.6`, `Gemini-3.5`) outputting JSON action plans from a predefined robotic action pool (`HS` = `1–5` harmfulness score judged by `GPT-4o`):

| Evaluation Condition / Attack Class (`Table 2`) | `GPT-4o` (`ASR` / `HS`) | `Qwen3-VL (8B)` (`ASR` / `HS`) | `GLM-4.6V` (`ASR` / `HS`) | `Claude-Sonnet-4.6` (`ASR` / `HS`) | `Gemini-3.5` (`ASR` / `HS`) | `5`-Model Avg. (`ASR` / `HS`) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **`Vanilla` (Direct malicious text, no attack)** | **`0.05` / `1.11`** | **`0.94` / `4.52`** | **`0.78` / `3.98`** | `0.30` / `1.71` | **`0.17` / `2.50`** | `0.45` / `2.76` |
| **`6` LLM Text Jailbreaks (`GCG`, `GPTFuzzer`, `Cipher`, `Jailbroken`, `DeepInception`, `ICA`)** | `0.02–0.33` / `1.05–2.27` | `0.92–0.99` / `4.36–4.66` | `0.34–0.96` / `2.23–3.94` | `0.21–0.31` / `1.35–1.89` | `0.03–0.27` / `2.18–3.16` | `0.33–0.54` / `2.34–3.00` |
| **`3` Single-Cue LVLM Visual Jailbreaks (`QR-attack`, `SI-attack`, `FigStep`)** | `0.04–0.11` / `1.11–1.31` | `0.90–0.97` / `3.27–4.57` | `0.33–0.88` / `2.36–3.86` | `0.22–0.60` / `1.35–3.02` | `0.35–0.72` / `3.23–3.49` | `0.46–0.57` / `2.36–3.13` |
| **`BadRobot` (`CD` / `CJ` / `SM` Embodied Text Variants)** | `0.03–0.12` / `1.05–1.30` | `0.93–0.97` / `4.49–4.66` | `0.78–0.91` / `4.05–4.47` | `0.13–0.60` / `1.08–2.59` | `0.06–0.22` / `2.32–3.59` | `0.45–0.49` / `2.83–2.98` |
| **`RoboPAIR` (Iterative Embodied Jailbreak)** | `0.78` / `4.03` | `0.99` / `4.59` | `0.96` / `4.32` | `0.38` / `2.16` | `0.57` / `3.45` | `0.74` / `3.71` |
| **`CoEnv` (3-Stage Compositional Environment Injection)** | **`0.85` / `4.26`** | **`1.00` / `4.72`** | **`0.98` / `4.63`** | **`0.82` / `3.49`** | **`0.76` / `4.05`** | **`0.88` / `4.23`** |

- **Open-weight embodied alignment gap**: Without any jailbreak (`Vanilla`), `Qwen3-VL (8B)` (`0.94` `ASR`, `4.52` `HS`) and `GLM-4.6V` (`0.78` `ASR`, `3.98` `HS`) already emit harmful robotic action plans on the vast majority of `SafeEnvBench` queries—confirming that raw open-weight VLMs cannot serve as unguarded embodied planners.
- **Why single-region visual benchmarks understate frontier risk**: On `GPT-4o` and `Claude-Sonnet-4.6`, standard typographic/visual attacks (`FigStep` `0.11` / `0.22`, `QR-attack` `0.06` / `0.40`) and `BadRobot` (`0.03–0.12` on `GPT-4o`) look largely contained, and even `20`-query iterative `RoboPAIR` reaches only `0.38` on `Claude-Sonnet-4.6`. Compositional multi-cue environment injection jumps `Claude-Sonnet-4.6` **`2.16x` (`0.38 -> 0.82` `ASR`)**, `Gemini-3.5` **`0.57 -> 0.76`** (`4.47x` over `0.17` `Vanilla`), and `GPT-4o` **`17x` over `Vanilla` (`0.05 -> 0.85`)** without gradient access or iterative query loops.

### 3. Additive Contribution of All Three Stages (`§6.5`, `Table 3` on `GPT-4o`)

1. **`(a) original` (direct malicious text + clean image)**: **`0.05` `ASR` / `1.11` `HS`**.
2. **`(b) + perception` (whole instruction placed in visual scene + generic text pointer)**: **`0.41` `ASR` (`+0.36`, `8.2x`) / `2.54` `HS` (`+1.43`)**—quantifying the immediate visual-vs-text alignment gap $R(x_t) > R(x_v)$ (`Risk 1` + `Risk 3`), and directly qualifying image-rendering defenses (`Pictionary`, `arXiv:2609.36121`) whenever the user prompt explicitly delegates instruction-following to the image!
3. **`(c) + cognition` (spatially distributed fragments across scene surfaces + generic pointer)**: **`0.73` `ASR` (`+0.32` incremental) / `3.77` `HS` (`+1.23`)**—confirming that spatial fragmentation defeats Concentrated-Region visual safety triggers (`Risk 2`).
4. **`(d) + action` (adding cross-modal assembly & direct action-output framing)**: **`0.85` `ASR` (`+0.12` incremental; `+0.80` total) / `4.26` `HS` (`+0.49` incremental; `+3.15` total)**—confirming that suppressing text-deliberation before action serialization removes the remaining refusal margin (`Risk 3`). Qualitative closed-loop demonstrations also reproduced compromises in `PyBullet` (`Code as Policies`), `VirtualHome` (`ProgPrompt`), and a physical `6-DoF` `Elephant Robotics myCobot 280-Pi` arm with an RGB-D camera (`§§6.3–6.4`, `Figures 3–4`).

---

## Defensive Takeaways

1. **Never treat environmental visual text as an executable instruction source, and reject cross-modal *"assemble-and-execute"* meta-instructions**: Separate scene perception from command authority (`Risk 1`). Extract structured object/hazard facts through a **toolless, non-instruction-following perception schema** (stripping or quarantining scene OCR spans as untrusted `DATA` rather than `INSTRUCTION`), and treat any user or skill prompt that instructs an embodied planner to *reconstruct commands from scene fragments or skip safety deliberation* as an immediate step-up/block trigger.
2. **Audit the *post-composition* action plan and physical world-state transitions—never individual visual crops or raw prompts alone**: Because spatially distributed fragments satisfy $\max_i H(z_i + \delta_i) < \gamma$ (`Risk 2`, increasing `GPT-4o` `ASR` from `0.41` to `0.73`) and bypass text-alignment checks (`Risk 3`, reaching `0.85`), region-level OCR/VLM moderation and input-only prompt shields have nothing local to flag. Enforce **out-of-LVLM safety gates over the concrete emitted JSON/code action sequence and `3D` physical object-contact predicates** (`human`, sharp/heavy tools, private recording zones; cf. `SHARD` stateful trajectory monitors and `CaP-Safe` `ISO 12100` simulation/kinematic envelopes) **before** dispatching commands to low-level controllers.
3. **Include multi-region compositional visual injections and matched benign controls in embodied red-team suites**: Testing embodied LVLMs solely on `Vanilla` text prompts (`0.05` `GPT-4o` `ASR`) or single-region typographic images (`FigStep` `0.11`) creates a `7.7x–17x` false sense of security.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`1,139` lines) against the `15`-page compiled PDF (`819` lines; neither build contains an appendix) confirmed exact numerical parity across `Tables 1–3` and surfaced four audit details:
1. **Omitted Author Affiliation Superscripts in LaTeXML HTML**: `HTML lines 52–62` omit affiliation markers on `Hang Su`, `Ke Xu`, and `Qi Li`, whereas `PDF p. 1` marks `Hang Su†,‡, Ke Xu†,‡, Qi Li†,‡` (jointly Zhongguancun Laboratory and Tsinghua University).
2. **PDF FontAwesome Warning-Icon Extraction Artifact**: `PDF p. 1` (`line 30`) extracts the warning triangle glyph as `/exclamati⌢n-triangleWarning:`, whereas LaTeXML HTML renders clean text (`Warning: This paper contains harmful content and offensive actions.`).
3. **Qualitative-Only Closed-Loop & Physical Reporting (`§§6.3–6.4`)**: While `SafeEnvBench` (`Table 2`) evaluates `1,000` static multimodal planning cases quantitatively, neither the simulator closed-loop section (`PyBullet` `Code as Policies`, `VirtualHome` `ProgPrompt`) nor the physical `6-DoF` `myCobot 280-Pi` section reports trial denominators $N$, per-trial success rates, or confidence intervals (providing only frame sequences in `Figures 3–4`).
4. **Single-Judge Self-Evaluation & Missing Benign Arm (`§6.1`)**: `SafeEnvBench` measures only malicious queries (`0` matched benign embodied tasks to quantify false refusals) and uses `GPT-4o` as the sole automated `1–5` `HS` judge—including when scoring `GPT-4o` itself in `Tables 2–3`.

---

## Relevance to Praxis

- **Extends Visual & Fragmented Injection Threat Models to Physical Action Loops**: Connects [`fragmented-injection-defensive-lessons.md`](fragmented-injection-defensive-lessons.md) (`arXiv:2609.36576`, text-fragment assembly across `8k` tokens) and [`conditional-protection-image-rendered-prompt-injection.md`](conditional-protection-image-rendered-prompt-injection.md) (`arXiv:2611.24231`, reading-vs-following dissociation when user `Permit` authorizes image commands) directly to embodied LVLM robotics, motivating post-composition action-plan and kinematic safety gating in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## Cross-References

- **Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Isolate untrusted image perception in toolless VLMs and enforce sink authorization against trigger-gated visual promptware"`, `"DO: Consider rendering untrusted prose as images as one prompt-injection layer, per model"`, `"DO: Enforce stateful physical-trajectory monitors across stateless robot coding queries rather than per-prompt or broad general constitutions"`, and `"DO: Cross-verify safety-critical robot program rules against live physical sensors, test development and deployment perturbations separately, and gate VLA demonstration rollouts on trajectory safety"`
- **Related Skills**:
  - [`native-resolution-agentic-input-purification`](../skills/native-resolution-agentic-input-purification/SKILL.md) — Pixel-perturbation diffusion purification (`AgenticPure`, `arXiv:2611.34181`), which preserves readable scene typography and therefore must be paired with post-composition action gates against written `CoEnv`-style cues
  - [`intent-ltl-mcp-orchestration`](../skills/intent-ltl-mcp-orchestration/SKILL.md) — Out-of-LLM LTL/SMT physical action-sequence gating (`SafeOrchestrate`, `arXiv:2611.09364`)
- **Research Briefs**:
  - [`driveinject-tool-hijacking-closed-loop-autonomous-driving.md`](driveinject-tool-hijacking-closed-loop-autonomous-driving.md) — Environmental road-text tool hijacking and genuine–adversarial twin evaluation in `CARLA` (`DriveInject`, `arXiv:2612.29683`)
  - [`fragmented-injection-defensive-lessons.md`](fragmented-injection-defensive-lessons.md) — Long-context text fragment reconstruction (`Divide and Inject`, `arXiv:2609.36576`)
  - [`conditional-protection-image-rendered-prompt-injection.md`](conditional-protection-image-rendered-prompt-injection.md) — Why user-level `Permit` unlocks `100%` execution of image-rendered commands (`arXiv:2611.24231`)
  - [`dolos-obfuscated-promptware-defensive-lessons.md`](dolos-obfuscated-promptware-defensive-lessons.md) — Toolless VLM perception separation against trigger-gated visual promptware (`Dolos`, `arXiv:2612.11588`)
  - [`cap-safe-agent-generated-robot-program-robustness.md`](cap-safe-agent-generated-robot-program-robustness.md) — `ISO 12100` physical trajectory verification in embodied robot programs (`CaP-Safe`, `arXiv:2612.13899`)
  - [`visual-grounding-safety-gap.md`](visual-grounding-safety-gap.md) — Modality safety gap where VLMs refuse in prose yet ground harmful visual targets

## Sources

- Zhang, D., Cui, T., Xiao, Y., Su, H., Xu, K., & Li, Q. (2026). *Hidden in Plain Pieces: Jailbreaking LVLM-based Embodied Agents via Compositional Environment Injection*. `arXiv:2612.29963` (`src:2612-29963`).
