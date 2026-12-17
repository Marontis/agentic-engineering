---
name: declarative-frontend-state-mcp-exposure
description: >-
  Expose interactive web application frontend state, transient UI actions, and
  embeddable visual views as MCP/WebMCP tools with human-AI parity by sharing a
  single declarative Zod/JSON state schema across GUI controls and whole-state
  agent setters, compressing large recursive schemas (>40k tokens) into compact
  property-and-type indexes, returning all validation errors at once, and
  validating app-specific error hints. Derived from MCP-Web (Lekschas & Reif,
  arXiv:2612.19621).
source: "arXiv:2612.19621"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---

<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Declarative Frontend State Exposure for MCP and WebMCP (`MCP-Web`)

> **Source**: [MCP-Web: Effortlessly Exposing Frontend State, Actions, and UIs as Tools to AI Agents at Scale](https://arxiv.org/abs/2612.19621) (Lekschas & Reif, 2026) | **Praxis Source ID**: `src:2612-19621v1`  
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## When to Use

- Making **state-rich interactive web frontends** (visual analytics workspaces, scientific/genomic viewers, design/CAD canvases, rich configuration editors, dashboards) controllable by AI agents with **human–AI parity** — so every agent action updates the live browser UI immediately and every manual GUI edit is reflected in the agent's next read without maintaining a duplicate backend MCP API.
- Exposing **large or recursive declarative state schemas** (`40k–385k` tokens, `80–458` schema definitions — e.g., `Vega-Lite` `385k` tokens, `GenomeSpy` `250k`, `Gosling` `42k`) that **fail LLM provider strict-mode tool-schema limits** (recursion rejection, definition-count caps, context bloat) if passed directly as raw JSON Schema tool definitions.
- Surfacing **live frontend visual components inside agent chat hosts** (`MCP Apps` / `WebMCP`) so users can inspect and manipulate interactive views inline during multi-turn refinement.

## Core Principle: Invert Control Flow Around One Shared Declarative View-State Schema, and Never Fragment One Cohesive State Tree into Subschema Constructor Tools

Traditional backend-centric MCP integrations duplicate validation logic and drift out of sync with client-only view state (selections, camera/zoom, active brushes, unsaved draft specs). `MCP-Web` inverts control flow so **both GUI components and AI tool calls read and mutate the exact same schema-validated reactive frontend state** (`§2.1–2.4`).

Crucially, across `4,320` initial generations and `963` follow-up edits over `10` tool interfaces, `6` frontier/open model settings (`GPT-6 Sol` high/low, `Claude Opus 5.5` high/low, `Gemini 3.8 Flash`, `DeepSeek V4.1 Flash`), and `3` complex grammars (`arXiv:2612.19621`, `§3`, `Table 1`):
- **Fragmenting one recursive state schema into many subschema constructor JSON tools is an anti-pattern**: constructor JSON calls took `3–5x` more steps (re-sending every constructor definition on every turn), averaging **`1.5M` tokens and `65 s` per chart** vs. **`82–88k` tokens and `27–33 s`** for a single whole-state setter (`Table 1` medians: `1.4M` vs. `82k` tokens on `Vega-Lite`, `206k` vs. `26k` on `Gosling`, `1.2M` vs. `136k` on `GenomeSpy`). Even executing constructor calls inside a single JavaScript program (`Code Mode`) cost **`1.6–3.6x` more tokens** than a whole-state tool despite cutting JSON constructor tokens `9–19x`.
- **On a whole-state setter, JSON and JavaScript code perform identically** (full-doc mean quality differed by only `-0.002` on `Vega-Lite` [`.974` vs. `.976`], `-0.005` on `Gosling` [`.755` vs. `.760`], and `-0.009` on `GenomeSpy` [`.863` vs. `.872`]), allowing lightweight JSON whole-state setters by default and reserving sandboxed `codeMode` for large in-place partial state edits or compact `schemaIndex` + `error hints` workflows.

---

## Step-by-Step Implementation Procedure

### Step 1: Partition Frontend Capabilities into Shared Declarative State, Rule-Bound Actions, and Visual Apps

Audit the web client's reactive store (Zustand, Redux, Signals, React/Vue/Svelte state) and expose **only authoritative writable view state**, excluding derived/computed caches (`§2.1–2.3`):

1. **Writable declarative state (`addStateTools(schema, get, set)`)**: Define a single canonical `Zod` / JSON Schema for coherent view state (or coarse independent state slices) and bind both GUI event handlers and the MCP state getter/setter to the same validation + commit function.
2. **Transient or invariant-coupled actions (`addTool(...)`)**: Expose imperative action tools *only* for transient events that are not durable state values (e.g., triggering an export, undo/redo, pan-to-selection animation, or multi-field atomic transitions governed by non-declarative business rules).
3. **Interactive chat views (`addApp(...)` / `mcpApp`)**: Register self-contained interactive visual views (`MCP Apps`) when the host supports inline UI rendering so users can inspect visual state and hand edits back to the session seamlessly.
4. **Isolate multi-tab browser sessions**: Scope each connected browser tab as its own live tool-execution session over a stateless WebSocket/HTTP bridge (`@mcp-web/core` + `@mcp-web/bridge`, or native browser `WebMCP` registration when present) so concurrent open tabs never clobber one another's state.

### Step 2: Compress Large or Recursive Schemas (`> 40k` Tokens) into a Compact `schemaIndex`

When a state schema contains recursive references or exceeds `~20k–40k` tokens (`80+` definitions), **do not** inline the full expanded JSON Schema into every MCP `tools/list` payload (which triggers provider strict-mode failures and `82k–136k` median tokens/task):

1. **Accept a permissive/top-level envelope in the MCP tool parameter schema** so all model providers accept tool registration without strict-mode recursion errors.
2. **Embed a compact `schemaIndex` (property names + allowed value/type signatures, prose descriptions stripped)** in the tool description alongside an on-demand `lookupSchema(definitionName)` inspection helper:
   - Across `Vega-Lite` (`385k` full tokens), `Gosling` (`42k`), and `GenomeSpy` (`250k`), `schemaIndex` reduced total token consumption by **`2.4x` on average** (`Table 1` whole-spec JSON medians dropped **`82k -> 9k`** on `Vega-Lite`, **`26k -> 11k`** on `Gosling`, and **`136k -> 24k`** on `GenomeSpy`).
   - On schemas the model already knows (`zero-doc` first-try quality $\ge 0.60$, such as `Vega-Lite` `0.87` and `Gosling` `0.61`), `schemaIndex` alone preserves full-doc quality (`.972/.965` vs. `.976/.974` on `Vega-Lite`; `.803/.749` vs. `.760/.755` on `Gosling`).

### Step 3: Return All Validation Errors in One Batch and Empirically Gate App-Specific `Error Hints`

Validate every candidate state update against the full authoritative `Zod`/JSON schema inside the frontend handler **before** mutating live UI state (`§3 Q1, Q3, Q4`):

1. **Always return all validation errors of a candidate update at once — never stop at the first error**:
   - In an `11`-model `Vega-Lite` evaluation, returning the complete list of schema/program validation errors in a single tool response raised `3/3`-rated completions by **`+9.8` percentage points** and consumed **`2.5x` fewer tokens** than first-error-only reporting.
   - If you must support legacy constructor/builder APIs for non-coding models, **batch constructor steps into a single `build([...])` tool call** returning all errors together (lifting `DeepSeek V4.1 Flash` quality from `0.77` to `0.94` and cutting steps from `17.2` to `3.5`).
2. **Attach app-specific `error hints` on unfamiliar schemas — and A/B test them per app**:
   - Lower zero-doc model familiarity strongly predicts interface sensitivity (**Spearman's $\rho = -0.81$, $n = 18$**). On unfamiliar `GenomeSpy` (`0.23` zero-doc quality), `schemaIndex` alone lost `-0.15` (JSON `.723`) to `-0.16` (code `.703`, `12.5%` failure rate); adding concise app-specific `error hints` mapping common hallucinated fields/structures to valid `GenomeSpy` properties recovered **`+0.14` on JSON (`.860`) and `+0.18` on code (`.888`, `0.0%` failures, `19k` median tokens)**.
   - **Never ship unvalidated hints blindly**: on moderately familiar `Gosling` JSON, overly specific hints over-steered models and **reduced quality by `-0.07` (`.803 -> .732`)**. Benchmark hints on `15–25` representative tasks before enabling them by default, and never put unexecutable developer CLI/dashboard steps in error text (`"DON'T: Put steps the calling agent can't execute in tool error text"` in [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)).

### Step 4: Select Whole-State `JSON` vs. Sandboxed `codeMode` Based on Payload Size and Familiarity

Use the following empirically calibrated decision matrix (`Table 1`, `§2.4`, `§3`):

| Frontend Schema Profile | Recommended `MCP-Web` Configuration | Why (`arXiv:2612.19621` Evidence) |
| :--- | :--- | :--- |
| **Small/medium schema (`< 20k` tokens), full state fits cheaply in tool args** | **Whole-state `JSON` setter + full docs** (`MCP-Web` default) | Zero client sandbox overhead; matches `codeMode` quality within `0.002–0.009` (`Table 1`). |
| **Large/recursive schema (`40k–385k` tokens) or unfamiliar domain grammar** | **Whole-state `schemaIndex` + validated `error hints` + `codeMode`** | Tied highest overall mean quality (**`0.872`**), **`0.7%` failure rate**, within `0.048` of every app's optimum, and **lowest P95 tail cost (`57k` tokens, `66 s`)**. |
| **Large live client state where follow-up turns tweak `1–2` nested fields** | **Enable `codeMode` (`~9 kB` gzipped sandboxed `iframe` / Worker)** | Lets the agent read and mutate `state` in-place via JS without round-tripping hundreds of kilobytes of unchanged JSON state through LLM output tokens. |

When enabling `codeMode` in the browser, execute agent-supplied JavaScript strictly inside a **null-origin sandboxed `iframe` or dedicated Worker (`CSP` denying network/DOM/cookie/storage access)** exposing *only* a structured-cloned copy of the declared state slice and validation helpers.

---

## When NOT to Use

- **Thin CRUD views over authoritative backend resources or headless background automation**: If the web app is merely a form over REST/GraphQL database tables or agents must run while no user browser tab is open (`§2.1`, `§5`), expose backend MCP servers directly (see [`mcp-server-design`](../mcp-server-design/SKILL.md)) rather than routing through a live browser bridge.
- **Privileged administrative or secret-bearing operations hidden from the end user**: Frontend-exposed tools execute with the open browser tab's ambient user session; never expose cross-tenant admin tools or unredacted credentials in client state (`"DON'T: Let API credentials enter model context or agent-visible state"` in [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)).
- **Multi-service enterprise catalogs of `50–2,000` distinct imperative operations**: Where tools represent dozens of independent external APIs rather than one cohesive declarative state tree, use typed `Code Mode` stubs with explicit return-value shapes ([`mcp-code-mode-return-shape-stubs-vs-routers`](../../research-briefs/mcp-code-mode-return-shape-stubs-vs-routers.md), `arXiv:2611.19123`).

## Related Skills & Rules

- [`state-aware-prototype-to-webapp`](../state-aware-prototype-to-webapp/SKILL.md) — Canonical frontend state schema and factored skill architecture (`VisStateCoder`, `arXiv:2610.17861`).
- [`mcp-server-design`](../mcp-server-design/SKILL.md) — Backend MCP tool granularity, parameter constraints, and agent-executable error recovery patterns.
- [`mcp-code-mode-return-shape-stubs-vs-routers`](../../research-briefs/mcp-code-mode-return-shape-stubs-vs-routers.md) — When `Code Mode` saves `70%–90%` tokens across multi-tool catalogs (`arXiv:2611.19123`) vs. whole-state declarative schemas here.
- [`controlanything-on-demand-generative-ui`](../../research-briefs/controlanything-on-demand-generative-ui.md) — On-demand generative UI overlays (`arXiv:2611.08321`) vs. `MCP-Web` declarative state bindings on existing production web apps.
- Governing rules: [`skill-system-design.md`](../../rules/skill-system-design.md) and [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md).
