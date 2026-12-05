<!--
Licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
Attribution: Marontis / agentic-engineering (https://github.com/Marontis/agentic-engineering).
-->

# Deconfliction Report — 2026-12-03 (`cs.AI` Agentic High-Tier Wave 17)

## Scope

This audit covers all **6** strictly agentic `cs.AI`-only high-tier (`score >= 8.0`) papers announced on `Thu, 3 Dec 2026` (`226` raw `cs.AI` announcements -> `33` `NEW` `score >= 3.0` -> `7` `score >= 8.0`, excluding `1` non-agentic base-LLM paper: `2612.02865` on static token-level watermarking under paraphrasing), which produced:

- **3 new skills**:
  - [`mcp-kernel-causal-cone-attribution`](../skills/mcp-kernel-causal-cone-attribution/SKILL.md) (`arXiv:2612.03557` — *Living-off-the-Agent: Enforcing MCP-to-Kernel Capability Boundaries*, defensive cross-layer capability attribution & containment procedure only)
  - [`deontic-receipt-discharged-tool-authorization`](../skills/deontic-receipt-discharged-tool-authorization/SKILL.md) (`arXiv:2612.04095` — *AgenticRei: A Holistic Security Framework for Agentic AI Systems*)
  - [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md) (`arXiv:2612.03069` — *From Self-Correction to Self-Evolution: Agentic Test-Time Learning for Mathematical Reasoning*)
- **3 new research briefs**:
  - [`semfw-intent-bound-mcp-authorization-defensive-lessons`](../research-briefs/semfw-intent-bound-mcp-authorization-defensive-lessons.md) (`arXiv:2612.03586` — *Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls*, defensive protocol & fail-closed proxy lessons only)
  - [`contextual-policy-agentic-guardrail-evaluation`](../research-briefs/contextual-policy-agentic-guardrail-evaluation.md) (`arXiv:2612.02844` — *Guardrailing in Context: How Agentic Behavior with Policy Design Protects Users in Context*)
  - [`philivebench-live-mcp-earth-observation-agent-benchmark`](../research-briefs/philivebench-live-mcp-earth-observation-agent-benchmark.md) (`arXiv:2612.03735` — *PhiLiveBench: Benchmarking LLMs in Agentic Frameworks for Earth Observation*)
- **7 new rule entries + 1 in-place rule extension** across 4 rule files ([`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md), [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md), [`skill-system-design.md`](../rules/skill-system-design.md), and [`recursive-improvement.md`](../rules/recursive-improvement.md)), plus checklist updates across 7 spec templates.

---

## Genuine Tensions Resolved (`Tension with`)

### 1. Monotone-Narrowing `3B–8B` Inspectors & Destination Provenance (`SemFW` `arXiv:2612.03586`) vs. SLM Security-Artifact Bans (`CapLite` `arXiv:2611.17115`) & Raw History Monitors (`arXiv:2609.30217`)
- **Entries**: `"DO: Bind MCP proxy proofs of possession to JSON-RPC request bodies, reject batch arrays, and verify multi-step destination provenance"` vs. `"DON'T: Place SLM-generated security artifacts on the write-integrity path"` and `"DO: Give blocking action monitors recent call history, and make denials terminal"` (`agent-sandbox-safety.md`).
- **Resolution**: `3B–8B` SLM-generated `Progent-LLM` policies fail (`11.8%–35.3%` benign pass, `30.8%` `Llama` `ASR`), whereas placing a delimiter-hardened `3B–8B` inspector *behind* deterministic passport confinement (`C2`) strictly for **monotone narrowing (`allow -> hold/block` only)** cuts in-scope semantic misuse `ASR_sem` `100.0% -> 0.0%–4.2%`. Likewise, passing raw 6-call traces cut `Gemma 4 E4B` multi-step false alarms (`32.4% -> 14.7%`) **but collapsed `Qwen2.5 3B` `AlignmentCheck` stop rate to `55.0%`**—prefer salted prompt $n$-gram + taint-checked destination provenance (`6.9%` FA / `91.4%` stop).

### 2. Incarnation-Safe MCP-to-Kernel Causal Cones (`LotAGuard` `arXiv:2612.03557`) vs. Speculative `OverlayFS` (`Tether` `arXiv:2611.25599`) & Socket SQL Ceilings (`MAP` `arXiv:2611.35948`)
- **Entries**: `"DO: Bind MCP JSON-RPC invocations to incarnation-safe OS process cones, hunk-blame persistent rule edits, and discount benign syscall quirks by calibration rarity"` vs. `"DO: Infer abstract actions from speculative OverlayFS and proxy syscalls..."` and `"DO: Enforce process-scoped SQL operation-class ceilings at the kernel socket boundary..."` (`agent-sandbox-safety.md`).
- **Resolution**: `Tether` speculatively sandboxes single-turn Linux POSIX commands and `MAP` caps SQL wire operations by `TGID`; `LotAGuard` stitches multi-hop child/IPC/HTTP cones (`(PID, G)` + `AsyncCtx`) across both Linux (`eBPF`) and Windows (`Sysmon64` + `Kernel-File` ETW) while replacing startup `CLAUDE.md`/`.cursorrules` monotone taint (`636` FPs) with diff hunk blame (`30/30` delayed-trigger catches, `0` FPs).

### 3. Out-of-Band Vetted-Registry Compliance Tools (`arXiv:2612.02844`) vs. In-Agent CUA Fetch Bans (`arXiv:2611.29977`) & Toolless RCA Judges (`DeepBinary` `arXiv:2611.33486`)
- **Entries**: `"DO: Pair bespoke domain guardrail policies with capped authoritative-registry tools, isolate untagged criteria, and audit multilingual source jurisdiction"` (`agent-evaluation-quality.md`) vs. `"DON'T: Allow self-initiated CUA risk checks to widen read scope, fetch untrusted URLs, or leave flagged secrets in context"` (`agent-sandbox-safety.md`) and `"DO: Validate open-ended binary vulnerability discovery via multi-replay VM memory-check matrices, toolless root-cause deduplication, and patch-diff cutoff controls"` (`agent-evaluation-quality.md`).
- **Resolution**: In-agent pre-action `IPI` monitors remain networkless (`P5`), and RCA judges with complete ground truth in context perform best toolless (`100%` vs. `98.1%`); out-of-band post-generation vertical compliance guardrails benefit strictly from capped (`<= 8` call) read-only queries against **vetted external registries (`SEC`, `FINRA`, `OFAC`, `ReliefWeb`, `URLScan.io`)** isolated from `untagged` text-only criteria (`97/170` untagged spillover flips).

### 4. Diagnostic-Only Trajectory Matching on Live `MCP` (`PhiLiveBench` `arXiv:2612.03735`) vs. CI/CD Golden Trajectory Validation (`adk-security-and-evaluation.md`)
- **Entries**: `"DO: Keep reference-trajectory matching diagnostic-only and route live MCP outcome grading by answer type across numerical, trace-bound deterministic, rubric, and tool-equipped judges"` (`agent-evaluation-quality.md`) vs. `"DO: Gate production deployment on golden dataset trajectory validation in CI/CD"` (`adk-security-and-evaluation.md`).
- **Resolution**: Deterministic `tool_call_match` gates remain right for fixed single-path regression tests, whereas on multi-step scientific/live `MCP` benchmarks with valid exploration and recovery (`2.56x–9.83x` reference calls), blending `Tools-Exact-Match` into outcome scores penalizes higher-accuracy multi-agent exploration (`0.364` vs. `0.404` EM despite `0.545` vs. `0.361` verified `Meta Score`).

### 5. Dual-Stage Role-Calibrated Correction Skills (`SC2SE` `arXiv:2612.03069`) vs. Tool-Free Markovian Refinement (`TT-RSI` `arXiv:2611.30965`)
- **Entries**: `"DO: Calibrate correction-distilled skills to the solver role both before and after library merging while keeping stepwise verifiers skill-blind"` (`skill-system-design.md`) vs. `"DO: Scale unlabeled inference-time compute via neutral full-solution Markovian refinement..."` (`recursive-improvement.md`).
- **Resolution**: Use `TT-RSI` on tool-free tasks or `< 16`-call budgets (`Self-Refine` leads `SC2SE` `65.9%` vs. `55.3%` at `16` calls), and switch to first-inconsistency programmatic claim verification (`6.2%` of `ProgCo-Py` tokens) + pre/post-merge solver-role calibration (`+7.1 pp` initial, `+3.5 pp` post-correction) when programmatic checks and `>= 32`-call or offline skill-amortization budgets exist.

---

## Reviewed Non-Contradictory Lexical Overlaps (`kb_lint_reviewed.txt`)

One flagged pair was linked directly via `See also` (`AgenticRei` `arXiv:2612.04095` -> `"DON'T: Treat debate consensus as authorization for tool side effects"`), and one unrelated-scope lexical overlap was audited in full and recorded in [`scripts/kb_lint_reviewed.txt`](../scripts/kb_lint_reviewed.txt):
- `"DO: Keep reference-trajectory matching diagnostic-only..."` (`PhiLiveBench`, `arXiv:2612.03735`) vs. `"DON'T: Trust MCP tool metadata without trace-aware vetting"` (`A2M`, `arXiv:2609.26761`) — live `MCP` benchmark trajectory scoring vs. registration-time `MCP` tool-metadata vetting.

---

## Offensive-Security Scoping, Manuscript Verification & Lint Audit

- **Dual-Use Scoping**: `arXiv:2612.03586` (*SemFW*) and `arXiv:2612.03557` (*LotAGuard*) exclude exploit payloads and living-off-the-agent attack recipes, capturing strictly defensive `bdh`-bound `DPoP`, fail-closed JSON-RPC parsing, `(PID, G)` + `AsyncCtx` causal-cone stitching, hunk-blame rule lineage, and `Landlock`/Windows Job containment.
- **Manuscript Cross-Check**: All figures across all 6 papers were verified against extracted HTML + PDF tables and appendices (e.g., `2612.03586` `X1–X12` `10` exploits + `2` controls & `C5` post-hoc logging; `2612.03069` PDF-only `tcolorbox` prompts, `DeepSeek Flash` vs. `Flash*` snapshot shift, and LaTeXML table-ref glitches; `2612.03557` `30` vs. `31` `Table 2` rows, `2.8%` vs. `4.2%` `S_loop` FPR, `Table 12` `62.5%–87.5%` vs. caption `78%–97%`, and `Table 17` `75.0%` recall in `FPR` column; `2612.02844` `§4.2` prose vs. `Table 7` `97/170` untagged flips & `151` vs. `150` preference count; `2612.04095` `Fig. 1` simplified predicates vs. prose & prototype scope boundary; and `2612.03735` `Tools-Exact-Match` vs. `exact-prefix` prose & `254/261` live/static sum).
- **Protected Rule Check**: `"DO: Pass every self-modification through one acceptance gate"` in [`rules/recursive-improvement.md`](../rules/recursive-improvement.md) verified byte-for-byte untouched.
- **Automated `kb_lint.py` Check**: `python -X utf8 scripts/kb_lint.py --base origin/master` passed with **`0` errors, `0` `conflict:` warnings, and `0` `unbacked:` warnings**.
