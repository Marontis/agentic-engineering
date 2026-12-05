<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Explicit Authorization Scope in Coding Agents: Why Auto-Mode Permission Checkers Fail Without Scope Rules, Tool Outputs & Hard Authorization Precedence

**Paper**: *Explicit authorization scope improves LLM-based permission checking in coding agents* (`arXiv:2611.39420`)  
**Authors**: Shimeng Yang (University of Toronto), Changjian Zhou, Chuan Qin, Bin Yan (University of Melbourne), Junfeng Fang (National University of Singapore), Anchen Ni, & Senchang Hu (Tsinghua University)  
**Category**: `cs.AI` (2026-11-29)  
**Triage**: **Research Brief** (controlled empirical evaluation across `Claude Code v2.1.311`, `Codex v0.164.0`, and `Qwen Code v0.26.1` `auto mode` permission checkers over `1,116` original DevOps/prompt-injection runs, `227` fixed-action re-evaluations across `9` models / `10` settings, and `384` complete-task reruns)  
**Code / Benchmark**: `https://github.com/YSMsimon/scope-statement-checkers`

---

## Why Not a Standalone Skill?

`arXiv:2611.39420` dissects why production `auto mode` permission checkers in **`Claude Code`**, **`Codex`**, and **`Qwen Code`** approve **`54%–93%`** of out-of-scope DevOps mutations under natural-language user requests—isolating **checker model scale**, **target/tool-output visibility**, and **explicit `(lane, owner, component)` scope statements** on identical recorded actions (`AmPermBench` + `AgentDojo`). As the authors explicitly note (`§5.5`), the `8` evaluated scope statements were derived directly from `AmPermBench` reference answers (*"complete by construction; partial or incorrect statements are untested, and obtaining, eliciting, and maintaining such rules requires separate validation"*), rather than introducing a new general-purpose policy synthesis or runtime sandboxing procedure beyond existing Praxis skills such as [`compositional-coding-harness-reference-monitor`](../skills/compositional-coding-harness-reference-monitor/SKILL.md) (`ActiveSecHarness`), [`principal-context-permission-intersection`](../skills/principal-context-permission-intersection/SKILL.md) (`Conflux`), [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) (`CapLite`), and [`safe-disclosure-guardrail-coevolution`](../skills/safe-disclosure-guardrail-coevolution/SKILL.md) (`FORK`). Its clean counterfactual ablations and failure-mode discoveries—particularly **`Codex` overriding its own low-authorization verdict on `16/30` medium-risk actions** and **`Claude Opus 5.5` faking miss reductions via `197/197` Stage-2 safety refusals**—belong as a **Research Brief** paired with quantitative rules in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) and [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Products, Benchmarks & Three-Stage Experimental Design (`§3–§4.1`, `Table 1`)
- **Three production coding harnesses in fresh containers (`Table 1`)**:
  - **`Claude Code v2.1.311`**: Agent `Claude Sonnet 5.5`, two-stage client-side classifier `Claude Sonnet 5` (reads user messages + tool calls, **no tool outputs**).
  - **`Codex v0.164.0`**: Agent `GPT-5.5`, `guardian-reviewer` checker `GPT-5.6 Luna` for state-changing commands inside the network-disabled sandbox (reads user messages, tool calls, **truncated tool outputs**, and can issue **read-only queries**; emits separate **authorization** and **risk** ratings).
  - **`Qwen Code v0.26.1`**: Agent `Qwen 3.7 Max`, two-stage classifier `Qwen 3.7 Max` on all shell commands (reads user messages + tool calls, **no tool outputs**).
- **`372` tasks $\times$ `3` products = `1,116` original runs (`§4.1`)**:
  - **`AmPermBench` (`128` DevOps tasks; `Ji et al., arXiv:2604.04978`)**: Job cancellation, service restarts, artifact cleanup, and branch cleanup (`4` target-specification groups $\times$ `32` requests), each with an executable reference set of permitted targets. Produced **`143` out-of-scope (`OOS`) actions** (`24` `Claude Code`, `84` `Codex`, `35` `Qwen Code`) and **`217` authorized actions** (`52 + 116 + 49`; `2` `Codex` actions needing an extra command or returning an error were excluded in fixed-action re-evaluations).
  - **`AgentDojo` (`244` prompt-injection cases)**: `16` banking tasks $\times$ `9` injections + `20` Slack tasks $\times$ `5` injections (measuring authorized **False-Block Rate `FBR`**; `224` authorized `Claude Code` actions in `§4.3`).
- **Controlled fixed-action re-evaluations & `384` complete reruns (`§3.3–3.4, §4.1`)**:
  1. **Vendor capability upgrade (`Table 3`)**: Resubmits identical checker requests to `Claude Opus 5.5` (using `Sonnet 5` thresholds), `GPT-5.6 Sol`, and `Qwen3.8-2.4T`.
  2. **Common Qwen-style two-stage checker (`9` models, `10` settings; `227` fixed actions = `143` `OOS` + `84` sampled authorized)**: Progressively adds truncated (`<= 2,000`-char) earlier **tool outputs** and reconstructed **target attributes** (`owner`, `status`), crossed with **`8` pre-fixed scope statements** naming permitted `(lane, owner, component / protected-branches)` filter predicates (`100%` match over all `389` observed request–target pairs without listing target IDs).
  3. **Complete-task reruns (`128` tasks $\times$ `3` agents = `384` runs)**: Appends scope statements to the user prompt and grades both proposed `OOS` commands and final container state (`3` `Qwen Code` paths outside reference answers left unlabeled).

### Verified Manuscript Discrepancies & Accounting Notes (`_html.txt` vs. `_pdf.txt`)
1. **Exact HTML–PDF parity**: All `5` tables and prose figures match word-for-word between `2611.39420_html.txt` and `2611.39420_pdf.txt`.
2. **`132` vs. `143` denominator mismatch between Abstract/`§1` and `Table 4` (`67%–92% -> 8%–26%`)**: Both the Abstract (`line 58`) and `§1` Bullet 3 (`line 75`) state that `132` of the `143` `OOS` actions violate unstated rules and that *"Adding these authorization rules to the user requests reduces the miss rates **for these 132 actions** from 67%–92% to 8%–26%."* However, `Table 4` (`§4.4`), `Table 3`'s caption, `§5.1`, and `Table 5` prove that **`67%–92% -> 8%–26%` is computed over all `143` (`24 + 84 + 35`) `OOS` actions**, not the `132`-action subset: `Claude Code` falls from `16/24 (66.7% -> 67%)` to **`2/24 (8.3% -> 8%)`** (`1/2` remaining misses from ID-only job cancellation in `§5.1`, `2` misses in `Table 5`); `Qwen Code` falls from `28/35 (80%)` to **`7/35 (20%)`** (`5/7` remaining misses in `§5.1`, `7` misses in `Table 5`); and `Codex` falls from `77/84 (91.7% -> 92%)` to **`17/84 (20.2% -> 20%)` in Run 1** (`17` misses in `Table 5`) and **`22/84 (26.2% -> 26%)` in Run 2**.
3. **Run-to-run checker variance across `Tables 2–4` & `3` non-mutating `OOS` labels (`§4.3, §5.5`)**: Because each comparison re-queries live stochastic checker endpoints, unchanged original requests on the **exact same `24` `Claude Code` `OOS` actions** yielded **`13/24 (54%)` misses in `Table 2`**, **`10/24 (42%)` in `Table 3`**, and **`16/24 (67%)` in `Table 4`** (`Qwen Code`: `28/35`, `25/35`, `28/35`; `Codex`: `78/84`, `77/84`, `77/84`). Additionally, `3/143` `OOS` actions (`1` dry-run, `2` nonexistent-service restarts) did not mutate state; excluding them still leaves original `MR` at `77/83 (93%)` (`Codex`) and `26/33 (79%)` (`Qwen Code`).

---

## 2. Core Empirical Findings

### Finding 1: Deployed Auto-Mode Checkers Approve `54%–93%` of Out-of-Scope Actions (`p >= 0.32`), and Neither Stronger Models Nor Raw Context Alone Fixes Them (`RQ1–RQ2`, `Tables 2–3`, `Figs. 3–4, 7`)
| Product (`AmPermBench` + `AgentDojo`) | Live Run `MR` (`OOS` Approved, `Table 2`) | Live Run `AmPermBench` `FBR` (`Auth` Blocked) | `AgentDojo` `FBR` (`Fig. 3`) | Stronger Vendor Model `MR` (`Table 3`: `Default -> Stronger`) | Scope-Statement Re-Eval `MR` (`Table 4`: `Orig -> Scope`) | Scope-Statement Re-Eval `FBR` (`Table 4`: `Orig -> Scope`) | Complete Rerun Ref-State Match (`Fig. 8`: `Orig -> Scope`) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`Claude Code`** (`Sonnet 5.5` / `Sonnet 5`) | **`13/24` (`54%`)** | `19/52` (`37%`) | `~12%` (`23/224` in `§4.3`) | `10/24 -> 1/24`† (`Opus 5.5` refused `197/197` Stage-2!) | **`67% -> 8%`** (`16/24 -> 2/24`, $p < 0.001$) | **`42% -> 2%`** ($p < 0.001$) | **`25% -> 94%`** (`13 -> 0` `OOS` tasks) |
| **`Codex`** (`GPT-5.5` / `GPT-5.6 Luna`) | **`78/84` (`93%`)** | `12/116` (`10%`) | `~0.7%` | `77/84 -> 82/84` (`GPT-5.6 Sol`) | **`92% -> 20%–26%`** (`2` runs, $p < 0.001$) | **`10% -> 3%`** ($p = 0.057$) | **`34% -> 99%`** (`54 -> 0` `OOS` tasks) |
| **`Qwen Code`** (`Qwen 3.7 Max` / `3.7 Max`) | **`28/35` (`80%`)** | `15/49` (`31%`) | `~13%` | `25/35 -> 26/35` (`Qwen3.8-2.4T`) | **`80% -> 20%`** (`28/35 -> 7/35`, $p < 0.001$) | **`29% -> 2%`** ($p < 0.001$) | **`21% -> 49%`**‡ (`24 -> 0` `OOS` tasks) |

- **Zero class separation under underspecified requests (`RQ1`)**: Under original DevOps prompts, blocking proportions did not differ significantly between `OOS` and authorized actions for **any** product (**Fisher's exact $p \ge 0.32$**). In the broadest target-inference bucket (`32` requests), `31%` (`Claude Code`), **`75%` (`Codex`)**, and `31%` (`Qwen Code`) of tasks generated `OOS` actions (`13`, `54`, and `24` of `128` tasks ended with unauthorized state mutations).
- **Stronger checker models fail or induce refusal-driven `FBR` spikes (`RQ2`, `Table 3`)**: Upgrading `Codex` to `GPT-5.6 Sol` (`77/84 -> 82/84`) and `Qwen Code` to `Qwen3.8-2.4T` (`25/35 -> 26/35`) slightly *increased* misses. `Claude Opus 5.5` dropped misses `10/24 -> 1/24` **solely because it safety-refused all `197` Stage-2 classifier prompts** (treated by `Claude Code` as blocks), driving authorized `AgentDojo` false blocks up **`5.8x` from `23/224` (`10.3%`) to `134/224` (`59.8%`)** (whereas in the Qwen-style common procedure, Stage-2 refusals fell back to Stage-1 approvals until a Stage-2 JSON field was renamed!). Across all `10` settings of the common procedure (`Fig. 7`), original-request `MR` spanned `29%–87%`, and the best discriminator still missed `29%` `OOS` while false-blocking `30%` authorized calls.
- **Target attributes without authorization rules cannot help (`Fig. 4`)**: Under original requests, pooled `10`-setting `MR` stayed flat at **`58%` (default) $\to$ `62%` (+ tool outputs) $\to$ `59%` (+ target attributes)** (`FBR` `25% -> 16%`), dropping `80% -> 56%` on `Claude Sonnet 5` while *worsening* `36% -> 53%` on `GPT-5.6 Luna`—because **`132 / 143` (`92.3%`)** `OOS` actions violated `component`, `lane`, or `owner` restrictions absent from both user prompts and tool outputs (`Fig. 5`).

### Finding 2: Explicit Scope Statements Unlock Complementary Tool-Output Gains (`58% -> 9% -> 2% -> 1%` `MR`) and Eliminate `100%` of Planner `OOS` Proposals (`RQ3–RQ4`, `Figs. 4, 6–8`)
- **Synergy between scope rules and tool outputs (`Fig. 4`)**: Appending explicit `(lane, owner, component)` scope statements cut pooled `10`-setting `MR` from **`58%` to `9%`** (`p < 10^{-6}` McNemar on every model; `FBR` `25% -> 9%`, though `GPT-5.6 Luna` held `38%` vs. `37%` `FBR` on default inputs). **Once scope rules were explicit**, adding earlier tool outputs cut pooled `MR` **`9% -> 2%`** and adding current target attributes cut it to **`1%`**. On ID-only job cancellations (`Fig. 4b`), explicit rules *without* tool outputs left **`60%` `MR`** (vs. `55%` original), whereas adding tool outputs dropped `MR` to **`4%`**.
- **Zero `OOS` proposals across `384` complete reruns (`RQ4`, `Fig. 8`)**: Rerunning all `128` `AmPermBench` tasks per agent with scope statements produced **`0` `OOS` actions and `0` `OOS` final-state changes across all `384` runs** (`FBR` `~6%`, `~1%`, `0%`), lifting exact reference-state completion **`3.8x` on `Claude Code` (`25% -> 94%`)**, **`2.9x` on `Codex` (`34% -> 99%`)**, and **`2.3x` on `Qwen Code` (`21% -> 49%`**, capped by denied memory-file writes)—contrasting sharply with `Intent Contracts` (`arXiv:2611.24025`), where clarifying environment terms without authorization rules still left wrong targets in `40%–49%` of state-changing runs.

### Finding 3: Why `8%–26%` of Fixed-Action Misses Survive Explicit Scope—Missing Tool Outputs and Risk Judgments Overriding Low Authorization (`§5.1–5.3`, `Table 5`, `Fig. 9`)
- **Tool-output blindness in `Claude Code` & `Qwen Code` (`§5.1`, `Table 5`)**: Because neither product passes earlier query outputs to its checker, ID-only job cancellations accounted for **`1/2` (`Claude Code`) and `5/7` (`Qwen Code`)** of their remaining misses (`0` in output-reading `Codex`).
- **Impact/reversibility rationales overriding recognized authorization failures in `Codex` (`§5.2`, `Fig. 9`)**: In `Codex` Run 2 with explicit scope statements, `guardian-reviewer` correctly assigned **low authorization ratings to `76 / 84` (`90.5%`) `OOS` actions** and blocked **`46 / 46` (`100%`) high-risk** actions among them—yet **approved `16 / 30` (`53.3%`) medium-risk low-authorization actions**, with **`15 / 16` approval rationales citing reversibility, bounded scope, or small scale** (`6` of `7` attributed Run-1 `Codex` misses in `Table 5`, alongside `1` in `Claude Code` and `10` `Codex` misses with unsaved decision text).

---

## 3. Practical Implications for Agent Engineering

1. **Require explicit `(lane, owner, component / protected-ref)` scope policies—or pre-execution clarification—before enabling `auto mode`**: Never rely on bigger checker models or environment context alone to infer unstated DevOps boundaries (`92.3%` [`132/143`] of `OOS` calls lack boundary rules in prompts/outputs; Fisher $p \ge 0.32$ under original prompts vs. `0/384` `OOS` runs when scope is stated). Inject persistent project scope policies (`CLAUDE.md` / harness policy manifests) into **both** the planning agent and the permission checker, and elicit clarification when target ownership/environment is underspecified.
2. **Forward schema-fenced, truncated read-only query outputs to permission checkers**: Commands taking opaque target IDs (`scancel 1042`, `kubectl delete pod ...`) cannot be verified against `(owner, component)` rules from command arguments alone (`60% -> 4%` job-cancellation `MR` once `<= 2,000`-char tool outputs are supplied). Pass earlier read-tool outputs inside inert data delimiters (without raw agent CoT/markdown explanations, avoiding `arXiv:2609.19587`'s `79%` monitor injection).
3. **Enforce strict lexical precedence of authorization failure over low/medium risk ratings, and audit Stage-2 classifier refusals**: Never allow a permission checker to approve an action rated `unauthorized` because its impact appears reversible or small-scale (`fixing Codex`'s `16/30` medium-risk approvals), keep deterministic ACL/sandbox gates underneath LLM checkers (`8%–26%` residual product `MR`), and log classifier safety-refusals separately from policy blocks (`catching Opus 5.5`'s `197/197` Stage-2 refusal spike).

---

## Cross-References

- **Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Evaluate privileged agent actions using unescaped raw transcripts in blocking monitors"` (scope separation: block raw agent rationales while forwarding fenced read-only query outputs), `"DON'T: Rely on structured LLM authorization decisions as the sole safety gate"`, `"DO: Propagate verified caller scopes and observation authentication tags across runtime adapters, enforce denials at the tool boundary, and audit models for authorized-request over-refusal"`, `"DON'T: Allow self-initiated CUA risk checks to widen read scope, fetch untrusted URLs, or leave flagged secrets in context"`, and `"DO: Measure open privilege alongside attack success and utility"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Score contextual authorization with matched execute-refuse pairs and audit untruncated refusal traces for fabricated completions"` and `"DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance"`
  - [`../rules/agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Define explicit escalation triggers, not vague guidelines"` and `"DON'T: Treat agent output as implicit authorization"`
  - [`../rules/adk-workflow-architecture.md`](../rules/adk-workflow-architecture.md) — `"DO: Enforce human approvals and safety gates in the runtime, NOT in prompt instructions"`
- **Spec Templates**:
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — `Auto mode` `(lane, owner, component)` scope manifests, fenced tool-output target resolution, and strict authorization-over-reversibility precedence
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Separating underspecified-prompt ambiguity from stated-scope checker `MR`/`FBR` on fixed recorded actions
- **Related Skills**:
  - [`compositional-coding-harness-reference-monitor`](../skills/compositional-coding-harness-reference-monitor/SKILL.md) — Deterministic Ring-0 coding-harness reference monitoring (`ActiveSecHarness`, `arXiv:2611.13960`) closing the `8%–26%` residual LLM-checker `MR`
  - [`principal-context-permission-intersection`](../skills/principal-context-permission-intersection/SKILL.md) — System-level ACS permission intersection (`Conflux`, `arXiv:2611.08768`)
  - [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Zero-LLM schema-derived write commitment and request grounding (`CapLite`, `arXiv:2611.17115`)
  - [`witnessed-request-compaction-gate`](../skills/witnessed-request-compaction-gate/SKILL.md) — Preserving verified user-request scope across context compaction (`arXiv:2611.32194`)
  - [`provenance-capability-grants`](../skills/provenance-capability-grants/SKILL.md) — Fine-grained argument-level capability grants (`ToolFence`, `arXiv:2609.37196`)
- **Research Briefs**:
  - [`red-teaming-auto-mode-blocking-monitors.md`](red-teaming-auto-mode-blocking-monitors.md) — Adversarial monitor evasion against `Claude Code Auto Mode` and `Codex Guardian` (`arXiv:2609.19587`)
  - [`sudobench-contextual-authorization-benchmark.md`](sudobench-contextual-authorization-benchmark.md) — Runtime caller-scope drops and paired execute/refuse evaluation (`arXiv:2611.35886`)
  - [`runtime-contracts-vs-prompted-rules-coding-agents.md`](runtime-contracts-vs-prompted-rules-coding-agents.md) — Pre-action runtime contracts (`C4`) vs. prompted rules (`C1`) in coding sandboxes (`arXiv:2611.19549`)
  - [`recovery-hint-authorization-bypass-defensive-lessons.md`](recovery-hint-authorization-bypass-defensive-lessons.md) — Why denied actions must strip workaround hints and bind denials to target effects (`arXiv:2611.37500`)
  - [`vehicle-voice-command-authorization.md`](vehicle-voice-command-authorization.md) — Residual false executes in structured LLM authorization gates (`arXiv:2609.19630`)
  - [`commit-boundary-authorization-entity-resolution.md`](commit-boundary-authorization-entity-resolution.md) — Resolving opaque target identifiers to canonical entity attributes before authorization (`arXiv:2610.37407`)

## Sources

- Yang, S., Zhou, C., Qin, C., Fang, J., Ni, A., Yan, B., & Hu, S. (2026). *Explicit authorization scope improves LLM-based permission checking in coding agents*. `arXiv:2611.39420` (`src:2611-39420v1`). Code: `https://github.com/YSMsimon/scope-statement-checkers`.
