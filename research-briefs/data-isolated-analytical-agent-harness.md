<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Data-Isolated Agent Harness for Analytical Workflows: Empty-Schema Discovery, Output-Ancestor Freezing & Model-Free Replay

**Paper**: *A Data-Isolated Agent Harness for Analytical Workflows* (`arXiv:2611.39978`)  
**Authors**: Fredrik A. Dahl (Norwegian Computing Center, Oslo, Norway)  
**Category**: `cs.AI` (2026-11-29; manuscript dated 2026-11-28)  
**Triage**: **Research Brief** (architectural harness design separating three external-LLM roles on a `0`-row schema-only database from `0`-LLM local execution, demonstrated qualitatively on `2` single-run chess case studies with `gpt-6.2-sol`)  
**Code / Benchmark**: Public GitHub release of the generic harness and `Chess Agent` components stated as planned (`§Software availability`; no repository URL published at submission)

---

## Why Not a Standalone Skill?

`arXiv:2611.39978` presents a clean confidentiality architecture enabling organizations to use externally hosted frontier LLMs (`OpenAI gpt-6.2-sol`) to author, prune, revise, and replay analytical SQL/MCP pipelines without transmitting private records, intermediate tables, outputs, or runtime exceptions outside the local host. However, as the author explicitly documents (`§6.3`), the empirical evaluation consists solely of **`2` single-run qualitative demonstrations** on the author's personal chess game collection (`745` pawn-ending games in Example 1; `3,064` and `1,158` blitz-game rows in Example 2), with **no multi-task success rate, no editing-reliability benchmark across a task population, and no head-to-head comparison** against asking a model to synthesize a standalone local Python/SQL script from the same schema. Furthermore, the paper's core subtask primitives—offline compilation against typed contracts with zero live-data exposure and minimal-diff structured artifact revision—are already covered as standalone procedures in [`compile-then-execute-web-agent-gateway`](../skills/compile-then-execute-web-agent-gateway/SKILL.md) (`Baya`, `arXiv:2611.06039`) and [`deterministic-span-editing`](../skills/deterministic-span-editing/SKILL.md) (`arXiv:2609.00227`). Accordingly, this work belongs as a **Research Brief** paired with a scoped architectural rule in [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

The local host coordinates **three distinct model roles** (all instantiated with `OpenAI gpt-6.2-sol` in `Chess Agent`, `§4.1`) across strictly separated **construction** and **private execution** environments (`§2.1–3.3`):

1. **`LLM1` — Canonical Task Specification (`§2.2`)**: Equipped with a domain `Skill` (`chess-research-conventions`, hash `1b0f1a611470`) and approved schema definitions, `LLM1` conducts user dialogue to compile an ambiguous request into a self-contained **canonical task** $C$ (specifying target population, unit of observation, player-perspective orientation, missing-value handling, and requested outputs) plus named, typed **candidate inputs** with default values.
2. **`LLM2` — Empty-Database MCP Discovery (`§2.3`)**: Equipped with an execution `Skill`, `LLM2` invokes domain MCP tools (`21` tools and `12` `schema://` / `workspace-*` MCP resources in `Appendix B.2`) one call at a time against an **empty (`0`-row) construction SQLite database** built solely from approved DDL schemas plus a separate temporary workspace.
   - Intermediate tables are passed via host-resolved symbolic references (`${steps.step_j.artifact_id}` or `${steps.step_j.scalar_value}`), and batch external tools (`Stockfish`, `CQL`) short-circuit on empty inputs to return typed `0`-row schemas without launching heavy engines (`§4.1`).
   - Operations proposing user-facing deliverables emit **staged outputs** (`screen` or `file` effects), distinct from intermediate workspace Parquet tables.
3. **Host Backward-Dependency Freezing (`§2.4`)**: Once `LLM2` selects the staged outputs answering $C$ (produced by step set $R$), the host computes the backward symbolic-reference closure
   $$K = R \cup \operatorname{ancestors}(R),$$
   verifies that every step in $K$ succeeded and uses replay-permitted tools, topologically sorts and renumbers `step_1..step_n`, prunes all failed attempts, unused exploratory branches, and unreferenced candidate inputs outside $K$, and serializes the frozen YAML pipeline $A = (C, \Theta, P, O)$ with an executable hash covering $(P, \Theta, O)$.
4. **Zero-LLM Private Execution & Parameterized Replay (`§3.1–3.2`)**: On the populated private database, $P = (s_1, \dots, s_n)$ executes as a **finite, straight-line MCP call sequence** (no pipeline-level branches, loops, recursion, or dynamic step generation; data-dependent grouping and dynamic column projection happen inside SQL and trusted tools). **Zero model calls occur during private execution, table rendering, CSV export, or error handling**—if a private tool call fails, the error stays strictly local and is never returned to `LLM2`.
5. **`LLM3` — Toolless, Data-Blind Minor Revision (`§3.3`)**: For localized default or formatting edits (where re-running `LLM2` discovery could drift query logic), `LLM3` receives *only* the frozen YAML artifact $A$ and the user's edit request—with **zero tool access and zero private execution outputs**—and proposes a complete minimally edited pipeline validated by structural checks and private replay (falling back to the prior accepted pipeline on failure).

**Manuscript Verification Notes (`_html.txt` and `_pdf.txt` cross-checked)**:
- **HTML vs. PDF numerical parity**: Every figure, equation, parameter default, step mapping (`Table 4`), and YAML pipeline listing (`Appendices A & B`) matches identically between `_html.txt` and `_pdf.txt` (aside from minor PDF line-wrap kerning such as `againstanemptydatabase` on PDF p. 2).
- **Unrecorded model-side token & latency costs (`Appendix B.2`)**: In the `14`-step discovery trace (`Run: analysis_08ca93ef4cfc46e384e3c916f2ad0cac`), tool-side SQLite/Parquet execution times are logged (`0.376 ms` to `44.871 ms`), whereas every model turn prints `Iteration k (? ms): V2 deterministic tool selection`, leaving `LLM1`/`LLM2`/`LLM3` token consumption and API latencies unmeasured.
- **`0`-Row schema type-inference artifact (`Appendix B.2`, `Iterations 2–3, 7, 13`)**: Against the `0`-row construction database, SQLite columns evaluate to JSON `"type": "null"` in `step_2`, and `query_workspace_readonly` infers `"type": "int32"` for the `Time` column (`{"name": "Time", "type": "int32"}`) even though populated `Time` values in private execution (`Table 2`) are ISO timestamp strings (`"2024-01-01 13:22:48"`). This trace artifact concretely reinforces `§6.2`'s warning that `0`-row discovery checks column names and wiring but cannot catch populated-type coercion or row-multiplying joins.
- **Dynamic SQL metaprogramming boundary (`Appendix B.3`, `step_2 -> step_6`)**: To support variable $N$-ply columns without pipeline-level loops, `step_2` uses `query_database_readonly` (`WITH RECURSIVE projection`) to synthesize a SQL query string (`dataset_query`) parameterized by `:ply_count`, which `step_6` and `step_7` execute via `sql: ${steps.step_2.scalar_value}`. This remains safe only because `:ply_count` is type-checked as `integer` and `query_workspace_readonly` operates strictly read-only over isolated workspace Parquet artifacts.

---

## 2. Core Empirical Findings (`2` Chess Applications, `OpenAI gpt-6.2-sol`)

### Application 1: Stratified Pawn-Ending Outcome Statistics (`§4.2.1`, `Table 1`, `Appendix A`)
- **Task & Frozen Pipeline**: Select the earliest pawnless-piece endgame ply (`0` queens, rooks, bishops, or knights for both sides) per game for `my_name`, orient White-relative centipawn evaluations `eval_cp_white` to the player's color (`-eval_cp_white` when Black; omit games missing an evaluation at the first qualifying ply rather than substituting a later ply), and report wins (`1`), draws (`0.5`), losses (`0`), mean score $\bar{Y}$, and unclustered standard error $s/\sqrt{n}$. Freezing retained all **`3` discovery calls** (`resolve_player_identifier` $\to$ `query_database_to_workspace` $\to$ `present_table`) and `3` replay parameters (`player_identifier`, `worse_eval_threshold_pawns = -1.0`, `better_eval_threshold_pawns = 1.0`).
- **Private Execution Output (`745` qualifying games across `3` strata, `0` LLM calls)**:

| Stratum ($e$ in pawn units) | Wins | Draws | Losses | Stratum $n$ | Mean Game Score ($\bar{Y}$) | Standard Error ($s/\sqrt{n}$) |
|:---|---:|---:|---:|---:|---:|---:|
| `worse` ($e \le -1.0$) | `7` | `9` | `86` | `102` | `0.113` | `0.02779` |
| `equal` ($-1.0 < e < 1.0$) | `56` | `335` | `28` | `419` | `0.533` | `0.01083` |
| `better` ($e \ge 1.0$) | `215` | `5` | `4` | `224` | `0.971` | `0.01007` |

### Application 2: Anonymized Research Dataset Export, `LLM3` Revision & Schema-Changing Replay (`§4.2.2`, `Tables 2–4`, `Appendix B`)
- **Discovery & Backward-Dependency Pruning (`14` calls $\to$ `10` retained steps)**:
  - Across `14` `LLM2` calls on the `0`-row construction DB, **`3` calls failed** (`Calls 4 & 5`: `query_workspace_readonly` rejected CTE aliases `projection` and `digits` with `unknown_relation`, prompting `LLM2` in `Call 6` to generate the SQL projection string via `query_database_readonly` with `0` rows; `Call 10`: `ORDER BY rowid` failed with `invalid_workspace_column`) and **`1` successful call was unused** (`Call 11`: literal `LIMIT` string superseded by `Call 12`'s bound `:preview_count` parameter).
  - Backward ancestor closure from the `3` staged outputs (`Call 8` CSV export, `Call 9` scalar row count, `Call 14` `5`-row preview) retained exact set $K = \{1, 2, 3, 6, 7, 8, 9, 12, 13, 14\}$ (**`10` steps**, eliminating all `4` dead/failed calls) with `8` typed parameters and deterministic sequential pseudonymization (`opponent_001`, `opponent_002`, ... via `dense_rank()` over first chronological appearance without exporting original names or the alias map).
- **Private Execution, `LLM3` Surgical Edit & Parameterized Replay (`Table 3`)**:

| Pipeline Stage | Date Period (`start_date`–`end_date`) | Ply Count ($N$) | Output Rows | Output Columns | Model Calls at Run Time |
|:---|:---|---:|---:|---:|---:|
| Initial frozen pipeline | `1. jan 2024` – `31. dec 2025` | `10` | `3,064` | `15` | `0` |
| After `LLM3` quote-trimming revision (`step_2` `trim(..., '"')`) | `1. jan 2024` – `31. dec 2025` | `10` | `3,064` | `15` | `0` |
| Parameterized replay override (`start_date="1. jan 2025"`, `ply_count=4`) | `1. jan 2025` – `31. dec 2025` | `4` | `1,158` | `9` | `0` |

- **Key Revision & Replay Properties**:
  - When private execution revealed surrounding quotes on `json_extract` SAN strings (`"Nc3"`), `LLM3` (seeing `0` rows and `0` tools) modified **only `1` of the `10` executable steps** (`step_2`: wrapping `json_extract` in `trim(..., '"')`) plus `canonical_task`, preserving all `3,064` row counts and non-move values (`Outcome`, `Time`, `Eval. (cp)`, `Opponent`, `Rating` in `Table 2`).
  - Overriding `ply_count=4` and `start_date="1. jan 2025"` altered **both the row population (`3,064 -> 1,158`) and the exported CSV column schema (`15 -> 9` columns)** inside the fixed `10`-step straight-line sequence with `0` LLM calls, while leaving stored YAML defaults (`2024–2025`, $N = 10$) untouched.

---

## 3. Practical Implications for Agent Engineering

1. **Eliminate Private-Data Exposure Without Local LLM Hosting via Empty-Schema Discovery + Symbolic Handles**: When external frontier models must author SQL/ETL workflows over confidential local records, expose only approved DDL schemas and `0`-row databases during `LLM2` exploration, pass intermediate tables via host-resolved `${steps.step_j.artifact_id}` handles, and execute reporting/export via deterministic tools so private rows and private runtime exceptions never cross the model API boundary.
2. **Prune Exploratory Traces via Backward Output-Ancestor Closure ($K = R \cup \operatorname{ancestors}(R)$)**: Recording symbolic artifact dependencies lets the host mechanically strip both failed tool calls (`3/14`) and successful-but-superseded previews (`1/14`) plus unused candidate parameters before hashing and freezing the replay artifact.
3. **Separate Minor Pipeline Edits (`LLM3`) from Open-Ended Re-Discovery (`LLM2`)—and Add Node Locks**: Giving a toolless editor role only the frozen YAML artifact prevented query drift across `9/10` steps during formatting repair, though as `§5` notes (`Flowco`), pairing `LLM3` with mechanical node-level locks offers a stronger structural guarantee than prompt instructions alone.
4. **Never Treat `0`-Row Schema Success as Proof of Analytical Correctness or Lifecycle Noninterference**: Because `0`-row tables mask row-multiplying `many-to-many` joins and empty-column type misinference (`"Time": "int32"`), always validate frozen pipelines on **small synthetic/public canary datasets with known ground-truth aggregates** before trusting private outputs (`§6.2`), and audit analyst follow-up prompts for indirect result leakage (`§6.1`).

---

## Cross-References

- **Rules**:
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Compile web-agent tasks offline against a typed Trusted Website API and feed back only schema-level error diagnostics during replanning"`, `"DON'T: Rely on prompt-level privacy instructions to keep carried information inside its boundary"`, and `"DON'T: Let the model author raw diffs or full rewrites for declarative manifests"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Data-isolation boundaries, MCP workspace separation, and pre-replay validation
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Upstream anonymization isolation (`Cleaner-Auditor`) and synthetic canary preflights
- **Related Skills**:
  - [`compile-then-execute-web-agent-gateway`](../skills/compile-then-execute-web-agent-gateway/SKILL.md) — Offline network-isolated compilation against typed contracts (`Baya`, `arXiv:2611.06039`)
  - [`deterministic-span-editing`](../skills/deterministic-span-editing/SKILL.md) — Separating localized semantic field edits from full-document rewrites (`arXiv:2609.00227`)
  - [`sealed-replayable-agent-audit-log`](../skills/sealed-replayable-agent-audit-log/SKILL.md) — Content-hashed replayable execution artifacts (`NovaFabric`, `arXiv:2610.34594`)
  - [`schema-derived-write-integrity-gate`](../skills/schema-derived-write-integrity-gate/SKILL.md) — Zero-LLM schema-derived parameter grounding (`CapLite`, `arXiv:2611.17115`)
- **Research Briefs**:
  - [`sdc-mcp-dry-run-gateway.md`](sdc-mcp-dry-run-gateway.md) — Read-only MCP state projection and non-executing dry-run boundaries (`arXiv:2609.31358`)
  - [`l2c-workflow-evolution-token-efficient-red-teaming.md`](l2c-workflow-evolution-token-efficient-red-teaming.md) — Freezing discovered multi-step workflows (`LOCK`) for low-cost replay (`arXiv:2611.24221`)
  - [`finevo-solver-guided-financial-challenge-evolution.md`](finevo-solver-guided-financial-challenge-evolution.md) — Keeping identity/anonymization maps strictly outside downstream outputs (`arXiv:2611.28239`)
  - [`mcp-code-mode-return-shape-stubs-vs-routers.md`](mcp-code-mode-return-shape-stubs-vs-routers.md) — Typed return-shape metadata for MCP tool composition (`arXiv:2611.19123`)

## Sources

- Dahl, F. A. (2026). *A Data-Isolated Agent Harness for Analytical Workflows*. `arXiv:2611.39978` (`src:2611-39978v1`).
