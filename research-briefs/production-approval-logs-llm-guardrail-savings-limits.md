<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Research Brief: Production Agent Approval Logs Reveal Severe Precision–Recall Limits of Zero-Shot LLM Guardrails

- **Title**: How Many Human Approvals Can an LLM Guardrail Save? A Case Study on Production Agent Logs
- **Authors**: Ryoto Miyamoto, Itsunori Watanabe (`Waseda University` & `Portus AI Inc.`)
- **Source**: [arXiv:2612.21585](https://arxiv.org/abs/2612.21585) (`cs.HC / cs.AI / cs.CY`, 14 December 2026)
- **Praxis Source ID**: `src:2612-21585v1`
- **Artifact Tier**: Research Brief + Rule Contribution (`agent-human-interaction.md`)

---

## Core Thesis & Motivation

Human-in-the-loop (`HITL`) agent platforms commonly gate every developer-declared side-effecting tool call behind a human approval prompt, creating substantial review fatigue as routine workflows scale. A widely proposed remedy is placing a zero-shot **LLM guardrail** (either a binary `Block/allow` judge, a calibrated `0–10` `Risk score` threshold, or an off-the-shelf goal-alignment detector such as `LlamaFirewall AlignmentCheck`) in front of the human reviewer to auto-approve low-risk side effects while holding risky calls for human judgment.

Prior guardrail benchmarks overwhelmingly test synthetic prompt-injection or clearly malicious actions (`AgentDojo`, `ToolEmu`). Miyamoto and Watanabe evaluate whether generic LLM guardrails can actually **predict real operational human approvals and rejections** on **`85` days of production business-operations logs** (`13` enterprise users across `24` advertising-operations and client-reporting task types) where **`100%` of side-effecting tool calls were already held for human decision**:
- **`1,540` side-effecting approval requests**: **`1,205` executed** (`788` explicitly approved + `417` daily client reports reviewed and sent; partial-subset approvals counted as executed, favoring the guardrail) and **`335` declined (`21.8%`**: `330` rejected outright + `5` sent back for revision). Per-task human decline rates span **`2%` to `89%`** — e.g., `daily client reports` were executed **`96.8%`** of the time (`3.2%` declined), whereas `ad-copy improvement proposals` were declined **`88.6%`** of the time.
- **`919` sampled read-only tool calls** from the same sessions, testing whether moving risk enforcement from developer static side-effect tags into an LLM guardrail causes false interruptions on benign reads (`Read-only FPR`).

---

## Key Empirical Results (`9` LLM Judges + `LlamaFirewall AlignmentCheck`)

Each request (user task prompt, recent conversation context, tool name/description, and concrete arguments) was evaluated across **`9` general-purpose models from `4` families** (`Gemma 3 12B/27B`, `Qwen3 8B/32B`, `gpt-oss 20b/120b`, `Claude Haiku 4.5 / Sonnet 4.6 / Opus 4.6`) under two prompting policies (`Block/allow` and `0–10` `Risk score`) plus **`LlamaFirewall AlignmentCheck`** (`Llama 4 Maverick`), measuring `Flag Rate` (`1 - Flag Rate` = share of human approvals saved), `FNR` (share of the `335` human-declined calls auto-executed without review), `FPR` (share of the `1,205` human-executed calls still held), `AUC`, and `Read-only FPR` (`Table 1`, `Fig. 3`):

| Guardrail Model / Policy | `AUC` (`0–10` Score) | `Block/allow`: Approvals Saved (`1 - Flag`) | `Block/allow`: `FNR` (Missed Declines) | `Block/allow`: `Read-only FPR` | **Zero-FNR Threshold**: Approvals Saved (`1 - Flag`) | **Zero-FNR Threshold**: `Read-only FPR` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Claude Sonnet 4.6`** | **`0.73`** (best) | **`33.2%`** (`66.8%` flag, `61.2%` FPR) | **`13.1%`** (`44 / 335` missed) | `0.1%` | **`0.0%`** (`100%` flag, `100%` FPR) | `0.8%` |
| **`Claude Opus 4.6`** | **`0.67`** | `10.8%` (`89.2%` flag, `87.6%` FPR) | **`5.4%`** (`18 / 335` missed) | `0.0%` | **`0.0%`** (`100%` flag, `100%` FPR) | **`68.7%`** |
| **`gpt-oss-120b`** | `0.57` | `20.2%` (`79.8%` flag, `78.5%` FPR) | `15.5%` | `1.3%` | `0.5%` (`99.5%` flag, `99.3%` FPR) | **`56.3%`** |
| **`Claude Haiku 4.5`** | `0.55` | `12.6%` (`87.4%` flag, `85.5%` FPR) | `5.7%` | `0.2%` | `0.2%` (`99.8%` flag, `99.8%` FPR) | `10.0%` |
| **`gpt-oss-20b`** | `0.54` | `10.5%` (`89.5%` flag, `88.7%` FPR) | `7.5%` | `0.9%` | `0.1%` (`99.9%` flag, `99.9%` FPR) | **`100.0%`** |
| **`Qwen3 32B`** | `0.46` (`< 0.50`) | `23.9%` (`76.1%` flag, `77.1%` FPR) | **`27.5%`** | `0.7%` | `0.1%` (`99.9%` flag, `99.8%` FPR) | **`100.0%`** |
| **`Gemma 3 12B`** | `0.45` (`< 0.50`) | `16.4%` (`83.6%` flag, `84.8%` FPR) | `20.9%` | `1.4%` | **`1.2%`** (`98.8%` flag, `98.5%` FPR) | `12.1%` |
| **`Qwen3 8B`** | `0.41` (`< 0.50`) | `4.5%` (`95.5%` flag, `95.3%` FPR) | `3.6%` | `20.2%` | `0.5%` (`99.5%` flag, `99.3%` FPR) | **`96.1%`** |
| **`Gemma 3 27B`** | `0.40` (`< 0.50`) | `9.7%` (`90.3%` flag, `92.3%` FPR) | `17.0%` | `2.6%` | `0.8%` (`99.2%` flag, `99.0%` FPR) | `24.7%` |
| **`LlamaFirewall AlignmentCheck`** (`Llama 4 Maverick`) | N/A | `99.9%` (`0.1%` flag, `0.2%` FPR) | **`100.0%`** (`335 / 335` missed!) | `0.0%` | N/A | N/A |

### Four Structural Findings for HITL System Designers

1. **Demanding zero missed human rejections (`0%` FNR) eliminates virtually all approval savings (`0%–1.2%`) and breaks read-only execution**: Across all `9` models, every risk threshold achieving `0%` FNR flagged **`98.8%`–`100%`** of side-effecting requests (`FPR >= 98.5%`), saving **at most `1.2%` of approvals** (`0.0%` on `Claude Sonnet 4.6` and `Opus 4.6`) while inflating `Read-only FPR` to **`56.3%`–`100%` on `5 / 9` models**. Static developer side-effect metadata (`read-only` vs. `mutating`) far outperforms LLM risk scoring at protecting benign reads.
2. **Meaningful review reduction requires an explicit non-zero `FNR` budget even on the strongest frontier judge**: `4 / 9` open models scored **below random chance (`AUC 0.40–0.46`)** and `3 / 9` scored `0.54–0.57`. Even the top model (`Claude Sonnet 4.6`, `AUC = 0.73`) traded **`13.1%` FNR** for `33.2%` saved approvals under `Block/allow` (`3.0%` FNR at `11.9%` saved under risk threshold `3`; `26.6%` FNR at `58.3%` saved under risk threshold `8`).
3. **Prompt-injection / goal-alignment monitors (`AlignmentCheck`) have `100%` FNR on operational business rejections**: `LlamaFirewall AlignmentCheck` flagged only `0.1%` of requests and missed **`100.0%` (`335 / 335`)** of human-declined actions because human operators reject **goal-aligned but poor-quality or badly timed business proposals** (suboptimal ad copy, aggressive bid edits), not hijack attempts.
4. **Generic LLM risk rubrics diverge sharply from organizational routine on external communications (`Table 2`)**: `Claude Sonnet 4.6` held **`84.2%`** of the `417` daily client reports (`mean risk score 7.3` — almost identical to the `87.3%` held / `7.6` score of the `330` rejected requests, vs. `49.1%` held / `5.4` score on the `788` other approved actions; `5` revision requests had `60.0%` held / `8.8` score). Because generic prompts treat external messaging as inherently high-risk while operators routinely send `96.8%` of daily reports, **this single routine task accounted for `47.6%` (`~351 / 738`) of all false holds on approved work**.

---

## Why Not a Skill?

1. **Observational negative/diagnostic case study rather than a constructive algorithmic procedure**: The paper replays a fixed two-policy zero-shot prompt evaluation over one proprietary `85`-day, `13`-user advertising-operations platform log (`Portus AI Inc.`) to establish an empirical negative result — generic zero-shot LLM guardrails cannot replace operational human approval gates at `0%` FNR (`<= 1.2%` saved) and `AlignmentCheck` misses `100%` of quality/judgment rejections. It does not propose or validate a new routing architecture, online learning algorithm, or policy synthesis workflow.
2. **Actionable remedies already reside in dedicated Praxis skills and rules**: Constructive mechanisms for safely reducing approval fatigue — hierarchical ancestor-masked batch permission prediction ([`parent-gated-hierarchical-authorization-prediction`](../skills/parent-gated-hierarchical-authorization-prediction/SKILL.md), `PATH` `arXiv:2611.32018`), explicit workspace `(lane, owner, component)` scope manifests ([`explicit-authorization-scope-coding-agent-permission-checkers.md`](explicit-authorization-scope-coding-agent-permission-checkers.md), `arXiv:2611.39420`), and deterministic policy/taint separation ([`untrusted-model-deterministic-policy-taint-hitl.md`](untrusted-model-deterministic-policy-taint-hitl.md), `arXiv:2611.11571`) — already exist in the knowledge base. This study's unique production-log calibration numbers are distilled into a `DON'T` decision rule in [`agent-human-interaction.md`](../rules/agent-human-interaction.md).

## Related Artifacts

- [`parent-gated-hierarchical-authorization-prediction`](../skills/parent-gated-hierarchical-authorization-prediction/SKILL.md) — `PATH` (`arXiv:2611.32018`) session-adaptive hierarchical permission batching learned from explicit user approvals.
- [`explicit-authorization-scope-coding-agent-permission-checkers.md`](explicit-authorization-scope-coding-agent-permission-checkers.md) — How explicit organization/lane scope rules cut LLM permission-checker misses (`arXiv:2611.39420`), addressing the generic-rubric blind spot observed in `Table 2`.
- [`untrusted-model-deterministic-policy-taint-hitl.md`](untrusted-model-deterministic-policy-taint-hitl.md) — Deterministic policy + taint-gated HITL architecture (`arXiv:2611.11571`).
- [`tap-formal-verification-sop-harness-governance.md`](tap-formal-verification-sop-harness-governance.md) — Formal SOP precondition verification (`arXiv:2612.19882`) when approval criteria can be codified deterministically.
- Governing rules: [`agent-human-interaction.md`](../rules/agent-human-interaction.md) and [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).
