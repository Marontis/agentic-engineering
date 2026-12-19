<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# What Do Additional Agents Buy? Controlled Compute- & Optimization-Matched Comparison of Single- vs. Multi-Agent Systems

> **Source**: *What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems* — Max Ruiz Luyten, Rahul Duggal, Tomas Pfister, Mihaela van der Schaar, & Jinsung Yoon (arXiv:2612.28759) (`src:2612-28759v1`)  
> **Category**: `cs.AI` (2026-12-17; University of Cambridge & Google Cloud AI Research)  
> **Triage**: **Research Brief** (controlled `6`-benchmark, `6`-model empirical audit decoupling optimization effort, multi-context isolation, test-time compute scaling, prefix-cache economics, and human-designed SOTA multi-agent scaffolds)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`9/10`) — rigorous Holm-adjusted cluster-bootstrap evaluation across `6` benchmarks (`BBEH` `4,520` tasks, `AutomationBench v1.0.6` `600` tasks, `BrowseComp-Plus` `830` queries, `SWE-bench Lite` `300` test + `77` dev, `WideSearch` `140` leak-free test tasks, and `ADRS` `4` systems + `SkyDiscover` `5` math/signal-processing discovery problems) and `6` models (`Claude Sonnet 5`, `Gemini 3.8 Flash`, `Claude Sonnet 4.6`, `Qwen3-235B`, `Claude Haiku 4.5`, and `Gemini 3.1 Pro`).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — the paper is a **controlled architectural evaluation and ablation study** comparing existing automated optimizers (`GEPA`, `AutoSaddler`, `AFlow`, `FlowBank`) and published SOTA multi-agent scaffolds (`HyperAgent`, `A-MapReduce`, `ScientistOne`) against compute- and optimization-matched single-agent systems (`SAS`), rather than introducing one new standalone procedure. Its actionable components—prefix-preserving context compaction ([`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md)), parallel team test-time scaling ([`parallel-small-team-tts-scaling`](../skills/parallel-small-team-tts-scaling/SKILL.md)), paired substrate MAS benchmarking ([`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md)), and population mechanism search ([`mechanism-rule-evolution-collective-search`](../skills/mechanism-rule-evolution-collective-search/SKILL.md))—already live as dedicated skills.
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`9 × 4 = 36 / 100 < 60`). Its primary contribution is a **high-leverage architectural decision rule** for [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md): when an optimized single-context loop with compaction dominates multi-agent role decomposition at up to `3x` lower cost, and the exact regimes where multiple contexts still buy real gains.

---

## Core Concept

Published claims that Multi-Agent Systems (`MAS`) outperform Single-Agent Systems (`SAS`) routinely conflate **three distinct factors**: (1) **asymmetric optimization effort** (comparing a tuned multi-role pipeline against an unoptimized zero-shot `ReAct` baseline $S_0$), (2) **unmatched test-time compute** (granting $k$ sub-agents $k\times$ the tool calls or tokens), and (3) **older or weaker backbone persistence limits** (models that prematurely stop searching or degrade past `33k–51k` tokens in one context).

Luyten et al. test **what multi-context agent separation itself buys** across three controlled experimental designs (`§§3–5`):
1. **Matched Automated & Hand-Designed Optimization (`§3`)**: Equal validation evaluation budgets (`520` dev evals on `BBEH`/`AutomationBench`, `96` on `BrowseComp-Plus`) across `SAS` (`GEPA`, `AutoSaddler`, `SAS-only` code-editing `GEPA`) vs. `MAS` (`AFlow`, `FlowBank`, `MAS-permitted` code-editing `GEPA`), plus matched `77`-dev-instance hand optimization on `SWE-bench Lite` and `BrowseComp-Plus`.
2. **Mechanical Single-Context Conversion (`OneFlow`) & Matched `1x / 2x / 4x` Test-Time Scaling (`§4`)**: Running the exact `MAS` workflow sequentially inside one shared context, then comparing single-context iterative `Continuation` (`~140k`-token compaction) against `2/4 Independent Attempts` and `Communicating MAS` at identical `60 / 122 / 246`-call budgets across four model capability tiers.
3. **Head-to-Head Audits Against Published Human-Designed SOTA MAS (`§5`)**: Comparing compacting `SAS` against `HyperAgent` (`SWE-bench Lite`), `A-MapReduce` (`WideSearch` `140` tasks, both ported and `5`-iteration re-optimized), and `ScientistOne` (`ADRS` + `SkyDiscover` at `~\$44`/problem cost parity).

---

## Key Findings

### 1. Matched Optimization Eliminates the "MAS Illusion" on Frontier Backbones (`§3`, `Tables 2, 9–12, 22`)

| Setting / Benchmark | `Claude Sonnet 5` (`SAS` vs. `MAS`, $\Delta = \text{MAS} - \text{SAS}$) | `Gemini 3.8 Flash` (`SAS` vs. `MAS`, $\Delta = \text{MAS} - \text{SAS}$) | Cost, Latency & Optimization Diagnostic |
|:---|:---:|:---:|:---|
| **Automated Opt. — `AutomationBench`** (`520` dev evals) | **`37.5%` vs. `33.2%`** (**`-4.3 [-8.0, -0.7]`**) | `47.2%` vs. `56.0%` (`+8.8`; `AutoSaddler` overfit vs. `S_0 = 48.5%`) | Running `FlowBank`'s `56.0%` workflow in **one context** scores **`55.5%`** (`+0.5 [-2.0, +3.0]`, `Table 13`)! |
| **Automated Opt. — `BBEH`** (`4,520` tasks, `520` dev evals) | **`77.7%` vs. `73.6%`** (**`-4.0 [-6.6, -1.4]`**) | **`82.0%` vs. `78.0%`** (**`-4.0 [-5.9, -2.1]`**) | `AutoSaddler` induced a single `hyperbaton` adjective-order rule worth `+75.0` pts on `10` tasks (`Table 10`) |
| **Automated Opt. — `BrowseComp-Plus`** (`96` dev evals) | `67.1%` vs. `68.4%` (`+1.3 [-1.0, +3.6]`, NS) | **`82.4%` vs. `—`** (**all MAS optimizers returned `<90%` multi-context SAS!**) | Selected MAS was **`1.2x–2.7x` slower (p50)** and up to **`2.5x` costlier** (`Table 22`) |
| **Controlled `GEPA` (`SAS-only` vs. `MAS-permitted`, `Table 11`)** | — | `BBEH`: `80.8%` vs. `80.7%` (`-0.1`); `BC+`: `82.5%` vs. `82.8%` (`+0.3`) | Explored `35.0%` MAS candidates (`136/389`), yet selected a MAS in only **`1 / 24` `BBEH`** & **`1 / 28` `BC+`** runs! |
| **Hand-Designed — `BrowseComp-Plus`** (`830` queries) | **`79.0%` vs. `77.3%`** (`-1.7 [-3.8, +0.4]`) | **`86.1%` vs. `83.4%`** (**`-2.7 [-5.0, -0.5]`**) | `Gemini` SAS: **`\$0.61` vs. `\$1.85` (`3.0x` cheaper)**; `Sonnet 4.6`: `75.0%` vs. `73.2%` (`-1.8`) |
| **Hand-Designed — `SWE-bench Lite`** (`300` instances) | **`74.3%` vs. `72.7%`** (`-1.7 [-5.0, +1.7]`) | **`69.8%` vs. `66.8%`** (**`-3.0 [-6.3, -1.3]`**) | `Sonnet 5` SAS: **`\$0.34` / `252 s` p50** vs. MAS `\$0.99` / `691 s` (**`2.9x` cheaper, `2.7x` faster**); `Claude Code CLI v2.1.299` (`73.3%`, `\$0.43`) spawned sub-agents on **`0 / 300`** runs! |

- **How asymmetric baseline tuning creates false MAS wins (`Table 2`, `Appendix C.5`)**: On `SWE-bench Lite` (`Gemini 3.8 Flash`), the optimized `Planner–Coder–Reviewer` MAS (`66.8%`) beat the unoptimized default single agent $S_0$ (`61.0%`) by **`+5.8` points**. Applying equal dev-set engineering to `SAS` (adding `git status`/`git diff` verification, `python -B` to prevent stale `.pyc` writes, and a final-turn submission gate cutting empty patches from **`95 / 600` to `8 / 600`**) lifted `SAS` by **`+8.8` points to `69.8%`**, flipping a `+5.8`-pt MAS victory into a statistically significant **`-3.0`-pt MAS loss**!

### 2. Single-Context Conversion, Prefix-Cache Economics & the Backbone Capability Crossover (`§4`, `Tables 3–4, 13–17`, `Appendix G`)

- **Outside long-horizon web search, running an MAS sequentially in one context matches or beats multi-context isolation (`Table 3`)**: Collapsing `AutomationBench` (`-5.2` pts on `Sonnet 5` & `Sonnet 4.6`), `SWE-bench Lite` (`-3.0` pts on `Gemini 3.8 Flash`), and `WideSearch Ported A-MapReduce` (`-10.8` pts on `Gemini`, `-11.2` pts on `Sonnet 4.6`) into a single shared context **improved or matched** accuracy everywhere because cross-agent summaries drop negative search history and edge details.
- **Why `BrowseComp-Plus` initially favored MAS—and how iterative continuation + compaction closes it (`Tables 3–4`)**: In an uncompacted one-shot single context, `Sonnet 5` voluntarily curtailed later research phases (`9.7 -> 4.3 -> 3.2` search calls across phases vs. `~13` calls per isolated researcher, yielding a `+7.0`-pt MAS edge in `Table 3`). Replacing passive phase prompts with an **explicit audit-and-continue loop + `~140k`-token context compaction** under matched `1x` (`60` calls), `2x` (`122` calls), and `4x` (`246` calls) budgets (`Table 4`) reveals a clean **monotonic capability crossover**:

| Backbone (`BrowseComp-Plus`) | `1x` (`60` calls): `Base SAS` vs. `Comm. MAS` | `2x` (`122` calls): `Continuation SAS` vs. `Comm. MAS` | `4x` (`246` calls): `Continuation SAS` vs. `Comm. MAS` (`\Delta`) | Why the Crossover Occurs |
|:---|:---:|:---:|:---:|:---|
| **`Gemini 3.8 Flash`** (`\$0.75/\$3.75/\$0.075`) | **`87.1%`** (`\$0.52`) vs. `84.8%` (`\$0.51`, `-2.3`) | **`90.2%`** (`\$0.65`) vs. `89.1%` (`\$0.80`, `-1.1`) | **`90.5%`** (`\$0.76`) vs. `90.2%` (`\$1.25`, **`-0.3 [-2.2, +1.6]`**) | SAS sustains multi-round search in one context at **`1.6x` lower `4x` cost** |
| **`Claude Sonnet 5`** (`\$2/\$10/\$0.20`) | **`78.0%`** (`\$1.49`) vs. `66.8%` (`\$1.42`, **`-11.1 [-15.5, -6.8]`**) | `82.6%` (`\$2.60`) vs. `83.7%` (`\$3.03`, `+1.1`) | `85.3%` (`\$3.10`) vs. `87.0%` (`\$4.14`, **`+1.6 [-1.6, +4.9]`**, NS) | Splitting `60` calls at `1x` **starves MAS verification**; at `2x–4x` SAS matches MAS at **`1.2x–1.3x` lower cost** |
| **`Claude Sonnet 4.6`** (`\$3/\$15/\$0.30`) | **`76.4%`** (`\$1.97`) vs. `66.3%` (`\$2.15`, **`-10.1 [-14.7, -5.4]`**) | `76.4%` (`\$3.09`) vs. **`79.6%`** (`\$4.55`, `+3.3`) | `77.2%` (`\$3.24`) vs. **`82.6%`** (`\$6.24`, **`+5.4 [+1.9, +9.0]`**) | `Sonnet 4.6` **stops early** on open-ended search (`40.2` calls used at `4x`); on test-driven `SWE-bench Lite` it uses `96.4` calls and **ties MAS (`-0.3`)** (`Table 16`)! |
| **`Qwen3-235B`** (`non-thinking`, `\$0.22/\$0.88`) | `22.3%` (`\$0.17`) vs. `27.7%` (`\$0.14`, `+5.4`) | `24.5%` (`\$0.33`) vs. **`34.0%`** (`\$0.26`, **`+9.5`**) | `21.7%` (`\$0.39`) vs. **`37.5%`** (`\$0.46`, **`+15.8 [+7.5, +24.2]`**) | SAS degrades past `33k–51k` tokens (`3–14/120` run failures vs. `0` in fresh `15k`-token MAS workers) |

- **Prefix-cache economics & tail-latency trade-off (`Table 14`, `Appendix G`)**: In a single append-only context, **`83%–96%` of Claude SAS input tokens hit the `0.1x`-priced prefix cache**, whereas spawning sub-agents writes fresh uncached prefixes and generates **`~1.7x` more output tokens** in inter-agent handoff reports. Conversely, **parallel sub-agent execution cuts `BrowseComp-Plus` `p90` wall-clock latency to `0.68x–0.88x` of sequential `Continuation`** (`e.g., 289 s vs. 394 s` at `4x` `Sonnet 5`).
- **Mixed-capability routing loses to a single `1x` frontier SAS (`Table 17`)**: Pairing a `Sonnet 5` coordinator with cheaper `Haiku 4.5` researchers lifted `2x` `Haiku 4.5` by `+20.4` points (`46.5% -> 66.8%` at `\$1.51`/query), **yet lost to `1x` `Sonnet 5` Base SAS (`79.6%` at `\$1.25`/query) on BOTH accuracy (`-12.8` pts) and dollar cost**!
- **Evidence-grounded Best-of-2 selection (`Appendix E.1`, `Table 15`)**: When aggregating `2` independent attempts, passing **retrieved supporting passages alongside final answers** to the selector lifted discordant-pair accuracy from `51.1% / 72.7%` (answer-only) to **`89.4% / 81.8%`** (`+4.9 [+2.5, +7.3]` overall on `Sonnet 5`).

### 3. Compacting SAS Beats Published SOTA Human-Designed MAS (`HyperAgent`, `A-MapReduce`, `ScientistOne`) (`§5`, `Tables 5–6, 18–22`)

1. **`HyperAgent` on `SWE-bench Lite` (`299` instances, `Sonnet 4.6`, `Table 18`)**: Compacting `SAS` reached **`66.2%` at `\$0.87` (`p90 = 1,021 s`)**, beating `HyperAgent` (**`60.0%` at `\$1.29`, `p90 = 1,615 s`; `-6.2 [-8.1, -1.6]`**) and single-context `HyperAgent` (`61.7%` at `\$1.06`, `p90 = 925 s`).
2. **`A-MapReduce` on `WideSearch` (`140` leak-free table-construction tasks, `Tables 5, 19, 22`)**: After removing `27` `WideSearch` instances hardcoded inside `A-MapReduce`'s prompts/examples, a compacting `Notebook SAS` (`90k`-token compaction firing on `79%–93%` of runs, peak `132k–160k`) beat **both ported and `5`-iteration re-optimized `A-MapReduce` across all `4` models**:
   - `Claude Sonnet 5`: **`49.5%` Item F1 (`\$3.14`, `725 s` p50)** vs. **`43.9%` (`\$8.94`, `900 s` p50; `-5.6 [-11.5, +0.2]`)** — **`2.85x` cheaper**!
   - `Gemini 3.8 Flash`: **`52.3%` (`\$2.64`, `677 s` p50)** vs. **`49.0%` optimized (`\$8.53`, `1,941 s` p50; `-3.3`)** and `31.3%` ported (**`-21.0`**) — **`3.23x` cheaper, `2.87x` faster**!
   - `Claude Sonnet 4.6`: **`48.4%` (`\$6.64`, `1,868 s` p50)** vs. **`43.1%` optimized (`\$21.48`, `3,248 s`; `-5.3`)** and `30.0%` ported (`-18.4`) — **`3.23x` cheaper**!
   - `Qwen3-235B`: **`19.9%` (`\$1.07`)** vs. **`13.0%` (`\$0.71`; `-6.9 [-11.4, -2.5]`)** (`manager` decomposition/page-summary/merge overhead multiplied calls `~5x` and left `15–65/140` ported runs unfinished vs. `0–2` SAS).
3. **`ScientistOne` on `ADRS` (`4` systems problems) & `SkyDiscover` (`5` math/signal-processing problems, `Gemini 3.1 Pro`, `Tables 6, 20–21`)**: At strict per-problem dollar parity (`\$44.72` vs. `\$44.82` on `ADRS`; `\$43.11` vs. `\$43.59` on `SkyDiscover`), compacting `SAS` beat `ScientistOne` on **`4 / 4` `ADRS` problems (`28.7` vs. `22.8` mean normalized gain, `-5.9 [-12.4, -0.9]`**; independent parallel SAS `27.5` vs. `25.0`) and **`5 / 5` `SkyDiscover` problems (`78.4` vs. `60.8` mean gain, `-17.7 [-32.9, -2.5]`**, with `1/25` vs. `8/25` invalid runs), matching or exceeding human SOTA on all `4` math benchmarks (`Circle packing`, `First/Second/Third autocorr`). Notably, on **`Signal processing`** (which rewards exploring genuinely distinct filter algorithm families simultaneously), population evolutionary methods (`Ada/EvoX` `0.7429`, `GEPA` `0.6798`) still led single-trajectory `SAS` (`0.5799`, `Table 21`).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of LaTeXML `html.txt` (`3,795` lines) against the `32`-page compiled `pdf.txt` (`2,429` lines) surfaced three structural rendering issues (with `100%` numerical agreement across all body cells):
1. **Dropped Multi-Column LaTeX `<th>` Headers in `html.txt`**: LaTeXML omitted the first model header (`Sonnet 5`) in `Table 5` (`WideSearch`), `Table 9` (`Automated optimizers`), and `Table 19` (`Full WideSearch`), omitted the `p50 / p90 (s)` latency subheaders in `Table 14`, and merged the `Acc. (%) | US$` column labels in `Table 17` (`Mixed-capability MAS`). All column alignments were verified directly against `pdf.txt` (`pp. 10, 20, 26, 28, 29`).
2. **`WideSearch` Benchmark Contamination Discovery (`§5.2`, `Appendix F.2`)**: Inspecting `A-MapReduce`'s official repository revealed `27` `WideSearch` tasks (`covering 35` of `200` instances via template clusters) embedded directly in `A-MapReduce`'s prompt templates and few-shot memory—explaining why published uncleaned `WideSearch` scores overstate `A-MapReduce` generalization relative to the `140`-task disjoint split.
3. **Sign Convention (`\Delta = \text{MAS} - \text{SAS}`)**: Throughout `Tables 2–6`, differences $\Delta$ are reported as **`MAS minus SAS`** (so negative values like `-4.0` or `-17.7` indicate **`SAS` outperforming `MAS`**).

---

## Relevance to Praxis

- **Foundational Default-to-SAS Rule (`multi-agent-coordination.md`)**: Establishes a quantitative compute- and optimization-matched baseline gate before introducing multi-agent role decomposition on frontier backbones (`Claude Sonnet 5`, `Gemini 3.8 Flash`, `Gemini 3.1 Pro`), while explicitly delineating the **four legitimate multi-agent regimes**: (a) wall-clock `p90` tail-latency reduction (`0.68x–0.88x`) via parallel tool/search fan-out, (b) rescuing weaker or early-stopping backbones (`Qwen3-235B` `+15.8` pts, `Sonnet 4.6` open-ended search `+5.4` pts), (c) population-level diversity across distinct hypothesis families (`Signal processing`, or `AMMA` `6–8`-Worker governed MLE search in [`mechanism-rule-evolution-collective-search`](../skills/mechanism-rule-evolution-collective-search/SKILL.md)), and (d) security/privilege or principal-context isolation boundaries.

---

## Cross-References

- **Rules**:
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Default to a fixed multi-agent topology"`, `"DO: Optimize topology and model assignment jointly"`, and `"DO: Materialize explicit vertex-cut interfaces during divide-and-conquer subgraph decomposition and order planner revisions lexicographically"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Write sub-agent role specifications in plain functional register, log API refusal-stop events, and audit solver-verified combinatorial relaxation beyond planning saturation"` (`AJuG` zero-shot vs. `5`-agent debate parity)
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — whole-trajectory token-efficiency and meta-optimization break-even accounting
- **Spec Templates**:
  - [`adk-agentic-workflow.spec.md`](../specs/adk-agentic-workflow.spec.md) — Single-context iterative continuation + compaction vs. parallel sub-agent fan-out decision checklist
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Equal dev-evaluation budget controls and prompt/example benchmark-leakage audits
- **Related Skills**:
  - [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) — Preserving byte-identical KV-cache prefixes (`83%–96%` cache hit rate) during long-horizon single-agent compaction (`ContextPipe`, `arXiv:2609.00749`)
  - [`parallel-small-team-tts-scaling`](../skills/parallel-small-team-tts-scaling/SKILL.md) — Parallel test-time scaling trade-offs (`arXiv:2611.09798`)
  - [`cross-level-multi-agent-harness-optimization`](../skills/cross-level-multi-agent-harness-optimization/SKILL.md) — Node/Edge/Graph harness optimization (`MASH`, `arXiv:2611.38998`)
  - [`task-conditioned-model-harness-weaving`](../skills/task-conditioned-model-harness-weaving/SKILL.md) — Task-conditioned model and harness routing (`HarnessWeaver`, `arXiv:2612.16328`)
  - [`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md) — Paired substrate multi-agent latency and quality accounting (`MASSys`, `arXiv:2611.28671`)
  - [`mechanism-rule-evolution-collective-search`](../skills/mechanism-rule-evolution-collective-search/SKILL.md) — `5`-facet mechanism evolution where `6–8` parallel Workers outperform flat single/multi-agent search on open-ended MLE (`AMMA`, `arXiv:2612.28492`)
  - [`local-dilution-kernel-debate-topology-selection`](../skills/local-dilution-kernel-debate-topology-selection/SKILL.md) — Selecting adversary-resilient topologies when multi-agent deliberation is required (`LOKI`, `arXiv:2612.28226`)
- **Research Briefs**:
  - [`ajug-multi-agent-planning-ceiling-verified-repair-refusal-confound.md`](ajug-multi-agent-planning-ceiling-verified-repair-refusal-confound.md) — `1` zero-shot `Sonnet 5.5` call matching `5`-persona `3`-round debate on blocks-world feasibility (`arXiv:2612.19414`)
  - [`policy-placement-evidence-access-multi-agent-ehr.md`](policy-placement-evidence-access-multi-agent-ehr.md) — Single-agent (`95.3/150`) outperforming multi-agent pipeline writes (`81.7–91.3/150`) due to handoff summary loss (`arXiv:2612.17996`)
  - [`rsigraph-recursive-graph-partition-planning.md`](rsigraph-recursive-graph-partition-planning.md) — Structural `80–100`-node graph partitioning where explicit divide-and-conquer lifts `CoT` `+31.00` pp (`arXiv:2612.25152`)
  - [`evaluating-rsi-for-agent-token-efficiency.md`](evaluating-rsi-for-agent-token-efficiency.md) — Whole-trajectory token cost and search-amortization limits of automated workflow optimizers (`arXiv:2612.22689`)

## Sources

- Luyten, M. R., Duggal, R., Pfister, T., van der Schaar, M., & Yoon, J. (2026). *What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems*. `arXiv:2612.28759` (`src:2612-28759v1`).
