<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# LLM Tool Use over MCP: Tool-Level Experience and Cross-Server Interoperability in Engineering Design (Pallas14)

**Paper**: [arXiv:2612.23474](https://arxiv.org/abs/2612.23474) (Submitted 2026-12-15; Announced 2026-12-16)  
**Authors**: Amir Behbahanian, Kyungjin Moon (Independent researchers; employed by Blue Origin, work conducted independently)  
**Category**: Multi-Server MCP Tool Use / Tool-Scoped Operational Experience / Automated Engineering CAD-CAE Pipelines  
**Triage**: Research Brief + Rule Contribution (`output/rules/skill-system-design.md`, with reciprocal tension in `output/rules/agent-sandbox-safety.md`)  
**Code / Benchmark**: `Pallas14` v0.1.3 (MIT license) & full run traces at `https://github.com/amirbehbahanian/MyChipAgent-Paper`

---

## Why Not a Standalone Skill?

The Praxis skill library already captures general subtask-level procedures for persistent knowledge distillation, failure-driven MCP server hardening, and live simulation MCP bridging in [`knowledge-compounding-loop`](../skills/knowledge-compounding-loop/SKILL.md) (`WikiSkill`, `arXiv:2608.27454`), [`failure-driven-mcp-tool-evolution`](../skills/failure-driven-mcp-tool-evolution/SKILL.md) (`AIRun`, `arXiv:2612.21382`), [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md) (`VISE`, `arXiv:2611.32480`), and [`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md) (`arXiv:2611.33926`).

Furthermore, the authors explicitly note four experimental scope boundaries (`Discussion`, `Methods`):
1. **Unablated experience bundle & treatment prompt**: Tool-level experience (`PITFALLS.md` + `RUNS.md` + `runs/` write-ups + an extra prompt sentence instructing the agent to read rules and matching write-ups) was evaluated as a single frozen bundle on **one program (`KiCad`)**, **one model (`Claude Opus 5.5`)**, and **`15` near-transfer test boards** (`similarity 0.74–0.89`), without ablating individual components or comparing against agent-scoped or task-scoped memory baselines.
2. **Cross-server transfer tested with empty experience**: Experiment 2 (`16` tasks across `KiCad`, `ngspice`, `FreeCAD`, `Elmer`, and `openEMS`) ran with **all five experience repositories empty**, isolating file-level interoperability rather than cross-server experience accumulation.

Instead, `Pallas14` provides two high-leverage empirical boundary results for MCP tool engineering:
- **Diagnostic-signal parity bounds experience gains**: Tool-scoped plain-text experience doubled full-board completion (`16/30` [`53%`] vs. `8/30` [`27%`], paired exact Wilcoxon $p = 0.035$) and slashed visible Design Rule Check (`DRC`) violations (`18/30 -> 3/30`, BH-FDR $q = 0.010$), **yet left unobservable unconnected-pad failures completely unchanged (`14/30` vs. `14/30`, $q = 1.0$)** even though rule `R27` (*"`0` DRC errors is not proof of connectivity"*) was present in the prompt and explicitly cited in `13/30` runs—because the agent-callable MCP `DRC` tool did not report unconnected pads while the external CLI acceptance checker did.
- **Direct file handoffs are call-cheap (`2–6` calls) but propagate numerical errors faithfully**: Passing native CAD/CAE files (`netlist`, `.kicad_pcb`, `STEP` via `Gmsh`) directly across five MCP servers enabled single-prompt end-to-end multiphysics execution (`9.8 min`, `$2.53` in `C1`), but upstream solver inaccuracy (`B9`: `openEMS` sphere absorbed power `+53.9%` above quasi-static theory) propagated cleanly into `Elmer` thermal analysis and induced a `10.4%` energy-balance loss—proving automated MCP tool chains require per-stage physics/invariant checks rather than end-only or file-existence checks.

---

## 1. System Architecture & Experimental Protocol

### The `Pallas14` Five-Server MCP Graph

`Pallas14` wraps five open-source engineering packages as local Windows MCP servers driven by `Claude Opus 5.5` (`claude-opus-5-5` via Claude Agent SDK, single-shot non-interactive `--run <file>`, `5,400 s` [`90 min`] and `200`-turn caps, no autorouter installed so all PCB traces are routed step-by-step by the agent):

| MCP Server | Engineering Role | Upstream File Inputs & Downstream Handoffs |
|:-----------|:-----------------|:-------------------------------------------|
| **`KiCad 10`** (`189` tools) | Schematic capture, ERC, footprint placement, manual trace routing, copper pours, DRC, Gerber/drill/PDF export | Exports SPICE netlist $\to$ `ngspice`; exports `.kicad_pcb` $\to$ `openEMS` & `Elmer`; exports `STEP` solid $\to$ `FreeCAD` |
| **`ngspice`** | Mixed-signal circuit simulation (operating point, AC bandwidth) | Reads `KiCad` schematic netlist directly |
| **`FreeCAD`** | Parametric 3D enclosure generation and clearance fit-checking | Reads `KiCad` board `STEP`; exports enclosure/solid `STEP` $\to$ `Elmer` & `openEMS` (meshed via **`Gmsh`**) |
| **`openEMS`** | FDTD electromagnetic field simulation (trace $Z_0$, $S_{11}/S_{21}$, dipole/waveguide/SAR) + analytical reference check | Reads `.kicad_pcb` (trace over ground pour) or `FreeCAD`/`Gmsh` solids; exports absorbed power $\to$ `Elmer` |
| **`Elmer`** | FEM thermal and structural analysis (board/enclosure heat transfer, energy balance, cantilever mechanics) + reference check | Reads `.kicad_pcb` + `FreeCAD` enclosure `STEP` (measuring box dimensions/walls directly) or `openEMS` heating |

### Tool-Scoped Experience Repository (`MCP Experience`)

Each MCP server owns a project-independent folder exposed through `4` scoped file tools (`list`, `read`, `write`, `edit`):
1. **`PITFALLS.md`**: Numbered general rules (`evidence first`, followed by a single imperative `"Do ..."` or `"Don't ..."` sentence covering tool behavior, call ordering, or arithmetic—never board-specific part numbers or dimensions). Lessons that refine an existing rule **merge in place** (preserving prior evidence) rather than appending duplicates.
2. **`RUNS.md`**: Chronological ledger of recorded runs (`request`, `outcome`, link to `runs/<id>.md`).
3. **`runs/`**: Per-run write-ups (`request`, `what was built`, `lessons learned`, detailed record).

`Pallas14` appends all `PITFALLS.md` rules plus the last `10` `RUNS.md` rows to the system prompt. In Experiment 1, `161` public board projects (`67` KiCad *"Made with KiCad"* + `94` Flux projects, scraped `2026-08-14`) were filtered to `142` eligible requests (`51` easy, `66` medium, `25` hard; `19` excluded pre-run for soldered memory buses, length matching, or controlled dielectric impedance). Deterministic average-linkage clustering (`0.3` Sentence-BERT cosine + `0.4` `11`-feature engineering agreement + `0.3` `6`-feature hardness closeness; `16` clusters) drew `15` difficulty-stratified pairs (`5` easy, `7` medium, `3` hard across `8` clusters; pair similarity `0.74–0.89`, skipping $\ge 0.90$ near-duplicates; mean hardness `0.347` train vs. `0.372` test) and coin-flipped one member per pair to **Training** (`15` sequential runs growing `PITFALLS.md` from `0 -> 10 -> ... -> 53` rules, `28,646` chars, `14` write-ups after `T14` timed out at `90 min`; `8/15` full boards) and one to **Testing** (`15` unseen boards $\times$ `2` conditions [`with` frozen hashed library vs. `without` empty repo] $\times$ `2` alternating-order passes = `60` test runs).

### Manuscript Verification & HTML-vs-PDF Discrepancy Notes

Cross-checking `100%` of the LaTeXML HTML against the `27`-page PDF surfaced five concrete discrepancies and build-boundary details:
1. **Prose rounded tolerances vs. `PDF Fig. 8` exact solver errors**: Results prose (`§Results`, `p. 10`) states `ngspice` buffered RC filter bandwidth (`A2`) was *"within `0.2%` of theory"* and `Elmer` loaded cantilever (`A4`) *"within `2%`"*, whereas `PDF Fig. 8` (`p. 11`) plots the exact solver-file errors as **`< 0.001%`** (`A2`) and **`0.26%`** (`A4` cantilever)—prose quotes rounded pre-registered/summary bounds while `Fig. 8` prints exact result-file deviations (`1.45%` vs. `1.5%` on `A4` `2 mm` sphere; `2.64%` vs. `2.7%` on `A5` coax; `8.17%` vs. `8.2%` on `A5` dipole resonance; `0.00291%` vs. `0.003%` on `B1` `5 V` rail; `53.9%` vs. `54%` and `10.4%` vs. `10%` on `B9`).
2. **PDF figure-only data absent from LaTeXML HTML**: All per-run rule-growth counts (`Fig. 1`: `10, 16, 21, 25, 29, 33, 35, 38, 39, 40, 44, 49, 51, 51, 53`), all `15` test-board slugs and paired pass counts (`Fig. 2`), training check-pass rate (`92.8%`), median training runtime (`33 min`), and median training cost (`$9.77`, `Fig. 6`), top-`12` cited rule frequencies (`Fig. 4`: `R1` `23/30` down to `R16` `8/30`), and per-task `0.1.2` vs. `0.1.3` outcomes (`Fig. 7`) appear only in PDF vector figure labels.
3. **CLI flag en-dash rendering bug in PDF**: HTML (`Methods`) renders `Pallas14.exe --run <file>`, whereas PDF (`p. 18`) collapses `--run` into an en-dash (`Pallas14.exe –run <file>`).
4. **Build `0.1.0 -> 0.1.2 -> 0.1.3` prompt-truncation and rerun progression**: Training ran on build `0.1.0`, which truncated `PITFALLS.md` in the system prompt at `24,000` characters (crossed around `T12` en route to `28,646` chars); all Experiment 1 test runs used build `0.1.2` carrying the full `28,646`-char library, and Pass 2 was added post-Pass-1 with the pooled Wilcoxon test pre-fixed before Pass 2 ran (neither single pass alone reaches $p < 0.05$ because only `5` boards differ per pass). Experiment 2 initial runs used `0.1.2` (`9/16` pass) and `4` environment-defect reruns (`A4`, `B5`, `B8`, `B9`) used `0.1.3` (`12/16` pass).
5. **`KiCad` capitalization**: `PDF Figs. 7–8` print `KiCAD` while prose and `Figs. 10–11` print `KiCad`.

---

## 2. Core Empirical Findings

### Experiment 1: Tool-Scoped Experience on `15` Unseen KiCad Boards (`Table 1`, `Figs. 2–6`)

| Metric | Training (`15` runs) | Without Experience (`30` runs) | With Frozen Experience (`30` runs) | Paired Statistical Test (`15` boards) |
|:-------|:---------------------|:-------------------------------|:-----------------------------------|:--------------------------------------|
| **Full boards (Pass 1 / Pass 2 / Pooled)** | `8 / 15` (`53%`) | `3/15` + `5/15` = **`8 / 30` (`27%`)** | `8/15` + `8/15` = **`16 / 30` (`53%`)** | **`8` higher, `1` lower (`matter-radio-board`), `6` tied**; exact Wilcoxon **$p = 0.035$** |
| **Mandatory checks passed (%)** | `92.8%` | `87.9%` / `83.9%` (**`85.9%` pooled**) | `96.0%` / `96.4%` (**`96.2%` pooled**) | Higher on **`11 / 13` differing boards**; exact Wilcoxon **$p = 0.002$** |
| **Design Rule Check (`DRC`) violations** | `4 / 15` | **`18 / 30` (`60%`)** | **`3 / 30` (`10%`)** | Lower on **`10 / 10` differing boards**; exploratory BH-FDR **$q = 0.010$** |
| **Missing manufacturing exports** | `1–2 / 15` | **`7 / 30`** Gerbers (`6` drill, `6` PDF) | **`0 / 30` (`0%`)** | Exploratory BH-FDR **$q = 0.078$** |
| **Unconnected pads (blind in internal tool)** | `3 / 15` | **`14 / 30` (`47%`)** | **`14 / 30` (`47%`)** | **Zero reduction** (`R27` cited in `13/30` runs; BH-FDR **$q = 1.0$**) |
| **Mean tool calls / tool errors per run** | — | `451` calls / `6.1` errors | **`399` calls** / **`2.0` errors** | Fewer calls on **`12 / 15` boards ($p = 0.03$)**; errors `9 / 11` ($p = 0.08$) |
| **Exact repeated calls (`tool + input`)** | — | `11.7%` (`2` hit `90-min` timeout) | `10.7%` (`0` timeouts; `9.1` rules cited/run) | Not significant (**$p = 0.48$**) |
| **Median runtime / vendor-reported cost** | `33 min` / `$9.77` | `32 min` / `$9.80` (excl. `2` timeouts) | `35 min` / `$10.82` (`+10.4%` prompt carry) | `1–4` repository reads per run; `8/30` pairs flipped outcome across passes |

- **Procedural rules dominate retrieval & prevent repair spirals**: All `30/30` runs with experience cited numbered rules (`mean 9.1` distinct rules/run vs. `0/30` without). The most-cited rules encoded **tool call ordering and hygiene** rather than board geometry: `R1` register libraries before placing parts (`23/30`), `R5` force-save after sync/pour refill (`21/30`), `R2` check autorouter availability first and plan manual routing (`20/30`), and `R21` run `DRC` *before* adding copper pours (`19/30`). On `cubesat-mainboard` (`Fig. 5`), `E15` read the `pocketqube-satellite` write-up (`0.81` similarity), applied `R21`, and passed `14/14` checks in Pass 1, whereas `B15` without experience trapped connector `J4` pad 1 (`3.3 V`) in a starved thermal relief (`"starved"` appeared `26` times in its repair trace, ending `13/14` despite `R6`/`R7` covering that exact defect).
- **Rules cannot substitute for missing tool observability**: Although `44/60` final replies acknowledged the internal `DRC` tool's inability to report unconnected pads and `13/30` experience runs cited `R27` (*"`0` DRC errors is not proof of connectivity"*), manual agent inspection still missed unconnected pads in `14/30` runs—identical to baseline.

### Experiment 2: Cross-MCP File Handoffs Across Five Engineering Programs (`Figs. 7–12`)

- **`12 / 16` tasks passed after fixing `4` cross-server environment defects (`9 / 16` on `0.1.2` $\to$ `12 / 16` on `0.1.3`)**: Single-prompt `C1` carried a `12 V -> 5 V` regulator board through all `5` servers in **`9.8 min` (`$2.53`, `81` program calls: `71` `KiCad`, `3` `ngspice` [`4.9999 V`], `2` `FreeCAD` [`48 × 38 × 19.5 mm` ABS box, `2.0 mm >= 1.5 mm` clearance], `3` `openEMS` [`118.5 Ω` trace $Z_0$, `12%` vs. Hammerstad–Jensen], `2` `Elmer` [`138.7 °C` `U1` hotspot, `62.7 °C` internal air, `1.00` energy balance])** with zero human intervention—autonomously switching `FreeCAD` to headless execution when a GUI dialog blocked its window and disclosing unsettled `openEMS` fields. Each cross-server handoff took only **`2–6` tool calls** vs. **`55–77` calls** to lay out and route the board.
- **Physical coupling & error propagation across servers**: Coupling `FreeCAD` enclosure geometry into `Elmer` (`B7` vs. free-air `B4` at `0.7 W`) raised simulated peak copper temperature from **`82.1 °C` to `139.5 °C`** (`+37.7 K` box air rise). Conversely, four tasks failed: `A5` (`openEMS` half-wave dipole resonance `8.17%` [`8.2%`] error vs. `5%` test limit, while tool internal check allowed `10%`), `B6` (rectangular waveguide cutoff found, but $S_{21}$ never crossed `-3 dB`), **`B9` (`openEMS` sphere absorbed power `+53.9%` [`+54%`] above quasi-static theory propagated directly into `Elmer`, causing a `10.4%` [`10%`] thermal energy-balance loss)**, and `C2` (agent correctly skipped `openEMS` on a ground-plane-free board, but invoked a read-only `openEMS` inspection tool prohibited by the task rule).
- **End-to-end tasks as MCP server integration tests**: Running multi-program chains exposed `4` latent server bugs invisible to single-tool unit checks (missing heat source in detailed `Elmer` model, `openEMS` reading `STEP` solids as hollow shells, mis-scaled plane wave, and a global `10-min` tool-call timeout that killed `27.3-min` `B8` FDTD solver runs).

---

## 3. Practical Implications for Agentic MCP Systems

1. **Close observability gaps in agent-callable MCP diagnostic tools before adding warning rules**: Audit every condition checked by your CI/production acceptance gate and expose it directly in the MCP server's own check/lint output (and align internal tool tolerances—such as `A5`'s `10%` vs. `5%`—with acceptance thresholds). Textual `"remember to check X manually"` pitfalls (`R27`) do not reduce blind-spot failure rates (`14/30 -> 14/30`).
2. **Store merged procedural experience per MCP tool server, gated on validation**: Keep concise, evidence-prefixed procedural `DO/DON'T` rules (`call ordering`, `state-save barriers`, `pre-pour staging`) with the MCP server (`+$1.02` median prompt cost to double full completion), merge refinements in place rather than appending raw transcripts, and gate persistent rule updates via `"DO: Pass every self-modification through one acceptance gate"` (`output/rules/recursive-improvement.md`).
3. **Insert per-stage invariant checks on direct file handoffs and enforce precondition-before-probe skipping**: Let MCP servers exchange native artifact paths directly (`2–6` calls/handoff) rather than serializing large geometries through LLM tokens, but require every numerical stage to pass a conservation/reference check (`energy balance`, `field settling`, `mesh convergence` as in `B8`) before downstream servers consume its output, and check upstream structural preconditions (e.g., ground-plane presence in `C2`) before invoking downstream server tools.

---

## Cross-References

- **Rules**: [`skill-system-design.md`](../rules/skill-system-design.md) (`"DO: Pair anti-pattern MCP tool annotations and schema-discovery tools with durable async handles and correlation-ID ops logging, without silently injecting missing query filters"`, `"DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand"`, `"DO: Synchronize MCP integration-boundary fixes across packaging specs, stdio channels, and auto-invoked diagnostics"`); [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) (`"DON'T: Trust MCP tool metadata without trace-aware vetting"`); [`recursive-improvement.md`](../rules/recursive-improvement.md) (`"DO: Pass every self-modification through one acceptance gate"`).
- **Skills**: [`failure-driven-mcp-tool-evolution`](../skills/failure-driven-mcp-tool-evolution/SKILL.md), [`shared-console-async-simulation-mcp`](../skills/shared-console-async-simulation-mcp/SKILL.md), [`knowledge-compounding-loop`](../skills/knowledge-compounding-loop/SKILL.md), [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md).
- **Research Briefs**: [`protocol-level-reliability-false-commitment-audit.md`](protocol-level-reliability-false-commitment-audit.md), [`mcp-repairbench-integration-boundary-fix-patterns.md`](mcp-repairbench-integration-boundary-fix-patterns.md).

---

## Sources

- Behbahanian, A., & Moon, K. (2026). *LLM Tool Use over MCP: Tool-Level Experience and Cross-Server Interoperability in Engineering Design*. arXiv:2612.23474 (`src:2612-23474v1`).
