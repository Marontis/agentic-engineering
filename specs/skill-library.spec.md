# Skill Library Specification Template

> Fill in this template when designing a skill memory system for LLM agents.
> Each section surfaces research-backed decision points for skill authoring,
> storage, retrieval, and selection.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## 1. Scope & Purpose

### What kind of agent will use this skill library?

- [ ] Coding agent (code generation, debugging, tooling)
- [ ] Productivity agent (office workflows, automation)
- [ ] Research agent (paper analysis, data science)
- [ ] General-purpose assistant
- [ ] Other: ___

### What is the expected library size?

- [ ] Small (< 10 skills) — top-k retrieval is sufficient
- [ ] Medium (10–100 skills) — need set-level selection
- [ ] Large (100–1000 skills) — need retrieval pre-filter + set-level selection
- [ ] Ecosystem-scale (1000+ skills) — need registry, routing, and selection pipeline

### What is the context budget?

- Total context window: ___ tokens
- Reserved for system prompt: ___ tokens
- Reserved for task input: ___ tokens
- Reserved for agent reasoning: ___ tokens
- **Available for skills**: ___ tokens

> **Research note**: the residual token budget after system prompt, task
> input, and reasoning space is the hard constraint for skill selection.
> Every skill token has a measurable cost (κ). (arXiv:2608.19993)

---

## 2. Skill Authoring

### Skill induction level:

- [ ] **Subtask-level** (recommended) — one skill per reusable procedure
- [ ] Task-level — one skill per completed workflow
- [ ] Rule-level — one skill per learned constraint
- [ ] Step-level — one skill per individual action

> **Evidence**: task-level skills harm performance by 1.2–4.1 pts.
> Subtask-level skills improve by 0.5–1.9 pts. Validated across 11 models
> and 3 benchmarks. (arXiv:2608.20274)

### Skill format:

- [ ] **Text** (recommended) — natural-language workflow notes with caveats
- [ ] Code — Python functions with parameterized values
- [ ] Hybrid — text description with illustrative code snippets

> **Evidence**: text skills transfer better than code skills at both
> induction levels, on every benchmark, at every difficulty stratum.
> (arXiv:2608.20274)

### Skill structure:

Each skill should contain:

- [ ] **Description** (1-2 sentences) — used for retrieval matching
- [ ] **When to use** — decision criteria for when this skill applies
- [ ] **Procedure** — the step-by-step workflow
- [ ] **Environment caveats** — where the procedure differs across contexts
- [ ] **Failure modes** — what goes wrong when applied incorrectly
- [ ] **Cross-references** — links to related skills

### Authoring checklist (apply to every new skill):

- [ ] Does this skill describe ONE reusable procedure?
- [ ] Could this procedure appear in 3+ different project types?
- [ ] Is the body written as natural language, not executable code?
- [ ] Does it explain WHEN and WHY, not just HOW?
- [ ] Does it note failure modes?

> **Source**: skill-design-methodology skill (arXiv:2608.20274)

---

## 3. Skill Storage

### Storage backend:

- [ ] Flat files (SKILL.md in directories) — simplest, works with version control
- [ ] Database (SQLite/PostgreSQL with vector column)
- [ ] Vector store (Pinecone, Weaviate, Chroma)
- [ ] Knowledge graph (Praxis-style with semantic edges)

### Metadata per skill:

- [ ] Name/ID
- [ ] Description (embedding target)
- [ ] Source reference (paper, codebase, experience)
- [ ] Creation date
- [ ] Last validated date
- [ ] Utility score (specificity × abstractness)
- [ ] Token length (for budget planning)
- [ ] Category/tags
- [ ] Cross-references to related skills
- [ ] Origin policy-key scope $C(a) = (r, p, \mathrm{ext}_d)$ minted by the harness from authenticated recipient role, declared purpose, and consent state (`arXiv:2612.07857`)

### Deduplication strategy:

- [ ] Embedding similarity threshold (merge if cosine > ___)
- [ ] Manual review for near-duplicates
- [ ] Automated pruning of low-utility skills (utility < ___)

---

## 4. Skill Retrieval

### Retrieval method:

- [ ] Embedding similarity (dense retrieval)
- [ ] BM25 (keyword matching)
- [ ] Hybrid (dense + sparse)
- [ ] Bidirectional sparse topic-basin attractor + dense chunk fusion (`Nomi-Mem`, `arXiv:2612.06375`: $T = 3$ spectrally inhibited $\kappa_0(q) > \lambda_{\max}(\mathbf{B}(q))$ semantic+associative settling, stop-gradient dense-to-sparse KL feedback, and `softplus` adaptive gating; [`sparse-dense-attractor-memory-retrieval`](../skills/sparse-dense-attractor-memory-retrieval/SKILL.md))
- [ ] LLM-based routing (model selects by description)
- [ ] Graph traversal (follow semantic edges)

### Retrieval scope:

- [ ] Query with task description
- [ ] Query at each subtask/step
- [ ] Query with task description + current context
- [ ] Progressive disclosure (names first, load body on request)

### Top-k setting:

- [ ] Fixed k = ___
- [ ] **Dynamic k based on token budget** (recommended)
- [ ] Return all above similarity threshold

> **Pitfall**: fixed top-k ignores skill length. A budget-aware selector
> should consider token cost, not just relevance rank. (arXiv:2608.19993)

---

## 5. Skill Selection (Runtime)

### Selection method:

For libraries with < 10 skills:
- [ ] Top-k by relevance (acceptable for small libraries)

For libraries with 10+ overlapping skills:
- [ ] **BPS algorithm** (recommended — provably optimal)
- [ ] Density greedy (45% optimal, simpler to implement)
- [ ] MMR (diversity-aware, 7.5% optimal)
- [ ] LLM self-selection (executor picks, 0.52 success vs 0.73 for BPS)

> **Evidence**: BPS reaches 0.73 task success vs 0.20–0.52 for baselines,
> on 28% fewer tokens. (arXiv:2608.19993)

### Capability modeling:

If using BPS or capability-aware selection:

- [ ] Number of capability dimensions (d): ___ (default: 8–16 to learn)
- [ ] Encoder type:
  - [ ] Lookup tables (281 params, requires fixed task/skill sets)
  - [ ] **Neural encoder** (projects text embeddings into capability space)
- [ ] Response function: h(x) = 1 − e^(−x) (recommended default)
- [ ] Training data: (query, skill_set, pass/fail) records from execution

### Token budget allocation:

- [ ] Hard budget B = ___ tokens for skill documents
- [ ] Context penalty coefficient κ = ___ (fit from execution data)
- [ ] Selection objective: max_{S: ℓ(S) ≤ B}  [G(S) − κ·ℓ(S)]

---

## 6. Skill Library Health

### Pre-deployment audit:

Run the skill utility score against your task corpus:

- [ ] Compute specificity × abstractness for each skill
- [ ] Flag skills with utility < 0.15
- [ ] Identify skills with high specificity / low abstractness (too narrow)
- [ ] Identify skills with low specificity / high abstractness (too vague)

### Ongoing monitoring:

- [ ] Track transfer density: what share of skill transfers actually happen
- [ ] Track retrieval hit rate: are skills being found when needed?
- [ ] Track execution lift: do tasks with skills outperform tasks without?
- [ ] Review low-reuse skills for revision or removal
- [ ] Schedule: audit every ___ (weeks/months)

### Scaling triggers:

| Library Size | Action |
|:-------------|:-------|
| Reaching 50+ skills | Add retrieval pre-filter before selection |
| Reaching 100+ skills | Implement capability modeling and BPS |
| Transfer density declining | Audit for redundancy and low-utility skills |
| New domain added | Create domain-specific retrieval indexes |

---

## 7. Knowledge Persistence

> **Research note**: separating persistent knowledge from executable skills
> adds +15.0pp average performance. The knowledge layer survives skill
> rollbacks and compounds across iterations. (arXiv:2608.27454)

### Does your skill system persist knowledge across rollbacks?

- [ ] **Yes** (recommended for iterative skill evolution) — maintain a
  knowledge layer (patterns, root-cause analyses, evolution logs) that
  persists even when skills are rolled back
- [ ] **No** — skills are the only knowledge representation; rollback
  discards everything

### If persisting knowledge:

- [ ] Knowledge layer is append-and-update, never reset
- [ ] Knowledge is NOT accessible to the executing agent (only to the
  skill proposer) — ablation shows wiki access during execution degrades
  quality by −2.8pp
- [ ] Each skill links back to the knowledge patterns that motivated it
- [ ] Every skill proposal's outcome (accepted/rejected, validation score,
  diff) is recorded in an impact tracker

### Admission gate for new or evolved skills:

Optimizer and evolution skills pick candidates; admission follows
`rules/recursive-improvement.md` "DO: Pass every self-modification
through one acceptance gate": accept a change only if it shows no
regression beyond a noise margin δ on previously-correct cases and
held-out tasks, where δ is estimated from repeated runs of the unchanged
baseline; the negative security testbed is always strict (zero
tolerance, no margin).

- [ ] δ estimated from ___ runs of the unchanged library (at least 3; fewer only if deterministic)
- [ ] Protected (previously-correct) cases and held-out tasks re-run on every admission
- [ ] Negative security testbed run on every candidate; any failure rejects it
- [ ] Provenance verified before admission (see [`skill-evolution-defense`](../skills/skill-evolution-defense/SKILL.md))

> **Source**: knowledge-compounding-loop skill (arXiv:2608.27454)

---

## 8. Pitfall Checklist

Before deploying the skill library, verify:

- [ ] Skills are at subtask level, not task level
- [ ] Skill bodies are text, not code
- [ ] Every skill has been scored for utility (specificity × abstractness)
- [ ] Selection considers set-level interactions, not just individual relevance
- [ ] Token budget is explicitly set and enforced
- [ ] Deduplication prevents near-duplicate skills from entering the library
- [ ] Monitoring is in place to detect skill degradation over time
- [ ] Admitted skills or persistent behavioral hypotheses track an online runtime violation EMA and are automatically evicted or quarantined when violations exceed threshold $\tau_{\text{evict}}$ ([`falsification-gated-memory-evolution`](../skills/falsification-gated-memory-evolution/SKILL.md), arXiv:2611.14326)
- [ ] Distilled skills or trajectory memories generated by a stronger writer model are validated on the actual reader/executor model tier before promotion, avoiding capability-mismatched guidance (arXiv:2611.14256)
- [ ] For multi-backend constructive generators, distilled skills strip concrete backend asset IDs and native serialization calls into orthogonal structural (`Layout`) vs. semantic/substitution (`Content`) skills + thin prompt recipes behind an Orchestrator-only export adapter, paired with deterministic geometry/bounds checks since text skills improve completeness (`63.8%`) without guaranteeing spatial plausibility (`46.2%` vs. `0` skills; [`sceneagent-portable-game-scene-generation`](../research-briefs/sceneagent-portable-game-scene-generation.md), arXiv:2611.17821)
- [ ] Under reference-free continual tool or workflow drift, playbook sections are bounded (`<= 4,200` chars), keyed to `Turn-0` tool/schema signatures, pinned on `Mastered` criteria ($\mathrm{Priority}_t = 0$), and gated via `Soft-HURT` + one-pass `[iff]` precondition narrowing with windowed JSONL rejection ledgers ([`regret-guided-continual-harness-evolution`](../skills/regret-guided-continual-harness-evolution/SKILL.md), arXiv:2611.23476)
- [ ] Executable state-compaction (`state`) and counterfactual world-model (`wm`) harness modules run in time/line-capped sandboxes against framework-owned graph state and quarantine automatically after $L = 3$ consecutive episode failures ([`asynchronous-system1-harness-evolution`](../skills/asynchronous-system1-harness-evolution/SKILL.md), arXiv:2611.22432)
- [ ] Shared multi-agent episodic/insight memories (`Basic` / `G-Memory`) strip uncorroborated peer side-claims not verified by tools or primary sources rather than gating writes on episode-level team answer correctness alone, retain `originating_agent_id` across distillation, and elicit Round-1 agent commitments before injecting retrieved memories ([`mimpa-insider-shared-memory-poisoning-defensive-lessons`](../research-briefs/mimpa-insider-shared-memory-poisoning-defensive-lessons.md), arXiv:2611.31307)
- [ ] For script-bearing skills (`S = (P, M)`) revised without task-specific verifiers, bundled scripts `P` stay frozen read-only (`SHA-256`-checked) while `M` is patched via `<= 4` non-overlapping substring edits grounded in AST-indexed operational contracts aligned against trace gaps—avoiding raw script dumping (`-18.89 pp` `P@1` drop) ([`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md), arXiv:2611.32480)
- [ ] Under sparse binary pass/fail evaluation, memory distillation overrides agent self-reported success with external verdicts (`50%` false-verified rate otherwise), separates silent-contradiction failures from terminal tracebacks, generalizes docstrings (`+6.3 pp`), pre-injects `solution_pattern` entries as **API names only** at Turn 0 (`+4.7 pp`), and serves `pitfall` entries **on demand** upon runtime/AST errors rather than Turn-0 pre-injection (`-8.0 pp` drop) ([`anti-leakage-sparse-feedback-memory-distillation`](../skills/anti-leakage-sparse-feedback-memory-distillation/SKILL.md), arXiv:2611.26912)
- [ ] For recurring API or database workflows with trainable open-weight adapters, workflow skills (`< 1,500` chars) or SQL helper views are co-trained with the `Solver` via a single shared-weight `Improver`+`Solver` adapter using case-balanced counterfactual gain over $\mathcal{H}_0$, dual-temperature memory replacement margin $\delta = 0.03$, and TF-IDF top-3 reference retrieval for unseen workflows—avoiding majority-agreement candidate selection on action-optional tasks ([`dual-role-model-harness-coevolution`](../skills/dual-role-model-harness-coevolution/SKILL.md), arXiv:2611.26806)
- [ ] Persistent secure-coding principle libraries (`B = (I, \mathcal{D})`) track pre-first-edit file reads to separate `unread` routing fixes (`I`) from `misapplied` / `too strict` content edits ($\mathcal{D}$), enforce explicit valid-input clauses (`v`) to prevent cross-CWE refusal overreach (`CWE-200 -> CWE-77` `-23.0 pp` `p@1`), and check target-language functional floors before cross-language reuse ([`failure-grounded-security-principle-evolution`](../skills/failure-grounded-security-principle-evolution/SKILL.md), arXiv:2611.33519)
- [ ] Cross-task repair memories (`ChipArc`) regex-strip task IDs/paths/literals, enforce strict same-task exclusion across initial and restart trails, retain non-improving attempt records (`60.7%` of cited entries), and budget memory-index prompt tokens ([`verifier-ranked-repair-cross-task-memory`](../skills/verifier-ranked-repair-cross-task-memory/SKILL.md), arXiv:2611.37679); provenance-gated memories never merge `trusted` user statements with `untrusted` external notes (`min(trust)`/`min(TTL)` downgrades cost `11–16 pp` clean completion) and attach document `source_id`s to model-written notes ([`provenance-gated-agent-memory-cost-and-lifecycle`](../research-briefs/provenance-gated-agent-memory-cost-and-lifecycle.md), arXiv:2611.36401); compacted scientific timelines maintain revisable `MERGED` / `REVISED` / `ACTIVE` tags ([`cytocoscientist-within-task-biological-rsi`](../research-briefs/cytocoscientist-within-task-biological-rsi.md), arXiv:2611.37495); and zero-code Markdown workflow specs separate run-local preferences ($C_{\mathrm{taste}}$) from audited systemic edits ($C_{\mathrm{sys}}$) ([`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md), arXiv:2611.35783)
- [ ] Amortized KV-cache compaction of trusted procedural `SKILL.md` prompts (`Anchor`) keeps low-weight document-reconstruction anchoring ($\mu = 0.2$, $\alpha = 3$ identifier upweighting, `NoPE` hidden-state pooling) active during Stage-2 forward-KL distillation, pairs compacted procedural prefixes with verbatim API schemas (`12.6%` tokens lifting `Call-F1` `0.497 -> 0.565`), and avoids compacting code-dense software skills (`-0.049` to `-0.321` `SWE-Skills-Bench` drop; [`anchor-procedural-skill-kv-compaction-and-domainbench`](../research-briefs/anchor-procedural-skill-kv-compaction-and-domainbench.md), arXiv:2612.02283)
- [ ] Correction-distilled skill libraries (`SC2SE`) enforce itemwise solver-role calibration (`\mathcal{A}_{\mathrm{cal}}`) **both before and after** library merging (`+7.1 pp` initial, `+3.5 pp` post-correction lift), cap cross-dataset packs (`<= 30` skills / `<= 8,000` tokens), keep runtime stepwise verifiers unconditioned on evolved skills, and gate multi-round retention via validation rollback + the acceptance gate (`preventing Update-4 70.0% -> 53.3% regression`; [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md), arXiv:2612.03069)
- [ ] Multi-role self-evolved skills and consolidated memory notes (`EvoPrivacy`) partition consolidation per canonical `(role, purpose, consent)` key ($C(a) = \bigcap_{b \in P(a)} C(b)$), filter ineligible artifacts **before** top-$k$ ranking with zero unfiltered fallback or total-library-size side channel, and pass byte-identical out-of-support prompt-equality + pre-deletion selection-invariance conformance tests (`7/7` selector faults caught, `0/3,672` out-of-support drift; [`policy-key-bound-artifact-confinement`](../skills/policy-key-bound-artifact-confinement/SKILL.md), arXiv:2612.07857); multi-session/multi-hop memory retrieval (`Nomi-Mem`) pairs $T = 3$ spectrally inhibited topic-basin settling with `softplus` adaptive sparse–dense gating (`> 20` pp `2Wiki` `R@5` loss under a fixed scalar weight; `-13.58` to `-24.15` pp multi-hop `R@5` loss without `SA`) while restricting LLM topic merging within matching provenance tiers ([`sparse-dense-attractor-memory-retrieval`](../skills/sparse-dense-attractor-memory-retrieval/SKILL.md), arXiv:2612.06375)
- [ ] Load-time third-party `skill.load` boundaries (`Sentinel` / `ECMA-434`) pin verdicts to `(SHA-256 content_hash, engine_fingerprint)` (`1.4 ms` cache hit vs. `4.75–18 s` cold check), verify per-analyzer LLM completion fail-closed (`catching 6/8 silent rule-only fallbacks`), separate `malicious` intent (`0.5%` FPR) from `suspicious` warnings, and verify bytes directly or in `PostToolUse` alongside post-load runtime guards (`only 5/38 followed B10–B15 agent-control injections caught at load`; [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md), arXiv:2612.09027); admitted third-party skill invocations (`SkillMediator`) bind each call at `Gate 2` to a task-scoped `(purpose, resources, effects, recipients, duration)` tuple anchored to the trusted user request $q$ (preserving `89%` benign utility vs. `53%–54%` under static capability blocks at `10%` vs. `8%` `ASR`) and treat declared-vs-observed `scope drift` relative to $G_S$ as a `Gate 3` mediation-escalation signal backed by cross-session provenance $G_\tau$ (`49% -> 14%` `3`-session persistence `ASR`; [`skillmediator-lifecycle-task-scoped-skill-mediation`](../research-briefs/skillmediator-lifecycle-task-scoped-skill-mediation.md), arXiv:2612.11838); co-evolved RL skill libraries (`BadCoEvo`) audit trigger-free rationalized recovery heuristics on local attested simulators and roll back skills + policy weights jointly ([`badcoevo-interface-coevolution-backdoor-defensive-lessons`](../research-briefs/badcoevo-interface-coevolution-backdoor-defensive-lessons.md), arXiv:2612.08466); constructive decompilation-trajectory skills (`Decompile to Learn`) enforce dual Alignment + Structural-Quality trajectory review, `1`-mechanism-per-round edits, and blind reviewer-rendered artifact tournaments ([`decompilation-trajectory-skill-distillation`](../skills/decompilation-trajectory-skill-distillation/SKILL.md), arXiv:2612.11310); and preference/reranking memories (`AgentCR`) use chronological contrastive reflection (`POSITIVE` vs. `TOP_NEGATIVE`) forbidding literal item IDs under `{add, revise, strengthen, weaken}` consolidation ([`prior-preserving-listwise-reranking`](../skills/prior-preserving-listwise-reranking/SKILL.md), arXiv:2612.11277)
- [ ] Continual multi-surface `Living Pool` libraries (`HarnessWeaver`) restrict executable composition to `<= 8` non-arbitrary typed hook components (`prompt blocks`, `skills`, parameterized `processors`, `tool toggles` across `8` lifecycle hooks) weighted by Beta-smoothed token-penalized reliability $\omega_t(a)$, validate candidate additions on cached source failures **and** withheld native peers (`-10.0` pts FE and `+8.1%` tokens under source-only replay), induce `Playbooks` strictly from verified executions (`Unconditional Admission` degrades `-4.3` pts within-batch), and retire idle assets after `8` unselected rounds (`21/33` narrow playbooks retired; [`task-conditioned-model-harness-weaving`](../skills/task-conditioned-model-harness-weaving/SKILL.md), arXiv:2612.16328)
- [ ] Production data/observability MCP servers (`AIRun`) return `correlationId` in agent error text while keeping `failureStage` enums developer-facing (`< 60 s` triage), embed `CRITICAL` operational consequence + `CORRECT`/`WRONG` examples and `describeIndices` discovery (`75% -> 5%` partition-filter omission, `5–6 -> 1` exploratory queries) **without silently injecting default time/partition filters**, re-probe `HTTP 400` vs. `404` before retaining negative capability claims in living docs, and offload `20–300+`-item uniform sweeps to direct REST scripts (`~95%` token savings; [`failure-driven-mcp-tool-evolution`](../skills/failure-driven-mcp-tool-evolution/SKILL.md), arXiv:2612.21382)
- [ ] Small-suite evolved `SKILL.md` and Python wrapper diffs ($N = 14\text{--}50$) clear single-backbone `MDL-Gate` (`6`-token entity/PII spike $r_{\mathrm{win}}$ + $O(1/\sqrt{N})$ bit/regression caps) + `RSI-Verifier` ($\nu_{\mathrm{ast}}$ unused-parameter check, $w_c = 0$) with `~45 ms` batched `LOHO` bad-hunk pruning (`2.6x–4.6x` smaller prompts, `95.8%` bad-hunk localization; [`single-backbone-mdl-and-semantic-harness-verification`](../skills/single-backbone-mdl-and-semantic-harness-verification/SKILL.md), arXiv:2612.19209), while encapsulated Python API helper skills mandate live postcondition/version/changelog checks rather than trusting wrapper summaries (`> 91%` stale-skill invocation and `83%–100%` `False Done` in [`rsi-drift-silent-environment-change-benchmark`](../research-briefs/rsi-drift-silent-environment-change-benchmark.md), arXiv:2612.21771)
- [ ] First-party engineering/CAD MCP servers (`Pallas14`) store merged procedural experience (`PITFALLS.md` `Do`/`Don't` ordering & hygiene rules + `RUNS.md` ledger + `runs/` write-ups) per **tool server** rather than per task (`doubling unseen KiCad full-board completion 8/30 -> 16/30, p = 0.035, DRC errors 18/30 -> 3/30, q = 0.010, calls 451 -> 399`), align agent-callable MCP diagnostic checks with every final acceptance criterion (`unconnected pads stayed 14/30 -> 14/30, q = 1.0, when omitted from MCP DRC despite R27 being cited in 13/30 runs`), gate cross-server native-file handoffs (`2–6` calls) on per-stage physical/conservation invariants (`preventing B9 +53.9% openEMS -> 10.4% Elmer error propagation`), and never auto-inject unvetted third-party MCP server experience files ([`pallas14-mcp-tool-experience-engineering-handoffs`](../research-briefs/pallas14-mcp-tool-experience-engineering-handoffs.md), arXiv:2612.23474)
- [ ] Cross-task relational experience stores (`BoRSI`) enforce $\operatorname{type}(a) = \mathrm{M} \implies r_t = 1$ before extracting source-name-free `8`-field role anchors (`transferable` $n^+ \ge 3, n^- = 0$; `validated` $n^+ \ge 2$; `diagnostic guard` $n^+ = 0 < n^-$ restrictions only), isolate prerequisite schemas $\mathcal{S}^{\mathrm{pre}}$ from the $|Z_t| \le 3$ ($N_c \le 2$) Reverse-Grounding cap (`saving 46.8% AppWorld and 78.0% HotpotQA inference tokens vs. full-store injection`), prune unbound roles during instantiation, and re-verify frozen CLI/shell anchors when changing executor models (`+20.33` pp `HotpotQA` vs. `-13.33` pp `Terminal-Bench` on `Step-5`; [`relational-anchor-consolidation-and-reverse-grounding`](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md), arXiv:2612.24958)
- [ ] Multi-objective harness mechanism ledgers (`NavSkill` in `NavRSI`) are maintained in a dedicated distiller session separate from the code proposer, record quantitative cross-objective deltas $(\Delta S, \Delta U, \Delta c_1, \Delta c_2)$ across **both promoted and pilot-rejected** variants (`-10` pp `Qwen3.5-9B` utility loss when ablated), and retain explicit `abandoned` falsification cards (`preventing recurrence of +20%-tool-call generic stop-hints M07`; [`pareto-guided-multi-objective-harness-evolution`](../skills/pareto-guided-multi-objective-harness-evolution/SKILL.md), arXiv:2612.25663), while divide-and-conquer partitioning skills (`RSIGraph`) rank offline revisions lexicographically by `(accuracy, -invalid_plans, -token_cost)` and freeze $p^*$ after selection gating (`catching Round-2 -2.3 pp Hard dips`; [`rsigraph-recursive-graph-partition-planning`](../research-briefs/rsigraph-recursive-graph-partition-planning.md), arXiv:2612.25152)
- [ ] Every admitted or updated skill passed the acceptance gate (δ margin; strict security testbed)
- [ ] The system works correctly with zero skills (graceful degradation)

---

## Sources

- Break It Down, Pass It On: arXiv:2608.20274
- Optimal Skill Selection: arXiv:2608.19993
- WikiSkill: arXiv:2608.27454
- Self-Evolving Multimodal Agents Across Scenarios: arXiv:2611.14256
- FGSE (Falsification-Gated Self-Evolution): arXiv:2611.14326
- SceneAgent (Multi-Agent Framework for Portable Game Scene Generation): arXiv:2611.17821
- JevRSI (Cost-Effective RSI for Decision Model Harness): arXiv:2611.22432
- GUARD (Stabilizing Recursive Self-Improvement with Regret Guidance): arXiv:2611.23476
- MIMPA (Insider Shared-Memory Poisoning in Multi-Agent Systems): arXiv:2611.31307
- VISE (Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations): arXiv:2611.32480
- ZhuLong-SE (Self-Evolving Beyond Human-Crafted Experience for EDA Scripting): arXiv:2611.26912
- MedicalRSI (Clinical Model-Harness Co-Evolution): arXiv:2611.26806
- PRECEPT (Security Self-Improvement of Coding Agents via Evolving Principles): arXiv:2611.33519
- ChipArc (Verifier-Ranked RTL Repair & Cross-Task Memory): arXiv:2611.37679
- WeaveMX (Declarative Port-Contract & Manifest Orchestration): arXiv:2611.35783
- CytoCoScientist (Within-Task RSI & Revisable Timeline Compaction): arXiv:2611.37495
- Ask, Forget, Repair (Provenance-Gated Agent Memory Consolidation): arXiv:2611.36401
- Anchor (Amortized KV-Cache Compaction for Procedural Skills & DomainBench): arXiv:2612.02283
- SC2SE (From Self-Correction to Self-Evolution: Role-Calibrated Skill Distillation): arXiv:2612.03069
- EvoPrivacy (Policy-Key-Bound Confinement for Self-Evolved Skills & Notes): arXiv:2612.07857
- Nomi-Mem (Hippocampus-Neocortex Sparse-Dense Memory Self-Organization): arXiv:2612.06375
- Sentinel (Hash-Pinned Load-Time Skill Vetting at the NLIP Tool Boundary): arXiv:2612.09027
- BadCoEvo (Environment-Interface Co-Evolution Backdoors — Defensive Lessons): arXiv:2612.08466
- Decompile to Learn (Decompilation-Trajectory Skill Distillation & Blind Artifact Ranking): arXiv:2612.11310
- AgentCR (Contrastive Memory Consolidation & Prior-Preserving Listwise Reranking): arXiv:2612.11277
- SkillMediator (Lifecycle Skill Capability Graphs, Task-Scoped Invocation Authorization & Cross-Session Mediation): arXiv:2612.11838
- HarnessWeaver (Typed Living Pool Component Composition, Native-Peer Validation & Lifecycle Retirement): arXiv:2612.16328
- AIRun (A Production Framework for Failure-Driven MCP Tool Evolution): arXiv:2612.21382
- MDL-Gate & RSI-Verifier (Single-Backbone Conditional-MDL, Calibrated Semantic-AST Verification & LOHO Pruning): arXiv:2612.19209
- RSI-Drift (Silent Environment Drift & Encapsulated Skill Staleness Benchmark): arXiv:2612.21771
- Pallas14 (Tool-Level MCP Experience & Five-Program Engineering Interoperability): arXiv:2612.23474
- BoRSI (Relational Experience Anchor Consolidation & Sparse Conflict-Bounded Reverse Grounding): arXiv:2612.24958
- NavRSI (Direction-Conditioned NavSkill Mechanism Ledger & Pareto-Guided Harness Evolution): arXiv:2612.25663
- RSIGraph (Lexicographic Offline Planning-Skill Evolution for Graph Decomposition): arXiv:2612.25152
