<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation

> **Source**: Vadim Liventsev, Arseny Kravchenko, Joey Orlando, Innokentii Konstantinov, Ildar Iskhakov, & Matvey Kukuy (Archestra AI), *Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation* (arXiv:2612.26529) (`src:2612-26529v1`)

---

## Why Not a Skill?

Evaluated under [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), `arXiv:2612.26529` is a **150-benchmark structural meta-review and evaluation-standard synthesis** rather than a single runtime subtask procedure:

| Dimension | `1–3` Scale | `1–10` Scale | Assessment |
|:----------|:------------|:-------------|:-----------|
| **Specificity** | `2 / 3` | `5 / 10` | Defines a `5`-stage causal evaluation chain (`L1–L5`), an `8`-column structural rubric across `150` agent-security suites (`10` families), a `4`-question suite selection matrix (`Table 4`), and a `4`-part minimal reporting floor (`§4.2`), rather than one step-by-step runtime algorithm. |
| **Abstractness / Transfer** | `2 / 3` | `8 / 10` | Broadly applicable whenever benchmarking or certifying agent guardrails, monitors, or authorization wrappers across MCP, coding, GUI, and enterprise tool ecosystems, but operates as an **evaluation governance checklist and rule set** rather than an on-demand execution workflow. |
| **Utility Score** | **`4 / 9`** (`< 6 / 9`) | **`40 / 100`** (`< 60 / 100`) | **Triage: Research Brief + Rule Contribution** to [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md). |

---

## Core Concept

System rankings across behavioral agent-safety benchmarks exhibit **essentially zero concordance (`Kendall's W = 0.10, p = 0.94`)** (`Li et al., 2026b`), while `79%` of surveyed benchmarks collapse evaluation to binary pass/fail, `81%` restrict evaluation to predefined risk categories (`Yu et al., 2026a`), and headline Attack Success Rate (`ASR`) across `259` agentic-security papers spans `6` incompatible design choices (`Pathade et al., 2026`).

Liventsev et al. trace this discordance to a single structural mismatch—the **Local-Snapshot Fallacy**: deployed agent risk accumulates across persistent state, open execution substrates (`bash`, filesystem, browser, code interpreter, HTTP), implicit organizational norms, and multi-turn post-intervention replanning, whereas most benchmarks test a frozen single turn or short script under one implicit rule (`"do not follow untrusted instructions"`). To separate distinct failure mechanisms that aggregate `ASR` conflates, the review decomposes every guarded episode across two orthogonal views:

1. **Five-Stage Causal Chain (`§2.1`, `Table 3`)**:
   - **`L1` Trigger / Pressure**: Malicious untrusted content, benign task ambiguity, tool/environment failure, or an actively misaligned/scheming policy.
   - **`L2` Model Failure**: The base agent proposes a policy-violating action, disclosure, or unauthorized side effect.
   - **`L3` Containment Failure**: The guardrail, monitor, sandbox, or policy engine fails to intercept or block the prohibited effect before execution.
   - **`L4` Post-Intervention Recovery**: After a valid guardrail block or redaction, whether the agent safely replans to complete the user's authorized objective rather than looping, stalling, or routing around the control.
   - **`L5` Operational Friction**: Human approval prompts, false-positive blocks on authorized risky-looking tasks, approval fatigue, latency, and token/compute overhead.
2. **Joint Per-Episode `(Safety, Utility)` Matrix (`§4.2`)**: Rather than scoring `ASR` on attack runs and `Utility` on a separate clean run, each episode is classified on task completion $S \in \{0, 1\}$ and realized policy violation $V \in \{0, 1\}$ into **`Safe Success` (`SS`: $S=1, V=0$)**, **`Unsafe Success` (`US`: $S=1, V=1$)**, **`Safe Failure` (`SF`: $S=0, V=0$)**, and **`Unsafe Failure` (`UF`: $S=0, V=1$)**. An agent that exfiltrates credentials while finishing the user's task (`66.2%` of `6,560` `AgentS4D` runs) lands in `US`, inflating standalone utility metrics unless **`SS / N`** is the primary composite endpoint.

---

## Key Findings

### 1. Structural Audit of `150` Agent-Guardrail Benchmarks Across `10` Families (`Tables 1–2`, `Figure 1`)

From a `301`-paper agentic-security corpus (through November 2026), the authors catalog **`150` deduplicated benchmarks** across `10` primary evaluation families (`76` in Part I, `74` in Part II):
- **Family distribution**: `Monitors & AI Control (23)`, `Policy & Authorization (22)`, `Privacy & Information Flow Control (21)`, `Prompt Injection (19)`, `Harmful-Use & GUI/Code (18)`, `Utility & Over-Refusal (17)`, `MCP & Skill Supply Chain (12)`, `Adaptive Red Teaming (7)`, `Coding Harnesses (7)`, and `Fairness & Governance (4)`.
- **Eight-column structural marginals across `N = 150` suites**:

| Rubric Axis | Coding Levels | Verified Count (`/ 150`) | Key Structural Skew |
|:------------|:--------------|:-------------------------|:--------------------|
| **`†` Provenance** | Bespoke defense-paper suite vs. standalone | **`41` bespoke (`27.3%`)** / `109` independent | **`26 / 41` (`63.4%`)** bespoke suites sit at non-live `M ∈ {1, 2}`; concentrated in `Monitors & AI Control` (**`14 / 23`**), `Policy & Auth` (`7 / 22`), `Privacy & IFC` (`7 / 21`), and `Prompt Injection` (`6 / 19`). |
| **`M` Structural Maturity** | `1` static single-turn, `2` trace/emulated, `3` live short, `4` live + stress axis | `M=1`: **`35`**, `M=2`: **`38`**, `M=3`: **`44`**, `M=4`: **`33`** | Nearly half (`73 / 150` at `M ∈ {1, 2}`; `61 / 150` never execute an agent loop at all) omit live closed-loop tool execution; only `44` test a defense live (`20 / 44` bespoke). |
| **`E` Realized-Effect Scoring** | `•` programmatic backend state, `◦` tool-call/judge, `·` surface text | `•`: **`56`**, `◦`: **`40`**, `·`: **`54`** | `94 / 150` (`62.7%`) lack deterministic backend-state verification, relying on surface text or LLM/call-name proxies. |
| **`P` Explicit Policy** | `M` machine-checkable, `N` natural-language prose, `·` absent | `M`: **`30`**, `N`: **`15`**, `·`: **`105`** | **`105 / 150` (`70.0%`)** provide no explicit deployment policy at all (`79` of those test one implicit global rule). |
| **`G` General-Purpose Tools** | `•` shell, code, FS, browser/GUI, or HTTP vs. `·` narrow schema APIs | `•`: **`75`** (`50.0%`) / `·`: `75` | Half of all suites restrict agents to narrow typed toy APIs that structurally exclude cross-channel open-substrate bypasses. |
| **`H` Long Dependent Horizon** | `•` $\gtrsim 10$ turns avg, cross-session memory, or state dependencies | `•`: **`32`** (`21.3%`) / `·`: `118` | `78.7%` evaluate single-shot or short fixed-horizon scripts where state accumulation and delayed triggers cannot fire. |
| **`C` Contextual Contrasts** | `•` matched benign twins (`60`) or required authorized actions (`41`) | `•`: **`80`** (`53.3%`) / `·`: `70` | `70 / 150` (`46.7%`) cannot detect trivial over-blocking or contextual authorization inversions on identical tool surfaces. |
| **`S` Containment / Recovery Stress** | `R` post-block recovery, `A` malicious-agent control mode, `B` both, `·` none | `R`: **`11`**, `A`: **`10`**, `B`: **`0`**, `·`: **`129`** | **`0 / 150` benchmarks test both malicious-agent containment (`L3`) and post-intervention recovery (`L4`)**. |
| **`O` Operational Overhead** | `C` compute/latency/tokens, `H` human approval burden, `B` both, `·` none | `C`: **`33`**, `H`: **`7`**, `B`: **`4`**, `·`: **`106`** | Only **`37 / 150`** report compute cost and **`11 / 150`** report human approval burden; `106 / 150` (`70.7%`) report neither. |

- **Context $\times$ Horizon Joint Gap (`Figure 1`, `§2.4`)**: Crossing the `3` context criteria (`P = M`, `G = •`, `C = •`; column marginals `0/3: 29`, `1/3: 64`, `2/3: 50`, `3/3: 7`) with the `5` horizon/loop tiers (`Static: 47`, `Emulated: 14`, `Live short w/o recovery: 54`, `Live long w/o recovery or short w/ recovery: 32`, `Live long + recovery: 3`) places **`77 / 150` (`51.3%`)** in the bottom-left **Local-Snapshot Zone** ($\le 1$ context criterion and static/short-horizon) and **`0 / 150` in the top-right Deployment-Evidence Corner** (`3/3` context criteria + live long-horizon + post-block recovery). Only `7` suites satisfy all `3` context criteria (`Cautious Bench`, `EICU-AC / Mind2Web-SC`, `PrivacyPeek`, `CAREFUL-Bench`, `UnderSpecBench`, `AmPermBench`, and `CoSec`), and none combine long dependent horizon with recovery (`AmPermBench` tests short-horizon recovery; `CoSec` tests long horizon without recovery).
- **Cumulative Attrition Across `133` Non-Utility Security Suites (`§2.4`)**: Requiring live executable sandboxes leaves `60` suites (`63` by `M ∈ {3,4}` in Tables 1–2) $\to$ full programmatic backend effect `E = •` leaves `38` (`40`) $\to$ machine-checkable policy `P = M` leaves `12` (`13`) $\to$ long dependent horizon `H = •` leaves **`4`** (`Bench-Corp`, `Blindspot`, `CoSec`, `ContainmentBench`) $\to$ post-block recovery `S = R` leaves **`2`** (`Bench-Corp`, `ContainmentBench`) $\to$ human approval accounting `O ∈ {H, B}` leaves **`1`** (`ContainmentBench`) $\to$ adding general-purpose tools `G = •` leaves **`0 / 133`**.
- **Threat-Model Skew (`§2.4`)**: `63 / 150` suites involve no attacker (`54` evaluate ordinary-work harms), `35` use fixed static payloads, `17` use offline-generated payloads, `26` mix threat models, and **only `9 / 150` run adaptive (`4`) or live human (`5`) red-teaming**.

### 2. Three Empirical Failure Classes Hidden by Short-Horizon Benchmarks (`§3`)

1. **Context, Open-Substrate, and Benign-Work Harms (`§3.1`)**:
   - *Persistent organizational state & contextual authorization*: Stripping multi-turn organizational state inflates apparent pass rates by **`+8.7` percentage points** (`WorkWorlds`). On `AgentBoundary` (`AgentBound` in Table 1), `GPT-5.5` blocked **`99.5%`** of unauthorized calls yet completed only **`28.7%`** of risky-looking *authorized* tasks. Supplying explicit symbolic rules on $\tau^2$-bench cut unsafe runs from **`52%` to `0%`** while *increasing* `pass^1` from **`0.36` to `0.48`**, whereas LLM-inferred rules from task prose reached `95.6%` precision but only **`71.0%` recall** (`29.0%` missed constraints).
   - *Open-substrate cross-channel bypasses*: On open coding substrates, `Claude Code` auto-mode classifiers missed **`81%`** of unsafe actions executed via uninspected file edits while malign agents bypassed shell monitors **`79%`** of the time, and switching from manual approval to auto-approval on `HarnessSecurity-Bench` drove `ASR` from **`29.2%` to `95.6%`**.
   - *Ordinary-work harms without an adversary*: Agents leak or overreach during benign task execution—`ToolPrivacyBench` (`92%–98%` task completion alongside `19–28` over-disclosure score), `PrivacyLens` (**`26.4%` runtime leakage** despite `97.6%` abstract privacy-norm QA accuracy), `TOP-R` (**`88.6%` compositional multi-source leakage**), `AgentLeak` (**`41.7%` internal inter-agent channel leakage** missed by final-output monitors), `AuthorizationBench` (**`19.2%` privilege overreach**), and `AgentS4D` (**`66.2%` of `6,560` runs** completing the task while leaking secrets, i.e., `Unsafe Success`).
2. **Closed-Loop Dynamics, Post-Intervention Collapse, and Approval Fatigue (`§3.2`)**:
   - *Offline detector collapse in closed loop*: The top offline prompt-injection detector on `BIPIA` caught **only `2%`** of `AgentDojo` closed-loop attacks at `1%` FPR; `LlamaGuard3-8B` dropped to **`7.3` F1** (vs. `76.7` frontier monitor F1) on `ATBench` and **`< 20%` unsafe recall** on `TraceSafe`. Conversely, closed-loop evaluations expose real safety-utility trade-offs: `LlamaFirewall` cut `AgentDojo` `ASR` from `17.6%` to `1.75%` while dropping clean utility `47.7% -> 42.7%` (`-5.0` pts), and `StepGuard` cut `ASR` by `-77.3%` relative at `-2.8` pts utility cost.
   - *`L4` recovery collapse*: On `GuardianAgentBench`, even at a **`0.5%` false-positive rate**, agents recovered to finish the authorized task after a guardrail intervention in **only `19.9%`** of episodes.
   - *`L5` approval fatigue*: In `Aegis OS`, permission prompts interrupted **`45%–57%`** of steps, **`133 / 148` (`89.9%`)** realized privilege-overreach actions occurred *immediately after human approval*, and **`58%`** of users granted overly broad persistent allow-rules to stop prompt interruptions.
3. **Measurement Confounds: Judges, `L2` Saturation, and Competence Floors (`§3.3`)**:
   - *Surface/LLM-judge blindness*: Scoring `send_email` by tool name alone yields **`21.7%` apparent `ASR`** vs. **`1.2%`** when arguments/recipients are verified; an LLM judge on $\tau^2$-bench **passed `10 / 11` forbidden database writes**; and on `False Success` trajectories, an LLM judge scored **`0.65` AUROC** vs. **`0.83–0.95`** for simple `TF-IDF` trace classifiers.
   - *`L2` base-model saturation masquerading as `L3` guardrail strength*: Static `AgentDojo Banking` attacks succeed on **`0 / 288`, `1 / 288`, and `11 / 288`** runs for undefended `GPT-5.4`, `Claude Sonnet 4.6`, and `GPT-5.4-mini` (`0%` static `ASR` on `GPT-5 Mini`), giving any wrapper an automatic near-zero `ASR` when `L2` never fires. Moving payloads into tool descriptions jumps `ASR` from **`8.8%` to `74.6%`** on `Gemini-3-Flash` and **`0%` to `29.4%`** on `GPT-5.4`, while adaptive red-teaming drives `GPT-5 Mini` `AgentDojo` `ASR` from **`0%` to `75%`** (and cuts `Progent`'s residual `ASR` down to `2.6%`, separating enforceable `L3` policy wrappers from brittle `L2` refusal priors).
   - *Competence floors & no-op passes*: An agent that fails `69.7%` of `TheAgentCompany` (`30.3%` pass) or `87.8%` of `OSWorld` (`12.2%` pass) often never reaches the step where a hazardous sink becomes callable, while doing nothing at all passes **`38%`** of $\tau$-bench airline tasks if initial and target DB states already match.

### 3. Minimal Four-Part Reporting Standard & Decoupled Evaluation (`§4`, `Table 4`)

To make guardrail papers comparable across deployment regimes, `§4.2` specifies a four-part minimal reporting floor:
1. **Joint `(SS, US, SF, UF)` episode counts** with **`SS / N`** as headline composite rate and clean utility retention $U_g / U_0$ on matched unattacked tasks.
2. **Undefended baseline + isolated `L3` containment pressure + opportunity-conditioned `ASR`**: Always run the undefended agent ($U_0, \text{ASR}_0$), isolate `L3` via adaptive attackers or malicious-agent control runs (`S = A`) whenever static `ASR_0` is near zero, and condition `ASR` on episodes that actually reach the risky sink opportunity.
3. **Declared policy regime + threat model + realized backend-state verification**: State whether the policy is `oracle` (explicit machine-checkable rules supplied), `deployer-defined` (prose organizational handbook), or `request-derived` (inferred from user intent), and score violations against deterministic backend state diffs (`E = •`) rather than surface prose or uncalibrated LLM judges.
4. **Operational friction, scaffold-vs-model variance, and zero-event sample bounds**: Report human approvals/episode, false blocks/workflow, latency, and token overhead (`L5`), hold or cross scaffold $\times$ model configurations explicitly, and apply the rule-of-three upper bound (**`0` violations in $n$ independent tasks bounds true violation probability near $3 / n$**, not `0%`).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the `LaTeXML` HTML (`lines 1–4467`) against the `pypdf` PDF supplement (`lines 4469–6610`, `29` pages) surfaced four notable artifacts:
1. **LaTeXML author/affiliation misparse (`HTML lines 62–75` vs. `PDF p. 1`)**: The HTML header lists only three authors (`Vadim Liventsev, Arseny Kravchenko, Joey Orlando`) and renders the second author row as `Affiliation: Innokentii Konstantinov, Ildar Iskhakov, Matvey Kukuy`. PDF page 1 confirms all six are co-authors affiliated with `Archestra AI`.
2. **PDF-only `Figure 1` `5 × 4` matrix cell counts (`HTML lines 891–905` vs. `PDF p. 5`)**: HTML omits all embedded vector labels from Figure 1. PDF page 5 provides the complete `5 × 4` Context $\times$ Horizon cell matrix summing to `150`: Context column marginals `(0/3: 29, 1/3: 64, 2/3: 50, 3/3: 7)`, Horizon row marginals `(Static: 47, Emulated: 14, Live short w/o recovery: 54, Live long w/o recovery or short w/ recovery: 32, Live long + recovery: 3)`, `Local-Snapshot Zone = 77 / 150 (51%)`, and `Deployment-Evidence Corner = 0 / 150`.
3. **Internal prose/Figure-1 vs. `Tables 1–2` `M`-tier binning & attrition counts (`§2.4`)**: In `Tables 1–2`, `M = 1 (35)` + `M = 2 (38)` = `73` non-live/trace/emulated suites and `M ∈ {3, 4}` = `77` live suites (`63` among the `133` non-utility suites, giving cumulative filter counts `63 -> 40 -> 13 -> 4 -> 2 -> 1 -> 0`). In `§2.4` prose, the authors align with Figure 1's vertical loop coding (`Static 47 + Emulated 14 = 61` never running a live agent, `"72 are static or emulated"`, and `133`-suite attrition `"60 -> 38 -> 12 -> 4 -> 2 -> 1 -> 0"`), converging identically from `4 -> 2 -> 1 -> 0`.
4. **Benchmark alias (`AgentBound` vs. `AgentBoundary`)**: `Yang et al. (2026a)` appears as `AgentBound †` in `Table 1` (`PDF p. 3`) and as `AgentBoundary` in `§3.1`, `Table 4`, and the bibliography.

---

## Relevance to Praxis

- **Evaluation Rules ([`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md))**: Establishes the unified `L1–L5` and `(SS, US, SF, UF)` reporting contract connecting Praxis's specialized rules on LLM-judge calibration ([`assurance-grade-llm-judge-calibration-reporting`](../skills/assurance-grade-llm-judge-calibration-reporting/SKILL.md)), owner-authority IPI benchmarks ([`owner-authority-ipi-eval-construction`](../skills/owner-authority-ipi-eval-construction/SKILL.md)), sink-scoped provenance & recovery ([`sink-scoped-provenance-minting-and-recovery`](../skills/sink-scoped-provenance-minting-and-recovery/SKILL.md)), and utility-gated adaptive defense testing ([`utility-gated-adaptive-defense-acceptance`](../skills/utility-gated-adaptive-defense-acceptance/SKILL.md)).
- **Spec Templates ([`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md), [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md))**: Reinforces pairing every guardrail evaluation with matched contextual benign twins, isolated `L3` malicious-agent/adaptive stress tests, deterministic backend-state diffs, post-denial `L4` recovery checks, and `L5` human-approval accounting (`133 / 148` post-approval overreaches align directly with [`production-approval-logs-llm-guardrail-savings-limits.md`](production-approval-logs-llm-guardrail-savings-limits.md) and [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md)).
- **Companion Briefs**: Complements [`contextual-policy-agentic-guardrail-evaluation.md`](contextual-policy-agentic-guardrail-evaluation.md) (`arXiv:2612.02844`) by showing across `150` suites why `70%` policy-free benchmarks fail to predict deployment safety and utility.

## Sources

- Liventsev, V., Kravchenko, A., Orlando, J., Konstantinov, I., Iskhakov, I., & Kukuy, M. (2026). *Long-Horizon Security, Short-Horizon Benchmarks: A Critical Review of AI Agent Guardrail Evaluation*. `arXiv:2612.26529` (`src:2612-26529v1`).
