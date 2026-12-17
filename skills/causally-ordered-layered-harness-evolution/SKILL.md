---
name: causally-ordered-layered-harness-evolution
description: >
  Evolve tool-using search, RAG, and deep-research agent harnesses around frozen
  models by separating three immutable zero-cache evaluation layers from four
  causally ordered upward-evidence execution layers, diagnosing bottlenecks
  bottom-up from judge-independent behavioral telemetry, filtering transient
  infrastructure faults with a three-state gate, and escalating stalled prompt
  layers to executable verification loops. Use when optimizing multi-step
  retrieval, synthesis, or open-web agent scaffolds under non-stationary tools
  or LLM-as-judge variance without modifying model weights.
---

> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

# Causally Ordered Layered Harness Evolution

When a deep-research, enterprise-RAG, or multi-hop search agent operates over external APIs or the live web, flat prompt/code self-modification loops fail for two coupled reasons: **evaluation drift** (transient HTTP timeouts, rate limits, cached answers, or judge revisions masquerading as harness regressions or improvements) and **top-down misattribution** (rewriting final report-planning prompts when upstream retrieval extracts noisy boilerplate or context compaction discards URL provenance).

This procedure (`SearchEvo`, `arXiv:2612.15230`) isolates **three immutable Locked Evaluation Layers** from **four Evolvable Execution Layers** ordered along the upward flow of evidence ($L_4 \to L_3 \to L_2 \to L_1$), diagnoses bottlenecks bottom-up from judge-independent behavioral telemetry on a `~25%` practice split, separates external infrastructure missingness (`Invalidate`) from true candidate regressions (`Reject`), and escalates stalled prompt edits into executable $L_2$ multi-pass verification loops before passing retained candidates through the frozen deployment acceptance gate.

## When to Use

- Optimizing an open-web research, enterprise-search, multi-hop QA, or long-horizon report-generation harness around a frozen open-weight (`9B–552B`) or frontier API model.
- Diagnosing why single-edit prompt tweaks (`length floors`, `tighter call budgets`, `anti-repeat prompt rules`, `prompt compression`) regress factuality or stall on plateaued scores.
- Preventing non-stationary external APIs, webpage extraction failures, or context compaction from polluting iterative harness evolution.
- Transferring an evolved evidence-acquisition and synthesis harness zero-shot to adjacent domain benchmarks or weaker/stronger model backbones.

Do **not** use this procedure to edit evaluation rubrics, gateway caches, or sandbox network permissions, and do **not** treat practice-split (`D_evo`) improvements as deployment-ready without passing `"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../../rules/recursive-improvement.md).

## Why It Works

Across three strictly frozen model scales (`DeepSeek-V4.1-Flash-1017` `552B` MoE, `Qwen3.8-27B`, and `Qwen3.5-9B`, `249K` context with `180K` compaction), `4` benchmarks (`DRACO` `25` practice / `75` blind test; zero-shot OOD `ResearchRubrics` `101` tasks; `BrowseComp100` `23` practice / `77` blind test; and `WideSearch` `200` bilingual tabular tasks), and `6` external agent harnesses (`Codex`, `Claude Code`, `Pi`, `DSH`, `Agents-A1`, and `MiroFlow 1.7`), `SearchEvo` (`4` accepted steps `S0 -> S4`) won **all `18/18` backbone × benchmark cells** (`arXiv:2612.15230`, `Table 1`, `Figures 1, 4–7`):

- **Monotonic blind-test & zero-shot OOD scaling across `9B–552B`**: Over `S0 -> S1 -> S2 -> S3 -> S4`, `DRACO` `75`-task blind-test rubric scores rose monotonically on `DeepSeek-V4.1-Flash-1017` (**`66.2 -> 71.1 -> 74.9 -> 75.8 -> 77.2`**, `+11.0` pts; `77.69` Overall, `+5.55` over `DSH`), `Qwen3.8-27B` (**`61.1 -> 65.7 -> 69.0 -> 72.3 -> 72.7`**, `+11.6` pts; `74.12` Overall), and `Qwen3.5-9B` (**`37.2 -> 40.7 -> 45.7 -> 47.3 -> 53.1`**, `+15.9` pts; `52.85` Overall, `+11.19` Held-Out / `+10.09` Overall over `DSH`). Zero-shot transfer from `DRACO` practice to OOD `ResearchRubrics` (`76`-task blind split) likewise rose monotonically (`62.2 -> 74.8` [`+12.6`], `59.0 -> 70.7` [`+11.7`], and `39.0 -> 54.9` [`+15.9`]). Notably, **`Qwen3.8-27B + SearchEvo` (`74.12` DRACO / `70.51` ResearchRubrics) outperformed every external harness running the `552B` `DeepSeek-V4.1-Flash-1017` backbone** (`<= 72.14` DRACO, `<= 68.29` ResearchRubrics), while lifting `27B` `BrowseComp100` by **`+16.89` Held-Out / `+17.00` Overall pp** (`74.03% / 73.00%` vs. `Claude Code` `57.14% / 56.00%`) and `WideSearch` by **`+6.61` pp** (`76.50%` vs. `Codex` `69.89%`). Under uncapped evolution (`Figure 1b`), `DeepSeek-V4.1-Flash-1017` reached **`82.4` on `ResearchRubrics`** (`Opus 5` judge, vs. `LongCat 2.5` `81.0`, `GPT-5.6` `74.2`, `Opus 5` `72.9`), **`86.4` on `DRACO`**, **`88.3%` on full `1,266`-question `BrowseComp`**, and **`81.7%` zero-shot (`82.50%` evolved) on `WideSearch`**.
- **Simultaneous quality gain and `51%–57%` cost reduction**: Batched goal-guided $L_4$ extraction, $L_3$ URL-provenance ledgers, and $L_2$ pre-draft sufficiency checks cut main-agent tool calls by **`2.4x–6.1x` on `DeepSeek` and up to `6.9x` on `Qwen3.5-9B`**, raised batched operations per call from `1.0` to `2.7–3.5`, cut duplicate URL fetches by **`84%–88%`** on `DeepSeek` (`DRACO` `21.8% -> 2.7%`, `ResearchRubrics` `15.2% -> 2.2%`, `WideSearch` `15.4% -> 2.5%`), lifted the share of fetched pages actually cited by **`2.0x–2.8x` on `DeepSeek`** (`21.4% -> 59.1%` DRACO) and **`3.6x–8.1x` on `27B`** (`4.7% -> 37.9%` ResearchRubrics), reduced context compactions per task from `> 1` to `< 0.3`, and lowered per-task API spend by **`57%` on `WideSearch` (`$0.464 -> $0.198`)** and **`51%` main-model spend on `DRACO` (`$0.493 -> $0.24`, `$0.481` total upper bound including the extractor)**.
- **Minimal-seed failure rejection & stall escalation**: Evolving from an `11`-line minimal seed on `Qwen3.5-9B` (`S0 = 48.05`), the loop accepted $L_4$ goal-guided webpage extraction (`S1 = 50.31`, `+10.7` CITE), $L_3$ URL-linked verbatim fact ledgers (`S2 = 54.94`, `+6.7` FACT), and $L_1$ synthesis planning (`S4 = 56.11`), rejected `4` intuitive prompt tweaks (`25,000`-char length floor `S3 = 53.58`; tighter call budget `S5 = 52.6`; anti-repeat rules `S6 = 56.1` where `+14.0` CITE canceled `-6.4` PRES; prompt compression `S7 = 52.8`), and on `3` consecutive prompt-layer rejections escalated to an executable $L_2$ two-pass draft-and-targeted-verification loop (`S8 = 57.70`, `+9.65` practice, `+8.73` blind DRACO-75, `+4.29` zero-shot ResearchRubrics-101).

## Procedure

### Step 1: Lock the Three-Layer Evaluation Floor and Split Practice from Blind Test

Before generating any candidate harness edit, enforce a strict read-only boundary around three evaluation components (`E` locked across all iterations):

1. **Execution Sandbox (`Locked Layer 1`)**: Block direct outbound internet/database sockets from the agent container so every external retrieval call must traverse the instrumented gateway, and bound per-task wall-clock timeouts.
2. **Zero-Cache Anti-Leakage Tool Gateway (`Locked Layer 2`)**: Disable cross-run response caching (so candidates cannot inherit lucky cached snippets), block benchmark/answer-leakage domains, and record structured upstream HTTP/provider error telemetry separately from agent-authored query errors.
3. **Version-Pinned Zero-Imputing Judge (`Locked Layer 3`)**: Pin the exact judge model version, prompt template, decoding parameters, and `[0, 100]` or exact-match rubric, and impute **`0` (never drop from the denominator)** for missing, empty, malformed, or timed-out outputs so selective task abandonment cannot inflate survival averages.

Partition tasks into a small **`~25%` evolution practice split (`D_evo`)** and a **`~75%` zero-leak blind test split (`D_test`)** (plus an untouched cross-benchmark OOD suite when available). Never expose `D_test` prompts, traces, or scores to the diagnostic or proposal steps.

### Step 2: Factor the Editable Harness into Four Upward-Evidence Execution Layers

Organize all mutable harness code and prompts into four explicitly separated interfaces ordered by how raw observations flow upward into final answers:

- **`L_4` — Retrieval Tools (Evidence Acquisition)**: Search and document-fetch schemas, batching support (multi-query search, multi-URL extraction), sub-query/goal-guided boilerplate stripping, and structured error/truncation payloads.
- **`L_3` — Evidence Memory (Retention & Provenance)**: Working-memory schema, URL-to-verbatim-claim fact ledgers, duplicate-URL suppression registries, and compaction-preservation hooks ensuring source provenance survives context window resets.
- **`L_2` — Loop Control (Stopping, Budgeting & Verification)**: Executable orchestration logic governing search-before-draft gates, adaptive budget pacing, loop/stagnation detection, pre-draft evidence sufficiency checks, and multi-pass draft-then-verify control flow.
- **`L_1` — Research Planning (Decomposition & Synthesis)**: High-level query decomposition prompts, conflict-reconciliation rules, citation discipline, and report organization guidelines.

### Step 3: Diagnose Bottlenecks Bottom-Up (`L_4 -> L_1`) from Judge-Independent Telemetry

On each round $t$, extract a judge-independent behavioral profile $\phi(\mathcal{T}_t^*)$ from incumbent `D_evo` trajectories—measuring tool-call volume, batching ratio, duplicate-URL fetch share, extraction failure/truncation rate, context compaction frequency, fetched-to-cited page conversion, and premature/budget-exhausted stops—before inspecting rubric sub-dimensions (`Factuality`, `Depth`, `Presentation`, `Citation` or verifiable `Accuracy`/`Item F1`).

Attribute the active bottleneck **bottom-up along $L_4 \to L_3 \to L_2 \to L_1$**:
1. Inspect **`L_4`** first: if raw page fetches dump full HTML noise, fail silently, or force serial `1.0`-op calls, repair tool batching and goal-guided extraction before touching memory or prompts.
2. Inspect **`L_3`** second: if retrieved facts and URLs disappear across `180K+` compactions or trigger `15%–22%` duplicate URL re-fetches, introduce a persistent URL-linked verbatim fact ledger reread prior to synthesis.
3. Inspect **`L_2`** third: if the agent drafts prematurely without evidence, burns its call budget on redundant loops, or leaves unverified claims in a single-pass draft, enforce executable loop guards and targeted verification passes.
4. Inspect **`L_1`** last: refine decomposition and synthesis instructions only after $L_4\text{--}L_2$ supply clean, provenance-linked, loop-controlled evidence.

Consult an append-only **Optimization Ledger (`L`)** recording every prior `(target_layer, hypothesis, diff_summary, behavioral_delta, score_delta, decision)` tuple so refuted mechanisms are never re-proposed.

### Step 4: Propose Single-Layer General Edits and Escalate Stalled Prompt Layers to `L_2` Code

Generate a candidate harness $H'_t$ targeting **one** diagnosed layer at a time so credit assignment remains unambiguous:

- **Enforce task generality and pre-register expected shifts**: Strip benchmark-specific entity literals, domain hints, or hardcoded output lengths (`25,000`-char floors induce unsupported filler and regress factuality). Require every proposal to pre-register both its expected behavioral telemetry shift (e.g., *"duplicate URL fetch rate drops by >= 50%"*) and target sub-metric shift without degrading orthogonal dimensions (`Presentation` vs. `Citation`).
- **Escalate prompt-layer stalls (`c_stall >= tau_stall`) to executable `L_2` control flow**: Maintain a consecutive rejection counter `c_stall` (`tau_stall = 3`) over prompt-centric edits on $L_1$ and $L_3$. Once `c_stall` reaches `tau_stall`, freeze prompt-only rewrites and escalate to **executable `L_2` multi-pass control flow**—for example, generating a Stage-1 draft from the $L_3$ fact ledger, running a programmatic/targeted gap audit issuing `3–6` verification searches for uncited or contested claims, and retaining the Stage-1 draft automatically if the Stage-2 revision fails structural validation.

### Step 5: Filter Candidates via the Three-State Gate and Final Acceptance Gate

Evaluate $H'_t$ on `D_evo` under the locked evaluation floor `E` and classify the run into one of **three** states rather than a binary pass/fail:

1. **`Invalidate` (Infrastructure Missingness Filter `M`)**: If gateway telemetry flags systemic upstream provider outages, HTTP `5xx`/rate-limit storms, or sandbox daemon faults exceeding pre-set missingness bounds, mark the trial **`Invalidate`**, repair/wait on external infrastructure, and re-run without logging $H'_t$ as a failed design hypothesis in Ledger `L`. (Agent-caused syntax errors, invalid tool arguments, or normal task timeouts are **not** invalidated; they remain `0`-imputed behavioral outcomes.)
2. **`Accept` (Incumbent Advance on `D_evo`)**: Promote $H'_t$ to the next search incumbent $H_{t+1}^*$ and reset `c_stall <- 0` only when overall `D_evo` score improves over $H_t^*$, pre-registered behavioral telemetry shifts in the predicted direction, and no rubric sub-dimension suffers a compensating collapse.
3. **`Reject` (Ledger Record & Rollback)**: Otherwise revert to $H_t^*$, record the refuted mechanism and sub-metric trade-off in `L`, and increment `c_stall` if the rejected edit was prompt-only.

Before committing any evolved harness checkpoint to production or shared repositories, evaluate the final incumbent once on untouched held-out tasks, previously-correct regression anchors, and the strict zero-tolerance negative security testbed under **"DO: Pass every self-modification through one acceptance gate"** in [`recursive-improvement.md`](../../rules/recursive-improvement.md).

## Key Failure Modes & Guardrails

- **Top-down prompt patching over broken retrieval**: Rewriting $L_1$ citation or depth instructions while $L_4$ dumps raw webpage boilerplate causes citation/presentation trade-off oscillation (`+14.0` CITE canceled by `-6.4` PRES) with zero net gain. Always verify $L_4$ signal-to-noise and $L_3$ provenance retention first.
- **Hard output-length floors and tighter call-budget caps**: Mandating character floors (`>= 25,000` chars) forces hallucinated padding (`-1.36` pts), while bluntly slashing tool-call caps (`-3.50` pts) or compressing prompts (`-3.33` pts) starves complex queries. Cut cost structurally via $L_4$ multi-query/multi-URL batching and $L_3$ deduplication instead.
- **Binary rejection under live-web outages**: Treating transient search-API `502`/`429` outages as `Reject` poisons the Optimization Ledger against valid $L_4$/$L_2$ edits, while dropping agent timeouts from denominators inflates scores via selective abstention. Separate gateway-attested provider faults (`Invalidate`) from `0`-imputed agent failures.
- **Cross-run gateway caching during evolution**: Allowing a shared search/fetch cache across rounds lets later candidates read instant, pre-filtered snapshots from earlier rounds and masks real latency, dead-link, and drift behavior. Keep the evaluation gateway strictly zero-cache.

## Source & Related Artifacts

- **Primary Source**: *Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement* (`SearchEvo`, Xikai Liu et al., `arXiv:2612.15230`).
- **Related Rules**:
  - [`recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"` and `"DO: Optimize full multi-file agent harnesses via execution-driven MCTS and gate memory harness evolution across disjoint splits and readers"`
  - [`skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"` and `"DO: Decouple agent context into file ledgers to prevent runaway reasoning loops"`
  - [`agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Let agents modify their own evaluation harness"`
- **Related Skills**:
  - [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Fixed-module regularized harness evolution (`RRSI`)
  - [`online-world-model-harness-lookahead`](../online-world-model-harness-lookahead/SKILL.md) — Multi-step virtual `(behavior, score)` lookahead screening before task execution (`HarnessWorld`)
  - [`task-conditioned-model-harness-weaving`](../task-conditioned-model-harness-weaving/SKILL.md) — Task-conditioned executor routing and typed harness component composition (`HarnessWeaver`)
