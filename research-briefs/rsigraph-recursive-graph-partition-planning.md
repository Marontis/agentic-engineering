# RSIGraph: A Recursively Self-Improving Planner for Scalable Graph Reasoning

> **Source**: [arXiv:2612.25152](https://arxiv.org/abs/2612.25152) — Amal Alamri and Jiaming Cui (`Virginia Tech`, October/December 2026) (`src:2612-25152v1`)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## Why Not a Skill?

Evaluated under the `skill-design-methodology` rubric (`arXiv:2608.20274`), `RSIGraph` scores **`20 / 100` (`Specificity: 5/10` $\times$ `Abstractness: 4/10`; `2/3` $\times$ `1/3 = 2/9`)**, below the `60 / 100` (`6 / 9`) threshold for a standalone transferable skill:

- **Single-domain textbook graph-query scope (`Abstractness = 4/10`)**: All experiments operate on serialized `<= 100`-node undirected graph prompts (`NLGraph` and `NLGraph-extended`) across three classical polynomial-time graph problems (`connectivity`, `cycle detection`, and `nonnegative shortest path`) where `RSIGraph`'s `Graph Splitter` already parses the full graph into Python data structures to execute `5` deterministic ordering/partitioning operators (`identity`, `BFS ordering`, `DFS ordering`, `region growing`, `degree ordering`). In real software or data agents where the adjacency list is already parsed into deterministic code, exact BFS/DFS/Dijkstra solvers compute these answers directly in microseconds at zero LLM reasoning cost (`"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"` in [`../rules/skill-system-design.md`](../rules/skill-system-design.md)).
- **Underspecified operational constants & missing cost telemetry (`Specificity = 5/10`)**: `arXiv:2612.25152v1` omits the initial and evolved planning-skill prompt texts ($p_0, p^*$), the recursion depth/action budget constant $B$, the exact size of the selection set $\mathcal{D}_{\mathrm{sel}}$ (`§4.1.2` notes only `6` randomly sampled evolution questions), and any empirical token-consumption or latency measurements (`§5` defers matched-budget accuracy–cost evaluation to future work).

We therefore catalog `RSIGraph` as a Research Brief and distill its two genuinely transferable multi-agent invariants—**explicit cross-partition boundary-interface preservation ($I_i = B_i \cup (V_i \cap V_{\mathcal{Q}})$, $E_{\mathrm{inter}}$) with $O(|I_i|^2)$ synthesis awareness** and **lexicographic accuracy $\to$ plan-validity $\to$ cost evolution gating ($J(p) = (A(p), -I(p), -C(p))$) prior to test-time skill freezing**—into [`../rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md).

---

## Core Concept (`§3`, `Equations 1–10`, `Algorithm 1`)

Long natural-language graph descriptions degrade single-prompt LLM reasoning (`Few-Shot`, `CoT`, `GraphDO`, `Talk like a graph`) as node counts grow from `<= 20` to `80–100` because global path dependencies are dispersed across hundreds of serialized edge statements. Naive divide-and-conquer partitioning fails whenever cross-subgraph edges are dropped or global paths leave and re-enter a partition. `RSIGraph` separates **deterministic structural partitioning** from **localized LLM subgraph reasoning** and **offline planning-skill evolution**:

1. **Exact Disjoint Vertex Partition + Explicit Cross-Region Interface (`Eqs. 1–4`)**:
   - A `Graph Splitter`, conditioned on a task-specific natural-language planning skill $p$, selects among `5` deterministic partitioning operators (`identity` pass-through for small graphs, `BFS ordering`, `DFS ordering`, `region growing`, `degree ordering`) plus partition count $n$ and refinement parameters under budget $B$.
   - The vertex set is partitioned disjointly ($V = \dot{\bigcup}_{i=1}^n V_i$), inducing local subgraphs $g^{(i)} = G[V_i]$ with internal edges $E_i$ while explicitly retaining all cross-region edges $E_{\mathrm{inter}} = \{\{u, v\} \in E : u \in V_i, v \in V_j, i \neq j\}$ so $E = \bigl(\bigcup_{i=1}^n E_i\bigr) \dot{\cup} E_{\mathrm{inter}}$ is verified deterministically for complete node/edge preservation (`Eq. 4`).
   - Each subgraph exposes a **query-augmented boundary interface**
     $$B_i = \{u \in V_i : u \text{ is incident to } E_{\mathrm{inter}}\}, \qquad I_i = B_i \cup (V_i \cap V_{\mathcal{Q}})$$
     combining cross-cut boundary vertices $B_i$ with any query endpoints $V_{\mathcal{Q}}$ inside $V_i$ (`Eq. 3`).
2. **Task-Consistent Local Summaries & Global Master Synthesis (`Eqs. 5–7`, `§3.4`)**:
   - A `Question Describer` generates localized sub-queries $q^{(i)}$ over $(g^{(i)}, I_i)$; a `Local Reasoner` solves each sub-query independently; an `Extractor` + consistency `Validator` enforces structured local summary schemas $\widehat{a}^{(i)}$; and a `Master Agent` synthesizes $(\{\widehat{a}^{(i)}\}_{i=1}^n, E_{\mathrm{inter}})$ into the global answer $\widehat{y}$:
     - **Connectivity**: Preserves connected equivalence relations restricted to $I_i$ plus $E_{\mathrm{inter}}$.
     - **Cycle detection**: Short-circuits if any $g^{(i)}$ contains an internal cycle; otherwise contracts local interface connectivity while **preserving edge identities** so an undirected walk traversing a single edge back and forth is never misclassified as a simple cycle.
     - **Nonnegative shortest path**: Preserves all pairwise shortest-path distances among $u, v \in I_i$ within $g^{(i)}$ alongside $E_{\mathrm{inter}}$, guaranteeing global optimality even when the true shortest path exits and re-enters a subgraph—at **quadratic $O(|I_i|^2)$ local summary cost** whenever $|I_i|$ grows large (`Eq. 10`).
3. **Lexicographic Offline Planning-Skill Evolution (`Eqs. 8–9`, `Algorithm 1`)**:
   - Over $T = 5$ development rounds on `6` randomly sampled questions (`§4.1.2`), candidate skill revisions $\widetilde{p}_{t+1} = \mathcal{U}_\theta(p_t, M_t, F_t)$ are ranked against incumbent $p_t$ strictly in **lexicographic order**
     $$J(p) = \bigl(A(p),\; -I(p),\; -C(p)\bigr)$$
     prioritizing task accuracy $A(p)$ first, invalid-plan count $I(p)$ second, and average token cost $C(p)$ third. Both accepted and rejected skill revisions (with failure diagnostics $F_t$ covering invalid splits, boundary growth, local format errors, and synthesis mismatches) are logged in memory $M_{t+1}$. After round $T$, the development incumbent is compared once against $p_0$ on an independent selection split $\mathcal{D}_{\mathrm{sel}}$ and **frozen as $p^*$** for all held-out test graphs.

---

## Key Findings (`§4`, `Tables 1–4`, `Figures 2–3`)

### 1. Standard `NLGraph` Benchmark (`Table 2` — `3,762` Queries Across `3` Tasks)

Dataset composition (`Table 1`, `§4.1.1`): `Connectivity` (`2,232` queries across `224` graphs: `352` Easy / `1,200` Medium / `680` Hard; `20.76` avg nodes, `71.42` avg edges), `Cycle` (`1,150` graphs: `150` / `600` / `400`; `20.87` nodes, `20.86` edges), and `Shortest path` (`380` graphs: `180` Easy / `200` Hard, no Medium split; `11.71` nodes, `21.95` edges).

| Backbone | Method | Connectivity (`E / M / H / Overall`) | Shortest Path (`E / H / Overall`) | Cycle (`E / M / H / Overall`) |
|:---------|:-------|:-------------------------------------|:----------------------------------|:------------------------------|
| `GPT-OSS-120B` | `NLGraph-FewShot` | `99.15 / 99.33 / 95.88 / 98.25` | `100.00 / 99.00 / 99.47` | `99.33 / 98.17 / 96.75 / 97.83` |
| `GPT-OSS-120B` | `NLGraph-CoT` | `99.43 / 99.00 / 97.06 / 98.48` | `99.44 / 96.50 / 97.89` | `100.00 / 98.00 / 93.75 / 96.78` |
| `GPT-OSS-120B` | `Talk like a graph` | `100.00 / 98.17 / 96.03 / 97.80` | `98.89 / 97.50 / 98.16` | `100.00 / 99.17 / 98.25 / 98.96` |
| `GPT-OSS-120B` | **`RSIGraph`** | **`100.00 / 100.00 / 100.00 / 100.00`** | **`100.00 / 100.00 / 100.00`** | **`100.00 / 100.00 / 100.00 / 100.00`** |
| `DeepSeek-V4.1-Flash` | `NLGraph-FewShot` | `100.00 / 99.75 / 98.38 / 99.37` | **`100.00 / 99.50 / 99.74`** | `99.33 / 99.83 / 99.25 / 99.57` |
| `DeepSeek-V4.1-Flash` | `NLGraph-CoT` | `100.00 / 99.83 / 99.12 / 99.64` | `100.00 / 98.50 / 99.21` | `100.00 / 99.83 / 99.25 / 99.65` |
| `DeepSeek-V4.1-Flash` | `Talk like a graph` | `100.00 / 99.83 / 98.82 / 99.55` | `100.00 / 98.50 / 99.21` | `99.33 / 99.67 / 99.25 / 99.48` |
| `DeepSeek-V4.1-Flash` | **`RSIGraph`** | **`100.00 / 100.00 / 100.00 / 100.00`** | **`100.00 / 99.50 / 99.74`** | **`100.00 / 100.00 / 100.00 / 100.00`** |

### 2. Larger-Scale `NLGraph-extended` Scaling Across Five Node-Count Bins (`Table 3`)

`NLGraph-extended` distributes instances equally across `<= 20`, `20–40`, `40–60`, `60–80`, and `80–100` nodes (`3,000` Connectivity graphs [`50.33` avg nodes / `73.67` edges], `3,000` Cycle graphs [`50` / `90.33`], and `1,500` far-apart Shortest-Path graphs [`50.66` / `131.33`]):
- **Connectivity**: `RSIGraph` achieves **`100.00%`** across all `5` size bins on both `GPT-OSS-120B` and `DeepSeek-V4.1-Flash` (tied with `Talk like a graph`).
- **Cycle detection**: `RSIGraph` achieves **`100.00%`** across all `5` bins on `DeepSeek-V4.1-Flash` (vs. `99.50%` `GraphDO` and `97.50%` `CoT` at `80–100` nodes) and **`100.00% / 100.00% / 99.83% / 100.00% / 99.67%`** on `GPT-OSS-120B` (`+3.17` pp over strongest baseline `GraphDO` `96.50%` at `80–100` nodes).
- **Shortest path (largest scale separation)**:
  - On `GPT-OSS-120B` at `80–100` nodes, direct prompting collapses (`GraphDO` **`40.00%`**, `NLGraph-FewShot` **`46.33%`**, `NLGraph-CoT` **`49.33%`**), `Talk like a graph` reaches `76.33%`, and **`RSIGraph` reaches `80.33%`** (`+4.00` pp over strongest baseline; **`+31.00` pp over `CoT`**; bin curve `100.00% -> 100.00% -> 94.67% -> 89.00% -> 80.33%`).
  - On `DeepSeek-V4.1-Flash`, `RSIGraph` reaches **`100.00% / 100.00% / 98.67% / 96.67% / 93.00%`** across the `5` bins, outperforming `Talk like a graph` (`99.33% / 98.33% / 95.33% / 96.33% / 92.00%`), `CoT` (`85.33%` at `80–100`, **`+7.67` pp**), and `FewShot` (`82.33%` at `80–100`, **`+10.67` pp**).

### 3. Non-Monotonic Evolution Trajectory, Component Ablations, and Boundary-Cut Compression (`§4.4–4.6`, `Table 4`, `Figures 2–3`)

- **Non-monotonic Hard-split climb (`§4.4`, `Figure 2`, `DeepSeek-V4.1-Flash`)**: Across Rounds `0 -> 5`, Easy stays at `100%`, Medium climbs `91.3% (R0) -> 95.3% (R1) -> 98.6% (R2) -> 100.0% (R3–R5)` (`+8.7` pp), and Hard climbs **`79.0% (R0) -> 94.5% (R1, +15.5 pp) -> 92.2% (R2 dip, -2.3 pp) -> 97.5% (R3) -> 100.0% (R4–R5)` (`+21.0` pp)**—illustrating why unfiltered intermediate skill edits regress (`R2` `-2.3` pp on Hard) without validation gating.
- **Ablation hierarchy (`Table 4`, `NLGraph` Cycle on `DeepSeek-V4.1-Flash`)**: Relative to full `RSIGraph` (`100.0% Easy / 100% Medium / 100% Hard`), removing **`Decomposition`** causes the steepest collapse (`100.0% / 88.0% / 70.8%`, **`-29.2` pp Hard**), removing **`Evolution`** drops to `100.0% / 91.2% / 79.0%` (**`-21.0` pp Hard**), and removing **`Local Reasoning`** drops to `100.0% / 94.7% / 85.0%` (**`-15.0` pp Hard**).
- **Cross-region cut minimization (`§4.6`, `Figure 3`, `100`-node / `131`-unit-edge Shortest Path `node 3 -> node 92`)**: Progressive partitioning shrinks the largest subgraph from `45 -> 41 -> 34` nodes (**`-24.4%`**) while slashing cross-region edges $|E_{\mathrm{inter}}|$ from **`23 -> 7 -> 2` (`-91.3%`)**, eliminating cross-cut detours (`40` edges / `+21` extra $\to$ `23` edges / `+4` extra $\to$ **`19` edges, BFS-verified optimal**).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML against the `15`-page `pypdf` PDF supplement surfaced four internal/rendering discrepancies:
1. **HTML vs. PDF preprint header date**: The LaTeXML HTML title block (`line 61`) lists `October 9, 2026` (matching the PDF side arXiv stamp `arXiv:2612.25152v1 [cs.AI] 9 Oct 2026`), whereas the compiled PDF title block (`Page 1`, `line 2534`) prints `December 17, 2026`.
2. **`0.1` pp Round-0 Medium accuracy discrepancy (`§4.4` vs. `§4.5 Table 4`)**: `§4.4` prose (`line 1027`) reports Round-0 Medium accuracy as **`91.3%`** (`+8.7` pp to `100%`), whereas `§4.5` prose (`line 1054`) and `Table 4` (`line 1094`) report `RSIGraph w/o Evolution` (using the un-evolved initial skill $p_0$) on Medium as **`91.2%`** (`+8.8` pp to `100%`); Hard is `79.0%` in both.
3. **PDF vector `Figure 3` `"Round 6"` label & constructed diagnostic panels (`PDF p. 11` vs. `§4.6`)**: The PDF vector graphic in `Figure 3` labels the third panel **`Round 6 / Shortest path / 19 edges / Optimal`** even though `§4.4` ran evolution only for `Rounds 0–5`, and `§4.6` prose (`line 1129`) explicitly notes that the `Round 0` (`40`-edge) and `Round 2` (`23`-edge) panels are *"constructed"* candidates while the final `19`-edge panel was returned by `DeepSeek-V4.1-Flash` from the *complete adjacency list* and verified by BFS.
4. **`NLGraph` Connectivity query-vs-graph count (`§4.1.1` vs. `Table 1`)**: `§4.1.1` (`line 811`) clarifies `Connectivity` evaluates `2,232` node-pair queries over `224` underlying graphs, while `Table 1` (`line 855`) prints `224` in the `Graphs` column (whereas `Cycle = 1,150` and `Shortest path = 380` have one query per graph).

---

## Relevance to Praxis

- **Multi-agent divide-and-conquer topology contracts**: Whenever an orchestrator decomposes a dependency graph (call graphs, repository module DAGs, network topologies, or workflow schemas) across parallel local reasoners, dropping cross-cut edges or omitting query endpoints from local interfaces silently corrupts global synthesis—while over-wide cuts trigger quadratic $O(|I_i|^2)$ synthesis blowups. Explicitly materialize $(B_i, I_i, E_{\mathrm{inter}})$ in code and penalize boundary-cut size $|E_{\mathrm{inter}}|$ during partitioning ([`../rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md)).
- **Lexicographic gating & single acceptance gate**: Ranking planner revisions lexicographically by `(accuracy, -invalid_plans, -token_cost)` prevents cheap invalid decompositions from gaming scalar cost regularizers (`arXiv:2612.19209`), and any self-modified partitioning skill $p^*$ promoted into a persistent runtime must clear `"DO: Pass every self-modification through one acceptance gate"` in [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md).
- **Related Artifacts**:
  - **Rules**: [`../rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md), [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md), [`../rules/skill-system-design.md`](../rules/skill-system-design.md)
  - **Skills**: [`topology-warmup-decentralized-routing`](../skills/topology-warmup-decentralized-routing/SKILL.md) (`arXiv:2611.15521`), [`typed-operator-ir-multi-agent-orchestration`](../skills/typed-operator-ir-multi-agent-orchestration/SKILL.md) (`arXiv:2612.23566`), [`single-backbone-mdl-and-semantic-harness-verification`](../skills/single-backbone-mdl-and-semantic-harness-verification/SKILL.md) (`arXiv:2612.19209`)
