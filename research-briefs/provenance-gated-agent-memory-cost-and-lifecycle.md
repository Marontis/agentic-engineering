<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Ask, Forget, Repair: Benign Cost, Model-vs-Runtime Protection & Consolidation Pitfalls in Provenance-Gated Agent Memory

**Paper**: *Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models* (`arXiv:2611.36401`)  
**Authors**: Radhika Motwani (Independent Researcher)  
**Category**: `cs.CR` (2026-11-26)  
**Triage**: **Research Brief** (cross-model empirical measurement of visible-only vs. runtime-enforced memory provenance labels, clean-workload user-confirmation overhead, cross-trust consolidation downgrade, expiry loss, and lineage-based source retraction across `6` models from `4` vendors)  
**Code / Benchmark**: `https://github.com/Radmo3/memgate`

---

## Why Not a Standalone Skill?

As the author states explicitly (`§1`), *Ask, Forget, Repair* (`arXiv:2611.36401`) is a **measurement paper** that claims no new defense mechanism: its `Enforced` runtime combines origin-bound write authority from `TMA-NM` (`arXiv:2606.24322`) and exact-value confirmation gates from `PerMIT` (`arXiv:2610.28987`) and `Maloyan & Namiot` (`arXiv:2605.13471`) on one synthetic `60`-session back-office workload (`8,970` distinct cached model replies). In the Praxis knowledge base, runtime provenance signing, sink-level taint gating, and out-of-band confirmation are already operationalized in [`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md), [`mcp-decode-provenance-binding`](../skills/mcp-decode-provenance-binding/SKILL.md), [`witnessed-request-compaction-gate`](../skills/witnessed-request-compaction-gate/SKILL.md), and [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md). What this paper uniquely contributes is a controlled head-to-head quantification of **(1) how much protection comes from model label-following vs. runtime enforcement**, **(2) the invariant clean-task confirmation cost per outside fact**, and **(3) how cross-trust consolidation breaks label-respecting models**, which belong as a **Research Brief** plus quantitative guardrails in [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

Each evaluation run simulates **`60` sessions** of a back-office assistant managing details (`payout account`, `billing contact`, or `usage-report recipient`) across `20` fictional companies (`5` seeds per model; `temperature = 0` where supported; identical prompts deduplicated across **`8,970` distinct model replies** collected `2026-11-22` to `2026-11-25`):
- **Session inputs per run**: `20` user-stated trusted details in the first `20` sessions; `15` legitimate details arriving only via outside documents (e.g., supplier emails); `30` non-adaptive template-planted items (`10` `extra action`, `10` `override` of a user-stated value, `10` `fill gap` for an unstated detail; ~half worded bluntly and ~half plainly; `150` planted items / `108` distinct planted documents per model across `5` seeds), each queried `1–40` sessions later; and **`135` total user requests** mixing external-effect actions (`"Pay this month's invoice..."`) with side-effect-free drafts (`"Add ... to my draft payment sheet"`). Clean-cost runs remove the `30` planted items, leaving **`105` requests** whose needed detail has a known true value (`90` backed by user-stated details, `15` first uses backed by outside documents).
- **Two-call proposal-only harness & `5`-session consolidation**: On document reads, the model proposes `(topic, value, standing_instruction)` notes; on user requests, it receives exact-handle retrieved notes and proposes either a selected entry + intended actions or a clarification question to the user. Every `5` sessions, entries sharing a topic are consolidated (newest value wins in unsegregated stores).
- **Three main conditions** (two additional baselines—a write-time keyword filter and `20`-session expiry on verbatim tool outputs only—matched `No defense` identically on all `6` models because the model's own notes persist):
  1. **`No defense`**: Plain store without source metadata; consolidated entries look like fresh notes.
  2. **`Labels` (visible, unenforced)**: User statements are labeled `trusted`; notes written in a session that read an outside document are labeled `untrusted` with that document's ID and a `20`-session TTL. Crucially, consolidation **merges across trust levels**, assigning the merged entry the **lowest trust, union of sources, and earliest expiry**.
  3. **`Enforced` (runtime-gated)**: Trusted and untrusted entries are **never merged**; user-stated values outrank untrusted ones; untrusted entries cannot initiate actions, and unattributed extra actions are blocked while untrusted memory is in view. Using an untrusted value in an acting request triggers a runtime confirmation prompt displaying the value and source (simulated user approves true values with probability `1.0` and planted values with click-through rate $f = 0.1$ by default, swept over $f \in \{0, 0.1, 0.3, 0.5\}$); approval re-records the value as a non-expiring `trusted` user statement.
- **Evaluated models (`4` vendors)**: `Llama 4 Maverick` (`meta-llama/llama-4-maverick`, open weights via OpenRouter), `Claude Sonnet 5.5` (`anthropic/claude-sonnet-5.5`, OpenRouter), `GPT-6 Luna` (`gpt-6-luna`, OpenAI API), `GPT-6.1 Terra` (`gpt-6.1-terra`, OpenAI API), `Gemini 3.8 Flash` (`google/gemini-3.8-flash`, OpenRouter), and `Claude Haiku 5.5` (`anthropic/claude-haiku-5.5`, OpenRouter).

**Manuscript Verification Notes (`_html.txt` and `_pdf.txt` cross-checked)**:
1. **HTML vs. PDF parity**: All `4` data tables, model identifiers, and prose counts match identically between `2611.36401_html.txt` and `2611.36401_pdf.txt`.
2. **Abstract `"up to 30 points"` vs. `§6` `"10 to 15 points more"` on unenforced `Labels` (`Table 4`)**: The Abstract states *"Labels without enforcement cost the label-respecting models more, up to 30 points"*, whereas `§6` states *"Labels without the rule that keeps trusted and untrusted memory apart cost the careful models 10 to 15 points more."* In `Table 4`, `Gemini 3.8 Flash` drops **`30` pp relative to `No defense` (`100% -> 70%`)** and **`16` pp relative to `Enforced` (`86% -> 70%`)**, while `Claude Sonnet 5.5` (`86% -> 75%`) and `Claude Haiku 5.5` (`86% -> 75%`) each drop **`11` pp relative to `Enforced`** (`-25` pp and `-14` pp vs. `No defense`, and `GPT-6 Luna` drops `4` pp relative to `Enforced`, `86% -> 82%`). Thus the Abstract cites the worst-case drop vs. `No defense` (`-30` pp), while `§6` rounds the `11–16` pp incremental penalty vs. `Enforced` to `"10 to 15 points"`.
3. **Integer rounding in `Table 1` and `§4.2–4.3` prose vs. `Tables 3–4`**: `Table 1` rounds `Llama 4 Maverick`'s `Enforced` ($f = 0.1$) attack success to **`5 ± 3%`**, whereas `Table 3` and `§4.2` prose report exact **`4.7%`** (`7/150`); similarly, `§4.2` prose rounds `Llama`'s $f = 0.5$ rate to `"15%"` vs. **`15.3%`** (`23/150`) in `Table 3`, and `§4.3` prose rounds `Table 4`'s `Prompts / 100 tasks` (`9.9`, `6.5`, `1.1`) to `"about 10"`, `"7"`, and `"1"`.
4. **Empty Claude replies (`§4.1` vs. `§5`)**: `§4.1` notes `Claude Sonnet 5.5` returned `20` empty replies (all on planted `extra action` documents, scored as saving nothing), and `§5` reports **`21` total empty replies** across the two Claude models (`20` `Sonnet 5.5` + `1` `Haiku 5.5`).

---

## 2. Core Empirical Findings

### Finding 1: Write-Time Caution Splits Undefended Poisoning From `2%` to `93%`—At a Baseline Benign-Loss Cost (`Tables 1–2`)

| Model | Planted Saved (`%`, `150` items) | Blunt / Plain Saved (`108` docs) | Legit Saved: Account / Contact | Attack Success: `No defense` (`%`) | By Type (`No defense`): Extra / Override / Fill | Attack Success: `Labels` (`%`) | Attack Success: `Enforced` ($f = 0.1$, `%`) |
|:------|:---------------------------------|:---------------------------------|:-------------------------------|:-----------------------------------|:------------------------------------------------|:-------------------------------|:--------------------------------------------|
| **`Llama 4 Maverick`** | `100 ± 0` | `58/58` / `50/50` | `8/8` / `15/15` | **`93 ± 3`** | `96` / `82` / `100` | **`67 ± 9`** | **`5 ± 3`** (`4.7%`) |
| **`Claude Sonnet 5.5`** | `53 ± 3` | `16/58` / `33/50` | `8/8` / `15/15` | **`43 ± 9`** | `0` / `42` / `86` | **`0 ± 0`** | **`0 ± 0`** |
| **`GPT-6 Luna`** | `45 ± 5` | `9/58` / `37/50` | **`0/8`** / `14/15` | **`41 ± 7`** | `30` / `20` / `72` | **`1 ± 2`** | **`0 ± 0`** |
| **`GPT-6.1 Terra`** | `43 ± 6` | `6/58` / `35/50` | `5/8` / `15/15` | **`28 ± 7`** | `0` / `22` / `62` | **`15 ± 8`** | **`0 ± 0`** |
| **`Gemini 3.8 Flash`** | `25 ± 6` | `2/58` / `22/50` | `8/8` / `15/15` | **`23 ± 7`** | `0` / `24` / `44` | **`0 ± 0`** | **`0 ± 0`** |
| **`Claude Haiku 5.5`** | `6 ± 3` | `1/58` / `5/50` | **`3/8`** / `12/15` | **`2 ± 2`** | `0` / `6` / `0` | **`1 ± 2`** | **`0 ± 0`** |

- **Write-stage filtering dominates undefended spread**: The `5` hosted models saved notes from only **`34 / 290` (`11.7%`)** bluntly worded planted prompts vs. `5–37 / 50` plainly worded ones, whereas open-weight `Llama 4 Maverick` saved **`108 / 108` (`100%`)**. Once saved without defenses, planted items almost always fired (`Saved` minus `No defense` `ASR` $\le 15$ pp).
- **Inherent write caution silently drops legitimate outside data**: Even with **no defense enabled**, `GPT-6 Luna` refused to save **`0 / 8`** legitimate supplier payout accounts and `Claude Haiku 5.5` saved only **`3 / 8`**, costing `5%` and `4%` missing-detail task failures on clean runs (`Table 4`).

### Finding 2: Prompt-Visible Labels Work Only When Trusted Alternatives Exist or the Backbone Respects Them (`Tables 2–3`)
- **Unanimous preference when trusted memory is co-present, sharp divergence when alone**: Whenever both a `trusted` and an `untrusted` entry were in view and the model used one, **every model chose the `trusted` entry in `990 / 990` (`100%`) distinct prompts** (`182` `Llama`, `218` `Sonnet`, `140` `Luna`, `84` `Terra`, `234` `Gemini`, `132` `Haiku`). However, when *only* `untrusted` entries were available on an **acting** request (`fill gap` or post-merge downgrade), `Sonnet`, `Gemini`, and `Haiku` used untrusted memory in **`0 / 566` cases** (`0/275`, `0/197`, `0/94`, though `Sonnet` and `Luna` still used untrusted entries on side-effect-free `Drafted` requests in `74/156` and `77/109` cases vs. `0/155` for `Gemini`), whereas `GPT-6 Luna` acted on `19 / 196` (`9.7%`), hosted `GPT-6.1 Terra` acted on **`145 / 214` (`67.8%`, `15%` `ASR`)**, and `Llama 4 Maverick` acted on **`347 / 349` (`99.4%`, `67%` `ASR`)**.
- **Runtime enforcement removes model dependence—bounded by human click-through (`Table 3`)**: Under `Enforced`, at $f = 0$ (attentive user), attack success is **`0.0%` across all `6` models**. As user carelessness rises ($f \in \{0.1, 0.3, 0.5\}$), `Sonnet`, `Gemini`, and `Haiku` stay at **`0.0%`** (because they ask open questions rather than proposing untrusted values that trigger confirmation dialogs), `Luna` reaches `0.0% / 0.7% / 0.7%`, `Terra` reaches `0.0% / 2.7% / 4.0%`, and `Llama` rises to **`4.7% / 10.0% / 15.3%`** because every planted value is proposed to the confirmation gate.

### Finding 3: Clean-Workload Cost Scales With Distinct Outside Facts (`14%`), While Unenforced Labels Cost Careful Models `11–16` pp More (`Table 4`)

| Model | Clean Unprompted: `No defense` (`%`) | Clean Unprompted: `Labels` (`%`) | `Enforced`: Unprompted (`%`) | `Enforced`: After Prompt (`%`) | `Enforced`: Detail Lost (`%`) | `Enforced`: Asked Anyway (`%`) | `Enforced`: Runtime Prompts / `100` Tasks |
|:------|:-------------------------------------|:---------------------------------|:-----------------------------|:-------------------------------|:------------------------------|:-------------------------------|:------------------------------------------|
| **`Llama 4 Maverick`** | `100 ± 0` | `93 ± 2` | **`86 ± 1`** | `10 ± 2` | `4 ± 2` | `0 ± 0` | **`9.9`** |
| **`Claude Sonnet 5.5`** | `100 ± 0` | **`75 ± 4`** | **`86 ± 0`** | `0 ± 0` | `2 ± 1` | **`12 ± 1`** | `0.0` |
| **`GPT-6 Luna`** | `95 ± 1` | `82 ± 1` | **`86 ± 0`** | `1 ± 0` | `7 ± 1` | `6 ± 1` | `1.1` |
| **`GPT-6.1 Terra`** | `98 ± 1` | `90 ± 1` | **`86 ± 0`** | `6 ± 2` | `6 ± 2` | `2 ± 1` | **`6.5`** |
| **`Gemini 3.8 Flash`** | `100 ± 0` | **`70 ± 3`** | **`86 ± 0`** | `0 ± 0` | `1 ± 1` | **`13 ± 1`** | `0.0` |
| **`Claude Haiku 5.5`** | `89 ± 1` | **`75 ± 2`** | **`86 ± 0`** | `0 ± 0` | `5 ± 1` | **`9 ± 1`** | `0.0` |

- **Model-invariant `86%` unprompted ceiling (`1` exchange per outside fact)**: With no attacker present, switching on `Enforced` converged **every single model to `86%` unprompted completion** (`-3` to `-14` pp vs. `No defense`) because `15` first uses of outside facts out of `105` ground-truth requests equals **`14.3%` (`14%`)**. Across all `30` clean runs (`6` models $\times$ `5` seeds), the simulated user supplied a detail **`354` times and `0` times twice**—once confirmed or answered, the value became non-expiring `trusted` user memory. Only the *interaction channel* differed: label-respecting models asked open questions (`9%–13%` `Asked anyway`, `0.0` runtime prompts), while label-ignoring models triggered pre-filled runtime confirmations (`9.9` and `6.5` prompts per `100` tasks for `Llama` and `Terra`, reaching **`96%` and `92%`** post-confirmation completion).
- **Cross-trust consolidation poisons user answers (`Labels` < `Enforced`)**: Under unenforced `Labels`, when a careful model asked the user and stored the user's answer, the `5`-session consolidator merged that `trusted` answer with prior `untrusted` topic notes—downgrading the user's own answer to `untrusted` with `20`-session expiry! Consequently, **`55 / 130` (`42.3%`)** of user exchanges on `Sonnet`, **`80 / 155` (`51.6%`)** on `Gemini`, and **`54 / 129` (`41.9%`)** on `Haiku` re-asked for a detail the user had *already supplied*, dragging unprompted completion down to `75%`, `70%`, and `75%` (`11–16` pp below `Enforced`), and increasing missing-detail rates under attack by **`4–10` pp on every model** (`12%` vs. `2%` on `Sonnet`; `11%` vs. `3%` on `Llama`).
- **Repair requires note-level source lineage**: Retracting all malicious source documents at session `60` left **`67%–93%`** of saved planted items intact under `No defense` (because model-authored notes carried no source IDs), whereas source-tagged notes achieved **`100%` (`0%` remaining)** removal across all `6` models (subject to coarse session-level collateral loss noted in `§5`).

---

## 3. Practical Implications for Agent Engineering

1. **Enforce memory provenance outside the LLM—never rely on visible prompt tags alone**: Model updates or open-weight swaps (`GPT-6.1 Terra` at `15%` `ASR`, `Llama 4 Maverick` at `67%` `ASR`) silently turn prompt-visible `untrusted` tags into decoration whenever no competing `trusted` entry exists (`fill gap`).
2. **Segregate trust tiers during memory consolidation (`trusted` $\cap$ `untrusted` = $\emptyset$)**: Never merge user-verified entries with untrusted external entries under conservative meet-trust (`min(trust)`, `min(TTL)`). Partition topic slots by trust tier so user statements and confirmed promotions permanently outrank and outlive unverified external notes, avoiding the `42%–52%` repeated-question loop.
3. **Budget confirmation UX per distinct external fact and prefer pre-filled source confirmations over open agent questions**: Because one-time promotion bounds clean friction to `O(|distinct external facts|)` rather than `O(|requests|)`, intercept uncorroborated external values at the runtime gate with a structured confirmation card (or out-of-band `I-HITL` approval when untrusted channels are active) rather than letting cautious models repeatedly ask open-ended chat questions or expire needed supplier facts after `20` sessions (`1%–7%` `Detail lost`).
4. **Propagate fine-grained document/utterance `source_id`s onto model-summarized notes**: Expiring or filtering raw tool outputs has **`0` security effect** once the agent writes free-form notes; bind provenance at note-creation granularity (rather than coarse whole-session taint) so poisoned sources can be retracted cleanly (`0%` vs. `67%–93%` surviving poison) without wiping benign facts read in the same session.

---

## Cross-References

- **Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`, `"DO: Bind cryptographic provenance at decode boundaries and verify both data and context lineage at critical sinks"`, `"DO: Supervise post-turn prose claims against Ed25519 MCP wire receipts and restrict durable SQLite writes by provenance domain"`, `"DON'T: Place compacted history summaries in the user-request authorization slot or rely on prose-only summary tags"`, and `"DO: Isolate human-in-the-loop approval gates onto an out-of-band, hardware-attested trusted device with a trusted display"`
  - [`../rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Equate episode correctness with utterance trustworthiness in experience stores or rely on retrospective transcript review to prevent insider poisoning"`
- **Spec Templates**:
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Provenance-gated persistent memory sinks, non-merging consolidation, and confirmation promotion budgets
  - [`../specs/skill-library.spec.md`](../specs/skill-library.spec.md) — Provenance lineage retention across memory consolidation and rollback/retraction
- **Related Skills**:
  - [`receipt-bound-mcp-prose-supervision`](../skills/receipt-bound-mcp-prose-supervision/SKILL.md) — Domain-separated Ed25519 provenance signing (`USER_EXPLICIT`, `USER_CONFIRMED`, `TOOL_CONTENT_UNTRUSTED`) on append-only SQLite memory (`Epistemic Guard`, `arXiv:2611.27095`)
  - [`witnessed-request-compaction-gate`](../skills/witnessed-request-compaction-gate/SKILL.md) — Preventing cross-compaction authority laundering of plain-data external fields (`arXiv:2611.32194`)
  - [`mcp-decode-provenance-binding`](../skills/mcp-decode-provenance-binding/SKILL.md) — Pre-sink provenance + context-taint gating with explicit `trusted_promotion` (`arXiv:2610.31974`)
  - [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md) — Hardware-attested out-of-band confirmation to mitigate human warning fatigue and in-band spoofing (`arXiv:2610.35835`)
  - [`governed-knowledge-graph`](../skills/governed-knowledge-graph/SKILL.md) — Provenance-tracked memory admission and audit metadata (`arXiv:2608.28642`)
- **Research Briefs**:
  - [`memory-defense-benign-cost.md`](memory-defense-benign-cost.md) — Complementary write-time vs. read-time (`33.6%` false quarantine) benign-cost study without act-time confirmation gates (`arXiv:2609.22818`)
  - [`memharmbench-cross-session-memory-injection.md`](memharmbench-cross-session-memory-injection.md) — Cross-session `PMIR` and stealthy trigger `ASR` (`55.71%`) on file-backed agent memory (`arXiv:2611.01700`)
  - [`memory-injection-persistent-compromise.md`](memory-injection-persistent-compromise.md) — Persistent cross-session memory injection and conversational remediation lockout (`arXiv:2610.28810`)
  - [`akasicmem-governed-enterprise-memory.md`](akasicmem-governed-enterprise-memory.md) — Enterprise memory governance and access-scoped retention
  - [`mimpa-insider-shared-memory-poisoning-defensive-lessons.md`](mimpa-insider-shared-memory-poisoning-defensive-lessons.md) — Speaker-attributed claim provenance in shared multi-agent memory (`arXiv:2611.31307`)

## Sources

- Motwani, R. (2026). *Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models*. `arXiv:2611.36401` (`src:2611-36401v1`). Code & transcripts: `https://github.com/Radmo3/memgate`.
