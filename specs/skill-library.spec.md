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
- [ ] Bidirectional sparse topic-basin attractor + dense chunk fusion (`Nomi-Mem`, `arXiv:2612.06375`: $T = 3$ spectrally inhibited $\kappa_0(q) > \lambda_{\max}(\mathbf{B}(q))$ semantic+associative settling, stop-gradient dense-to-sparse KL feedback, and `softplus` adaptive gating; `sparse-dense-attractor-memory-retrieval`)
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
- [ ] Under reference-free continual tool or workflow drift, playbook sections are bounded (`<= 4,200` chars), keyed to `Turn-0` tool/schema signatures, pinned on `Mastered` criteria ($\mathrm{Priority}_t = 0$), and gated via `Soft-HURT` + one-pass `[iff]` precondition narrowing with windowed JSONL rejection ledgers (`regret-guided-continual-harness-evolution`, arXiv:2611.23476)
- [ ] Executable state-compaction (`state`) and counterfactual world-model (`wm`) harness modules run in time/line-capped sandboxes against framework-owned graph state and quarantine automatically after $L = 3$ consecutive episode failures ([`asynchronous-system1-harness-evolution`](../skills/asynchronous-system1-harness-evolution/SKILL.md), arXiv:2611.22432)
- [ ] For script-bearing skills (`S = (P, M)`) revised without task-specific verifiers, bundled scripts `P` stay frozen read-only (`SHA-256`-checked) while `M` is patched via `<= 4` non-overlapping substring edits grounded in (see [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md)).
- [ ] Persistent secure-coding principle libraries (`B = (I, \mathcal{D})`) track pre-first-edit file reads to separate `unread` routing fixes (`I`) from `misapplied` / `too strict` content edits ($\mathcal{D}$), enforce explicit (see [`failure-grounded-security-principle-evolution`](../skills/failure-grounded-security-principle-evolution/SKILL.md)).
- [ ] Cross-task repair memories (`ChipArc`) regex-strip task IDs/paths/literals, enforce strict same-task exclusion across initial and restart trails, retain non-improving attempt records (`60.7%` of cited entries), and budget (see [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md)).
- [ ] Correction-distilled skill libraries (`SC2SE`) enforce itemwise solver-role calibration (`\mathcal{A}_{\mathrm{cal}}`) **both before and after** library merging (`+7.1 pp` initial, `+3.5 pp` post-correction lift), cap (see [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md)).
- [ ] Load-time third-party `skill.load` boundaries (`Sentinel` / `ECMA-434`) pin verdicts to `(SHA-256 content_hash, engine_fingerprint)` (`1.4 ms` cache hit vs. `4.75–18 s` cold check), verify per-analyzer LLM completion fail-closed (see [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md)).
- [ ] First-party engineering/CAD MCP servers (`Pallas14`) store merged procedural experience (`PITFALLS.md` `Do`/`Don't` ordering & hygiene rules + `RUNS.md` ledger + `runs/` write-ups) per **tool server** rather than per task (see [`pallas14-mcp-tool-experience-engineering-handoffs`](../research-briefs/pallas14-mcp-tool-experience-engineering-handoffs.md)).
- [ ] Cross-task relational experience stores (`BoRSI`) enforce $\operatorname{type}(a) = \mathrm{M} \implies r_t = 1$ before extracting source-name-free `8`-field role anchors (`transferable` $n^+ \ge 3, n^- = 0$ (see [`relational-anchor-consolidation-and-reverse-grounding`](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md)).
- [ ] Multi-objective harness mechanism ledgers (`NavSkill` in `NavRSI`) are maintained in a dedicated distiller session separate from the code proposer, record quantitative cross-objective deltas (see [`pareto-guided-multi-objective-harness-evolution`](../skills/pareto-guided-multi-objective-harness-evolution/SKILL.md)).
- [ ] Every admitted or updated skill passed the acceptance gate (δ margin; strict security testbed)
- [ ] The system works correctly with zero skills (graceful degradation)

---

## Sources

- Break It Down, Pass It On: arXiv:2608.20274
- Optimal Skill Selection: arXiv:2608.19993
- WikiSkill: arXiv:2608.27454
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
- SC2SE (From Self-Correction to Self-Evolution: Role-Calibrated Skill Distillation): arXiv:2612.03069
- EvoPrivacy (Policy-Key-Bound Confinement for Self-Evolved Skills & Notes): arXiv:2612.07857
- Sentinel (Hash-Pinned Load-Time Skill Vetting at the NLIP Tool Boundary): arXiv:2612.09027
- AgentCR (Contrastive Memory Consolidation & Prior-Preserving Listwise Reranking): arXiv:2612.11277
- HarnessWeaver (Typed Living Pool Component Composition, Native-Peer Validation & Lifecycle Retirement): arXiv:2612.16328
- AIRun (A Production Framework for Failure-Driven MCP Tool Evolution): arXiv:2612.21382
- MDL-Gate & RSI-Verifier (Single-Backbone Conditional-MDL, Calibrated Semantic-AST Verification & LOHO Pruning): arXiv:2612.19209
- Pallas14 (Tool-Level MCP Experience & Five-Program Engineering Interoperability): arXiv:2612.23474
- BoRSI (Relational Experience Anchor Consolidation & Sparse Conflict-Bounded Reverse Grounding): arXiv:2612.24958
- NavRSI (Direction-Conditioned NavSkill Mechanism Ledger & Pareto-Guided Harness Evolution): arXiv:2612.25663
