<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# MOFAgent: Knowledge-Graph-Grounded Cold-Start Search and Failure-Aware Strategy Distillation for Budgeted Scientific Discovery

> **Source**: *MOFAgent: A Knowledge-Enhanced Self-Evolving Agent for Accelerated Discovery of Metal–Organic Frameworks* — Hao Wang, Kehua Feng, Jiyu Cui, Qiang Zhang, Keyan Ding, & Huajun Chen (arXiv:2612.30384) (`src:2612-30384`)  
> **Category**: `cs.AI` / `cond-mat.mtrl-sci` (2026-12-18)  
> **Triage**: **Research Brief** (domain-specific reticular-chemistry `Planner–Executor–Reflector` framework coupling a `PorMake` topology/building-block Knowledge Graph with `Zeo++` / `PACMOF` / `RASPA2` GCMC molecular simulations across `2,000`-proposal `CO2` and `H2` inverse-design budgets)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8.5/10`) — concrete `3`-agent (`Planner`, `Executor`, `Reflector`) closed-loop search (`GPT-5-mini`, `T = 0.2`, `30` candidates/round, `50`-record initialization-to-optimization stage transition, `Tables A3–A4`) with explicit source-quota schedules (`Random 0.70 -> 0.00; KG 0.10 -> 0.40; similarity 0.10 -> 0.35; strategy 0.05 -> 0.15; literature 0.05 -> 0.10`), proposal buckets (`exploit = 0.60, adjacent_innovation = 0.30, far_innovation = 0.10`), `top-10 / bottom-5` + `rejected[-20:]` reflection payloads, and `PorMake -> Zeo++ -> PACMOF -> RASPA2` validation (`Appendix C–D`).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `MOFAgent` is a **task-level chemistry discovery pipeline** whose prompt schemas, rule tables, and `5` mutation operators (`metal_swap`, `linker_functionalize`, `linker_length_shift`, `topology_shift`, `coordination_match`) are bound to `PorMake`'s `2,404`-topology $\times$ `648`-node $\times$ `219`-linker reticular vocabulary ($\sim 10^{14}$ MOFs) and rigid-framework `RASPA2` GCMC adsorption protocols. Its domain-agnostic memory and search subtasks are already covered by standalone skills in this repository: separating raw traces, structured knowledge, and distilled strategies ([`knowledge-compounding-loop`](../skills/knowledge-compounding-loop/SKILL.md)), verdict-anchored failure/contradiction memory distillation ([`anti-leakage-sparse-feedback-memory-distillation`](../skills/anti-leakage-sparse-feedback-memory-distillation/SKILL.md)), verifier-settled delexicalized experience anchors ([`relational-anchor-consolidation-and-reverse-grounding`](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md)), and governed KG admission ([`governed-knowledge-graph`](../skills/governed-knowledge-graph/SKILL.md)).
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`8.5 × 4 = 34 / 100 < 60`). `MOFAgent`'s distinct quantitative contribution—showing how **structured domain KGs + literature mechanism cards solve early-budget cold start (`Best@200: 7.051` vs. `5.427` w/o Knowledge) while condition-namespaced failure-and-outcome strategy distillation sustains top-$k$ set quality (`T5@500: 6.373` vs. `4.684` w/o Self-Evolving) without collapsing structural diversity (`438` vs. `54` topologies)**, and where diffusion generators trained directly on a low-pressure regime (`MOFDiff` at `0.15 bar CO2`) still lead—is captured here and in [`recursive-improvement.md`](../rules/recursive-improvement.md).

---

## Core Concept

Combinatorial scientific inverse design ($\sim 10^{14}$ constructible Metal–Organic Frameworks assembled from topologies $\mathcal{G}$, node building blocks $\mathcal{N}$, and edge linkers $\mathcal{L}$) exposes opposite weaknesses in standalone generative models (`MOFDiff`, `EGMOF`) and ungrounded evolutionary/LLM search: one-shot generators underuse explicit physical mechanisms and discard failed-simulation diagnostics, whereas knowledge-free `GA` or LLM loops burn scarce simulation slots (`RASPA2` GCMC) before finding valid high-performing basins.

**`MOFAgent`** (`arXiv:2612.30384`) operates weight-free (`GPT-5-mini`, `T = 0.2`, `0` LLM parameter updates, `n = 30` candidates/round) under a strict **all-proposals-billed budget** ($B = 2{,}000$, where every invalid blueprint, `PorMake` build failure, `Zeo++` geometry failure, `PACMOF` charge failure, or `RASPA2` crash consumes `1` slot without receiving an artificial `0` uptake; `§4.1`, `Appendix A.3–A.5`):

1. **Executable-Vocabulary Knowledge Engine & Two-Stage Source Shift (`§§3.3–3.4`, `Appendix B, C.2–C.3`)**:
   - Grounds retrieval directly in `PorMake`-constructible identifiers: **`2,404` topologies, `648` node building blocks (`NBBs`), and `219` edge building blocks (`EBBs`)**, paired with literature mechanism cards (`wiki_pack`), local slot/coordination-number compatibility rule tables ($\phi(a) = 1$, max `3` distinct NBBs and `3` distinct EBBs, $\ge 1$ metal-bearing NBB, atom-count ceiling; LLM invention of raw component IDs is forbidden), and write-back links from every evaluated or failed candidate (`Figure A1`).
   - Transitions after **`>= 50` historical records** (or existing task strategy/KG evidence, `Table A3`) from **Initialization** (`40%` simple / `40%` medium / `20%` complex; `Random 0.70, KG 0.10, similarity 0.10, strategy 0.05, literature 0.05`) to **Optimization** (**`Random 0.00, KG 0.40, similarity 0.35, strategy 0.15, literature 0.10`**, `Table A4`), allocating blueprints across `exploit = 0.60`, `adjacent_innovation = 0.30`, and `far_innovation = 0.10` (`Appendix C.6`) before `DiversitySelect` batch selection (`Eq. 7`).
2. **Strict Case-vs-Strategy Separation & Condition-Namespaced Failure Reflection (`§3.6`, `Appendix C.4–C.6`)**:
   - Separates immutable **case memory** $\mathcal{M}_r$ ($h = (a, x, y, \epsilon)$, recording `Zeo++` pore diameters $D_i, D_f, D_{if}$ [`1.86 Å` probe, `10,000` MC samples], `RASPA2` uptake $y$, or exact stage-failure diagnostics) from **distilled strategy memory** $\mathcal{S}_r^{\mathcal{T}}$ so unverified LLM recommendations are never mistaken for measured GCMC results (`§3.3`).
   - Summarizes only the round's **`top 10` and `bottom 5` completed candidates** (plus `rejected[-20:]` rule/validation errors in `Prompt B`, never replaying raw execution logs or simulator file/debug metadata, `Prompt C`) into a **condition-specific namespace** (`CO2 @ 298 K, 0.15 bar` strategies are isolated from `CO2 @ 298 K, 0.5 bar` and `H2 @ 77 K, 2 bar`), weakening chemically plausible hypotheses whenever simulation outcomes fail to support them (`Example C`: `zbu+N245+N270+N572` single-factor EBB pruning `3.20 -> 3.25 -> 3.54 -> 4.96 -> 5.35 mol kg^-1`; `Figure A2`: `zbc+N270+N572` EBB evolution `3.40 -> 5.09 -> 5.65 -> 6.44 -> 9.57 mol kg^-1`).

---

## Key Findings

### 1. Main `2,000`-Proposal Benchmark & Small-Budget Trajectory Scaling (`Tables 1–2`)

| Task & Method (`B = 2,000` proposals, `mol kg^-1` $\uparrow$) | `Best@200` / `T10@200` | `Best@500` / `T10@500` | `Best@1000` / `T10@1000` | `Best@2000` | `T10@2000` | `T50@2000` | `H90` / `H95` Hits ($\ge$ Random `90th`/`95th` pct) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **`CO2` (`298 K, 0.15 bar`)**: `Random Search` | `7.295 / 4.711` | `7.311 / 5.904` | `7.311 / 6.249` | `9.151` | `7.333` | `5.226` | `194 / 97` |
| **`CO2` (`298 K, 0.15 bar`)**: `MOFDiff` (native space) | **`8.720 / 6.644`** | **`8.720 / 7.604`** | **`9.536 / 8.369`** | **`11.283`** | `9.360` | `7.374` | `389 / 258` |
| **`CO2` (`298 K, 0.15 bar`)**: `GA` (`PorMake` space) | `5.573 / 4.626` | `8.321 / 7.277` | `8.499 / 8.203` | `8.499` | `8.449` | **`8.248`** | **`950 / 798`** |
| **`CO2` (`298 K, 0.15 bar`)**: **`MOFAgent`** | `7.051 / 3.464` | `7.051 / 5.230` | `8.701 / 7.164` | `10.612` (`#2`) | **`9.600`** (`#1`) | `8.141` (`#2`) | `849 / 671` (`#2`, `2.18x / 2.60x` `MOFDiff`) |
| **`CO2` (`298 K, 0.5 bar`)**: `Random` $\to$ `EGMOF` $\to$ `GA` | `8.941` $\to$ `8.473` (`T10` **`7.240`**) $\to$ `9.238` | `8.941` $\to$ `9.600` $\to$ `9.364` (`T10` **`9.000`**) | `8.941` $\to$ `9.600` $\to$ `9.871` (`T10 9.452`) | `9.957` $\to$ `9.600` $\to$ `9.871` | `8.673` $\to$ `8.773` $\to$ `9.819` | `6.991` $\to$ `7.931` $\to$ `9.586` | `GA`: **`883`** / `691` (`EGMOF`: `586 / 339`) |
| **`CO2` (`298 K, 0.5 bar`)**: **`MOFAgent`** | **`10.016`** / `5.421` | **`15.077`** / `8.109` | **`15.077 / 9.678`** | **`15.077`** (`+51.4%` vs Random) | **`12.772`** (`+30.1%` vs GA) | **`10.906`** | `876` (`#2`) / **`708`** (`#1`, `2.09x` `EGMOF`) |
| **`H2` (`77 K, 2 bar`)**: `Random` $\to$ `EGMOF` $\to$ `GA` | **`21.507`** $\to$ `20.935` $\to$ `17.132` | `21.507` $\to$ **`23.323`** $\to$ `20.144` | `22.482` $\to$ `23.323` $\to$ `23.053` | `22.482` $\to$ `23.323` $\to$ `27.891` | `21.112` $\to$ `22.012` $\to$ `27.028` | `18.124` $\to$ `20.529` $\to$ `25.325` | `EGMOF`: `894 / 616`; `GA`: `881 / 733` |
| **`H2` (`77 K, 2 bar`)**: **`MOFAgent`** | `21.202` / **`20.640`** | `22.656` / **`21.752`** | **`29.099 / 27.570`** | **`29.876`** | **`29.642`** | **`28.834`** | **`1,324 / 1,207`** (`66.2% / 60.4%` of all `2,000` slots!) |

- **Regime boundary (`0.15 bar CO2` vs. `0.5 bar CO2` & `2 bar H2`, `§§4.2–4.3`, `Limitations`)**: At `0.5 bar CO2`, `MOFAgent` hits its global `15.077 mol kg^-1` peak within the first `500` proposals (`+52.7%` over `GA`'s `2,000`-proposal `9.871`) and dominates `2 bar H2` across every `B >= 1000` metric (`1,207` `H95` hits vs. `93` Random, `616` `EGMOF`, `733` `GA`). Conversely, at low-pressure `0.15 bar CO2`—where uptake depends on fine-grained cooperative host–guest electrostatic pocket geometry not explicitly encoded in `MOFAgent`'s building-block KG—native coarse-grained diffusion (`MOFDiff`) leads small-budget `Best`/`T10` at `B = 200..1000` and final `Best@2000` (`11.283` vs. `10.612`), while `MOFAgent` overtakes `MOFDiff` on `T10@2000` (`9.600` vs. `9.360`) and `2.6x` `H95` yield (`671` vs. `258`).

### 2. Knowledge-vs-Evolution Synergy & Structural Diversity (`Tables 3–4`, `Figure 2`)

- **Complementary cold-start vs. top-$k$ consolidation (`Table 3`, `CO2 @ 298 K, 0.15 bar`, `B = 200, 500`)**:
  - `w/o Both` (constraint-valid LLM search alone) stalls completely from `B = 200` to `B = 500` (`Best: 4.998 -> 5.022`, `T5@500 = 4.591`, `T10@500 = 4.148`).
  - `w/o Self-Evolving` (KG + literature only) actually starts *lowest* on `Best@200` (`4.080`) before reaching `Best@500 = 6.997`, yet leaves top-$k$ pool density nearly identical to `w/o Both` (**`T5@500 = 4.684`, `T10@500 = 4.160`**) because unadapted priors keep re-sampling plausible-sounding but low-yielding combinations.
  - `w/o Knowledge` (self-evolution only) starts slow (`Best@200 = 5.427`) but climbs via outcome feedback to `Best@500 = 6.988`, `T5@500 = 5.551`, `T10@500 = 4.807`.
  - **Full `MOFAgent`** combines both to jump immediately at `B = 200` (**`Best@200 = 7.051`, `+29.9%` over `w/o Knowledge` and `+72.8%` over `w/o Self-Evolving`**) and lift top-$k$ depth at `B = 500` (**`T5@500 = 6.373` [`+36.1%` over `w/o Self-Evolving`], `T10@500 = 5.230`**).
- **8.1x broader topology diversity without mode collapse (`Table 4`, `Figure 2`)**: On `0.5 bar CO2`, `MOFAgent` explores **`438` topologies, `535` NBBs, and `216` EBBs** across its `2,000`-proposal pool vs. **`54` topologies, `177` NBBs, and `135` EBBs** for conditional diffusion-transformer `EGMOF` (`8.11x` more topologies), preserving **`113 vs. 28` topologies (`4.04x`) and `140 vs. 91` EBBs above `H90`** and **`80 vs. 19` topologies (`4.21x`) and `97 vs. 69` EBBs above `H95`** (`77 vs. 83` NBBs above `H95`). On `0.15 bar CO2` (`PDF Figure 2`), mechanism retrieval concentrates parsed CIFs on strong polarizing metals (**`Zn 44.5%`, `Ga 43.9%`, `Sm 29.7%`**, `Cu 14.2%`, `Cd 12.3%`, `Ni 9.15%`, `Co 7.35%`, `In 6.75%`, `Ag 6.05%`, `Mn 5.05%`) while still probing `25+` transition/lanthanide elements (`0.05%–1.40%`).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the `LaTeXML` HTML (`2,099` lines) against the `18`-page ACM two-column PDF (`2,221` lines) uncovered two major `LaTeXML` omissions where reading `pdf.txt` was indispensable:
1. **Six Framed Prompt & Runtime-Instantiation Boxes Omitted Entirely From HTML (`Appendices C.5–C.6`, `PDF pp. 13–15`)**: `LaTeXML` drops all `6` framed boxes (`Prompt A: Design-Intent Formation`, `Prompt B: Candidate-Blueprint Proposal`, `Prompt C: Outcome Reflection and Strategy Update`, and `Examples A, B, C`), leaving only surrounding commentary (`HTML lines 1732–1790`). Only `PDF pp. 13–15` contain the exact prompt schemas, the `5` mutation operators, the `rejected[-20:]` negative-constraint window, the `exploit = 0.60 / adjacent_innovation = 0.30 / far_innovation = 0.10` quotas, the `9.0–13.5 Å` LCD / `0.3–0.9 cm^3 g^-1` pore-volume hints, and the `5`-candidate `zbu+N245+N270+N572` progression (`3.20 -> 3.25 -> 3.54 -> 4.96 -> 5.35 mol kg^-1`). Note also `Appendix C.5`'s disclosure that `Prompt C` is issued in **Chinese** in production and translated to English in the paper.
2. **Periodic-Table Element Percentages Omitted From HTML (`PDF Figure 2`, `pp. 8–9`)**: `HTML` renders only the `Figure 2` caption, whereas `PDF pp. 8–9` supply every element's exact parsed-CIF percentage (`Zn 44.5%`, `Ga 43.9%`, `Sm 29.7%`, etc.). All `10` tables (`Tables 1–4`, `Tables A1–A6`) match verbatim across HTML and PDF (note that single-seed `2,000`-proposal trajectories are reported without multi-seed confidence intervals or exact valid-CIF completion denominators per baseline).

---

## Relevance to Praxis

- **Cold-Start Priors + Outcome-Conditioned Strategy Distillation (`recursive-improvement.md`)**: Demonstrates for budgeted combinatorial/tool-verified discovery ($B = 200\text{--}2{,}000$) why external domain KGs + mechanism cards must be grounded in executable tool vocabularies (preventing hallucinated identifiers and cutting cold-start `Best@200` lag `+29.9%`), separated strictly from verified case records ($h = (a, x, y, \epsilon)$ vs. strategy bias $\mathcal{S}_r^{\mathcal{T}}$), namespaced by operating condition, and updated from compact `top-10 / bottom-5 + last-20-rejected` digests so plausible-sounding priors that fail empirical verification are demoted rather than amplified.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Consolidate verifier-settled episodes into role-parameterized relational anchors and reverse-ground a conflict-bounded subset per task"`, and `"DO: Represent persistent memory updates as falsifiable behavioral hypotheses verified by counterfactual probes and runtime violation eviction"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"`
- **Spec Templates**:
  - [`skill-library.spec.md`](../specs/skill-library.spec.md) — Case-memory vs. strategy-memory separation and condition-namespaced strategy stores
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — All-proposals-billed budget accounting (counting build/verifier crashes without artificial zero imputation)
- **Related Skills**:
  - [`knowledge-compounding-loop`](../skills/knowledge-compounding-loop/SKILL.md) — Three-layer (`raw / knowledge / skill`) persistent consolidation (`WikiSkill`, `arXiv:2608.27454`)
  - [`anti-leakage-sparse-feedback-memory-distillation`](../skills/anti-leakage-sparse-feedback-memory-distillation/SKILL.md) — Verdict-anchored error/contradiction memory distillation (`ZhuLong-SE`, `arXiv:2611.26912`)
  - [`relational-anchor-consolidation-and-reverse-grounding`](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md) — Verifier-settled Experience Anchors (`BoRSI`, `arXiv:2612.24958`)
  - [`governed-knowledge-graph`](../skills/governed-knowledge-graph/SKILL.md) — Provenance-tracked KG write-back and admission (`MAGG`, `arXiv:2608.28642`)
  - [`directive-divergence-selective-convergence-discovery`](../skills/directive-divergence-selective-convergence-discovery/SKILL.md) — Scaling multi-track discovery under shared budgets (`Polyphonic Agents`, `arXiv:2612.30761`)
- **Research Briefs**:
  - [`first-principles-verifier-gated-virtual-organ-rsi.md`](first-principles-verifier-gated-virtual-organ-rsi.md) — First-principles hypothesis generation + verifier-gated sparse closure search (`arXiv:2612.29735`)
  - [`rsi4s-bench-scientific-recursive-self-improvement-benchmark.md`](rsi4s-bench-scientific-recursive-self-improvement-benchmark.md) — Active-acquisition scientific RSI across `48` projects (`RSI4S-Bench`, `arXiv:2612.10785`)
  - [`evoontology-self-evolving-ontology.md`](evoontology-self-evolving-ontology.md) — Attribution-guided ontology/KG updates for tool-using agents

## Sources

- Wang, H., Feng, K., Cui, J., Zhang, Q., Ding, K., & Chen, H. (2026). *MOFAgent: A Knowledge-Enhanced Self-Evolving Agent for Accelerated Discovery of Metal–Organic Frameworks*. `arXiv:2612.30384` (`src:2612-30384`).
