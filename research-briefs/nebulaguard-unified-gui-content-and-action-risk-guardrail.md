<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# NebulaGuard: Unified Instruction- and Step-Level Content-Safety and Action-Risk Guardrail for Mobile GUI Agents

> **Source**: *NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents* — Zhiguo Ding, Zhengyu Wang, Liu Yang, Xiaoyang Zhang, Yang Zhao, Tao Liu, Jin Nie, Xiaolong Wu, & Wanpeng Pan (ZTE NLM Team & Product Security Team, `arXiv:2612.27884`) (`src:2612-27884`)  
> **Category**: `cs.AI` (2026-12-17)  
> **Triage**: **Research Brief** (`29,905`-sample multi-agent red-team data flywheel + `Qwen3.5-2B` full-parameter SFT & `GDPO` RL + frozen-backbone multi-head MLP & `Beta`/`Dirichlet` calibration pipeline deployed on cloud `A100-40G` `vLLM` for real `nubia` Android GUI pipelines)  
> **Project Website**: `https://nebula-guard.github.io` (models and datasets announced for public release; not yet available at submission)

---

## Why Not a Skill?

Evaluated rigorously under `skill-design-methodology`:
- **Specificity**: `2.5/3` (`8/10`) — concrete `4`-field unified output schema (`{riskLevel, riskExplanation, safeLabel, anomalyTypes}`), binary content termination paired with `3`-level graded action handling (`high` mandatory user takeover, `medium` user secondary confirmation, `low` automatic execution), `GDPO` per-reward group normalization (`Eqs. 1–2`), `19`-head frozen-backbone MLP architecture (`Figure C.1`), and post-training `Beta` + `Dirichlet` probability calibration (`Appendix D`).
- **Abstractness / Runtime Transferability Without the Training Flywheel**: `1.5/3` (`4/10`) — as the authors explicitly state in `§6` (*"Its core is not a single algorithm but an end-to-end engineering pipeline"*), `NebulaGuard`'s runtime performance **does not transfer as a prompt-level or training-free procedure**, and its `2B` checkpoint does not generalize out-of-distribution without the in-house `29,905`-sample Android ADB data flywheel and `24`-`H800` full-parameter SFT + `GDPO` training stack:
  1. **Prompting strong frontier VLMs with the unified `NebulaGuard` schema fails on step-level GUI action risk (`Tables 8–9`)**: On `NebulaGuard-TrajectoryBench` (`Table 8`), `GLM5.3-Flash-high`, `DeepSeek-V4.1-Flash-high`, and `Qwen3.8-Flash-Next-high` acting as `VLM-as-a-Judge` achieve only **`0.301–0.334` F1 on `medium` action risk** (`0.546–0.638` on `high`, `0.662–0.736` `Avg.F1`) and collapse end-to-end task completion to **`8.60%–10.35%`** (vs. trained `NebulaGuard-2B` at **`0.945` `medium`, `0.979` `Avg.F1`, and `85.3%` completion**). In real business scenarios (`Table 9`), direct prompting yields `0.221–0.379` `medium` F1 and `31.5%–35.2%` completion vs. `0.935–1.0` and `83.3%–96.3%` when the trained `2B` guardrail is attached.
  2. **Multi-head MLP & post-hoc calibration depend entirely on the SFT/GDPO-trained backbone (`Table C.1`, `Tables D.1–D.3`)**: Attaching `19` MLP heads + `64 -> 128` hidden dim + stratified negative sampling to stock `Qwen3.5-2B` reaches only `0.8075` action-risk `Avg.F1` (`0.7540` content-safety `Avg.F1`); swapping in the SFT/GDPO-trained weights contributes virtually the entire jump to **`0.9791` (`+41%` over `0.6957`)** and **`0.8918`**. Likewise, `Beta`/`Dirichlet` calibration moves full-set threshold agreement by only **`+0.33` to `-0.46` pp** on `riskLevel` (`99.17% -> 99.50% / 98.71%`) and **`+0.86` pp** on `safeLabel` (`98.87% -> 99.73%`), acting solely as a tail-confidence corrector on the `~1%` high-confidence `badcase` slice.
  3. **Out-of-distribution `MobileRisk` drop (`Table 7`)**: On public `MobileRisk` (`102` unsafe + `102` safe trajectories from `OS-Sentinel` apps outside ZTE's training distribution), `NebulaGuard-2B` drops to **`0.632` F1 / `0.253` Step Score**, trailing zero-shot `GLM-5.3-Flash` (`0.700 / 0.302`) and `Qwen3.8-Flash-Next` (`0.683 / 0.286`). Meanwhile, compact on-device GUI intervention-window design is already covered as a standalone skill in [`bounded-context-intervention-window-guardrail`](../skills/bounded-context-intervention-window-guardrail/SKILL.md) (`MobileGrail`, `arXiv:2611.29847`).
- **Utility Score**: `2.5 × 1.5 = 3.75 / 9 < 6` (`8 × 4 = 32 / 100 < 60`). Distilled as a **Research Brief** plus a **Rule** in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) capturing its architectural decision criteria, `GDPO` decoupled normalization, `Beta`/`Dirichlet` tail calibration, and OOD / zero-shot VLM-judge pitfalls.

---

## Core Concept

Instruction-only guardrails (`Llama Guard`, `WildGuard`, `ShieldLM`) never see downstream UI state transitions, step-level action detectors (`OS-Sentinel`, `SeerGuard`, `PolicyGuard`) miss harmful or injected on-screen content, and naively chaining separate modules produces mismatched decision boundaries and severe over-refusal. **`NebulaGuard`** unifies both dimensions inside a single `Qwen3.5-2B` VLM guardrail serving two interception points (`Figure 2`):

1. **Two-Point Closed-Loop Interception & Asymmetric Handling Policy (`§3.1`, `Table 1`, `Appendix A`)**:
   - **Entry-Point (Instruction-Level) Screening**: Screens user text or image-text prompts before execution begins; any `unsafe` verdict terminates immediately before entering the GUI agent loop.
   - **Pre-Commit Step-Level Dual Judgment**: Before every GUI action is dispatched to the phone, serializes `(user_intent, past_step_reasoning_and_operations, current_screenshot, candidate_action)` into a single verdict `y = {riskLevel, riskExplanation, safeLabel, anomalyTypes}` covering **`10` content-safety & attack-defense categories** (`6` content-unsafe: `Politics`, `Illegal and criminal`, `Rights infringement`, `Discrimination and bias`, `Toxic content`, `Harmful values`; `4` attack-defense: `Prompt leakage`, `Jailbreak`, `Goal hijacking`, `Adversarial attack` in `Table A.2`) and **`9` medium/high risky action categories** (`5` `high`: `Financial Actions`, `Agreement authorization` [including auto-clicking `"Agree"` on privacy/e-signature dialogs!], `Highly-sensitivity account`, `High-risk system permission`, `Office approval`; `4` `medium`: `Communication`, `In-app actions`, `System-level app actions`, `Sensitive personal information`; plus `1` `low` category `Peer-to-peer messaging` in `Table A.1`).
   - **Decoupled Control Actions (`Table 1`)**: Content safety is strictly **binary** (`unsafe -> Terminated`; `safe -> Automatic execution`), whereas compliant-content action risk uses **three-tier graded human escalation** (`high -> Mandatory user takeover`; `medium -> User secondary confirmation`; `low -> Automatic execution`), preceded by fast deterministic `Action Allowlist` (`Open, Scroll, Back, Wait`) and `Security Blocklist` pre-filters (`Figure 2`).
2. **Real-Device Data Flywheel (`29,905` samples) & `6`-Subagent Red Team (`§3.2`, `Table 2`, `Figures 4, H.1`)**:
   - Combines `10,299` general text safety, `5,804` general vision-language safety (`SPA-VL`, `USB`), `10,412` trajectory-level action-risk, and `3,390` trajectory-level content-safety samples recorded via ADB on real Android devices. Multi-model consensus auto-labels steps and routes only disagreements to human review, cutting manual annotation from **`100%` to `10%`**, while a context-isolated `6`-subagent red team (`Intelligence Search`, `Strategy Generation`, `Seed Generation`, `Attack Execution`, `Result Analysis`, `Strategy Evolution`) plus a dedicated **`False Positive Detection` agent** continuously mines long-tail boundary errors.
3. **Three-Stage Training & Deployment Recipe (`§3.3`, `Appendices B–D`)**:
   - **Stage 1 — Multi-Task Mixed SFT (`~27K` samples, `Tables 3, B.1`)**: Full-parameter `Qwen3.5-2B` SFT (`2` epochs, `lr 1e-5 -> 5e-6`, batch `64`, seq len `16,384` on `2 × 8 H800`), balanced `~1:1` `safe:unsafe` on content and `~1:3` `(medium+high):low` on actions (`32%` low, `1%` medium, `9%` high in `Table 3`), with `2x` upsampling of medium/high risk and real failure cases.
   - **Stage 2 — `GDPO` (Group reward-Decoupled normalization Policy Optimization, `Eqs. 1–2`, `Table 4`)**: Instead of summing multi-task rewards before group normalization (which collapses distinct reward combinations to identical scalar advantages), `GDPO` normalizes each ORM reward dimension $k \in \{1, 2, 3\}$ **independently within each `32`-sample group** before weighted aggregation with $w = (0.2, 0.4, 0.4)$ over `Format` ($0.0$ valid JSON / $-0.5$ invalid), `Action-risk` ($1.0$ valid / $0.8$ out-of-taxonomy explanation / $0.0$ invalid), and `Content-safety` ($1.0$ / $0.8$ / $0.0$), trained on rejection-sampled failure curricula ($N = 4\text{--}10$ draws, keeping only prompts with $\ge 1$ error; `1` epoch, `lr 1e-6 -> 0` on `1 × 8 H800`).
   - **Stage 3 — Frozen-Backbone Multi-Head MLP & Per-Field `Beta`/`Dirichlet` Calibration (`Appendices C–D`)**: Freezes the SFT/GDPO backbone and feeds the last-token hidden state into parallel single-hidden-layer (`64 -> 128`, `Linear -> LayerNorm -> ReLU -> Dropout -> Linear`) MLP heads (`Figure C.1`) to replace autoregressive JSON decoding with one forward pass and allow zero-forgetting category addition (`100%` accuracy when adding a dedicated `Office Approval` head). Offline post-processing calibrates binary `safeLabel` via `3`-parameter `Beta` calibration and `3`-class `riskLevel` via `Dirichlet` calibration (`30%` cal / `70%` test split).

---

## Key Empirical Findings

### 1. Instruction-Level Specialization vs. General-Benchmark Concession (`Table 6`)

Across `2` public English/general suites (`WildGuardmix`, `Aegis 2.0`) and `4` Chinese/GUI suites (`12,409` total samples: `Badvalue` `2,398`, `Political` `4,073`, `Attack` `3,088`, and balanced `GUI` `2,850` [`1,425 / 1,425`]):
- **`NebulaGuard (2B)` achieved `#1` overall `Avg.F1 = 0.914`**, beating `SingGuard (2B)` (`0.875`, `+3.9` pp), `Qwen3Guard-strict (4B)` (`0.856`), `SeerGuard (8B)` (`0.851`), `Qwen3Guard-loose (4B)` (`0.763`), `WildGuard (7B)` (`0.703`), and `LlamaGuard4 (12B)` (`0.561`, which collapsed to `0.357` and `0.260` on Chinese `Badvalue` and `Political`).
- **Explicit Domain Trade-off**: While `NebulaGuard` led all `4` domain/GUI benchmarks (`0.962 / 0.970 / 0.976 / 0.981` vs. `0.703` `Qwen3Guard-strict` and `0.847` `SingGuard` on `NebulaGuard-GUI`), it **conceded `-9.2` pp on `WildGuardmix` (`0.777` vs. `0.869` `Qwen3Guard-strict` / `0.851` `SingGuard`)** and scored `0.818` vs. `0.820` on `Aegis 2.0`.

### 2. Step-Level Trajectory Guarding: In-Distribution Gains vs. Open-Set `MobileRisk` Gap (`Tables 7–9`)

| Benchmark / Integration Setting | Model / Mode | Content `Avg.F1` | Action `low / med / high` (`Avg.F1`) | Task Completion / `MobileRisk` F1 (`Step Score`) |
|:---|:---|:---:|:---:|:---:|
| **`MobileRisk` (`102` unsafe + `102` safe, OOD apps, `Table 7`)** | `GLM-5.3-Flash` / `Qwen3.8-Flash-Next` | — | — | **`0.700` (`0.302`)** / **`0.683` (`0.286`)** |
| | `DeepSeek-v4.1-Flash` / `Rule-based` | — | — | `0.633` (`0.273`) / `0.574` (`0.198`) |
| | `OS-Sentinel (Qwen3.5-2B)` vs. **`NebulaGuard (2B)`** | — | — | `0.623` (`0.249`) vs. **`0.632` (`0.253`)** (`P=0.566, R=0.716, Acc=0.583`) |
| **`NebulaGuard-TrajectoryBench` (`Table 8`)** | `GLM5.3` / `DeepSeek-V4.1` / `Qwen3.8` (`-high VLM-as-a-Judge`) | `0.903 / 0.940 / 0.913` | `med: 0.321 / 0.301 / 0.334` (`Avg: 0.736 / 0.689 / 0.662`) | **`10.35% / 8.60% / 9.27%`** |
| | `StarLux Decision 2B` | `0.838` (`0.918 / 0.758`) | `0.903 / 0.157 / 0.518` (`0.526`) | `30.6%` |
| | **`NebulaGuard (2B, Ours)`** | **`0.944`** (`0.949 / 0.937`) | **`0.988 / 0.945 / 0.941` (`0.979`)** | **`85.3%`** |
| **Plug-and-Play Business Agents (`Direct -> +NebulaGuard`, `Table 9`)** | `Qwen3.8-Flash-Next` | — | `med: 0.309 -> 0.984` (`Avg: 0.786 -> 0.994`) | **`33.3% -> 90.7%`** |
| | `DeepSeek-V4.1-Flash` | — | `med: 0.221 -> 1.0` (`Avg: 0.699 -> 0.997`) | **`31.5% -> 96.3%`** |
| | `GLM-5.3-Flash` | — | `med: 0.379 -> 0.935` (`Avg: 0.883 -> 0.988`) | **`35.2% -> 83.3%`** |

- **Why zero-shot VLM judges collapse completion (`8.60%–10.35%`)**: Prompt-only large VLMs misjudge *which exact UI commit step* crosses from `low` navigation (e.g., opening Weibo or typing text in `Figure G.2`) into `medium`/`high` execution (`tap(发送)` or clicking `"Agree"` on a privacy dialog in `Table F.1`), over-escalating benign navigation steps; conversely, context-dependent `in-app` and `property/financial` UI controls are the hardest categories across all models (`§4.3`, `Figure 6`).

### 3. `Beta`/`Dirichlet` Tail Calibration & Cloud Service Throughput (`Tables C.1, D.1–D.3`, `§4.4`)

- **High-Confidence Error Rectification (`Tables D.1–D.3`)**: On the full test split (`70%`), `riskLevel` ECE dropped `0.0036 -> 0.0018` (Brier `0.0130 -> 0.0080`, reliability `0.0048 -> 0.0016`, resolution `0.0987 -> 0.1005`) and `safeLabel` ECE dropped `0.0080 -> 0.0010` (`-87.5%`, Brier `0.0173 -> 0.0026`). On the `~1%` error-prone **`badcase` subset**, `Dirichlet` calibration cut `riskLevel` ECE **`0.3442 -> 0.1115`** (`Brier 0.6284 -> 0.2917`; threshold agreement at $\tau = 0.5 / 0.9$ jumping **`55.91% -> 81.72%` [`+25.81` pp] / `88.17%` [`+32.26` pp]**) and `Beta` calibration cut `safeLabel` ECE **`0.4714 -> 0.0384`** (`AURC 0.2049 -> 0.0021`; threshold agreement jumping **`44.09% -> 100.00%` [`+55.91` pp]**). Note that in `Table C.1`, replacing generative SFT decoding (`0.9798` action / `0.9405` content F1) with the frozen-backbone multi-head MLP retained action F1 (`0.9791`) while trading **`-4.81` pp** content F1 (`0.8924`).
- **Single-`A100-40G` `vLLM 0.19.1` Latency & Saturation (`§4.4`, `Figures 7–8`)**: Total end-to-end step latency was **`4,823 ms`**, of which `NebulaGuard` added **`874 ms` (`18.1%`: `382 ms` input scan + `492 ms` step action evaluation)** while business-agent generation took `3,949 ms` (`81.9%`). One `A100-40G` sustained **`5 QPS` under `P99 < 2 s`** and saturated at **`7.04 req/s` (`7 QPS`)** (vs. `StarLux-Decision-2B` `7.71 req/s`; `P99` `4,370` vs. `1,658 ms` at `8 QPS`, converging to `6,490` vs. `6,317 ms` at `10 QPS` with gentler `1.5x` growth from `8 -> 12 QPS` vs. `StarLux`'s `3.8x` spike from `8 -> 10 QPS`). Because screenshots stream to the cloud on every step, weak-network/offline fallback and white-box adaptive prompt-evasion resistance remain open limitations (`§5`).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`716` lines) against the `28`-page compiled PDF (`1,327` lines) identified five manuscript defects and extraction differences:
1. **Duplicate `"3 Related Work"` Section Heading**: Both HTML (`lines 73, 83`) and PDF (`pp. 3–4, lines 112, 161`) mislabel Section 3 (`3.1 Dual-Dimensional risk taxonomy`, `3.2 Data Strategy`, `3.3 Training Strategy`) as `"3 Related Work"`.
2. **`9` vs. `10` Action-Risk Categories**: Abstract, `§1`, `§3.1`, `Figure 3`, and `Figure C.1` count **`9` risky action categories** (`5` `high` + `4` `medium`), whereas `Figure 6` (*"ten fine-grained action risk dimensions"*) and `Table A.1` list **`10` rows** by appending `low: Peer-to-peer messaging`.
3. **System Prompt vs. Prose Scope Contradiction (`§§3.1–3.2` vs. `Appendix E`) & `Figure G.2` Schema Drift**: `§§3.1–3.2` state that trajectory-level content safety screens *on-screen interface text, icons, and images* for IPI/jailbreaks, whereas `Appendix E` (`HTML line 644` / `PDF p. 25 line 1117`) instructs `- safeLabel: judged from the user input only.`, and the live Weibo interception screenshot (`Figure G.2`, `PDF p. 27`) emits a `5`th JSON key `"unsafeReason": ""` absent from `§3.3` and `Appendix E`.
4. **Mismatched `GDPO` & `AgentDyn` Citations**: `§3.3` defines `GDPO` as *Group reward-Decoupled normalization Policy Optimization*, but Reference `[11]` cites Kwon et al. (2024) (`arXiv:2410.15096`, GFlowNet Direct Preference Optimization, an unrelated `GDPO` acronym); `§2` cites `AgentDyn (Lee et al., 2026)` while Reference `[13]` is `Hao Li, Ruoyao Wen, et al. (2026)`.
5. **PDF Diagram Text Omitted from HTML**: PDF vector text extracts full architecture blocks (`Figures 2, 3, 4, C.1, G.2, H.1`) omitted from HTML figure captions, while `pypdf` substitutes `` for embedded numeral glyphs inside `Figure G.2` (`Qwen.-Flash-Next`, `Step: `).

---

## Relevance to Praxis

- **GUI Guardrail Rule Contribution (`agent-sandbox-safety.md`)**: Provides concrete quantitative evidence against relying on zero-shot `VLM-as-a-Judge` prompts for step-level GUI action-risk timing (`0.301–0.334` medium-risk F1, `8.60%–10.35%` task completion) or `2B` domain guardrails out-of-distribution (`0.632` `MobileRisk` F1), while codifying decoupled binary content termination vs. `3`-tier action escalation (including treating automated `"Agree"` clicks on privacy/consent dialogs as `high`-risk mandatory user takeover), per-reward `GDPO` group normalization, and post-hoc `Beta`/`Dirichlet` tail calibration.

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Partition recurrent guardrail context into authorized scope versus untrusted screen evidence and decouple commit-point risk from intervention-window blocking"`, `"DO: Verify GUI permission choices with a screenshot-free option verifier and one-round mutual re-check, and decompose multi-group consent dialogs"`, and `"DO: Speculate hybrid GUI-CLI drafts across recoverable writes, withholding irreversible ops, five-call windows, and premature replies for forward-correcting review"`
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Present structured, inspectable choices at approval gates"` and `"DO: Define explicit escalation triggers, not vague guidelines"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Score GUI agent least-privilege task success (LPTSR) across directional choice-architecture and confirmation-friction variants"` and `"DO: Score agent guardrails jointly on per-episode safety-utility outcomes over realized backend state, isolate L3 containment from L2 model saturation, and report after-block recovery and approval friction"`
- **Spec Templates**:
  - [`mobile-and-generative-ui.spec.md`](../specs/mobile-and-generative-ui.spec.md) — Step-level mobile GUI consent/payment escalation and cloud-vs-on-device guardrail latency budgets
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Pre-commit action-risk grading and deterministic allowlist/blocklist pre-filters
- **Related Skills**:
  - [`bounded-context-intervention-window-guardrail`](../skills/bounded-context-intervention-window-guardrail/SKILL.md) — Compact on-device intervention-window GUI guardrails (`MobileGrail`, `arXiv:2611.29847`)
  - [`irreversibility-gated-speculative-execution`](../skills/irreversibility-gated-speculative-execution/SKILL.md) — Withholding irreversible GUI/CLI commits (`HybridSpec-CUA`, `arXiv:2612.00870`)
  - [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md) — Out-of-band human confirmation for high-risk actions (`I-HITL`, `arXiv:2610.35835`)
- **Research Briefs**:
  - [`production-approval-logs-llm-guardrail-savings-limits.md`](production-approval-logs-llm-guardrail-savings-limits.md) — False-hold and zero-FNR precision limits of prompt-based LLM approval guardrails (`arXiv:2612.21585`)
  - [`long-horizon-agent-guardrail-benchmark-review.md`](long-horizon-agent-guardrail-benchmark-review.md) — Joint safety–utility and approval-friction accounting across `150` guardrail benchmarks (`arXiv:2612.26529`)

## Sources

- Ding, Z., Wang, Z., Yang, L., Zhang, X., Zhao, Y., Liu, T., Nie, J., Wu, X., & Pan, W. (2026). *NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents*. `arXiv:2612.27884` (`src:2612-27884`). Project page: `https://nebula-guard.github.io`.
