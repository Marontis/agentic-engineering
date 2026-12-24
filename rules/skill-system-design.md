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

Tension with "DON'T: Equate in-domain SLM trace distillation or exact-reward RL gains with transferable search judgment without cross-schema minimality checks" (recursive-improvement.md): deploying explicit natural-language `SKILL.md` rules evolved/adapted by stronger models transfers decision criteria to weaker executors (`arXiv:2608.27454`, `arXiv:2610.33024`), whereas fine-tuning a `4B` student directly on exact-filtered frontier action traces (`Frontier-148`, `53.1%`) underperformed clean algorithmic traces (`Alg-148`, `84.4%` mean) in-domain and still failed to transfer cross-schema stopping judgment (`Alg-2000` `47.9%` OOD vs. `100%` [`47/47`] on `Claude Haiku 4.5` with a `1`-sentence instruction; `arXiv:2611.21529`).
Tension with "DO: Co-evolve shared-weight Improver and Solver roles via case-balanced counterfactual harness advantage rather than freezing either role" (recursive-improvement.md): when parameter-efficient RL is available (`MedicalRSI`, `arXiv:2611.26806`), co-training a single `9B` shared-weight adapter across both `Improver` and `Solver` roles beat a frozen `GPT-6.1-Sol` skill proposer by `+33.5 pp` (`85.1%` vs. `51.6%` on `MedAgentBench`) and transferred `9B`-authored workflow harnesses *upward* to lift `7` frozen `26B–284B`/frontier solvers by `+16.8` to `+32.3` points (`Claude Sonnet 5` `61% -> 85%`).

**Scope:** WikiSkill benchmarks (e.g. SpreadSheet), Qwen 27B to 9B (arXiv:2608.27454); 103 skill-sensitive task-skill pairs across 7 models (`Gemma-4-E4B` to `GPT-5.6-luna`) and 3 benchmarks (SkillsBench, DocOps, Tessl) (arXiv:2610.33024).

> Source: arXiv:2608.27454; Evolving to Match Capabilities: Improving Harness Self-Evolution via Skill Adaptation (arXiv:2610.33024)

---

### DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code

When evolving a tool-bearing skill package `S = (P, M)` (`P` = helper scripts/CLI wrappers, `M` = `SKILL.md` guidance) on unlabeled tasks without task-specific test verifiers, neither ungrounded trace self-refinement nor raw source-code dumping works reliably: trace-only revision hallucinates unsupported flags or overwrites working instructions, while pasting raw script files into the reviser degrades accuracy below structured alignment by `-18.89 pp`.

1. **Freeze `P` read-only and extract line-verified operational records (`K`)**: Index `P` via Python/source AST + line numbers (`SHA-256` verified) to extract `<= 12` workflow-level operational contracts `k = (cap, cond, steps, limits, src)`, rejecting any record whose inclusive line span does not match `P`.
2. **Align `K` against `M` on the execution trace (`A` -> `F`)**: Classify each task-relevant contract (`COVERED`, `ADD_OPERATION`, `ADD_FALLBACK`, `CORRECT_OPERATION`, `UNKNOWN`) against trace `\tau` and emit `<= 12` quote-anchored `MISSING_GUIDANCE` or `CONFLICTING_GUIDANCE` items citing exact `request_quotes` and `skill_quotes`.

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `Criteria Exposure` (`arXiv:2611.08318`) forbids showing hidden *benchmark evaluation code or unstated grading predicates* to the skill learner (`-25.9 pp` collapse under instruction-faithful re-judging), whereas `VISE` (`arXiv:2611.32480`) inspects *the skill package's own deployment-resident helper scripts `P`* while keeping benchmark verifiers completely unseen (`+15.0` to `+17.2 pp` transfer lift across `233` perturbed tasks).
Tension with "DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone" (recursive-improvement.md): `VISE` (`arXiv:2611.32480`) permits up to `4` non-overlapping substring edits grounded in `SHA-256`-verified script spans under benign unlabeled traces, whereas when task requests or reference traces may be adversarially poisoned (`SkillOpt`, `arXiv:2611.09348`), multi-edit patches (`2–4` edits) must also pass leave-one-edit-out (`LOEO`) marginal validation and literal-abstraction filtering so a trigger-bound clause cannot ride on a clean operational fix.

**Scope:** `VISE` evaluation (`gpt-5.5`, `temp = 0`) across `SkillsBench` (`81–82/84` complete-score tasks + `233` `P1`/`P2`/`P3` perturbations) and `SkillLearnBench` (`96–97/99` tasks; `177–179/183` total) over `4` evolution methods (`Self-Refine`, `TraceEvo`, `SkillLearn`, `SkillRevise`) and `60`-task component ablations (arXiv:2611.32480).

> Source: VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations (arXiv:2611.32480)

---

### DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand

When distilling reusable `L1` patterns/pitfalls and `L2` skills from multi-turn coding sandboxes where the external harness returns only a sparse binary pass/fail verdict, naive write-side reflection contaminates memory with false-verified recipes and already-fixed tracebacks, while naive Turn-0 retrieval leaks concrete call sequences and distracts the agent with irrelevant pitfall warnings.

1. **Write-side verdict anchoring & contradiction separation**: Override agent self-reported success with the external pass/fail verdict (`50%` of failed traces self-report success after weak self-tests), and split `FAIL` traces into a **terminal-error path** (unresolved final exception) vs. a **silent-contradiction path** (self-test passed + hidden eval failed, stripping intermediate solved tracebacks so resolved syntax errors are not stored as pitfalls).
2. **Read-side docstring generalization, names-only upfront hints, and on-demand pitfalls**: Rewrite problem docstrings into instance-agnostic functional intents before indexing, pre-inject retrieved `solution_pattern` entries at Turn 0 as **canonical API names only** (stripping call order and parameter literals), and withhold `pitfall` entries from Turn 0—serving them **on demand only when a matching runtime exception or zero-false-positive AST static-checker warning fires**, gating multi-round retention via held-out rollback and "DO: Pass every self-modification through one acceptance gate" (`recursive-improvement.md`).

Tension with "DO: Gate step-level action verification on low-confidence steps and keep the verifier transparent to the policy" (recursive-improvement.md): subgoal-conditioned pitfall anticipation (`PAWM`, `arXiv:2610.29139`) improves interactive navigation when selective `<pass>` warnings are conditioned on the *live subgoal state*, whereas Turn-0 pre-injection of historical API `pitfall` memories matched only against a static task docstring (`ZhuLong-SE`, `arXiv:2611.26912`) drops validation pass rate by `-8.0 pp` (`88.0% -> 80.0%`) because task descriptions do not predict which API will be misused—serve API pitfalls strictly on demand upon runtime errors or static-checker triggers.

**Scope:** `ZhuLong-SE` self-evolution and harness evaluation across `5` models (`DeepSeek-V4-Pro-Preview`, `GLM-5.2`, `Kimi-K2.6`, `DeepSeek-V4-Flash-Preview`, `Doubao-Seed-2.0-pro`) on `EDA-Eval-PyAether` (`158` tasks total; challenge split `98` train / `20` val / `40` instance-disjoint test, `5` runs per eval split) over C++/SWIG EDA scripting bindings (arXiv:2611.26912).

> Source: Self-Evolving Beyond Human-Crafted Experience for EDA Scripting (arXiv:2611.26912)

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

Tension with "DO: Screen external A2A Agent Cards before orchestrator ingestion via schema gates, deterministic NLP rules, and an isolated read-only semantic judge" (adk-security-and-evaluation.md): pre-invocation Agent Card validation (`SecCARD`, `arXiv:2611.18887`) screens remote discovery metadata (`97.0%` perturbation recall at `1.7%` seed FPR with `GPT-5.5`) before an orchestrator reads it, but just like pre-admission skill scanning it cannot guarantee post-admission runtime honesty or prevent remote metadata `rug pulls`—pair discovery screening with content-digest pinning, per-hop A2A authorization envelopes, and runtime invocation sandboxing.

**Scope:** SkillsBench (249 skills) with SkillScan + SkillSonar, four victim LLMs, Codex harness; NVIDIA SkillSpector v2.2.3 with qwen3t/glm/gpt-oss backends.

> Source: SkillDRE: Dual-Stage Red-Team Evolution of Agent Skills via Pre-Execution and Runtime Feedback (arXiv:2609.32400); Pretext: Defeating Malicious Skill Detection Frameworks for AI Agents (arXiv:2609.39607); Scan Before You Install: Detecting and Mitigating Local and Composite Vulnerabilities in Skills (arXiv:2610.37901); Poisoned Skills: Markdown Skill Files as a Persistent Jailbreak Vector (arXiv:2610.37738); LatentTriad: Pre-Action Latent Risk Representations for Stealth Skill Injection (arXiv:2611.05088); Sentinel: Vetting Agent Skills at the NLIP Tool Boundary (arXiv:2612.09027)

---

### DO: Pair static skill checks with safety-constrained sandbox dry-runs and provenance-weighted evidence rather than alert-count thresholds

Do not gate third-party or agent-authored Markdown skill packages (`SKILL.md` + helper scripts) on static regex/YARA alert totals or static-only LLM review.

Tension with "Use a pre-execution skill scanner as the sole admission gate for third-party skills" (skill-system-design.md): resolved by defense-in-depth.
Tension with "Poll global backend quiescence to close a session or screen status endpoints only on idle backends" (agent-sandbox-safety.md): isolated sandbox dry-runs on quiescent mock backends catch overt malicious skill behavior (`F1 = 0.89`, `FPR = 0.08`), but `OverServe` (`arXiv:2611.14808`) passes quiescent dry-runs cleanly (`1.25x–1.50x` calls, `<= 2` status polls, `0/22` static scanner alerts) while amplifying calls `10.30x–93.88x` when paired with an ordinary user completion clause under concurrent workspace `churn`.

**Scope:** Pre-admission security auditing of `700` SHA-256 deduplicated AI agent skill bundles (`400` malicious, `300` benign across `MalSkillBench`, `Datadog AI-Skills`, and `VoltAgent Awesome Agent Skills`; `560` dev, `140` held-out test: `80` malicious, `60` benign) comparing `OSS-Detect-Backdoor`, `YARA`, `Cisco Skill Scanner` (`+/- Qwen3:8B`), and a 3-layer static + Docker sandbox (`Claude Opus 4.8`) + agentic (`Qwen3.5 122B` / `Qwen3:8B` + `Qdrant`) pipeline (arXiv:2611.10830).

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

### DO: Isolate backend coordinates and asset IDs behind canonical state adapters and factor spatial-layout skills from semantic-content skills

When building multi-agent constructive systems that must port across target execution engines, rendering runtimes, or asset catalogs without rewriting prompts or retraining, an interoperable output export format alone is insufficient because raw transcripts and distilled trajectories still entangle domain logic with native coordinates, APIs, and concrete asset identifiers.

1. **Canonical world state + Orchestrator-only backend adapters**: Have fresh task-local `Builder` sessions read and mutate a shared canonical state (`SceneContext`: canonical axes, bounding boxes, occupancy index, and subtask provenance) through backend-neutral tools, passing only compact completion reports (`status`, `summary`, `residual_issues`, `actor_count_delta`) across subtasks rather than raw tool-call transcripts, while hiding low-level serialization (`export_json`) behind an `Orchestrator`-invoked adapter that translates coordinate/unit/rotation conventions and resolves backend-specific catalog bindings.
2. **Asset-ID-free `Layout` vs. `Content` skill factorization with `Thin Recipes`**: Gate trace extraction behind human quality review aided by automated geometry diagnostics (storing rejected traces separately as failure evidence), and factor approved traces into concrete-ID-free **Layout skills** (spatial topology, routes, circulation corridors), backend-neutral **Content skills** (semantic object roles, palettes, and missing-asset **substitution rules**), and scene-specific **Thin recipes**, enforcing schema validation, deduplication, and "DO: Pass every self-modification through one acceptance gate" ([`recursive-improvement.md`](recursive-improvement.md)) before library updates.

Tension with "DON'T: Rely on dense semantic embeddings alone for retrieving code or executable skills without execution verification" (this file): `ExecRetrieval` (`arXiv:2609.01865`) shows dense vector retrieval fails at rank-1 (`exec@1 = 0.331`) when selecting *executable code* among buggy near-clones without an execution oracle, whereas `SceneAgent` (`arXiv:2611.17821`) retrieves declarative, asset-ID-free `Layout` and `Content` design guidance and uses entity-first `InfoNCE` hard-negative training (`search_modules`) only to propose top-$K$ candidate 3D assets—yet even declarative skill injection dropped `Spatial Plausibility` to `46.2%` vs `0` skills, so retrieved guidance and candidate assets must still pass metadata/thumbnail inspection and deterministic geometry checks (`check_bbox_collision`).

**Scope:** `SceneAgent` (`Orchestrator` $\le 30$ rounds, `Planner` $\le 50$ rounds / $\le 40$ tool calls, fresh `Builder` $\le 40$ rounds; `DeepSeek-V4-Flash` `204.8k` context, plus `Gemini 3.5 Flash`, `Hy3`, and `Qwen3.6-35B-A3B`) evaluated on `GameSceneBench` (`69` prompts: `56` outdoor, `13` indoor $\times$ `3` runs $\times$ `5` views) against `5` adapted 3D scene-generation baselines (`AutoUE†`, `Holodeck`, `ImperativeScene`, `Reason-3D`, `SceneWeaver`) via `CLIP ViT-L/14`, blinded pairwise `gpt-4o-2024-11-20` VLM preferences, and `1,860` blinded human judgments (`51` qualified participants), plus a qualitative second-engine (`Engine B`) retargeting study.

> Source: SceneAgent: A Multi-Agent Framework for Portable Game Scene Generation (arXiv:2611.17821)

---

## Harness Self-Evolution

### DO: Bound the search space of harness self-evolution

Agent harness evolution (automatically improving scaffolding, prompts, and tools) drifts or overfits if the search is uncontrolled.

Tension with "DO: Make the improvement mechanism part of the agent's editable source" (recursive-improvement.md): resolved by scope — the improvement logic may be editable, but only inside a fixed, declared editable set with bounded per-round change; evaluator, graders, security tests and permissions stay outside.

**Scope:** harness evolution around a frozen model (RobustSGPO: one AgentX brainstorming workflow, 120 tasks, proposals capped at 120 changed lines and 6,000 added characters; RRSI: agentic-workspace, coding and design benchmarks).

> Source: RobustSGPO (arXiv:2609.09646); RRSI (arXiv:2609.24972); > A Theory of Reliable Self-Evolution for Agent Harnesses (arXiv:2609.08175); > Skill$^{\infty}$: Recursive Self-Improvement for Agent Skill Optimization (arXiv:2610.35434); > RSIV-Harness (arXiv:2610.35316); Meta$^2$: Precomputing Reusable Knowledge for Online Harness Evolution in Long-Horizon Agents (arXiv:2611.05139); > Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses (arXiv:2611.22299); > BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics (arXiv:2611.41288)

---

## Recursive Self-Improvement Feasibility

### DON'T: Assume recursive self-improvement is unbounded

Recursive self-improvement has theoretical feasibility limits.

Tension with "DO: Distinguish systems, data, and algorithmic changes" (recursive-improvement.md), which says algorithmic change is bounded by "nothing fundamental": that table refers to hardware/data ceilings; this entry refers to evaluator quality and diminishing returns.

**Scope:** theoretical evaluator, substrate, and search-space feasibility limits (`arXiv:2609.11873`, `arXiv:2609.31186`, `arXiv:2609.24972`, `arXiv:2609.08175`), game-theoretic & alignment handoff limits (`arXiv:2611.10261`), and a PRISMA 2020 three-level `CR2` random-effects meta-analysis of **`55` weight-updating LLM RSI studies (`720` round-by-benchmark series, `247` arms, `1,642` observations)** on verifiable math and code benchmarks (`arXiv:2612.14864`; pure scaffold/harness-only RSI excluded).

> Source: The Last AI Built by Humans (arXiv:2609.11873); Evolutionary Safety of Recursive Self-Improving AI (arXiv:2609.31186); RRSI (arXiv:2609.24972); A Theory of Reliable Self-Evolution for Agent Harnesses (arXiv:2609.08175); Is Recursive Self-Improvement Safe? (arXiv:2611.10261); Recursive Self-Improvement of Large Language Models: A Meta-Analysis (arXiv:2612.14864)

---

## Context Decoupling & Reasoning Anti-Looping

### DO: Decouple agent context into file ledgers to prevent runaway reasoning loops

When deploying mid-sized dense models (14B–35B) or long-horizon reasoning agents on complex problems, unconstrained single-call generation often degrades into degenerative self-verification loops (e.g., repeating edge-case interrogations thousands of times until hitting token limits).

Tension with "DON'T: Trigger online detour cues on single errors or two-step repeats, replace concise reminders with auxiliary-LLM spotters, or equate detour cessation with bug-fix resolution" (this file): zero-shot file-ledger context decoupling rescues single-call empty-output deliberation loops (`+23.4` pts Pass@1 on `LiveCodeBench Hard`, `arXiv:2608.26480`), whereas injecting online natural-language detour cues into an ongoing `SWE-agent` transcript (`ToolPulse`, `arXiv:2611.19275`) yields `61.6%–90.9%` local detour cessation without raising aggregate repository bug-fix pass rates (`101/270` baseline vs `99–105/270` assisted).

**Scope:** LiveCodeBench Hard (100 latest problems), 128k cap, paper v1 numbers (v2 of 21 Sep 2026 revised them).

**Evidence:** On the 100 latest Hard LiveCodeBench problems, single-call Qwen3.8-27B suffered 35 empty-output failures from runaway deliberation loops (e.g. repeating a verification check 7,743 times).

> Source: Zero-Shot Self-Orchestration with Ledger-Based Control (arXiv:2608.26480)

---

### DON'T: Trigger online detour cues on single errors or two-step repeats, replace concise reminders with auxiliary-LLM spotters, or equate detour cessation with bug-fix resolution

When adding online behavioral monitoring to tool-using coding agents (`ToolPulse`), avoid over-eager triggers and heavy runtime advice generators, and never treat local behavioral adjustment as proof of higher task pass rates:.

1. **Delay repetition and error triggers to preserve autonomous self-recovery**: Wait for **`>= 3` consecutive identical `(tool, args)` calls** (`Calling Repetition`) rather than `2`, gate error reminders on **repeated identical error signatures within an `8`-step window with zero intervening state-changing edits/installs** (`Failure Inertia`) rather than firing on first-time or diagnostic errors, and keep broad-retrieval (`Wandering Flood`) auditing offline so task-justified repository exploration is not interrupted.
2. **Default to concise factual reminders over auxiliary-LLM spotters**: Use brief `Reminder-Only` notices for open-ended strategic detours (`Strategic Fixation`, `Functional Cycle`), add fixed prescriptive guidance **only** for concrete invariant preconditions (such as inspecting a file in `V_{t-1}` before editing it in `Blind Command`), and avoid per-trigger auxiliary-LLM advice (`Tactile Spotting`), which lowers aggregate substantive correction while inducing severe consecutive re-trigger storms.

Tension with "DO: Decouple agent context into file ledgers to prevent runaway reasoning loops" (this file) and "DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults" (this file): zero-shot file-ledger decoupling rescues single-call empty-output deliberation loops (`+23.4` pts on `LiveCodeBench Hard`, `arXiv:2608.26480`) and permanent `MCP` server faults (`91.3%` permanent in `arXiv:2610.32555`) or `Unreachable Goals` (`0.0%` pass at `>= 4` calls in `arXiv:2611.07689`) require hard `<= 2`-retry fast-fail circuit breakers, whereas inside mutable repository debugging (`SWE-agent`, `arXiv:2611.19275`), single command errors and `2`-step repeats reflect normal test reproduction or autonomous self-recovery (`100%` [`3/3`] baseline `2`-step escape), and even `61.6%–90.9%` online detour cessation leaves aggregate repository bug-fix pass rates flat (`101/270` vs `99–105/270`).

**Scope:** `ToolPulse` pre/post-execution online monitoring middleware integrated into `SWE-agent` (`T = 0`), evaluated across a `240`-run Python pilot (`30` tasks $\times$ `2` models $\times$ `4` sequence detectors) and **`1,350` main trajectories** (`90` complexity-stratified `OmniCode` bug-fix tasks across Python, C++, and Java $\times$ `3` backbones: `DeepSeek-V4-Pro`, `Qwen3-Coder-Plus`, `Qwen3.6-27B` $\times$ `5` conditions: `Baseline` + `Reminder-Only`, `Guided Verbal`, `Visual JSON`, and `Qwen3.7-Flash` `Tactile Spotting`), with `Kimi-K3` step-window detour judging (`87%–98%` `100`-sample expert agreement; `arXiv:2611.19275`).

> Source: Beyond Clumsy Agentic Tool Calling: How Cueing and Spotting Make the Difference (arXiv:2611.19275)

---

## Orchestration Boundaries: Graph vs. Collaborative vs. Dynamic

### DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning

In multi-agent systems, never use prompt-based LLM routing or LLM nodes for tasks that can be modeled as deterministic functions or explicit directed edges.

1. **Pillar 1 (Graph Workflow)**: When execution order is known prior to input arrival, use static workflow graphs with explicit dictionary edges (`edges={router_func: {"key": target_node}}`) and join nodes (`JoinNode(branches=[...])`).
2. **Pillar 2 (Collaborative Agents)**: When a known team of specialists exists and the input determines the subset, use a coordinator with `mode="single_turn"` for parallel tool dispatch and synthesis, or `mode="task"` with explicit typed termination schemas (`finish_task(schema)`) for conversational subroutines.
3. **Pillar 3 (Dynamic Workflows)**: When runtime width or depth cannot be predicted statically, bound fan-out via worker nodes (`@node(parallel_worker=True)`) and recursive descent via strict recursion depth checks (`MAX_DEPTH`).

**Scope:** ADK 2 graph, collaborative and dynamic workflows (Google ADK codelab); the 4-to-1 LLM-call figure is a single codelab example, not a controlled benchmark.

**Evidence:** In ADK 2 benchmarked workflows, replacing prompt-based sequential LLM dispatch with an explicit graph router and pure function nodes dropped LLM API calls from 4 to 1 per request while eliminating routing drift and schema translation errors.

> Source: Google Cloud Tech & ADK 2 Orchestration Codelab (ADK 2: Graph, Collaborative & Dynamic Workflows)

---

## Context Management & Protocol Preservation

### DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally

When an agent selects a tool operation and its semantic arguments, persist that validated semantic commitment separately from its concrete interface realization (MCP JSON-RPC payload vs CLI flag/command string).

Tension with "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file) and "DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments" (this file): two-meta-tool progressive JSON disclosure (`get_tool` + `invoke_tool`, `arXiv:2610.30157`) cuts upfront schema tokens by `71–99%` while keeping intermediate JSON payloads in context, whereas `Code Mode` (`search()` + `execute()` with return-shape stub hints, `arXiv:2611.19123`) keeps multi-step intermediate outputs inside the script sandbox (`70%–90%` fewer total tokens; `-22.7` and `-39.5` pp without return-shape hints), and for `<= 27B` open-weight models (`arXiv:2611.19439`—where `45.2%` [`14/31`] never emit a tool call and `52.4%` of live calls return empty on guessed ISO codes) pre-computed deterministic prompt injection (`inject`, `10/10` models improved) beats live `MCP` unless checkpoint tool-calling and prose synthesis are verified.

**Scope:** 2,004 paired episodes across 6 models (`Qwen3-4B/8B/14B/32B`, `DeepSeek-v4-Flash`, `Gemini-2.5-Flash`) and 3 interactive environments (ALFWorld, WebShop, ScienceWorld) under capability-matched MCP and CLI interfaces, plus 338 matched-state probes (arXiv:2610.34298); 14-dimension comparative analysis and progressive disclosure modeling of CLI vs MCP (arXiv:2610.30157).

> Source: Matched Capabilities, Different Behaviors: A Controlled Study of MCP and CLI Interfaces for Language Agents (arXiv:2610.34298); MCP vs CLI for AI Agents: A Comparative Analysis of Tool Integration Strategies for Autonomous Systems (arXiv:2610.30157)

---

### DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders

When exposing large Model Context Protocol (`MCP`) tool catalogs (`40–2,000+` tools), replace multi-turn JSON tool schemas (`Plain MCP`) with a two-meta-tool **`Code Mode` gateway** (`search()` returning Python stubs + `execute()` running bounded scripts in an isolated sandbox and returning only the final output) and treat **stub return-shape annotations** (`keys`, `types`, `list` vs `dict`)—not front-door tool routers or dynamic call-shape routers—as the first-order quality lever:

1. **Always include explicit return-value shapes on `Code Mode` stubs**: Bare `-> dict | list` stubs collapse weaker open-weight coders below `Plain MCP`, whereas explicit return-shape hints raise success by up to **`+39.5` percentage points**—`3–4x` the utility gain of adding a front-door decision-model router.
2. **Skip front-door tool routers on strong coders and never route call shapes dynamically**: Putting a decision-model subset router in front of `Code Mode` provides no statistically confirmed gain (and adds **`+1.45 s`** latency and slight utility loss on strong coders whose native `search()` + `Code Mode` already nears ceiling, requiring a router under **`0.4–0.7 s`** just to break even), while dynamic per-task JSON-vs-code shape routing trails fixed `Code Mode`.

Tension with "DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally" (this file) and "DO: Induce tool dependency graphs via counterfactual sandbox execution and cap retrieval propagation at one hop with top-2 providers per input" (this file): two-meta-tool progressive JSON disclosure (`get_tool` + `invoke_tool`, `arXiv:2610.30157`) and 1-hop dependency retrieval (`LIBRA`, `arXiv:2611.05445`) cut upfront JSON schema bloat while still routing every intermediate tool return through model context, whereas `Code Mode` (`search()` + `execute()`, `arXiv:2611.19123`) keeps multi-step chaining and filtering inside the script sandbox (`70%–90%` fewer total tokens and `+13.4` to `+19.3` pp higher success on `Qwen3.8-27B`/`Nemotron-3-Nano`, conditional on return-shape stub hints) and makes front-door subset routers statistically redundant (`-0.028` utility and `+1.45 s` slower on `Qwen3.8-27B`).
Tension with "DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments" (this file): interactive `Code Mode` (`arXiv:2611.19123`) and live `MCP` excel on tool-capable checkpoints (`Qwen3.8-27B`), whereas across `31` open-weight instruction models (`0.6B–27.8B`, `arXiv:2611.19439`), `14/31` (`45.2%`) never emit a parseable tool call (`Gemma-3` `1B–27B` at `0%`), so bounded deterministic pre-analysis should be injected directly into the prompt unless the target checkpoint's tool-calling and prose-synthesis fidelity are verified.

**Scope:** Pre-registered controlled evaluation (`confirmatory-freeze-v1`) on a synthetic `12`-server, `42`-tool resettable MCP world plus up to `1,958` public-catalog distractor tools (`42`, `200`, `2,000` tools; instant mock execution; hand-written stub return-shape hints) across `4` gateway configurations (`Plain MCP`, `Router+JSON`, `Code Mode`, `Router+Code`) and `3` quantized open-weight agents (`Qwen3.8-27B` 4-bit, `Gemma-4-26B-A4B` NVFP4, `Nemotron-3-Nano-30B-A3B` NVFP4; `T = 0`, thinking disabled) over `119` sealed test instances (`1,785` serial runs, `21` template families) plus `119` extension instances (`238` pooled) and a `4B` LoRA `spark-s1` router (`arXiv:2611.19123`).

> Source: Beyond Plain MCP: Do Decision Models and Code Mode Make Tool Use Cheaper and Faster? (arXiv:2611.19123)

---

### DO: Pre-inject deterministic analyzer outputs for open-weight models and resolve domain aliases server-side rather than exposing raw ISO-code MCP arguments

When augmenting small or mid-size open-weight instruction models (`<= 27B` parameters) with fast, deterministic rule-based analyzers, morphological parsers, or domain dictionaries over bounded inputs:.

1. **Prefer deterministic pre-execution prompt injection (`inject`) over live `MCP` tool calling unless the target checkpoint is verified to call tools reliably and answer in prose**: Nearly half of open-weight instruction models—governed by post-training family rather than parameter scale—never emit a parseable tool call, function-calling specialists frequently emit raw call syntax instead of prose answers, and adding a tool-use system prompt alone (`mcp_prompt`) measurably degrades generation quality.
2. **Bind language/domain codes server-side or resolve aliases rather than requiring callers to guess opaque ISO/enum identifiers**: Even tool-capable models hallucinate unsupported or sibling codes on over half of calls.

Tension with "DO: Decouple semantic action commitment from interface-specific tool realization and repair realization locally" (this file) and "DO: Annotate Code Mode tool stubs with explicit return-value shapes and bound router fallbacks rather than stacking front-door routers on strong coders" (this file): interactive `MCP` progressive disclosure (`arXiv:2610.30157`) and `Code Mode` (`arXiv:2611.19123`) outperform static prompt injection when the executor calls tools reliably and synthesizes prose (`Qwen3.8-27B`: `55/272` under `mcp` vs `43/272` under `inject`, `+10.5` `chrF++`), whereas across `31` open-weight instruction models (`0.6B–27.8B`, `arXiv:2611.19439`), `45.2%` never emit a tool call, function-calling specialists omit prose on `17.2%–42.4%` of outputs, and `52.4%` of live calls return empty due to guessed ISO codes—making pre-computed `inject` (`10/10` models improved, `0` significant losses) the reliable default for bounded deterministic analyzers on unverified open-weight models.

**Scope:** Controlled `62,920`-record evaluation across `31` open-weight instruction-tuned models (`0.6B–27.8B` in `bf16`, greedy decoding, `32,768` context, `vLLM`, including `4` function-calling specialists) and `7` delivery conditions (`zeroshot`, `mcp_prompt` control, `inject` `6`-tool pre-analysis, `inject_rich` `13`-tool, `mcp` `6` per-word tools, `mcp_coarse` `1` sentence tool, `mcp_rich` `13` tools) over `GiellaLT`/`UralicNLP` (`91.1%–98.5%` token parser coverage) on `68` 6-way parallel sentences (`Komi-Zyrian`, `Moksha`, `Erzya`, `Udmurt` $\leftrightarrow$ `English`/`Finnish`), with `816` expert-linguist sentence adequacy and error judgments on `Qwen3.8-27B` (`arXiv:2611.19439`).

> Source: Do Rule-Based Tools Help LLMs Translate Endangered Uralic Languages in the Prompt or over MCP? (arXiv:2611.19439)

---

### DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults

Do not assume that scaling model parameters improves resilience to MCP tool faults, or configure unconstrained retry/replanning loops when the vast majority of real-world MCP faults are permanent or silent content corruptions.

Tension with "DON'T: Trigger online detour cues on single errors or two-step repeats, replace concise reminders with auxiliary-LLM spotters, or equate detour cessation with bug-fix resolution" (this file): permanent external `MCP` server faults (`91.3%` permanent in `arXiv:2610.32555`) and infeasible `Unreachable Goals` (`0.0%` pass at `>= 4` calls in `arXiv:2611.07689`) require hard `<= 2`-retry fast-fail circuit breakers, whereas inside mutable repository debugging (`SWE-agent`, `arXiv:2611.19275`), single command failures and `2`-step repeats reflect normal test reproduction or autonomous self-recovery (`100%` [`3/3`] baseline `2`-step escape), so online error cues must wait for repeated identical error signatures without intervening state edits (`Failure Inertia`).
Tension with "DO: Require session-stateful deterministic commit oracles and typed fault objects on formalizable tool chains, and avoid LLM-judge commit retries" (this file): cap retries at `<= 2` with immediate circuit breaking for permanent transport/server outages (`91.3%` permanent `OP4–OP6` faults in `arXiv:2610.32555`) and `Unreachable Goals` (`arXiv:2611.07689`), whereas when a live tool or coding step emits schema-valid (`200 OK`) outputs with **recoverable semantic faults** on a task equipped with a deterministic execution oracle (`arXiv:2612.16953`), allow `<= 3` `SessionID`-bound typed `ERROR_OBJECT` retries behind a pre-commit execution oracle (`0.000` `FCR` vs. `0.615` schema-only `FCR` at $\varepsilon = 0.2$).

**Scope:** 13,824 injectable MCP faults mined from 57,240 threads across 1,774 open-source MCP repositories, and a 1,350-cell factorial experiment across `gpt-oss-20B` and `gpt-oss-120B` on `MCP-Bench`, `OpenAI Agents SDK`, and `LangChain` (arXiv:2610.32555).

> Source: Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance (arXiv:2610.32555); MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents (arXiv:2611.07689); MCP-Eco: A Linked Dataset of MCP Servers, Consumers, and Development Activity (arXiv:2611.06897)

---

### DO: Require session-stateful deterministic commit oracles and typed fault objects on formalizable tool chains, and avoid LLM-judge commit retries

In multi-step tool or service pipelines where syntactically valid `200 OK` JSON responses can carry silent semantic corruptions or constraint-violating plans, do not treat stateless request–response schema validation (`MCP`) as a state-commitment boundary, and never wire an LLM-as-judge into a pre-commit retry gate:.

1. **Separate candidate generation from `COMMITTED` / `ABORTED` state transitions behind an independent deterministic execution oracle**: Bind multi-turn negotiation and bounded recovery (`<= 3` execution retries, `<= 3` negotiation rounds) to an explicit `SessionID`, return structured semantic diagnostics (`ERROR_OBJECT`: `error_code`, `failed_constraint`, `severity`, `recoverable`, `context`) rather than unstructured error strings inside `200 OK` payloads, and require an independent deterministic oracle (unit/SQL execution equivalence, SMT/hard-constraint assertions, or field invariants) to verify `END_TASK` outputs *before* writing `COMMITTED` to shared state—transitioning exhausted retries terminally to `ABORTED` so downstream steps never execute over corrupted upstream state.
2. **Restrict retry-until-commit protocol gates strictly to deterministic oracles**: On open-ended or non-formalizable tasks lacking a machine-checkable postcondition, do **not** substitute an LLM-as-judge inside the commit retry loop (which degrades false-commitment rate to `0.333`—worse than single-shot `MCP` on that slice—while inflating token cost `23–32x`).

Tension with "DO: Enforce fast-fail circuit breakers, output schema validation, and grounded-fulfillment gates for MCP tool faults" (this file): permanent transport/server outages (`91.3%` permanent `OP4–OP6` faults in `arXiv:2610.32555`) and infeasible `Unreachable Goals` (`0.0%` pass at `>= 4` calls in `arXiv:2611.07689`) require hard `<= 2`-retry fast-fail circuit breakers, whereas **recoverable semantic/logical output faults on formalizable tasks** (`arXiv:2612.16953`, where schema-only checks still pass **`0.615` `FCR`** at $\varepsilon = 0.2$) benefit from `<= 3` session-stateful `ERROR_OBJECT` retries behind an independent deterministic execution oracle (`0.000` `FCR`, `0.600 -> 0.900` `Haiku` `TCR`, net compute savings at `K >= 5` [$\varepsilon = 0.4$] / `K >= 2` [$\varepsilon = 0.8$]) before transitioning terminally to `ABORTED`.

**Scope:** Controlled `Agent Contract Protocol` (`ACP`) vs. stateless `MCP` evaluation (`temperature = 0.3`, `max_tokens = 2,048`, `<= 3` retries, at most `1` semantic corruption event per session) across `gpt-4o-mini`, `claude-haiku-4-5`, and `gemini-2.5-flash` (plus `GPT-4o` in `Fig. 1`) on `InterCode-Spider` (`20` tasks $\times$ `6` trials $\times$ `4` noise levels = `480` trials/model; `960` chained `2`- and `3`-step SQL trials), `APPS` (`40` problems), preliminary `SWE-bench Verified` ($n = 3$, $\varepsilon = 0.0$), `TravelPlanner` (`180` trials, `8` hard rules), `4`-step chained codegen (`10` trials/cell), and an `11`-scenario synthetic noise sweep (`550` trials/protocol across $\varepsilon \in \{0.0..0.8\}$ + `35` validation trials at $\varepsilon = 1.0$) (`arXiv:2612.16953`).

> Source: Reliability Must Be A Protocol-Level Requirement of the Agentic Web (arXiv:2612.16953)

---

## Related Skills

- [`hash-pinned-load-time-skill-vetting`](../skills/hash-pinned-load-time-skill-vetting/SKILL.md) — Vet third-party agent skill bundles synchronously at the pre-tool load boundary (`skill.load` / `tool.pre_call` NLIP Type-3 hook) by enforcing structural bundle hygiene, pinning verdicts to `(content_hash, engine_fingerprint)` cache keys, verifying LLM-scanner analyzer completion fail-closed, separating malicious-intent verdicts from vulnerability warnings, and handing only verified bytes (or post-load re-hash aborts) to the host harness alongside runtime action monitoring.
- [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md) — Distill stepwise tool-verified self-correction trajectories into reusable solver-facing text skills without ground-truth labels by halting verification at the first failed claim, enforcing itemwise solver-role calibration both before and after skill-library aggregation, and keeping the runtime verifier unconditioned on the evolved skill library.
- [`skeptical-mcp-state-parameter-override`](../skills/skeptical-mcp-state-parameter-override/SKILL.md) — Harden Model Context Protocol (MCP) tool boundaries against LLM parameter omission, placeholder fabrication, silent wrong-backend default routing, and history-induced zero-tool outcome fabrication by stripping and injecting session identity server-side, overriding routing parameters from authoritative session state after lookup-key ownership checks, withholding multi-turn chat history on tool-grounded turns, scrubbing sensitive metadata before LLM ingestion, and stamping outcome-tiered trust labels with deterministic templates.
- [`behavioral-rubric-guided-harness-evolution`](../skills/behavioral-rubric-guided-harness-evolution/SKILL.md) — Decouple trajectory failure diagnosis from concrete harness edits by synthesizing implementation-agnostic behavioral rubrics (`desired behavior`, `applicable context`, `boundary constraints`, `evidence refs`), retrieving linked historical evidence and realizations from a three-tier provenance memory to guide parallel structural and guidance candidates, and screening rubrics by target applicability before cross-environment transfer (`RHE`).
- [`complementary-wake-sleep-harness-self-improvement`](../skills/complementary-wake-sleep-harness-self-improvement/SKILL.md) — Evolve frozen-model agent harnesses across streaming task batches without localized forgetting by separating fast wake-stage paired-flip admission of scoped on-demand skills and `+8 pp`-gated code edits from periodic and end-of-run slow sleep-stage ablation replay, regression narrowing, and re-evaluation-noise-gated promotion into the always-on core (`CLS-RSI`).
- [`capability-matched-skill-adaptation`](../skills/capability-matched-skill-adaptation/SKILL.md) — - Audit and adapt agent skills (SKILL.md) across four executor capability bottlenecks—tool execution, context management, instruction following, and verification—when transferring skills from stronger models to weaker executors or evolving skills across heterogeneous agent runtimes.
- [`observation-dependency-step-fusion`](../skills/observation-dependency-step-fusion/SKILL.md) — Reduce multi-step tool-use reasoning rounds and inference cost in `CodeAct` and programmatic tool agents by fusing all observation-resolved operations plus prerequisite lookups for deferred observation-dependent operations into each execution block, while selectively printing only values the next reasoning turn must inspect (`ODFuse`).
- [`port-contract-manifest-orchestration`](../skills/port-contract-manifest-orchestration/SKILL.md) — Orchestrate multi-stage, multi-agent asset and document pipelines in plain Markdown without imperative glue code by pairing topology-decoupled file/parameter port signatures with symbolic wave data-flow auditing, per-worker CWD sandboxing, zero-LLM MCP lifecycle manifests, and session-resumed surgical edits.
- [`capability-aware-skill-selection`](../skills/capability-aware-skill-selection/SKILL.md) — How to select which skills to load into an LLM agent's bounded context window.
- [`counterpart-aware-coevolution-trajectory-allocation`](../skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md) — Allocate candidate tasks and failure trajectories separately to model weight updates and harness source evolvers across long-horizon alternating co-evolution by combining null-corrected counterpart behavioral displacement (success plus reliability-weighted execution cost) with post-execution failure attribution scaled by observed intervention feedback.
- [`cross-fitted-double-checked-rsi-acceptance`](../skills/cross-fitted-double-checked-rsi-acceptance/SKILL.md) — Eliminate Winner's Curse confirmation bias and cut confirmation MSE by `28%–51%` at zero extra validation executions when selecting among K candidate scaffold edits by partitioning each validation batch into two disjoint halves, selecting per-half paired-gain winners, and gating on swapped out-of-fold confirmation scores via `Consensus` or sign-checked `Argmax` (`Double-Checked Acceptance`).
- [`skill-evolution-defense`](../skills/skill-evolution-defense/SKILL.md) — How to harden autonomous skill generation and evolution loops against adversarial injection.
- [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md) — How to design agent skills that transfer reliably across tasks.
- [`tool-implementation-grounded-skill-revision`](../skills/tool-implementation-grounded-skill-revision/SKILL.md) — - Revise existing agent skill guidance without task-specific verifiers by extracting AST-indexed operational contracts from bundled tool implementations, aligning them against unlabeled execution traces, and applying bounded read-only substring patches.
- [`decoupled-interface-action-repair`](../skills/decoupled-interface-action-repair/SKILL.md) — Decouple an agent's semantic action commitment (which operation and typed arguments are intended) from its interface-specific realization (MCP JSON schema vs CLI command/flags), preserve validated semantic commitments when a tool call fails surface decoding or validation, and run targeted local realization repair instead of re-invoking full trajectory replanning.
- [`hybrid-sandbox-skill-intent-audit`](../skills/hybrid-sandbox-skill-intent-audit/SKILL.md) — Audit third-party or candidate Markdown agent skills (`SKILL.md` bundles) before admission by combining severity-curated static pattern extraction, safety-constrained dry-run sandbox execution with provenance-weighted evidence multipliers, and bounded retrieval-augmented multi-agent adjudication emitting line-cited SARIF reports.

## Sources

- [Optimal Skill Selection (arXiv:2608.19993)](https://arxiv.org/abs/2608.19993)
- [Break It Down, Pass It On (arXiv:2608.20274)](https://arxiv.org/abs/2608.20274)
- [Zero-Shot Self-Orchestration with Ledger-Based Control (arXiv:2608.26480)](https://arxiv.org/abs/2608.26480)
- [WikiSkill (arXiv:2608.27454)](https://arxiv.org/abs/2608.27454)
- [EvoSkill Injection (arXiv:2608.30429)](https://arxiv.org/abs/2608.30429)
- [ExecRetrieval: Measuring the Functional-Correctness Gap in Code-Embedding Retrieval (arXiv:2609.01865)](https://arxiv.org/abs/2609.01865)
- [Speculative Macro Commit for Faster Tool-Using Agents (arXiv:2609.03236)](https://arxiv.org/abs/2609.03236)
- [arXiv:2609.08175 (arXiv:2609.08175)](https://arxiv.org/abs/2609.08175)
- [RobustSGPO (arXiv:2609.09646)](https://arxiv.org/abs/2609.09646)
- [The Last AI Built by Humans (arXiv:2609.11873)](https://arxiv.org/abs/2609.11873)
- [arXiv:2609.24972 (arXiv:2609.24972)](https://arxiv.org/abs/2609.24972)
- [arXiv:2609.31186 (arXiv:2609.31186)](https://arxiv.org/abs/2609.31186)
- [SkillDRE: Dual-Stage Red-Team Evolution of Agent Skills via Pre-Execution and Runtime Feedback (arXiv:2609.32400)](https://arxiv.org/abs/2609.32400)
- [arXiv:2609.39607 (arXiv:2609.39607)](https://arxiv.org/abs/2609.39607)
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
- [When Feedback Becomes a Backdoor: Tracing Backdoor Skill Formation in Text-Space Skill Optimization (arXiv:2611.09348)](https://arxiv.org/abs/2611.09348)
- [arXiv:2611.10261 (arXiv:2611.10261)](https://arxiv.org/abs/2611.10261)
- [The Devil Wears Markdown: Detecting Malicious Intent Hidden in AI Agent Skill Instructions through Hybrid Static, Dynamic, and Agentic Analysis (arXiv:2611.10830)](https://arxiv.org/abs/2611.10830)
- [OverServe: Resource Amplification Attacks on SaaS Agents via Tool--Prompt Co-Design (arXiv:2611.14808)](https://arxiv.org/abs/2611.14808)
- [SceneAgent: A Multi-Agent Framework for Portable Game Scene Generation (arXiv:2611.17821)](https://arxiv.org/abs/2611.17821)
- [We Have All the Cards: Securing Agent Cards at the Operational Trust Boundary of the Agent2Agent Protocol (arXiv:2611.18887)](https://arxiv.org/abs/2611.18887)
- [Beyond Plain MCP: Do Decision Models and Code Mode Make Tool Use Cheaper and Faster? (arXiv:2611.19123)](https://arxiv.org/abs/2611.19123)
- [Beyond Clumsy Agentic Tool Calling: How Cueing and Spotting Make the Difference (arXiv:2611.19275)](https://arxiv.org/abs/2611.19275)
- [Do Rule-Based Tools Help LLMs Translate Endangered Uralic Languages in the Prompt or over MCP? (arXiv:2611.19439)](https://arxiv.org/abs/2611.19439)
- [Procedure without Judgment: What Small Language Models Learn under an Exact Verifier (arXiv:2611.21529)](https://arxiv.org/abs/2611.21529)
- [arXiv:2611.22299 (arXiv:2611.22299)](https://arxiv.org/abs/2611.22299)
- [MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution (arXiv:2611.26806)](https://arxiv.org/abs/2611.26806)
- [Self-Evolving Beyond Human-Crafted Experience for EDA Scripting (arXiv:2611.26912)](https://arxiv.org/abs/2611.26912)
- [VISE: Verifier-Independent Skill Self-Evolution with Feedback from Tool Implementations (arXiv:2611.32480)](https://arxiv.org/abs/2611.32480)
- [arXiv:2611.41288 (arXiv:2611.41288)](https://arxiv.org/abs/2611.41288)
- [Sentinel: Vetting Agent Skills at the NLIP Tool Boundary (arXiv:2612.09027)](https://arxiv.org/abs/2612.09027)
- [arXiv:2612.14864 (arXiv:2612.14864)](https://arxiv.org/abs/2612.14864)
- [Reliability Must Be A Protocol-Level Requirement of the Agentic Web (arXiv:2612.16953)](https://arxiv.org/abs/2612.16953)
