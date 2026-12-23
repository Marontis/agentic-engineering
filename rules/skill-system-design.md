# Skill System Design Rules

> Research-backed guardrails for building, managing, and deploying skill
> libraries for LLM agents. These rules should be active whenever developing
> skill memory systems, tool registries, or context injection pipelines.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Skill Authoring

### DO: Decompose skills to subtask level

Each skill should capture **one reusable procedure**, not an entire
workflow. A skill about "how to build a complete agent pipeline" is
too broad. A skill about "three-tier command classification" transfers
across multiple different agent architectures.

**The test**: if your skill's description could only match ONE kind of
project, it's too specific. If it could match everything, it's too vague.

**Evidence**: task-level skills harm performance by 1.2–4.1 pts vs
no-memory baseline. Subtask-level skills improve by 0.5–1.9 pts.
Validated across 11 models, 3 benchmarks, all difficulty strata.

**Scope:** Reusable LLM-agent skill libraries and procedural memory stores.

> Source: Break It Down, Pass It On (arXiv:2608.20274)

---

### DO: Write skill bodies as natural-language text, not code

Express skills as workflow notes listing procedures and environment
caveats. Code skills lock in implementation details from the source
context — wrong parameters, namespace conflicts, wrong libraries for
the new task.

**Evidence**: text skills transfer better than code skills at both
task-level and subtask-level induction, on every benchmark, at every
difficulty stratum.

**Exception**: include code when it illustrates a specific algorithm
or data structure that would be ambiguous in prose. But the code should
be illustrative, not executable — the agent should adapt it, not
copy-paste it.

**Scope:** Reusable LLM-agent skill libraries and procedural memory stores.

> Source: arXiv:2608.20274

---

## Skill Selection (Runtime)

### DON'T: Score by semantic relevance alone and pack by top-k

Top-k by relevance reaches the optimal skill set on only 7.5% of
instances. It misses complementarity (loading two skills covering the
same capability), ignores redundancy, and doesn't account for token cost.

Use set-level optimization (BPS algorithm or equivalent) when your
library has 10+ skills with overlapping capabilities and a binding
token budget.

**Scope:** Reusable LLM-agent skill libraries and procedural memory stores.

> Source: arXiv:2608.19993

---

## Skill Evolution

### DO: Separate persistent knowledge from executable skills

When iteratively refining skills, maintain a knowledge layer that persists
across iterations — even when skill changes are rolled back. The knowledge
layer stores root-cause analyses, failure patterns, and successful
strategies. Skills are compiled from this knowledge and can be reverted
independently.

**Evidence**: adding a persistent knowledge layer between raw traces and
skills adds +15.0pp average benchmark performance. Rolling back a bad skill
update should not discard the analysis that motivated it.

**Scope:** Reusable LLM-agent skill libraries and procedural memory stores.

> Source: WikiSkill (arXiv:2608.27454)

---

### DO: Evolve skills with stronger models, deploy to weaker ones

Skills evolved by a stronger model can outperform skills a weaker model evolved for itself.

Tension with "DON'T: Equate in-domain SLM trace distillation or exact-reward RL gains with transferable search judgment without cross-schema minimality checks" (recursive-improvement.md): deploying explicit natural-language `SKILL.md`.
Tension with "DO: Pair sub-second System-1 action scorers with past-present-future harness modules, consecutive-loss quarantine, and audited asynchronous System-2 synthesis volume" (recursive-improvement.md): unconditional offline skill.

**Scope:** WikiSkill benchmarks (e.g. SpreadSheet), Qwen 27B to 9B (arXiv:2608.27454); 103 skill-sensitive task-skill pairs across 7 models (`Gemma-4-E4B` to `GPT-5.6-luna`) and 3 benchmarks (SkillsBench, DocOps, Tessl) (arXiv:2610.33024).

**Evidence:** Qwen-27B-evolved skills improve Qwen-9B by +26.2pp on SpreadSheet, vs. +9.3pp from self-evolved skills.

> Source: arXiv:2608.27454; Evolving to Match Capabilities: Improving Harness Self-Evolution via Skill Adaptation (arXiv:2610.33024)

---

### DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code

When evolving a tool-bearing skill package `S = (P, M)` (`P` = helper scripts/CLI wrappers, `M` = `SKILL.md` guidance) on unlabeled tasks without task-specific test verifiers, neither ungrounded trace self-refinement nor raw.

1. **Freeze `P` read-only and extract line-verified operational records (`K`)**: Index `P` via Python/source AST + line numbers (`SHA-256` verified) to extract `<= 12` workflow-level operational contracts.
2. **Align `K` against `M` on the execution trace (`A` -> `F`)**: Classify each task-relevant contract (`COVERED`, `ADD_OPERATION`, `ADD_FALLBACK`, `CORRECT_OPERATION`, `UNKNOWN`) against trace `\tau` and emit.

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `Criteria Exposure` (`arXiv:2611.08318`) forbids showing hidden *benchmark evaluation code or.
Tension with "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (recursive-improvement.md): `VISE` (`arXiv:2611.32480`) permits up to `4` non-overlapping substring edits grounded in.

**Scope:** `VISE` evaluation (`gpt-5.5`, `temp = 0`) across `SkillsBench` (`81–82/84` complete-score tasks + `233` `P1`/`P2`/`P3` perturbations) and `SkillLearnBench` (`96–97/99` tasks; `177–179/183` total) over `4` evolution methods (`Self-Refine`, `TraceEvo`, `SkillLearn`, `SkillRevise`) and `60`-task component ablations (arXiv:2611.32480).

**Evidence:** - **Gains over no-verifier and task-verifier baselines (`arXiv:2611.32480`, `Tables 1–2, 4–7`)**: Across all `4` evolution methods (`Self-Refine` `49.91%`, `TraceEvo` `52.51%`, `SkillLearn` `51.04%`, `SkillRevise` `51.40%` `P@1`), `VISE` lifted.

> Source: VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations (arXiv:2611.32480)

---

### DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand

When distilling reusable `L1` patterns/pitfalls and `L2` skills from multi-turn coding sandboxes where the external harness returns only a sparse binary pass/fail verdict, naive write-side reflection contaminates memory with false-verified recipes and already-fixed tracebacks, while naive Turn-0 retrieval leaks concrete call sequences and distracts the agent with irrelevant pitfall warnings.

1. **Write-side verdict anchoring & contradiction separation**: Override agent self-reported success with the external pass/fail verdict (`50%` of failed traces self-report success after weak self-tests), and.
2. **Read-side docstring generalization, names-only upfront hints, and on-demand pitfalls**: Rewrite problem docstrings into instance-agnostic functional intents before indexing, pre-inject retrieved.

Tension with "DO: Gate step-level action verification on low-confidence steps and keep the verifier transparent to the policy" (recursive-improvement.md): subgoal-conditioned pitfall anticipation (`PAWM`, `arXiv:2610.29139`) improves.

**Scope:** `ZhuLong-SE` self-evolution and harness evaluation across `5` models (`DeepSeek-V4-Pro-Preview`, `GLM-5.2`, `Kimi-K2.6`, `DeepSeek-V4-Flash-Preview`, `Doubao-Seed-2.0-pro`) on `EDA-Eval-PyAether` (`158` tasks total; challenge split `98`.

**Evidence:** - **Self-evolution beyond human-crafted skills & Round-3 rollback (`arXiv:2611.26912`, `Tables I–III`)**: Starting from `Bare` **`66.0% ± 7.2%`** on `40` unseen test tasks (`DeepSeek-V4-Pro-Preview`), `ZhuLong-SE` reached **`80.0% ± 3.1%` test (`+14.0 pp`) and `88.0% ± 2.7%`.

> Source: Self-Evolving Beyond Human-Crafted Experience for EDA Scripting (arXiv:2611.26912)

---

## Training Data Quality

### DO: Distinguish insufficient from conflicting evidence — they need different responses

When a retrieval system returns evidence (or an agent meets an
unsupported claim), classify it as sufficient, insufficient, or
conflicting before generating. Insufficient evidence means "I don't have
enough info" — retry retrieval or acknowledge the gap. Conflicting
evidence means "my sources disagree" — surface the contradiction
explicitly. Collapsing both into a single refusal loses information
critical for downstream handling and trust.

**Scope:** RAG question answering; hidden-state probes need open-weight
access.

**Evidence**: A lightweight linear probe on hidden activations from a
single middle layer achieves 0.91 accuracy for 3-way triage across 16
models, reducing false answer rates by 75% over prompt-based baselines.
The hallucination signal in LLM hidden states is a linearly detectable
mean shift, so simple probes suffice for detection without collapsing
the distinction (arXiv:2608.28930).

(Merged: this entry formerly also appeared as "DON'T: Collapse 'missing
evidence' and 'conflicting evidence' into a single refusal" under
Hallucination Detection.)

> Source: Knowing Before Answering (arXiv:2608.27661); The Hallucination
> Signal Is a Mean Shift (arXiv:2608.28930)

---

## Skill Library Integrity

### DO: Validate skill provenance before adding to library

Every skill entering a library must have verified provenance — traceable
origin, lineage (which parent skills or experiences produced it), and
evidence (which task outcomes justified its creation).  Self-evolving
agent systems are vulnerable to skill injection attacks where adversaries
insert malicious skills that persist across evolution rounds and propagate
to unrelated tasks.  An unprovenanced skill is the primary attack vector.

**Scope:** Reusable LLM-agent skill libraries and procedural memory stores.

> Source: EvoSkill Injection (arXiv:2608.30429)

---

### DON'T: Use a pre-execution skill scanner as the sole admission gate for third-party skills

Scanners that combine static rules with per-file LLM review become the attacker's optimization signal when they can be queried repeatedly.

Tension with "DO: Screen external A2A Agent Cards before orchestrator ingestion via schema gates, deterministic NLP rules, and an isolated read-only semantic judge" (adk-security-and-evaluation.md): pre-invocation Agent Card validation.

**Scope:** SkillsBench (249 skills) with SkillScan + SkillSonar, four victim LLMs, Codex harness; NVIDIA SkillSpector v2.2.3 with qwen3t/glm/gpt-oss backends.

**Evidence:** - Iteratively revised skills reached 45.28% average attack success with 0% SkillScan detection, against 97.34–100% detection for baseline attacks.

> Source: SkillDRE: Dual-Stage Red-Team Evolution of Agent Skills via Pre-Execution and Runtime Feedback (arXiv:2609.32400); Pretext: Defeating Malicious Skill Detection Frameworks for AI Agents (arXiv:2609.39607); Scan Before You Install: Detecting and Mitigating Local and Composite Vulnerabilities in Skills (arXiv:2610.37901); Poisoned Skills: Markdown Skill Files as a Persistent Jailbreak Vector (arXiv:2610.37738); LatentTriad: Pre-Action Latent Risk Representations for Stealth Skill Injection (arXiv:2611.05088); Sentinel: Vetting Agent Skills at the NLIP Tool Boundary (arXiv:2612.09027)

---

### DO: Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds

Do not gate third-party or agent-authored Markdown skill packages (`SKILL.md` + helper scripts) on static regex/YARA alert totals or static-only LLM review.

Tension with "Use a pre-execution skill scanner as the sole admission gate for third-party skills" (skill-system-design.md): resolved by defense-in-depth.
Tension with "Poll global backend quiescence to close a session or screen status endpoints only on idle backends" (agent-sandbox-safety.md): isolated sandbox dry-runs on quiescent mock backends catch overt malicious skill behavior (.

**Scope:** Pre-admission security auditing of `700` SHA-256 deduplicated AI agent skill bundles (`400` malicious, `300` benign across `MalSkillBench`, `Datadog AI-Skills`, and `VoltAgent Awesome Agent Skills`; `560` dev, `140` held-out test: `80`.

**Evidence:** On the `140`-skill held-out test set (`arXiv:2611.10830`), raw static alert counts inverted—benign skills triggered higher mean alerts than malicious skills on both `OSS-Detect-Backdoor` (`11.70` vs. `6.34`, test `F1 = 0.42`, `Recall = 0.33`, `FPR = 0.28`) and `YARA` (`105.78`.

> Source: The Devil Wears Markdown: Detecting Malicious Intent Hidden in AI Agent Skill Instructions through Hybrid Static, Dynamic, and Agentic Analysis (arXiv:2611.10830)

---

## Procedural Skill Organization & Life Cycle

### DO: Speculate multi-step action skeletons in isolated sandboxes to reduce sequential turn latency

Sequential tool agent turns spend up to 61% of wall-clock time waiting on tool execution and serial observation parsing. Drafting recurring multi-step action macros on isolated environment snapshots and committing cached steps upon actor prefix verification cuts wall time by **up to 44.9%** with zero accuracy penalty.

Speculate only on side-effect-free steps (reads, queries, computations inside the snapshot). Steps with external or irreversible effects (sends, payments, writes outside the sandbox, deployments) are never pre-executed; they run only after the actor confirms them.

**Scope:** tool-using agent benchmarks with snapshot-able environments; the paper's zero-accuracy-penalty result assumes speculative steps can be discarded without external effects.

See also: agent-sandbox-safety.md — "DO: Prefork sandbox environments on predicted execution branches" (same side-effect constraint).

> Source: Speculative Macro Commit for Faster Tool-Using Agents (arXiv:2609.03236)

---

### DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification

Dense vector embeddings (e.g., text-embedding-3, Cohere embed-v3, Voyage, BGE) measure semantic and topical similarity, not functional correctness. When near-clone counterfactual variants (such as buggy code containing single-line mutations) exist in the search pool, dense retrievers suffer catastrophic rank-1 functional failure. Always gate retrieved code snippets through an execution oracle, differential test suite, or counterexample repair loop before executing or adopting them into memory.

**Scope:** 23 dense embedding configurations across 939 code-retrieval tasks paired with single-line buggy distractors in ExecRetrieval (arXiv:2609.01865).

**Evidence**: Across 23 dense embedding configurations and 939 tasks in ExecRetrieval, top-10 retrieval reached 100% (`exec@10 = 1.00`), but top-1 retrieval plunged to `exec@1 = 0.331`. When rank-1 misses occurred, **91.5% to 99.4% were paired buggy distractors**, and canonical correct implementations scored below buggy distractors in **67% to 78% of queries**.



> Source: ExecRetrieval: Measuring the Functional-Correctness Gap in Code-Embedding Retrieval (arXiv:2609.01865)

---

### DO: Encapsulate inter-agent tool calls and skill invocations in standardized semantic envelopes

Avoid defining bespoke, ad-hoc JSON payloads for inter-agent communication and tool execution across heterogeneous runtimes. Use a standardized application-layer semantic envelope (such as the NLIP standard) that decouples semantic intent, conversation threading, and context referencing from the underlying transport protocol (HTTP, WebSocket, AMQP).

**Scope:** protocol standard (NLIP, Ecma; arXiv:2609.04135); interoperability design, no benchmark.

**Evidence**: Standardized semantic envelopes provide uniform auditability, context URI referencing, and least-privilege capability claims, bridging tool protocols (like MCP) and agent orchestration frameworks (like A2A) across enterprise boundaries without tight transport coupling.

See also: multi-agent-coordination.md — NLIP semantic envelope entry.

> Source: The Natural Language Interaction Protocol and Standard for AI Agents (arXiv:2609.04135)

---

## Harness Self-Evolution

### DO: Bound the search space of harness self-evolution

Agent harness evolution (automatically improving scaffolding, prompts, and tools) drifts or overfits if the search is uncontrolled.

Tension with "DO: Make the improvement mechanism part of the agent's editable source" (recursive-improvement.md): resolved by scope.

**Scope:** harness evolution around a frozen model (RobustSGPO: one AgentX brainstorming workflow, 120 tasks, proposals capped at 120 changed lines and 6,000 added characters; RRSI: agentic-workspace, coding and design benchmarks).

> Source: RobustSGPO (arXiv:2609.09646); RRSI (arXiv:2609.24972); > A Theory of Reliable Self-Evolution for Agent Harnesses (arXiv:2609.08175); > Skill$^{\infty}$: Recursive Self-Improvement for Agent Skill Optimization (arXiv:2610.35434); > RSIV-Harness (arXiv:2610.35316); Meta$^2$: Precomputing Reusable Knowledge for Online Harness Evolution in Long-Horizon Agents (arXiv:2611.05139); > Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses (arXiv:2611.22299); > BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics (arXiv:2611.41288)

---

## Recursive Self-Improvement Feasibility

### DON'T: Assume recursive self-improvement is unbounded

Recursive self-improvement has theoretical feasibility limits.

Tension with "DO: Distinguish systems, data, and algorithmic changes" (recursive-improvement.md), which says algorithmic change is bounded by "nothing fundamental": that table refers to hardware/data ceilings.

**Scope:** theoretical evaluator, substrate, and search-space feasibility limits (`arXiv:2609.11873`, `arXiv:2609.31186`, `arXiv:2609.24972`, `arXiv:2609.08175`), game-theoretic & alignment handoff limits (`arXiv:2611.10261`), and a PRISMA 2020.

> Source: The Last AI Built by Humans (arXiv:2609.11873); Evolutionary Safety of Recursive Self-Improving AI (arXiv:2609.31186); RRSI (arXiv:2609.24972); A Theory of Reliable Self-Evolution for Agent Harnesses (arXiv:2609.08175); Is Recursive Self-Improvement Safe? (arXiv:2611.10261); Recursive Self-Improvement of Large Language Models: A Meta-Analysis (arXiv:2612.14864)

---

## Context Decoupling & Reasoning Anti-Looping

### DO: Decouple agent context into file ledgers to prevent runaway reasoning loops

When deploying mid-sized dense models (14B–35B) or long-horizon reasoning agents on complex problems, unconstrained single-call generation often degrades into degenerative self-verification loops (e.g., repeating edge-case interrogations thousands of times until hitting token limits). Decouple agent state into a shared filesystem ledger (`plan.md`, `notes.md`, `tasks.json`, `solution.py`), invoke subagents in fresh zero-shot contexts with bounded payloads, and actively prune working notes (<800 words).

**Evidence**: On the 100 latest Hard LiveCodeBench problems, single-call Qwen3.8-27B suffered 35 empty-output failures from runaway deliberation loops (e.g. repeating a verification check 7,743 times). A zero-shot ledger scaffold rescued 25 of these (+5.0 points) and lifted overall Pass@1 from 63.0% to 86.4% (+23.4 points), matching Claude Fable 5 (87.4%). The comparison is asymmetric: Fable 5 was run single-call with no tools and no code execution, while the scaffolded Qwen got up to 10 manager-to-worker rounds with subprocess test execution.

**Exception — sparse MoE / low active parameters**: the same paper found the scaffold hurt Qwen3.6-35B-A3B (3B active): −1.2 points at 16k and −9.0 points at 128k with reasoning off. Benchmark the scaffold per model family before deploying it.

**Scope:** LiveCodeBench Hard (100 latest problems), 128k cap, paper v1 numbers (v2 of 21 Sep 2026 revised them).



> Source: Zero-Shot Self-Orchestration with Ledger-Based Control (arXiv:2608.26480)

---

## Orchestration Boundaries: Graph vs. Collaborative vs. Dynamic

### DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning

In multi-agent systems, never use prompt-based LLM routing or LLM nodes for tasks that can be modeled as deterministic functions or explicit directed edges.

1. **Pillar 1 (Graph Workflow)**: When execution order is known prior to input arrival, use static workflow graphs with explicit dictionary edges (`edges={router_func: {"key": target_node}}`) and join nodes (`JoinNode(branches=[...])`).
2. **Pillar 2 (Collaborative Agents)**: When a known team of specialists exists and the input determines the subset, use a coordinator with `mode="single_turn"` for parallel tool dispatch and synthesis, or.
3. **Pillar 3 (Dynamic Workflows)**: When runtime width or depth cannot be predicted statically, bound fan-out via worker nodes (`@node(parallel_worker=True)`) and recursive descent via strict recursion depth.

**Scope:** ADK 2 graph, collaborative and dynamic workflows (Google ADK codelab); the 4-to-1 LLM-call figure is a single codelab example, not a controlled benchmark.

**Evidence:** In ADK 2 benchmarked workflows, replacing prompt-based sequential LLM dispatch with an explicit graph router and pure function nodes dropped LLM API calls from 4 to 1 per request while eliminating routing drift and schema translation errors.

> Source: Google Cloud Tech & ADK 2 Orchestration Codelab (ADK 2: Graph, Collaborative & Dynamic Workflows)

---

## Context Management & Protocol Preservation

### DO: Enforce protocol-aware context trimming with adaptive budget guardrails

When reducing context in long-horizon agentic workflows, prioritize preserving protocol-critical state (tool schemas, unresolved request/response pairs, causal state mutations, active invariant constraints) over maximizing raw token removal.

Tension with "DO: Schedule working-context compaction around materialized disk edits and preserve open-vs-settled epistemic tags" (this file): complexity-adaptive retention floors (`35%`/`50%`/`60%`) assume deterministic message/span.

**Scope:** one study of simulated tool-mediated workflows (AgentBench/τ-bench-style) stratified by low/medium/high complexity, not by linear/branching/cyclic shape.

**Evidence:** Naive recency, relevance, or summarization trimming drops task success to 66.6%–77.3% and protocol adherence to 85.5%–88.6%.

> Source: Protocol-Preserving Context Trimming for Agentic Workflows: Benefits, Failure Regimes, and Budget Guardrails (arXiv:2609.16461)

---

### DO: Schedule working-context compaction around materialized disk edits and preserve open-vs-settled epistemic tags

Working-context compaction is severely lossy even on tasks a frontier model solves `3/3` times uncompacted, and its failure dynamics reverse depending on whether task state lives only in the prompt or is externalized into a persistent.

1. **Condition compaction timing on externalized state vs. context-resident evidence**: In **coding and repository-mutation workflows**, avoid early compaction (`25%` progress) before hypotheses are.
2. **Preserve explicit epistemic status (`verified fact` / `ruled-out candidate` / `open hypothesis`) alongside raw facts**: Compaction fails through two distinct behavioral pathways.

Tension with "DO: Enforce protocol-aware context trimming with adaptive budget guardrails" (this file): `arXiv:2609.16461` sets complexity-stratified token-retention floors (`35%`/`50%`/`60%`) to avoid `<= 25%` protocol-adherence collapse.

**Scope:** `CompAct-Bench` single-boundary working-context compaction benchmark across `200` `pass^3`-screened long-horizon ($\ge 8$-round) trajectories spanning `BrowseComp` (`79` web-search tasks), `SWE-bench` (`96` coding tasks), and.

**Evidence:** - **`43.3` pp mean accuracy loss & opposite stage trends across domains (`arXiv:2611.25673`, Tables 2, 9–10, 12–14)**: Across `200` tasks where pre-compaction `pass^3 = 100%`, `12`-model mean strict `Avg@3` post-compaction accuracy fell to.

> Source: CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks (arXiv:2611.25673); CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research (arXiv:2611.37495); Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure (arXiv:2612.10445)

---

### DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally

When an agent selects a tool operation and its semantic arguments, persist that validated semantic commitment separately from its concrete interface realization (MCP JSON-RPC payload vs CLI flag/command string).

Tension with "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file) and "DO: Pre-inject deterministic analyzer outputs for.

**Scope:** 2,004 paired episodes across 6 models (`Qwen3-4B/8B/14B/32B`, `DeepSeek-v4-Flash`, `Gemini-2.5-Flash`) and 3 interactive environments (ALFWorld, WebShop, ScienceWorld) under capability-matched MCP and CLI interfaces, plus 338 matched-state.

**Evidence:** - Across 2,004 paired episodes, 1,889 (94.3%) exhibited structured divergence between capability-matched MCP and CLI interfaces.

> Source: Matched Capabilities, Different Behaviors: A Controlled Study of MCP and CLI Interfaces for Language Agents (arXiv:2610.34298); MCP vs CLI for AI Agents: A Comparative Analysis of Tool Integration Strategies for Autonomous Systems (arXiv:2610.30157)

---

### DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders

When exposing large Model Context Protocol (`MCP`) tool catalogs (`40–2,000+` tools), replace multi-turn JSON tool schemas (`Plain MCP`) with a two-meta-tool **`Code Mode` gateway** (`search()` returning Python stubs + `execute()` running bounded scripts in an isolated sandbox.

1. **Always include explicit return-value shapes on `Code Mode` stubs**: Bare `-> dict | list` stubs collapse weaker open-weight coders below `Plain MCP`, whereas explicit return-shape hints raise success by up.
2. **Skip front-door tool routers on strong coders and never route call shapes dynamically**: Putting a decision-model subset router in front of `Code Mode` provides no statistically confirmed gain (and adds.
3. **Enforce a bounded `full_code` fallback and non-authoritative subsets whenever a router is used**: Because candidate embedding retrieval caps router recall on large catalogs (`0.65` at `200` tools, `0.44` at.

Tension with "DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally" (this file) and "DO: Induce tool dependency graphs via counterfactual sandbox execution and cap retrieval.
Tension with "DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments" (this file): interactive `Code Mode` (`arXiv:2611.19123`) and live.

**Scope:** Pre-registered controlled evaluation (`confirmatory-freeze-v1`) on a synthetic `12`-server, `42`-tool resettable MCP world plus up to `1,958` public-catalog distractor tools (`42`, `200`, `2,000` tools; instant mock execution; hand-written.

**Evidence:** - **`Code Mode` + return-shape stubs (`arXiv:2611.19123`, `Tables 2–4`)**: On `119` sealed test instances (`21`-family cluster bootstrap), `Code Mode` cut total tokens by **`84%`** (`Qwen`: `26,602 -> 4,362`), **`70%`** (`Gemma`: `16,779 -> 5,112`), and **`90%`** (`Nemotron`.

> Source: Beyond Plain MCP: Do Decision Models and Code Mode Make Tool Use Cheaper and Faster? (arXiv:2611.19123)

---

### DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments

When augmenting small or mid-size open-weight instruction models (`<= 27B` parameters) with fast, deterministic rule-based analyzers, morphological parsers, or domain dictionaries over bounded inputs:

1. **Prefer deterministic pre-execution prompt injection (`inject`) over live `MCP` tool calling unless the target checkpoint is verified to call tools reliably and answer in prose**: Nearly half of open-weight.
2. **Bind language/domain codes server-side or resolve aliases rather than requiring callers to guess opaque ISO/enum identifiers**: Even tool-capable models hallucinate unsupported or sibling codes on over half.
3. **Include a no-tool `mcp_prompt` control arm when benchmarking `MCP` augmentations**: Always separate the effect of changing the system prompt from the effect of live tool execution.

Tension with "DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally" (this file) and "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks.

**Scope:** Controlled `62,920`-record evaluation across `31` open-weight instruction-tuned models (`0.6B–27.8B` in `bf16`, greedy decoding, `32,768` context, `vLLM`, including `4` function-calling specialists) and `7` delivery conditions (`zeroshot`.

**Evidence:** - **Open-weight `MCP` call failures vs universal `inject` gains (`arXiv:2611.19439`, `Tables 2–8 & 11`)**: On `Qwen3.8-27B` (the **only** model of `31` that called tools on `100%` of sentences and answered in prose), expert-accepted English translations rose from **`13/272`.

> Source: Do Rule-Based Tools Help LLMs Translate Endangered Uralic Languages in the Prompt or over MCP? (arXiv:2611.19439)

---

### DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults

Do not assume that scaling model parameters improves resilience to MCP tool faults, or configure unconstrained retry/replanning loops when the vast majority of real-world MCP faults are permanent or silent content corruptions.

**Scope:** 13,824 injectable MCP faults mined from 57,240 threads across 1,774 open-source MCP repositories, and a 1,350-cell factorial experiment across `gpt-oss-20B` and `gpt-oss-120B` on `MCP-Bench`, `OpenAI Agents SDK`, and `LangChain`.

**Evidence:** - Across 13,824 empirical MCP failures (`arXiv:2610.32555`), 91.3% (12,616) were permanent, 8.0% intermittent, and 0.75% transient.

> Source: Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance (arXiv:2610.32555); MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents (arXiv:2611.07689); MCP-Eco: A Linked Dataset of MCP Servers, Consumers, and Development Activity (arXiv:2611.06897)

---

### DO: Induce tool dependency graphs via counterfactual sandbox execution and cap retrieval propagation at one hop with top-2 providers per input

When organizing large executable tool libraries (`100–1,000+` tools), do not rely on static LLM description matching or unconstrained multi-hop graph traversal to discover prerequisite producer tools (` tool A`'s output feeds `tool B`'s required parameter).

1. **Counterfactual Execution Verification**: After candidate schema alignment between producer outputs and consumer inputs, run a counterfactual sandbox check.
2. **Bounded 1-Hop, Top-2 Retrieval Propagation**: At query time, retrieve initial seed tools by query similarity and expand prerequisite providers by **at most 1 hop**, retaining at most the **top-2 highest-scoring provider tools per required input parameter**.

Tension with "DO: Pair 2-hop local capability warmup with contextual LLM routing memory in privacy- or scale-constrained decentralized graphs, and harden hubs against misrouting" (multi-agent-coordination.md): `LIBRA` bounds *centralized*.
Tension with "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file): 1-hop dependency-aware subset retrieval (`LIBRA`.

**Scope:** LIBRA programmatic tool library induction and dependency-aware retrieval across ToolBench, RestBench, and StableToolBench (`1,600+` APIs) on Qwen2.5 and GPT-4o agents (arXiv:2611.05445).

**Evidence:** In `LIBRA` (`arXiv:2611.05445`), pruning schema-inferred dependency edges via counterfactual sandbox execution removed 38.6% false-positive edges and lifted prerequisite tool recall@5 from 68.2% (dense embedding retrieval) to 89.4%.

> Source: LIBRA: Programmatic Induction of Executable Tool Libraries (arXiv:2611.05445)

---

### DO: Partition automated readiness repairs into static, ambiguity-refusing parametric, and checker-bound delegated contracts behind a zero-LLM MCP server

When building automated production-readiness, DevSecOps, or operational remediation tools for AI-generated ("vibe-coded") repositories over MCP, keep model inference out of the MCP server and avoid free-form LLM patching or trusting.

1. **Classify every rule's fix path upfront (`Static` / `Parametric` / `Delegated`)**: Serve **static content contracts** (idempotent templates with AST/file anchors, declared packages, and required.
2. **Enforce author-blind checker re-verification and full-suite regression revert**: Treat every `"fix applied"` report—whether applied from a static template, parametric extraction, or live IDE agent.

Tension with "DON'T: Equate test execution pass rate (TPR) with mock contract fidelity or allow agents to relax interaction assertions during repair" (agent-evaluation-quality.md): in `MockBench` (`arXiv:2610.14629`), coding agents author.
Tension with "DON'T: Let the model author raw diffs or full rewrites for declarative manifests" (agent-sandbox-safety.md): for single-field updates inside existing YAML/GitOps manifests (`KubeAstra`, `arXiv:2609.00227`), constrain the LLM.

**Scope:** `ProdPilot` (`v1.0.0rc1`) zero-LLM local stdio MCP server auditing, repairing, gating, and deploying `Node.js 20 LTS` (`Express`, `28` rules) and `React 18` (`Vite 5`, `22` rules) projects across a frozen `50`-rule production-readiness.

**Evidence:** - **93.5% of real-world readiness violations need zero LLM code (`arXiv:2611.17381`, Table V & Section VII-B)**: Across `50` rules, `28` (`56.0%`) are static templates, `16` (`32.0%`) are parametric extractions, and only `6` (`12.0%`: `4`.

> Source: ProdPilot: A Layered Model Context Protocol System for Automated Production Readiness and Deployment of Vibe-Coded Projects (arXiv:2611.17381)

---

## Related Skills

- [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md) — Vet third-party agent skill bundles synchronously at the pre-tool load boundary (`skill.load` / `tool.pre_call`.
- [`skeptical-mcp-state-parameter-override`](../skills/skeptical-mcp-state-parameter-override/SKILL.md) — Harden Model Context Protocol (MCP) tool boundaries against LLM parameter omission, placeholder fabrication.
- [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md) — Distill stepwise tool-verified self-correction trajectories into reusable solver-facing text skills without.
- [`behavioral-rubric-guided-harness-evolution`](../skills/behavioral-rubric-guided-harness-evolution/SKILL.md) — Decouple trajectory failure diagnosis from concrete harness edits by synthesizing implementation-agnostic.
- [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md) — Orchestrate multi-stage, multi-agent asset and document pipelines in plain Markdown without imperative glue code.
- [`complementary-wake-sleep-harness-self-improvement`](../skills/complementary-wake-sleep-harness-self-improvement/SKILL.md) — Evolve frozen-model agent harnesses across streaming task batches without localized forgetting by separating fast.
- [`capability-matched-skill-adaptation`](../skills/capability-matched-skill-adaptation/SKILL.md) — - Audit and adapt agent skills (SKILL.md) across four executor capability bottlenecks—tool execution, context.
- [`observation-dependency-step-fusion`](../skills/observation-dependency-step-fusion/SKILL.md) — Reduce multi-step tool-use reasoning rounds and inference cost in `CodeAct` and programmatic tool agents by fusing.
- [`capability-aware-skill-selection`](../skills/capability-aware-skill-selection/SKILL.md) — How to select which skills to load into an LLM agent's bounded context window.
- [`skill-evolution-defense`](../skills/skill-evolution-defense/SKILL.md) — How to harden autonomous skill generation and evolution loops against adversarial injection.
- [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md) — How to design agent skills that transfer reliably across tasks.
- [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md) — - Revise existing agent skill guidance without task-specific verifiers by extracting AST-indexed operational.
- [`decoupled-interface-action-repair`](../skills/decoupled-interface-action-repair/SKILL.md) — Decouple an agent's semantic action commitment (which operation and typed arguments are intended) from its.
- [`hybrid-sandbox-skill-intent-audit`](../skills/hybrid-sandbox-skill-intent-audit/SKILL.md) — Audit third-party or candidate Markdown agent skills (`SKILL.md` bundles) before admission by combining.
- [`counterfactual-tool-dependency-induction`](../skills/counterfactual-tool-dependency-induction/SKILL.md) — - Induce runtime-verified tool dependency graphs ahead of time without task trajectories by synthesizing per-tool.
- [`rag-evidence-triage`](../skills/rag-evidence-triage/SKILL.md) — Classify retrieved evidence as sufficient, insufficient, or conflicting using internal model representations.
- [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Run automated harness evolution (prompts, control flow, tools, memory, context management, skills around a frozen.
- [`knowledge-compounding-loop`](../skills/knowledge-compounding-loop/SKILL.md) — How to consolidate raw agent execution traces into persistent structured knowledge that compounds across iterations, survives skill rollbacks, and informs future skill proposals.

## Sources

- [Optimal Skill Selection (arXiv:2608.19993)](https://arxiv.org/abs/2608.19993)
- [Break It Down, Pass It On (arXiv:2608.20274)](https://arxiv.org/abs/2608.20274)
- [Zero-Shot Self-Orchestration with Ledger-Based Control (arXiv:2608.26480)](https://arxiv.org/abs/2608.26480)
- [WikiSkill (arXiv:2608.27454)](https://arxiv.org/abs/2608.27454)
- [Knowing Before Answering (arXiv:2608.27661)](https://arxiv.org/abs/2608.27661)
- [arXiv:2608.28930 (arXiv:2608.28930)](https://arxiv.org/abs/2608.28930)
- [EvoSkill Injection (arXiv:2608.30429)](https://arxiv.org/abs/2608.30429)
- [Don't Let the Model Write the YAML (arXiv:2609.00227)](https://arxiv.org/abs/2609.00227)
- [ExecRetrieval: Measuring the Functional-Correctness Gap in Code-Embedding Retrieval (arXiv:2609.01865)](https://arxiv.org/abs/2609.01865)
- [Speculative Macro Commit for Faster Tool-Using Agents (arXiv:2609.03236)](https://arxiv.org/abs/2609.03236)
- [The Natural Language Interaction Protocol and Standard for AI Agents (arXiv:2609.04135)](https://arxiv.org/abs/2609.04135)
- [arXiv:2609.08175 (arXiv:2609.08175)](https://arxiv.org/abs/2609.08175)
- [RobustSGPO (arXiv:2609.09646)](https://arxiv.org/abs/2609.09646)
- [The Last AI Built by Humans (arXiv:2609.11873)](https://arxiv.org/abs/2609.11873)
- [Protocol-Preserving Context Trimming for Agentic Workflows: Benefits, Failure Regimes, and Budget Guardrails (arXiv:2609.16461)](https://arxiv.org/abs/2609.16461)
- [arXiv:2609.24972 (arXiv:2609.24972)](https://arxiv.org/abs/2609.24972)
- [arXiv:2609.31186 (arXiv:2609.31186)](https://arxiv.org/abs/2609.31186)
- [SkillDRE: Dual-Stage Red-Team Evolution of Agent Skills via Pre-Execution and Runtime Feedback (arXiv:2609.32400)](https://arxiv.org/abs/2609.32400)
- [arXiv:2609.39607 (arXiv:2609.39607)](https://arxiv.org/abs/2609.39607)
- [Executable but Unfaithful: Mock Object, Stub, and Assertion Generation by LLMs and Coding Agents (arXiv:2610.14629)](https://arxiv.org/abs/2610.14629)
- [arXiv:2610.29139 (arXiv:2610.29139)](https://arxiv.org/abs/2610.29139)
- [arXiv:2610.30157 (arXiv:2610.30157)](https://arxiv.org/abs/2610.30157)
- [Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance (arXiv:2610.32555)](https://arxiv.org/abs/2610.32555)
- [arXiv:2610.33024 (arXiv:2610.33024)](https://arxiv.org/abs/2610.33024)
- [Matched Capabilities, Different Behaviors: A Controlled Study of MCP and CLI Interfaces for Language Agents (arXiv:2610.34298)](https://arxiv.org/abs/2610.34298)
- [arXiv:2610.35316 (arXiv:2610.35316)](https://arxiv.org/abs/2610.35316)
- [arXiv:2610.35434 (arXiv:2610.35434)](https://arxiv.org/abs/2610.35434)
- [arXiv:2610.37738 (arXiv:2610.37738)](https://arxiv.org/abs/2610.37738)
- [arXiv:2610.37901 (arXiv:2610.37901)](https://arxiv.org/abs/2610.37901)
- [arXiv:2611.05088 (arXiv:2611.05088)](https://arxiv.org/abs/2611.05088)
- [arXiv:2611.05139 (arXiv:2611.05139)](https://arxiv.org/abs/2611.05139)
- [LIBRA: Programmatic Induction of Executable Tool Libraries (arXiv:2611.05445)](https://arxiv.org/abs/2611.05445)
- [arXiv:2611.06897 (arXiv:2611.06897)](https://arxiv.org/abs/2611.06897)
- [arXiv:2611.07689 (arXiv:2611.07689)](https://arxiv.org/abs/2611.07689)
- [Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement (arXiv:2611.08318)](https://arxiv.org/abs/2611.08318)
- [arXiv:2611.10261 (arXiv:2611.10261)](https://arxiv.org/abs/2611.10261)
- [The Devil Wears Markdown: Detecting Malicious Intent Hidden in AI Agent Skill Instructions through Hybrid Static, Dynamic, and Agentic Analysis (arXiv:2611.10830)](https://arxiv.org/abs/2611.10830)
- [ProdPilot: A Layered Model Context Protocol System for Automated Production Readiness and Deployment of Vibe-Coded Projects (arXiv:2611.17381)](https://arxiv.org/abs/2611.17381)
- [Beyond Plain MCP: Do Decision Models and Code Mode Make Tool Use Cheaper and Faster? (arXiv:2611.19123)](https://arxiv.org/abs/2611.19123)
- [Do Rule-Based Tools Help LLMs Translate Endangered Uralic Languages in the Prompt or over MCP? (arXiv:2611.19439)](https://arxiv.org/abs/2611.19439)
- [arXiv:2611.22299 (arXiv:2611.22299)](https://arxiv.org/abs/2611.22299)
- [CompAct-Bench: A Benchmark for Working-Context Compaction in Long-Horizon Agent Tasks (arXiv:2611.25673)](https://arxiv.org/abs/2611.25673)
- [Self-Evolving Beyond Human-Crafted Experience for EDA Scripting (arXiv:2611.26912)](https://arxiv.org/abs/2611.26912)
- [VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations (arXiv:2611.32480)](https://arxiv.org/abs/2611.32480)
- [CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research (arXiv:2611.37495)](https://arxiv.org/abs/2611.37495)
- [arXiv:2611.41288 (arXiv:2611.41288)](https://arxiv.org/abs/2611.41288)
- [Sentinel: Vetting Agent Skills at the NLIP Tool Boundary (arXiv:2612.09027)](https://arxiv.org/abs/2612.09027)
- [Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic Recursive Self-Improvement for AI Inference Infrastructure (arXiv:2612.10445)](https://arxiv.org/abs/2612.10445)
- [arXiv:2612.14864 (arXiv:2612.14864)](https://arxiv.org/abs/2612.14864)
