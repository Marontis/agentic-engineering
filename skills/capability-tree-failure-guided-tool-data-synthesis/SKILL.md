---
name: capability-tree-failure-guided-tool-data-synthesis
description: >
  Iteratively synthesize multi-turn tool-use training trajectories without live
  executable sandboxes by diagnosing policy rollout failures into a two-tier
  domain-free Hierarchical Capability Evolution Tree (`HCET`) with lifecycle
  quota reallocation (`Active`/`Maintenance`/`Retired`) and grounding tool
  responses in a compact entity world paired with a cross-tool-verified
  observation cache (`EvoSynth`).
source: "arXiv:2612.29131"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Capability-Tree Failure-Guided Execution-Free Tool Data Synthesis

## When to Use

Use this procedure (`EvoSynth`, `arXiv:2612.29131`) when building or scaling multi-turn tool-use / Model Context Protocol (`MCP`) training corpora, synthetic benchmarks, or curriculum loops where:
- **Building and maintaining live executable sandboxes or SQLite backends across hundreds of servers is prohibitively expensive** (e.g., `535` MCP servers and `3,592` tools across `8` domains), yet unconstrained LLM tool-output simulators suffer severe multi-turn state drift (`3.5%` ground-truth answer match and `20.26` mean tool calls without shared world state vs. **`78.5%` match and `8.39` calls** with a cached entity world, at **`$0.29` per verified trajectory**).
- **Static or fixed-bucket iterative synthesis plateaus** because routine single-tool lookups are mastered early (`0.0%` Round-0 failure share on `6` base archetypes such as `Direct_attribute_lookup`) while remaining errors concentrate in specific compositional bottlenecks (`47.7%` in `Chained_cross_source_inference` and `11.4%` in `Temporal_derivation_and_alignment`).
- You want **zero-shot cross-benchmark generalization** from pure assistant-turn SFT without leaking target benchmark prompts or toolsets (`0.0%` `13`-gram prompt/answer overlap, `< 0.37` max per-task `ROUGE-L` F1 [`0.19` and `0.17` means], and `2.8%` [`84 / 3,020`] exact tool-name overlap on `MCP-Atlas`).

**Do NOT use when:**
- Your target tasks depend primarily on **long-horizon, mutative stateful application workflows** (e.g., persistent multi-app GUI/filesystem/database side effects in `Toolathlon`, where both `EvoSynth-8B` models improve `Qwen3-8B` from `0.99%` to `6.90%` by Round 1 and **plateau at `6.90%`** through Round 2): pair or switch to executable sandbox task co-evolution ([`agent-data-mutual-evolution`](../agent-data-mutual-evolution/SKILL.md), `EvoMCP`, `arXiv:2610.41479`) or execution-grounded RL ([`execution-grounded-advantage-reweighting`](../execution-grounded-advantage-reweighting/SKILL.md), `arXiv:2612.12533`) once cross-source retrieval and relational reasoning saturate.
- You lack a **stronger teacher/diagnostician LLM** (such as `DeepSeek-V4-Pro`) capable of enforcing cross-tool arithmetic/attribute consistency checks (`89.7% -> 98.0%`) and solving composed multi-hop tasks reliably.

## Core Insight

Iterative tool-data pipelines typically reweight fixed task categories over costly programmatic sandboxes, whereas unconstrained LLM world models hallucinate contradictory entity IDs and totals across turns. **`EvoSynth`** resolves both bottlenecks jointly:
1. **Two-Tier Domain-Free Hierarchical Capability Evolution Tree (`HCET`)**: Abstract tasks into relational role signatures (`roles`, `dependency`, `operation`, `decision_output`, `external_effect`, `shortcut`—stripping all domain nouns and spatial/temporal/infra medium terms so every node makes literal sense over plain relational tables). After each evaluation round, map failed trajectories (`Exact`, `TooBroad`, `Missing`) onto `HCET`, split recurring `TooBroad` clusters into child sub-capabilities (`<base>__<sub_capability>`), retire `0`-failure nodes (`0%` new quota while preserving all prior verified traces in historical reservoir $\mathcal{H}^{(r)}$), and cap per-node quota at $c_{\max} = 0.35$.
2. **Cache-Backed Entity-World Simulator ($W_0 + \mathcal{L}$)**: Ground each episode in a compact `<= 8`-entity typed world $W_0$ inferred solely from sampled tool schemas, freeze every verified `(server, tool, arguments)` response in an exact-match episode cache $\mathcal{L}$, and repair cache-miss responses up to `3` times against `4` cross-tool consistency rules (`99.0%` total rollout step consistency).

| Model / Ablation (`128K` Eval Context, `3`-Run Mean) | `MCP-Universe` Avg. Acc | `MCP-Atlas` `Pass@75` | `Claw-Eval` Avg. Score | `Toolathlon` Avg. Acc | Key Comparison (`Tables 1–2`, `Figures 4–7`) |
|:---|:---:|:---:|:---:|:---:|:---|
| **`Qwen3-8B` (Base Backbone)** | `9.80%` | `14.60%` | `38.36%` | `0.99%` | Starting policy (`32K -> 128K` YaRN $\times 4$ SFT target) |
| **Best `8B–14B` Prior Baselines (`Table 1`)** | `28.10%` (`AgentWorld-8B`) | `21.90%` (`EnvScaler-8B`) | `43.19%` (`EnvFactory` / `AgentWorld`) | `3.70%` (`EnvScaler-8B`) | Also beats `AWM-8B/14B` (`15.69%/20.91%` Univ.) & `EnvACE-8B` (`13.07%` Univ., `16.06%` Atlas) |
| **`EvoSynth-8B (Univ.)` (`Round 0 -> 1 -> 2`)** | **`29.41 -> 33.99 -> 36.60%`** (`+26.80`) | `29.31 -> 32.12 -> 34.31%` (OOD) | **`51.54 -> 53.80 -> 55.60%`** (`+17.24` OOD) | **`6.90 -> 6.90 -> 6.90%`** (`+5.91` OOD) | Matches `Nemotron-3-Super` (`36.60%` Univ.), beats it on `Claw-Eval` (`53.80%`), beats `GPT-OSS-120B` (`32.13% / 34.31% / 49.25% / 6.90%`) |
| **`EvoSynth-8B (Atlas)` (`Round 0 -> 1 -> 2`)** | `27.81 -> 28.10 -> 29.41%` (OOD) | **`33.95 -> 40.88 -> 48.91%`** (`+34.31`) | `49.25 -> 51.36 -> 53.80%` (OOD) | `5.82 -> 6.90 -> 6.90%` (OOD) | Beats `Qwen3-235B-A22B` on `3/4` suites (`22.22% / 33.58% / 46.93%`, vs. `9.26%` `Toolathlon`) |
| **Round-1 `HCET` Ablations (`Fig. 4b`, Atlas-targeted)** | — | `34.68%` (`w/o HCET`) / `35.77%` (`w/o Growth`) / `37.60%` (`w/o Lifecycle`) vs. **`40.88%` (`Full`)** | `50.24%` / `51.08%` / `50.76%` vs. **`51.36%`** | — | Vs. `Round-0` (`33.95%` Atlas, `49.25%` Claw-Eval): diagnostic guidance, node splitting, and lifecycle quotas each add distinct lift |
| **World State ($W_0, \mathcal{L}$) Ablation (`Fig. 4a`, `Fig. 7`)** | — | — | — | — | Validity **`85.8%` vs. `52.5%`**, GT match **`78.5%` vs. `3.5%`** (`58.3% -> 66.4% -> 81.0% -> 93.1%` across `0%` to `>70%` cache hits), calls **`8.39` vs. `20.26`** |

*(Manuscript verification note: `LaTeXML` HTML [`54,853` chars] omits all `8` verbatim prompt templates in `Appendices A.4.1–A.4.8`, which appear in full in the `30`-page PDF [`pp. 19–30`, `74,803` chars], alongside exact vector-plot labels in `Figs. 3–7` [`Finance 18.3%`..`Travel 7.0%` MCP shares; `13 Exact, 29 TooBroad` Round-0 `Chained_cross_source_inference` counts; per-domain `1st-pass -> post-repair` consistency]. Also note a minor arithmetic slip in `§4.3` prose [`HTML line 295` / `PDF p. 11`], which writes `"+4.25 on Claw-Eval"` for `EvoSynth-8B (Atlas)` whereas `Table 2` reports `49.25 -> 51.36 -> 53.80`, an exact `+4.55`-point gain.)*

## Step-by-Step Procedure

### Step 1: Induce Domain-Free Base Capability Archetypes (`r = 0`)

1. **Abstract target tasks into relational role signatures (`Appendix A.4.1`)**: Decompose independent task parts and rewrite every object as a functional role (`R1, R2, ...`: given input, candidate set, condition, evidence source, reasoning product—never external tools or domain nouns), outputting `{roles, dependency, operation, decision_output, external_effect, shortcut}`.
2. **Cluster signatures into `HCET` Base Nodes $\mathcal{V}_{\mathrm{base}}^{(0)}$ (`Appendix A.4.2`)**: Group parts that share the same evidence `dependency` and essential `operation` (supported by `>= 2` signatures, covering every part ID once). Assign each base node $v$ a `snake_case` name, a `1–2` sentence role-level `archetype_desc`, a `1`-sentence `verify` rule $\psi_v$ constructed so the `shortcut` fails it, and lifecycle state `Active`.
3. **Synthesize the uniform Round-0 corpus $\mathcal{D}^{(0)}$**: Sample base nodes via inverse coverage frequency $P^{(0)}(v) \propto m_v(1 + c_v)^{-\alpha_v}$ ($\alpha_v = 3, m_v = 1$, uniform at start; `5,000` verified trajectories in `EvoSynth`) using Steps 3–4, and train $\pi_\theta^{(0)}$.

### Step 2: Diagnose Rollout Failures and Evolve Two-Tier `HCET` (`r >= 0`)

After evaluating $\pi_\theta^{(r)}$ on target tasks (using **only failed trajectories $\tau \in \mathcal{F}^{(r)}$ without reference answers**):
1. **Extract structured failure diagnoses (`Appendix A.4.3`)**: For each failed trajectory $\tau$, identify `first_error_turn`, `failure_stage` $\in$ `{tool_routing, argument_grounding, incomplete_exploration, state_recovery, computation_and_synthesis}`, and the first matching objective `blind_signal`:
   - `constraint_omission`: a prompt requirement is never checked via tool or calculation;
   - `tool_anomaly`: unretried tool error, invented content after empty return, or ungrounded ID argument;
   - `premature_stop`: an available tool could verify/complete missing info, yet the agent stopped early;
   - `synthesis_error`: tool observations are correct, but final filtering/calculation contradicts them.
   Map $\tau$ to $\hat{u} \in \mathcal{V}^{(r)} \cup \{\varnothing\}$ with fit $y \in \{\text{\textsc{Exact}}, \text{\textsc{TooBroad}}, \text{\textsc{Missing}}\}$, and state `structural_gap` and `missing_verify_rule` in **strictly medium-free relational terms** (passing the *plain relational table self-check*: zero spatial, temporal, or webhook/endpoint nouns).
2. **Branch `TooBroad` clusters and add `Missing` root dimensions (`Appendices A.3, A.4.4–A.4.5`)**:
   - Build intervention set $\mathcal{I}$ of base archetypes $u$ that trigger child branching, or satisfy $F_u \ge 2$ with either $F_u / N_{\mathrm{diag}} \ge 1 / N_{\mathrm{active}}$ or top-`3` rank by $F_u$ ($M_u = F_u / \sum_{u' \in \mathcal{I}} F_{u'}$).
   - Specialize recurring `TooBroad` clusters under $u$ into `1..max_variants` domain-free child nodes `<base>__<sub_capability>` (`<= 350`-char `archetype_desc`, `<= 450`-char semicolon-separated `verify`, `world_init_hint`), capping tree depth at **two tiers**.
   - Add $K > 0$ new root base nodes from `Missing` clusters **only when `Missing` accounts for `>= 15%` of failures and `>= 2` cases** (scaling existing weights by `0.9` and splitting `0.1` evenly across new root nodes; e.g., `7` `Missing` [`8.0%`] in `Fig. 5` stayed below threshold and received `0%` quota).
3. **Update lifecycle states and compute clipped integer quotas $\mathcal{Q}^{(r+1)}$ (`Appendix A.3`)**:
   - Mark base nodes outside $\mathcal{I}$ (`0` failures) as `Retired` (`0` quota); move base nodes in $\mathcal{I}$ with children to `Maintenance`. If teacher pass rate on $u$ lies in `[0.65, 0.80]`, children share `1.0 M_u` (`0` to base); otherwise base keeps `0.3 M_u` and children share `0.7 M_u`.
   - Start new children as `Active`; transition a child to `Maintenance` (`0.7x` weight multiplier) once its parent's failure share drops `>= 30%` from baseline or $< 1 / N_{\mathrm{active}}$, and to `Retired` (`0` quota) once its errors vanish.
   - Renormalize, **iteratively clip any node exceeding $c_{\max} = 0.35$** (redistributing excess mass evenly across uncapped nodes), and convert to integer quotas summing to $B = \beta |\mathcal{D}^{(0)}|$ ($\beta = 0.25$, `1,250` trajectories/round) via `LargestRemainder(B p_v)`.

### Step 3: Construct Compact Entity Worlds ($W_0$) and Cache-Verified Tasks ($\mathcal{L}$)

For each target node $v$ with remaining deficit $D_v = \max(0, Q_v^{(r+1)} - S_v)$, size candidate batches via pseudo-count smoothing $\widehat{y}_v = (S_v + \kappa y_v^{\mathrm{prior}}) / (E_v + \kappa)$ ($\kappa = 10$), $R_v = \max(D_v, \lceil 1.15 D_v / \max(\widehat{y}_v, 0.25) \rceil)$:
1. **Two-level coverage-decayed server sampling (`Appendix A.3`)**: Sample domain $d$ with $w_d = \sqrt{T_d} / (1 + n_d)^\alpha$ ($\alpha = 1$) and anchor server $s$ (plus companion servers without replacement) with $w_s = (\sqrt{|\mathcal{T}_s|} G_s / (1 + n_s^{\mathrm{pend}})^\alpha) h_{v,s} \eta_s$, penalizing stalled servers via $\eta_s = 0.1$ and tracking pending concurrent worker reservations $n_s^{\mathrm{pend}}$. Expose **all tools from the selected domain** rather than subsampling individual tools.
2. **Build a `<= 8`-entity initial world $W_0$ (`Appendix A.4.6`)**: Conditioned only on `(persona, archetype, tool_info)`, generate a `>= 40`-char `system_summary` and `1..8` typed entities `{id, type, attributes}` containing candidate records that partially pass/fail rules or span multiple views so $v$'s relational structure has real backing data.
3. **Explore $W_0$, enforce 4-rule cross-tool consistency, and check anti-leakage (`Appendices A.4.7–A.4.8`)**:
   - Have the `World Explorer` investigate from a seed entity across **`>= min_calls` distinct successful tool calls**.
   - Key the observation cache $\mathcal{L}$ by normalized `(server, tool, arguments)`. On every new call sharing an entity or argument with frozen entries (`80.9%` of cache-miss calls), verify `JSON` schema plus **four domain-agnostic rules**: (1) *direct attribute identity*, (2) *derived arithmetic, ratio & count identities* (`> 0.5%` continuous relative difference or any exact-count mismatch is a conflict), (3) *summary & detail/series alignment*, and (4) *distinct-scope non-conflation*. Repair failed responses up to **`3` times** with exact conflict feedback before freezing in $\mathcal{L}$ (`89.7% -> 98.0%` consistency).
   - Compose `(Q, A^*, E^*)` citing only load-bearing successful calls, **verifying that zero evidence values leak into `Q`** and `A^*` states only the requested result.

### Step 4: Run Cache-Assisted Rollouts, Mix Historical Reservoir, and Gate Promotion

1. **Cache-assisted teacher rollout & triple-filter admission (`§3.4`)**: Roll out a `Task Solver` teacher against the `World Simulator` (returning exact hits from $\mathcal{L}$ on `83.5%` of trajectories and running $W_0 + \mathcal{L}$ simulation + `4`-rule verification on cache misses). Admit $\tau$ into $\Delta\mathcal{D}^{(r+1)}$ **iff** all tool calls succeed, node rule $\psi_v$ holds, and $\hat{A}$ matches $A^*$.
2. **Retain full historical reservoir $\mathcal{H}^{(r)}$ and mask non-assistant turns**: Form $\mathcal{D}_{\text{train}}^{(r+1)} = \Delta\mathcal{D}^{(r+1)} \cup \mathcal{H}^{(r)}$ ($\mathcal{H}^{(0)} = \mathcal{D}^{(0)}$, preventing catastrophic forgetting of `Retired` nodes) and fine-tune from the base checkpoint with SFT loss computed **strictly on assistant turns** (masking user prompts and simulated tool observations).
3. **Gate round-over-round checkpoint promotion**: Before promoting $\pi_\theta^{(r+1)}$ or persisting `HCET` quota updates, pass the candidate checkpoint through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) on held-out validation tasks alongside `13`-gram / `ROUGE-L` benchmark decontamination checks.

## Environment Caveats

- **Synthesis token economics rely heavily on prefix caching (`Table 3`)**: A full synthesized trajectory averages `718.6K` input tokens (`412.6K` task synthesis at `92.1%` cache hit + `306.0K` rollout at `73.5%` cache hit: `111.7K` `Task Solver` [`93.2%`], `186.7K` `World Simulator` [`64.6%`], `7.6K` `Result Judger` [`0.0%`]) and `85.9K` output tokens. Achieving **`$0.29`/trajectory** (`$0.17` synthesis + `$0.12` rollout at `$0.67/M` uncached, `$0.07/M` cached, `$2.01/M` output) depends on **`84.1%` overall prefix-cache reuse** (`113.9K` uncached input tokens); preserve byte-identical system/tool prefixes across exploration and rollout calls ([`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md)).
- **Long-context training footprint (`Appendix A.1.1`)**: Multi-hop MCP trajectories span up to `60K+` tokens (`Fig. 3d`); `EvoSynth` trains `Qwen3-8B` at `131,072` max sequence length (`YaRN` scale `4` from `32,768`, sequence parallelism `4`, global batch `32`, `lr = 1e-5`, `3` epochs from base checkpoint per round, `~10 h` on `8 × A100` GPUs, sequence packing disabled).

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Simulating tool responses without $W_0$ and $\mathcal{L}$** | Trajectory validity drops `85.8% -> 52.5%`, GT answer match collapses **`78.5% -> 3.5%`**, and tool calls/episode more than double (`8.39 -> 20.26`) from contradictory retries (`Fig. 4a`) | Always construct `<= 8`-entity $W_0$ first, serve exact `(server, tool, args)` hits from $\mathcal{L}$, and run `<= 3` consistency repairs on cache misses (Step 3) |
| **Domain- or medium-coupled `HCET` child descriptions** | Child nodes encode spatial/temporal/API terms (`route`, `webhook`, `schedule`), failing to pair with diverse MCP servers or overfitting target schemas | Enforce the *plain relational table self-check* in diagnosis and node-splitting prompts, stripping all domain and medium nouns (Step 2) |
| **Uniform quotas or unsplit base archetypes** | `MCP-Atlas` Round-1 `Pass@75` drops from `40.88%` to `35.77%` (`w/o Growth`) or `37.60%` (`w/o Lifecycle`) as budget leaks into mastered lookups (`Fig. 4b`) | Split high-demand `TooBroad` clusters, retire `0`-failure base nodes to `0%` new quota, and rely on $\mathcal{H}^{(r)}$ replay for retention (Steps 2 & 4) |
| **Single-node quota monopolization or premature root sprawl** | One dominant failure (`47.7%` `Chained_cross_source_inference`) starves sibling weaknesses, or noisy outliers spawn spurious root branches | Clip per-node quota at $c_{\max} = 0.35$ with iterative redistribution, and require `>= 15%` share (`>= 2` cases) before adding `Missing` root nodes (Step 2) |
| **Expecting execution-free simulation to master stateful app mutations** | `Toolathlon` accuracy lifts `0.99% -> 6.90%` then plateaus across Rounds 1–2 (`Table 2`) | Transition to real containerized/DB execution (`agent-data-mutual-evolution`) for long-horizon mutative workflows |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Anchor progressive curriculum hardening with diagnostic weakness expansion, strip rework hints from adapter tuples, and compile routine proxy trajectories deterministically"`, and `"DO: Warm-start unfamiliar tool-ecosystem RL with compositional SFT and reweight group outcome advantages multiplicatively by within-group reference rarity"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Assess agentic data along Accuracy, Complexity, and Diversity"` and `"DO: Maintain byte-identical prefix ordering for static skills and tools"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Failure-diagnosed curriculum quota reallocation, historical replay reservoirs, and held-out acceptance gates
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Domain-agnostic relational capability abstraction and two-tier lifecycle management
- **Related Skills**:
  - [`agent-data-mutual-evolution`](../agent-data-mutual-evolution/SKILL.md) — Executable-sandbox student-failure task & trajectory co-evolution (`EvoMCP`, `arXiv:2610.41479`)
  - [`execution-grounded-advantage-reweighting`](../execution-grounded-advantage-reweighting/SKILL.md) — Compositional API synthesis & scarcity-weighted RL (`AnyTool-Agent`, `arXiv:2612.12533`)
  - [`observation-attributed-tool-data-sampling`](../observation-attributed-tool-data-sampling/SKILL.md) — Observation-attributed visual tool-data curation (`AOVO`, `arXiv:2611.28558`)
  - [`observation-dependency-step-fusion`](../observation-dependency-step-fusion/SKILL.md) — Prompt-level eager-ready step fusion over tool observation dependencies (`ODFuse`, `arXiv:2612.28010`)
  - [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) — Preserving high prefix-cache hit rates (`84.1%`) across multi-turn synthesis pipelines (`ContextPipe`, `arXiv:2609.00749`)
- **Research Briefs**:
  - [`../../research-briefs/auraworld-self-evolving-code-to-world-harness.md`](../../research-briefs/auraworld-self-evolving-code-to-world-harness.md) — Why curriculum hardening degrades quality without diagnostic failure targeting (`arXiv:2612.26709`)
  - [`../../research-briefs/agentic-data-quality-framework.md`](../../research-briefs/agentic-data-quality-framework.md) — Accuracy, Complexity, and Diversity (`ACE`) criteria for synthetic agent trajectories (`arXiv:2608.27260`)

## Sources

- Zhou, Y., Wang, W., Hu, R., Du, Y., Lu, Y., Fan, L., & Chen, S. (2026). *EvoSynth: Self-Evolving Data Synthesis for Tool-Use Agents via Capability Diagnosis*. `arXiv:2612.29131` (`src:2612-29131v1`). Code: `https://github.com/justLittleWhite/EvoSynth`.
