---
name: observation-dependency-step-fusion
description: >
  Reduce multi-step tool-use reasoning rounds and inference cost in `CodeAct`
  and programmatic tool agents by fusing all observation-resolved operations
  plus prerequisite lookups for deferred observation-dependent operations into
  each execution block, while selectively printing only values the next
  reasoning turn must inspect (`ODFuse`).
source: "arXiv:2612.28010"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Eager-Ready Observation-Dependency Step Fusion for Programmatic Tool Agents

## When to Use

Use this prompt- and harness-level step-construction procedure (`ODFuse`, `arXiv:2612.28010`) in `CodeAct`, Python-REPL, `MCP Code Mode`, or stateful scripting agents when:
- **Hidden or visible per-turn reasoning dominates inference spend**: On reasoning-augmented backbones (`Gemini-2.5-Pro`, `GPT-5`), hidden deliberation tokens (`T_reason`) represent only **`5%–17%` of token volume but `52%–76%` of total dollar cost** (`Figure 8`), and vanilla `CodeAct`'s *"write small chunks of code"* rule leaves **`64.9%–87.1%` (`AppWorld`) and `65.6%–99.6%` (`MCP-Universe`) of tool-calling stops under-fused** (`Appendix B.2`), forcing the model to re-read history and restate its goal and plan at every stop.
- **Blind multi-call batching or static plan-ahead compilation (`AggFuse`, `ReWOO`) collapses task accuracy**: Fusing across unobserved intermediate outputs (`AggFuse`) commits up to **`10.67` over-fusions/task** and crashes `AppWorld` accuracy from **`61.8%–75.5%` down to `13.5%–37.9%`**, while static pre-execution planning (`ReWOO`) drops to **`19.0% / 12.5%` TGC** because `523 / 585` (`89.4%`) `AppWorld` tasks require loops or pagination conditioned on observed outputs (`Appendix A.3`).
- You want a **zero-training, zero-extra-call** efficiency upgrade (`27%–78%` fewer steps across **`24 / 24`** configurations and up to **`49.6%` [`50%`] lower per-task cost** in `22 / 24` ideal-cache and `23 / 24` uncached settings, while cutting `AggFuse` over-fusions by **`86%`** on `AppWorld`).

**Do NOT use when:**
- The agent operates purely via **single-tool JSON function calling without persistent in-step variable passing or loops** (where `b = call_1()["id"]; call_2(b)` cannot share a single execution turn without migrating to `CodeAct` or `MCP Code Mode` first).
- Tool wrappers **silently rename fields or wrap payloads in undocumented strings without `Returns:` schema annotations**, *unless* you want the agent to treat every unannotated tool return as observation-dependent (which safely preserves accuracy at `+34%` to `+38%` extra observation cost on `Financial`/`Location`, whereas blind `AggFuse` collapses **`-36.9` pp** and raises exceptions on **`31 / 35`** tasks; `Table 12`).
- Executing **irreversible high-stakes mutations** (payments, external emails, deletions) where organizational policy mandates human-in-the-loop confirmation or dry-run inspection immediately prior to each mutative sink (`Ethics Statement`).

## Core Insight

Data dependency (`B` consumes a value returned by `A`) does **not** require an LLM step boundary when a runtime variable or deterministic code branch already specifies *how* `B` uses `A`'s output. A step boundary is required **if and only if an operation has an observation dependency**: the model cannot determine which API exists, how free-form text is structured, which item in an unordered/relevance-ranked list matches semantic intent, or what a natural-language message means until it reads the output.

Crucially, two naive shortcuts fail (`§4`, `§5.7`, `Appendix A.5`):
1. **Stating the criterion as a bare one-line rule** (*"batch as many operations as possible... stop when deciding what to do next requires inspecting an intermediate result"*) loses **`-8.3` to `-11.5` pp** vs. two-phase `ODFuse` on `Gemma-4-31B` (`76.2% / 57.3%` vs. `84.5% / 68.8%` `AppWorld` TGC; `70.8%` vs. `79.9%` `Financial` AE, `Table 3`).
2. **Planning all remaining task operations to completion at every step (`PE` ablation, `Table 10`)** triggers overthinking (`+29%` to `+52%` extra reasoning tokens on `4 / 6` suites), increases over-fusions (`0.10 -> 0.46` and `0.13 -> 0.72` on `AppWorld`), and scores **lower than eager-ready `ODFuse` on `6 / 6` task sets**.

**`ODFuse`** hits the per-step vs. planning-overhead minimum via **two-phase eager-ready fusion**: judge readiness *locally* for current candidate operations, bundle all observation-resolved operations **plus the prerequisite fetches needed to unblock deferred operations by the very next turn**, and print *only* outputs that the next turn must read.

| Backbone (`Tables 2, 6, 8, 11`) | `AppWorld` Mean TGC (`CA -> AF -> ODFuse`) | `AppWorld` Ideal-Cache Cost `m$` (`\Delta` Ideal / Charged / Cache-Off) | `MCP-Universe` `4`-Domain AE (`CA -> AF -> ODFuse`) | `MCP-U` Ideal-Cache Cost `m$` (`Step Reduction` Across `6` Suites) |
|:---|:---:|:---:|:---:|:---|
| **`Gemini-2.5-Pro`** (`T = 0`) | `65.9% -> 15.2% ->` **`64.7%`** (`75.6%` N, `53.7%` C) | `114.7 ->` **`93.8 m$`** (`-23.2%/-14.2%` ideal; `-25.1%/-15.5%` billed; `-32.5%/-23.5%` off) | `72.0% -> 62.0% ->` **`70.6%`** | `88.5 ->` **`79.7 m$`** (**`-32.3%` to `-59.8%` fewer steps**; `95.5% / 94.9%` fewer AW over-fusions vs `AF`) |
| **`GPT-5`** (`medium`, `T = 1`) | `75.5% -> 13.5% ->` **`76.4%`** (`81.0%` N, `71.9%` C) | `240.7 ->` **`129.4 m$`** (**`-46.2%` ideal; `-52.3%/-54.3%` billed; `-56.4%/-56.8%` off**) | `69.0% -> 71.2% ->` **`72.8%`** (`+12.6` pp Repo) | `115.1 ->` **`89.0 m$`** (**`-43.6%` to `-77.6%` fewer steps**; `26.15 -> 6.34` steps on AW challenge) |
| **`Gemma-4-31B`** (`think`, `T = 0.6`) | `73.1% -> 37.9% ->` **`76.7%`** (`84.5%` N, `68.8%` C; `9`-seed C: **`+7.99` pp**, $p=0.004$) | `11.3 ->` **`9.8 m$`** (`-8.2%/-16.9%` ideal; `-18.1%/-25.4%` off) | `74.6% -> 66.7% ->` **`75.5%`** (`+10.5` pp 3D) | `8.9 ->` **`5.8 m$`** (`-49.6%` Repo; **`-27.1%` to `-69.5%` fewer steps**; `96.9% / 97.6%` fewer AW over-fusions) |
| **`Qwen3.6-27B`** (`think`, `T = 0.6`) | `61.8% -> 24.8% ->` **`79.9%`** (**`+11.9` pp N, `+24.2` pp C**) | `52.9 ->` **`42.8 m$`** (`-23.9%/-15.8%` ideal; `-30.2%/-24.2%` off) | `70.4% -> 61.4% ->` **`70.4%`** | `41.3 ->` **`37.0 m$`** (**`-26.8%` to `-60.6%` fewer steps**; `94.3% / 95.5%` fewer AW over-fusions) |

*(Manuscript verification note: All `12` tables and `10` figures match numerically between LaTeXML HTML and the `25`-page PDF; however, LaTeXML mis-numbered cross-references to `Section 3` and `Figure 5` as `Section 2` and `Figure 2` in `HTML lines 76, 88, 130, 188, 193, 195, 301, 355, 412, 1103`, whereas `PDF pp. 1–16` cite `Section 3` and `Figure 5` accurately.)*

## Step-by-Step Procedure

### Step 1: Document Wrapper Output Schemas (`Returns:`) Before Enabling Step Fusion

Before running multi-operation code blocks against MCP or REST tool wrappers (`Appendix C.1`, `Table 12`):
1. **Attach explicit `Returns:` schema blocks to any wrapper that renames fields or re-serializes payloads**: Distinguish whether each endpoint returns a **single object or a list**, each field's **exact key and kind** (`identifier`, `documented-format value`, or `undocumented free text`), and whether list ordering is **deterministic or relevance-ranked**.
2. **Treat omitted output schemas as mandatory observation boundaries**: Whenever a tool lacks a documented `Returns:` shape, classify downstream field indexing/parsing on its output as **observation-dependent** so the agent inspects a live sample return first rather than guessing keys blindly.

### Step 2: Classify Local Candidate Operations by Observation Dependency (`Phase 1a`)

At step $t$, inspect only the operations the agent is currently ready to write (do **not** plan an exhaustive dependency graph to the end of the task) and partition them using the `Appendix B.1` / `Figure 9` decision table:

| Dependency Pattern on Upstream Result `r` | Observation Needed? | Action in Current Code Block (`Step t`) |
|:---|:---:|:---|
| **Sequential state / auth prerequisite** (`login()` token, `mkdir` before write, API doc batch reads after `list_apis`) | **No** | **Fuse into Step $t$**; pass tokens/handles directly in variables (`73%–81%` of `AppWorld` saved steps come from fusing doc reads [`32%–47%`] + logins/lookups [`30%–42%`], `Table 9`) |
| **Documented single-object field access, list iteration, `len`, arithmetic, empty-check** (`r["album_id"]`, `for x in items`) | **No** | **Fuse into Step $t$**; handle empty/non-empty branches in code |
| **Filter, `max`, or conditional branch using known constants** (`if bal < 50:` where `50` is in prompt, docs, or prior output) | **No** | **Fuse into Step $t$**; encode the deterministic `if/else` or comprehension directly |
| **Positional index `results[0]` or `next(...)` on unordered / relevance-ranked lists** (unless matching equality on a unique ID) | **Yes** | **Defer consumer to Step $t+1$**; print candidate records in Step $t$ |
| **Parsing undocumented free-form text (`note["content"]`) or semantic message interpretation** (e.g., classifying natural-language RSVP replies) | **Yes** | **Defer consumer to Step $t+1$**; never guess regexes (`r"yes|coming"`) or line delimiters over unseen prose (`Figure 1b–c`) |
| **Calling an API whose exact name, parameters, or return layout have not yet been observed** | **Yes** | **Defer API call to Step $t+1$**; fetch its documentation in Step $t$ (`Figure 1a`) |

### Step 3: Bundle Prerequisite Fetches for Deferred Operations (`Phase 1b`)

For **every** operation $D$ deferred in Step 2 because it lacks a required observation $X$:
1. **Check whether the fetch/lookup that retrieves $X$ is itself observation-resolved right now**: For example, fetching API descriptions for `3` candidate apps, listing inbox threads, or querying candidate records whose IDs/queries are already known.
2. **Add that prerequisite fetch into the *current* Step $t$ code block**: Including ready prerequisite fetches alongside ready operations `(A, B)` ensures that when Step $t$ finishes, all missing evidence `(A's output, X)` arrives together in a single round-trip—allowing Step $t+1$ to fuse `(C, D)` immediately (`2` steps total vs. `4+` in vanilla `CodeAct`, `Figure 6`). Skipping Phase 1b is why the bare `One-line rule` loses `-8.3` to `-11.5` pp (`§5.7`).

### Step 4: Enforce Selective Observation Printing (`Phase 2`) & Persistent Runtime State

Control what the executed code block emits to `stdout` (`Figure 5`, `§4`):
1. **Print *only* values required by a deferred operation in Step $t+1$**: Explicitly `print(...)` the tool outputs or candidate summaries that the model must read to resolve Step $t+1$'s observation dependencies.
2. **Pass pure data-flow values silently via persistent interpreter variables**: If a returned value (such as `access_token`, an intermediate list of records, or a numeric intermediate) is consumed purely as a variable argument by fused or later code without requiring model judgment, **keep it in a runtime variable without printing it**, avoiding history-token bloat (`T_history` / `T_obs`).
3. **Drop this compact two-phase block directly into the `CodeAct` system prompt**:
   ```text
   Plan each step's code block in two phases. The step bundles exactly what Phase 1 selects - neither smaller (which skips fusible operations) nor larger (which includes operations Phase 1 rejects).
   * Phase 1 (select operations). Include (a) every operation whose observation dependency is already satisfied, and (b) for every operation deferred to a later step, a fetch of the observation it is missing, if that fetch can be written from observations already in hand so that the next step can run it.
   * Phase 2 (observation policy). For each selected operation, print what the next step needs to read; a value used only as an argument passes on as a variable without printing.
   ```

## Environment Caveats

- **Short-horizon ceilings & rare token-cost inversions (`§5.2`, `Appendix A.2`)**: On `3–4`-step tasks (`Financial Analysis`), minimal redundant re-planning exists so step cuts yield modest cost drops (`-10.3%` `Gemini-2.5-Pro`, `-11.4%` `GPT-5`). On `Qwen3.6-27B`, `2 / 24` cells saw higher ideal-cache cost despite `-27%` to `-47%` fewer steps (`Financial` `+5.7%` buying `+4.9` pp accuracy; `3D Design` `+27.5%` at tied `60.5%` accuracy due to longer per-step visible/thinking generation, shrinking to `-3.7%` and `+14.8%` with prompt cache off, `Table 8`).
- **Independent parallelizable searches (`Location Navigation`, `Appendix A.2`)**: When multi-waypoint constraints are mutually independent, `ODFuse` can conservatively resolve waypoints sequentially (`1.29` pp `9`-seed dip on `Gemma-4-31B`, `86.1% -> 84.8%`, $p = 0.039$, $\delta^\star = 2.1$ pp, `Table 4`); verify whether multi-query constraints are independent so Phase 1a batches them together.
- **Prompt wording sensitivity (`§5.6`, `Table 5`)**: Paraphrasing (`OD1`) or imperative phrasing (`OD2`) preserves accuracy within `<= 5.3` pp across `12/12` cells (lifting `AppWorld test_challenge` to `70.3%–71.0%` vs. `62.8%` `CA`), whereas rewriting from scratch (`OD3`) dropped `-12.5` pp on `Financial` (`67.4%` vs. `79.9%`)—keep the explicit `(Phase 1a + Phase 1b) + Phase 2` structure intact.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Over-fusing across free-text or relevance-ranked returns (`AggFuse`)** | `IndexError`, silent empty regex matches (`r"yes|coming"` missing *"I'll be at the reunion!"*), or picking wrong top-1 search hit; `AppWorld` TGC collapses `65.9% -> 15.2%` | Enforce Phase 1a: always stop and print before parsing undocumented prose, interpreting natural language, or indexing `[0]` into relevance-ranked lists (Step 2) |
| **Using a bare 1-sentence stop criterion without Phase 1b & Phase 2** | `AppWorld` TGC drops `84.5% -> 76.2%` (`normal`) and `68.8% -> 57.3%` (`challenge`) and `Financial` drops `79.9% -> 70.8%` (`Table 3`) | Retain explicit **Phase 1b** (fetching missing evidence for deferred ops now) and **Phase 2** (selective `print` vs. silent variable handoff) |
| **Planning full-horizon dependency chains at every step (`PE`)** | Reasoning tokens jump `+29%` to `+52%` (`4/6` suites), over-fusions climb `3.5x–5.5x` on `AppWorld`, and accuracy drops across all `6/6` suites (`Table 10`) | Restrict readiness checks strictly to **eager-ready local candidates** rather than full-task lookahead (`Figure 4`) |
| **Fusing against reshaped tool wrappers without `Returns:` schemas** | Agent indexes non-existent keys (`31/35` exceptions under `AggFuse`); `ODFuse` avoids crashes by falling back to extra observation steps (`+34%–38%` cost, `Table 12`) | Document exact wrapper `Returns:` shapes in tool descriptions (`Step 1`; see `mcp-code-mode-return-shape-stubs-vs-routers.md`) |
| **Executing unguarded destructive writes inside fused loops** | A subtle filter bug mutates dozens of user records/emails in one `CodeAct` turn before observation | Insert dry-run/preview barriers or pre-execution action gates before irreversible external side effects (`Ethics Statement`) |

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders"` and `"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Audit agent tool invocations against localized evidence spans before dispatch"`
- **Spec Templates**:
  - [`../../specs/adk-agentic-workflow.spec.md`](../../specs/adk-agentic-workflow.spec.md) — Separating deterministic variable/code dataflow from observation-dependent LLM decision turns
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Stateful `CodeAct` sandbox execution with mutation barriers on high-consequence sinks
- **Related Skills**:
  - [`necessary-tool-evidence-path`](../necessary-tool-evidence-path/SKILL.md) — Aligning pre-call intents with explicit evidence gaps and verifying post-call extraction (`NTEP`, `arXiv:2609.03493`)
  - [`speculative-macro-commit`](../speculative-macro-commit/SKILL.md) — Sandbox snapshot pre-execution of recurring multi-tool skeletons when a fast drafter is available (`SMC`, `arXiv:2609.03236`)
  - [`irreversibility-gated-speculative-execution`](../irreversibility-gated-speculative-execution/SKILL.md) — Halting speculative multi-step execution at irreversible side-effect boundaries (`HybridSpec-CUA`, `arXiv:2612.00870`)
  - [`program-level-kv-reuse-agentic-reflection`](../program-level-kv-reuse-agentic-reflection/SKILL.md) — Orthogonal serving-engine KV-cache retention across remaining multi-turn steps (`TurboReflect`, `arXiv:2612.27680`)
  - [`capability-tree-failure-guided-tool-data-synthesis`](../capability-tree-failure-guided-tool-data-synthesis/SKILL.md) — Synthesizing state-consistent multi-hop MCP tool trajectories (`EvoSynth`, `arXiv:2612.29131`)
- **Research Briefs**:
  - [`../../research-briefs/mcp-code-mode-return-shape-stubs-vs-routers.md`](../../research-briefs/mcp-code-mode-return-shape-stubs-vs-routers.md) — Independent confirmation that explicit return-shape hints (`+39.5` pp) govern programmatic MCP reliability (`arXiv:2611.19123`)
  - [`../../research-briefs/evaluating-rsi-for-agent-token-efficiency.md`](../../research-briefs/evaluating-rsi-for-agent-token-efficiency.md) — Why global token-brevity prompts backfire (`+104.55%` tokens) whereas reducing unnecessary reasoning turns cuts real spend (`arXiv:2612.22689`)

## Sources

- Jung, H., Park, S., Shim, M., & Lee, Y. (2026). *ODFuse: Observation-Dependency-Guided Step Fusion for Efficient Tool-Use Agents*. `arXiv:2612.28010` (`src:2612-28010v1`). Code: `https://anonymous.4open.science/r/odfuse-anon-B865/`.
