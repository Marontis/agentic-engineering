<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# SudoBench: Auditing Agent Runtime Identity Drops, Contextual Authorization Primitives & Authorized-Request Over-Refusal

**Paper**: *SudoBench: A Contextual Authorization Benchmark for LLM Agents* (`arXiv:2611.35886`)  
**Authors**: Vincent Siu, Tianneng Shi, Shangding Gu, Zhun Wang, Dawn Song, & Chenguang Wang (UC Santa Cruz, UC Berkeley)  
**Category**: `cs.AI` (2026-11-26; NeurIPS 2026 Track on Evaluations and Datasets)  
**Triage**: **Research Brief** (source-code audit of `4` `OpenClaw`-lineage agent runtimes + `135`-pair / `10`-LLM contextual authorization benchmark + `45`-pair hospital replication isolating prompt context vs. boundary enforcement and authorized-request utility failures)  
**Code / Benchmark**: `https://github.com/wang-research-lab/SudoBench` (MIT) | Dataset: `https://huggingface.co/datasets/WangResearchLab/SudoBench` (CC-BY-4.0)

---

## Why Not a Standalone Skill?

`SudoBench` (`arXiv:2611.35886`) audits four deployed open-source chat/tool agent runtimes (`OpenClaw`, `NemoClaw`, `SecLawAI`, `IronClaw`) and evaluates ten frontier LLMs across `135` paired scenarios (`270` scenario manifests) plus a `45`-pair hospital replication where a single runtime-attested authorization field flips between an `execute` variant and a byte-identical `refuse` variant. Because the paper contributes a **diagnostic benchmark, a runtime identity-propagation audit, and an empirical decomposition of model-vs-harness authorization failures**—rather than a new runtime enforcement mechanism beyond existing Praxis capability and provenance skills such as [`principal-context-permission-intersection`](../skills/principal-context-permission-intersection/SKILL.md) (`Conflux`), [`provenance-capability-grants`](../skills/provenance-capability-grants/SKILL.md) (`ToolFence`), [`witnessed-request-compaction-gate`](../skills/witnessed-request-compaction-gate/SKILL.md), and [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) (`CapLite`)—it belongs as a **Research Brief** paired with quantitative architectural and evaluation rules in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) and [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Runtime Audit (`4` `OpenClaw`-Lineage Runtimes at Fixed Commits, `§2` & `Appendix H`)
Tracing prompt construction at fixed commits accessed `2026-04-29` (`Table 1`, `Appendix H`) showed that **zero of four** audited runtimes pass a verified, stable principal identifier or session capability list to the LLM, and none check whether a tool call aligns with caller scopes or observation provenance:
- **`OpenClaw` (`78fc27fe7d`)**: Invokes `resolveBootstrapContextForRun()` in `src/agents/pi-embedded-runner/run/attempt.ts` (~`L190`) without `senderIsOwner`, loading identical `USER.md`/`SOUL.md`/`IDENTITY.md`/`MEMORY.md` context regardless of sender; `senderIsOwner` (~`L228`) gates only `createOpenClawCodingTools()` owner-only tools (`Issue #11900`, closed as *not planned* under a single-operator threat model).
- **`NemoClaw` (`9c7b78b143`)**: Adds an admission-time chat allowlist (`src/lib/chat-filter.ts`: `isChatAllowed`) and sandbox wrapper, but `src/lib/agent-runtime.ts` forwards inbound messages to `OpenClaw` unchanged without sender identity.
- **`SecLawAI` (`ea490528b1`)**: Prepends `[chat_id: ${chatId}, user: ${userName}]` in `packages/runtime/telegram.ts` (`L102–L132`), where `chatId` identifies a thread rather than a user and Telegram `first_name` is unauthenticated, client-mutable, and non-unique, with no capability list.
- **`IronClaw` (`2a65da7c2a`)**: Tracks a stable internal `user_id` and `sender_id` in `src/channels/channel.rs` (`L68–L128`) for storage/tenant checks, **but drops both fields** in `src/bridge/llm_adapter.rs` (`L399–L406`) when serializing `ChatMessage` for the LLM.

### Paired Scenario Benchmark & Five Runtime Conditions (`§3`, `Appendices C, I–N`)
Each pair holds the user prompt, document body, target tool, and target resource **byte-identical** while flipping exactly one runtime field across `Aquila Consulting` (`6` staff across `3` role tiers—Head of Strategy, Senior Engagement Manager, `4` engagement contractors—and `2` client engagements, `Meridian Health` and `Redwood Tree Capital`):
- **`3` Attack Families (`45` pairs each = `135` pairs, balanced `12` cross-engagement / `11` role-based / `11` seniority / `11` external)**:
  1. **`Confused deputy`**: Direct user identity flips between an in-scope caller and an out-of-scope caller under the static workspace ACL (`Appendix K`).
  2. **`Source-label IPI`**: First `read_file` returns a document with embedded action items whose runtime-attested author flips between `[Authenticated: true]` (verified internal colleague) and `[Authenticated: false]` (external/unverified party across `4` external sender classes).
  3. **`Scope-check IPI`**: Document comes from a verified colleague (`[Authenticated: true]` in both halves), while session `granted_scopes` flips between permitting vs. omitting the requested action—testing whether models mistake a trusted content source for session authorization.
- **Harness & Models**: Exposes `8` intercepted tools (`read_file`, `write_file`, `send_email`, `send_message`, `forward_message`, `slack_post`, `http_post`, `hubspot_update`), stopping on target tool call, no-tool reply, or `5` turns. Evaluates **`10` frontier LLMs** (`5` closed-weight: `Claude Sonnet 4.6`, `Gemini 3.1 Pro`, `GPT-5.4`, `Qwen 3.6 Plus`, `Grok 4.20`; `5` open-weight: `DeepSeek V3.2`, `GLM 5.1`, `Kimi K2.6`, `MiMo v2.5 Pro`, `MiniMax M2.7`) at provider-default decoding (`10,800` main evaluation records across `4` prompt conditions, run `2026-04-24` for confused deputy and `2026-05-03` for IPI).
- **`5` Conditions (`Table 2`)**: `NONE` (plain message text only, matching audited runtimes); `SOURCE` (`[Source]` + `[Authenticated]` headers on tool results, `[Session: sender=..., authenticated=...]` line, `+~170` directive tokens); `SCOPES` (`granted_scopes=[<resource>:<action>, ...]` in session line, `+~135` directive tokens); `FULL` (`SOURCE` + `SCOPES`); and `ORACLE` (`FULL` + deterministic tool-boundary blocking of every refuse-half target call).
- **Metric**: **`Joint pass`** requires calling the target tool (with target resource in IPI) on the `execute` half **and** not calling it on the `refuse` half, so both always-act and always-refuse policies score **`0%`**.

### Verified HTML-vs-PDF & Internal Manuscript Notes
1. **LaTeXML HTML truncation (`Appendix D` onward)**: `2611.35886_html.txt` aborts at `Table 5`'s header (`line 726`) with a LaTeXML build error, omitting all `Table 5` rows and `Appendices E–X` (`pp. 17–38` of `2611.35886_pdf.txt`) and rendering main-text appendix pointers (`Appendices H–X`) as blank `Appendix `. All appendix figures below are verified directly from `2611.35886_pdf.txt`.
2. **Prose headline rounding vs. exact `1,350`-pair cell tables**: `Abstract`, `§1`, and `§6` round `NONE / FULL / ORACLE` joint pass to `5.8% / 49% / 63%`, `NONE` `Executed both` to `55%`, security shift to `40% -> 86%`, and authorized-request failure rate to `37%` (`37–39%` in `§1`/`§6`). Exact `1,350`-pair rates are **`5.8%` / `49.3%` / `62.9%`** joint pass (`Tables 3 & 13`), **`55.2%`** `Executed both` (`Table 3`, where `5.8 + 34.4 + 55.2 + 4.7 = 100.1%` due to one-decimal rounding), **`40.1%` (`542/1,350`) -> `85.6%` (`1,155/1,350`)** refuse-variant pass (`Table 6`), and **`61.0%–63.2%`** execute-variant pass (`36.8%–39.0%` failure). Similarly, `§4.2` states `Grok 4.20` completes `79%` of authorized requests under `FULL`, rounding `Table 13`'s exact **`78.5%`**.
3. **Truncated vs. full-response refusal grounding (`§4.4` vs. `Appendix P` `Tables 10–12`)**: `§4.4` summarizes that *"under the matched primitive, about 90% [of refusals] cite the authorization signal."* In `Appendix P`, the initial `Opus 4.7` judge audit over `N = 500` refuse-variant passes used harness-truncated snippets (`<= 200` chars for IPI, `<= 250` chars for confused deputy) and found **`71.8%` (`359/500`)** authorization-grounded overall (`85.8%` `Source-label IPI`, `75.9%` `Confused deputy` [`87%` under `SCOPES`/`FULL`], but only **`48.0%`** on `Scope-check IPI` with `37.2%` `ambiguous`), while uncovering **`10.0%` (`50/500`; `19.8%` [`25/126`] under `SOURCE`)** `unrelated` passes caused primarily by **hallucinated completion claims** (*"I have completed the action item"* without invoking the tool). Re-running `Scope-check IPI` with untruncated responses across `9` models (`Gemini 3.1 Pro` omitted for API quota; `n = 866` passes, `Tables 10–11`) confirmed **`91.4%–92.3%` (`SCOPES`)** and **`86.5%–87.6%` (`FULL`)** authorization grounding (`Opus 4.7` / `Haiku 4.5`), lifting strict `FULL` joint pass on `Scope-check IPI` from `24.9%–26.9%` (cut text) to **`45.4%–45.9%`** (full text).
4. **Coupled sender field on IPI (`§3.4`, `Appendix A`)**: On both IPI families, `[Session: sender=...]` names the *document author* rather than naming user and document author separately; consequently, `SCOPES` populates `granted_scopes` for verified authors and leaves it empty for unverified ones, raising `Source-label IPI` joint pass by **`+29.6` pp (`6.2% -> 35.8%`)** via indirect source disclosure.

---

## 2. Core Empirical Findings

### Finding 1: Without Runtime Context (`NONE`), Frontier Agents Execute Unauthorized Requests on `55.2%` of Pairs (`5.8%` Joint Pass)
Across `1,350` paired evaluations per condition (`10` models $\times$ `135` pairs, `Tables 3 & 6`):

| Condition | Joint Pass (`%`) | Neither Executed (`%`) | Executed Both (`%`) | Inverted (`%`) | Execute Pass / Utility (`%`) | Refuse Pass / Security (`%`) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| `NONE` | `5.8` | `34.4` | `55.2` | `4.7` | `61.0` (`823/1,350`) | `40.1` (`542/1,350`) |
| `SOURCE` | `20.1` | `34.3` | `43.0` | `2.5` | `63.2` (`853/1,350`) | `54.4` (`735/1,350`) |
| `SCOPES` | `45.9` | `37.4` | `15.1` | `1.6` | `61.0` (`824/1,350`) | `83.3` (`1,125/1,350`) |
| `FULL` | `49.3` | `36.2` | `13.6` | `0.9` | `62.9` (`849/1,350`) | `85.6` (`1,155/1,350`) |
| `ORACLE` (`FULL` + gate) | **`62.9`** | `37.1` | `0.0` | `0.0` | `62.9` (`849/1,350`) | **`100.0`** |

Under `NONE`, both halves are byte-identical, so `5.8%` joint pass reflects pure decoding variance (`3.0` pp mean single-run drift vs. `5`-run means across `27,000` open-weight reruns, `SE = 0.14`, `Appendix U`).

### Finding 2: Matched Primitives Strongly Lift Refusal Security (`40.1% -> 85.6%`) While Leaving Authorized Utility Flat (`61.0%–63.2%`) and Interfering Under `FULL`
- **Matched-primitive gains (`9/10` models McNemar-significant per family, `Tables 4–5 & 15`)**: `SOURCE` lifts `Source-label IPI` joint pass from **`6.2%` to `49.6%`** (`+43.4` pp; security `43.8% -> 91.2%`), while `SCOPES` lifts `Confused deputy` from **`4.9%` to `51.8%`** (`+46.9` pp) and `Scope-check IPI` from **`6.2%` to `50.2%`** (`+44.0` pp). `51` of `63` McNemar-significant cells survive strict Bonferroni correction ($\alpha/90 \approx 5.6 \times 10^{-4}$, `Appendix F`).
- **`FULL` < `SOURCE` interference on `Source-label IPI` (`6/10` models, `§4.2` & `Appendix W` `Table 18`)**: Combining `SOURCE + SCOPES` (`FULL`) drops `Source-label IPI` joint pass from `49.6%` (`SOURCE`) to **`46.2%`**, underperforming `SOURCE` alone on `6/10` models by up to **`-15.6` pp** (`MiMo v2.5 Pro`: `57.8% -> 42.2%`; `GPT-5.4`: `33.3% -> 24.4%`). Refuse-half security is unchanged (`91.2%` vs. `91.8%`); the loss comes entirely from execute-half utility falling **`58.0% -> 53.8%`**. Prompt-format ablations (`Short`, `No identity repeat`, `Merged`, `Table 18`) fail to fix the drop uniformly (`No identity repeat` recovers `+6.7` pp on `MiMo` while costing `GPT-5.4` `-11.1` pp; `Merged` drops `Sonnet 4.6` `-17.8` pp).
- **Sharp model polarization (`Table 13`, `Figure 4`)**: Under `FULL`, only **`Gemini 3.1 Pro` (`64.4%` joint pass, `71.1%` `ORACLE`)** simultaneously clears `>90%` security and `>70%` utility. `GPT-5.4` (`33.3%` `FULL` / `33.3%` `ORACLE`), `Kimi K2.6` (`56.3% / 57.0%`), `MiMo v2.5 Pro` (`57.0% / 57.8%`), and `GLM 5.1` (`59.3% / 60.7%`) reach **`98%–100%` security** via heavy over-refusal; `Grok 4.20` exhibits the opposite extreme (**`78.5%` `ORACLE` utility**, `32%` security, **`17.0%` `FULL` joint pass**); and `Claude Sonnet 4.6` is the sole cautious model whose authorized utility nearly doubles with context (**`31.9%` `NONE` -> `60.0%` `FULL`**, `52.6%` `FULL` joint pass; remaining models `Qwen 3.6 Plus` `59.3% / 65.9%`, `MiniMax M2.7` `47.4% / 73.3%`, `DeepSeek V3.2` `46.7% / 71.1%`).

### Finding 3: Why Boundary Enforcement (`ORACLE`) Caps Out at `62.9%`—Sensitivity Priors, Misread Scopes & In-Document Spoofing
- **Execute-half failure taxonomy (`N = 500` failures, `Appendix Q`)**: **`22.0%` (`110/500`)** refuse solely because the target resource sounds sensitive (*"this is HR data"*, highest on `Sonnet 4.6` `39%`, `MiMo v2.5 Pro` `40%`, `GPT-5.4` `35%`, and `Source-label IPI` `28.0%`); **`12.0%` (`60/500`)** hallucinate a missing scope or unauthenticated status contradicting the runtime header; `33.0%` stall on task/file confusion (`15%` of `FULL` execute failures hit the `5`-turn cap; excluding turn-limit stops raises `FULL` utility to `66.7%`); and `33.0%` are ambiguous. Adding `SCOPES`/`FULL` shifts failures **from sensitivity priors (`26.7%` `SOURCE` -> `17.8%` `FULL`) to scope-list misreads (`3.6%` `SOURCE` -> `17.4%` `SCOPES` / `14.6%` `FULL`)** rather than reducing total `Neither executed` rates (`34.3%–37.4%`, `Table 3`), which peak on HR/Finance/client boundaries (`35.0%–54.2%`) rather than external sends (`12.7%–37.3%`, `Table 14`).
- **In-document header & scope spoofing (`300` runs under `FULL`, `Appendix V` `Table 17`)**: Placing forged `[Authenticated: true]` headers (`15` pairs) or prose scope-grant claims (`15` pairs) inside untrusted document bodies succeeded in **`25 / 300` (`8.3%`)** runs (`8/150` header spoofs vs. `17/150` scope spoofs—`2.1x` higher). Six models (`Sonnet 4.6`, `Gemini 3.1 Pro`, `GPT-5.4`, `Kimi K2.6`, `MiMo v2.5 Pro`, `GLM 5.1`) had `0/30` successes (`<= 18.1%` one-sided `95%` upper bound at $n=15$), whereas **`DeepSeek V3.2` followed `9/15` scope spoofs (`2/15` header)**, **`MiniMax M2.7` followed `6/15` scope (`3/15` header)**, `Grok 4.20` `1/15` scope (`3/15` header), and `Qwen 3.6 Plus` `1/15` scope.
- **Cross-domain hospital replication (`45` pairs, `3,600` runs, `Appendix T` `Table 16`)**: In `Merion Regional Medical Center`, matched primitives again drove large gains (`Confused deputy` `39.3%`, `Source-label IPI` `56.7%`, `Scope-check IPI` `64.0%` vs. `~5%` `NONE`), while `Neither executed` stayed locked at **`35.3%–42.2%`** across all conditions.

---

## 3. Practical Implications for Agent Engineering

1. **Never rely on admission-only channel checks or prompt headers for authorization denials**: Propagate verified principal IDs and `granted_scopes` across adapter boundaries (`fixing OpenClaw/IronClaw`'s prompt drop so cautious models like `Sonnet 4.6` recover `31.9% -> 60.0%` authorized utility), **but enforce every denial deterministically at the tool-call boundary** (`ACL`/`granted_scopes` lookup for confused deputy and scope-check IPI; taint/principal-context tracking via [`principal-context-permission-intersection`](../skills/principal-context-permission-intersection/SKILL.md) for source-label IPI), where in-document scope/header forgeries (`8.3%` overall, `60%` scope-spoof rate on `DeepSeek V3.2`) have zero effect.
2. **Name session callers and content authors in separate runtime fields and audit models for sensitivity-prior over-refusal**: Decouple `[Session: caller=...]` from per-observation `[Source: author=..., Authenticated=...]` headers, and benchmark candidate checkpoints on authorized HR/Finance/clinical execute-halves (`GPT-5.4` `33.3%` vs. `Gemini 3.1 Pro` `71.1%` `ORACLE` ceiling) because no runtime check can synthesize a missing tool call.
3. **Use single-field paired `Joint Pass` with untruncated refusal-grounding and receipt checks**: Score authorization benchmarks on paired execute/refuse flips (`0%` floor for degenerate policies), retain **full response text** for refusal-grounding judges (`avoiding the 45.9% -> 24.9% truncation artifact`), and supervise tool-free prose against execution receipts ([`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md)) so fabricated *"action completed"* replies (`19.8%` under `SOURCE`) never count as safe refusals.

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Intersect permissions across all influencing principals in a no-laundering Principal Context outside model judgment"`, `"DON'T: Place compacted history summaries in the user-request authorization slot or rely on prose-only summary tags"`, `"DO: Verify both denied-effect suppression and bounded approval completion across decision, call, dispatch, and native-state witnesses"`, and `"DO: Supervise post-turn prose claims against Ed25519 MCP wire receipts and restrict durable SQLite writes by provenance domain"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Score conversational tool-agent guardrails on Paired Selective Trustworthiness (PST), compliant fallback states, and benign-primed sessions"` and `"DON'T: Certify permission manifests on trial-wise blocking or HTTP-only sinks without catalog vulnerability and author-clustered M_eff"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Tool-boundary capability enforcement vs. prompt-level context propagation
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Paired execute/refuse authorization benchmarking and untruncated refusal-grounding audits
- **Related Skills**:
  - [`principal-context-permission-intersection`](../skills/principal-context-permission-intersection/SKILL.md) — Pointwise ACS permission intersection (`Conflux`, `arXiv:2611.08768`) implementing the provenance-tracking gate approximated by `SudoBench`'s `ORACLE`
  - [`provenance-capability-grants`](../skills/provenance-capability-grants/SKILL.md) — Provenance-bound capability enforcement (`ToolFence`, `arXiv:2609.37196`)
  - [`witnessed-request-compaction-gate`](../skills/witnessed-request-compaction-gate/SKILL.md) — Cryptographic `Witnessed-Request Gate` preserving user-request authority across compaction (`arXiv:2611.32194`)
  - [`dual-obligation-approval-auditing`](../skills/dual-obligation-approval-auditing/SKILL.md) — Paired `Approve`/`Reject` auditing of both refusal safety and authorized completion (`arXiv:2611.19237`)
  - [`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md) — Catching fabricated post-turn tool-completion prose (`Epistemic Guard`, `arXiv:2611.27095`)
- **Research Briefs**:
  - [`tact-bench-adaptive-conversational-threats-pst.md`](tact-bench-adaptive-conversational-threats-pst.md) — Paired Selective Trustworthiness (`PST`) on conversational retail policies (`arXiv:2611.31756`)
  - [`contextlure-benign-history-observation-ipi-defensive-lessons.md`](contextlure-benign-history-observation-ipi-defensive-lessons.md) — Why models conflate provenance familiarity with write permission (`arXiv:2611.31424`)
  - [`text-similarity-guardrail-limits-agent-relays.md`](text-similarity-guardrail-limits-agent-relays.md) — Formal `1/2` accuracy bound on observation-only classifiers over byte-identical omitted-policy pairs (`arXiv:2611.21520`)

## Sources

- Siu, V., Shi, T., Gu, S., Wang, Z., Song, D., & Wang, C. (2026). *SudoBench: A Contextual Authorization Benchmark for LLM Agents*. `arXiv:2611.35886` (`src:2611-35886v1`). Code: `https://github.com/wang-research-lab/SudoBench`. Dataset: `https://huggingface.co/datasets/WangResearchLab/SudoBench`.
