<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# What Improves, Who Drives It: A Two-Axis Taxonomy & Seven-Milestone Roadmap for Reliable Recursive Self-Improvement

**Paper**: *What Improves, Who Drives It: A Roadmap Towards Reliable Recursive Self-Improvement* (`arXiv:2611.37168`)  
**Authors**: Zhaoxu Liu, Yuyuan Feng, Sihan Huang, Haocong Niu, Chaobin Yang, Yujing Zhang, Chang Yang, Wei Chen, Jiwei Zheng, Jiao Li, Zhihong Zhang, Xiao Huang, Xin Wang, Qinggang Zhang, & Yi Chang (Jilin University, Xiamen University, The Hong Kong Polytechnic University, & Chinese Academy of Medical Sciences / Peking Union Medical College)  
**Category**: `cs.AI` (2026-11-27)  
**Triage**: **Research Brief** (`64`-page, `496`-reference taxonomic survey and evaluation roadmap organizing agent evolution by `What Improves` $\times$ `Who Drives Improve` across `7` milestones, `51` benchmarks/protocols, and `45` deployed/research agent systems; no new primary experiments)  
**Code / Benchmark**: `https://github.com/DEEP-JLU/Awesome-RSI`

---

## Why Not a Standalone Skill?

Liu et al. (`arXiv:2611.37168`) contribute a comprehensive literature synthesis, formal taxonomy, and evaluation audit across `496` primary works rather than a single executable runtime procedure. Following `skill-design-methodology` and `AGENTS.md`, surveys and roadmaps belong as **Research Briefs** that sharpen evaluation and governance invariants across existing Praxis skills—complementing [`hyperagent-self-improvement`](../skills/hyperagent-self-improvement/SKILL.md), [`algorithmic-design-evaluation`](../skills/algorithmic-design-evaluation/SKILL.md), [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md), [`online-fer-statistical-acceptance`](../skills/online-fer-statistical-acceptance/SKILL.md), and [`constructed-exam-nash-evaluator-evolution`](../skills/constructed-exam-nash-evaluator-evolution/SKILL.md)—especially around the survey's central distinction between **producing stronger successor task agents** and **verifiably improving the recursive improver itself**.

---

## 1. Architecture / Setup & Manuscript Verification Notes

The survey formalizes an agent system at generation $k$ as $A^{(k)} = (M^{(k)}, H^{(k)}; E^{(k)})$ (`Eq. 1`: Foundation Model $M^{(k)}$, Agent Harness $H^{(k)}$, and external Environment $E^{(k)}$) and any improvement step as $X^{(k+1)} = \mathcal{I}^{(k)}(X^{(k)}; \Phi^{(k)})$ (`Eq. 2`), organized along two orthogonal axes (`§2.1–2.2`, `Figs. 1–3`):
1. **`What Improves` (`5` evolution targets $X^{(k)}$)**:
   - **Task-local `Output` (`O`, Milestone I `§3`)**: Ephemeral single-run critique/repair (`Self-Refine`, `CRITIC`, `LDB`, `SWE-agent`) that leaves future runs unchanged unless distilled into persistent components.
   - **`Foundation Model` (`M`, Milestone II `§4`)**: Parameter updates for *intrinsic* reasoning/self-correction (`STaR`, `GRPO`, `DeepSeek-R1`, `SCoRe`, `Absolute Zero`, `R-Zero`) and *adaptive* harness/tool/memory/skill coordination (`Toolformer`, `Memory-R1`, `SkillRL`, `ToolOrchestra`, `Agent Lightning`).
   - **`Agent Harness` (`H`, Milestone III `§5`)**: Persistent updates across `5` sub-surfaces—*Workflow Optimization* (`GPTSwarm`, `ADAS`, `AFlow`, `EvoFlow`), *Tool Integration* (`LATM`, `CRAFT`, `ToolLibGen`, `GATE`, `ContDa`), *Memory Management* (`ExpeL`, `ReasoningBank`, `A-MEM`, `MemRL`, `MemEvolve`), *Skill Evolution* (`Voyager`, `Trace2Skill`, `PSN`, `ContractSkill`, `CoEvoSkills`), and integrated *Harness Design Orchestration* (`AgentSquare`, `Meta-Harness`, `Self-Harness`, `JIT-Agent`).
   - **`Environment` (`E`, Milestone IV `§6` & Milestone VI `§8`)**: *Synthesis* (`EnvGen`, `WorldCoder`, `Agent World Model`), *Orchestration* (`EnvScaler`, `SWE-Universe`, `RACES`, `LOGIGEN`), *Evolution* (`EnvHarness`, `WorldEvolver`, `OPINE-World`), and *Agent–Environment Co-Evolution*—split into **Asynchronous** sequential alternation (`POET`, `ACCEL`, `CoEvolve`, `RLAnything`, `CoMAP`) vs. **Synchronous** independent-parameter (`PAIRED`, `ONCE`, `SCOPE`, `SynCo`) or shared-parameter (`SPADE`, `EvoEnv`, `Self-Play SWE-RL`, `Absolute Zero`, `SPICE`) joint updates.
   - **`Improver` ($\mathcal{I}^{(k)}$, Milestone VII `§9`)**: Self-referential modification of search operators, mutation rules, and selection policies (`STOP`, `Promptbreeder`, `EvoX`, `MetaSkill-Evolve`, `Hyperagents`, `Escher-Loop`, `SpecRSI`, `MetaRSI-v1`).
2. **`Who Drives Improve` (`4` feedback regimes $\Phi^{(k)}$, Milestone V `§7`)**:
   - **`F1` Human-Steered** (`InstructGPT`, `PEBBLE`, `SURF`, `PILAF`); **`F2` Environment-Grounded** verifiable tests/outcomes (`CodeT`, `RLTF`, `RLEF`, `SWE-Gym`); **`F3` AI-Facilitated** across `LLM-as-a-Judge`, tool-probing `Agent-as-a-Judge` (`Agent-as-a-Judge`, `AJ-Bench`, `VAGEN`, `AgentV-RL`), and single-token/calibrated `Decision-Model-as-a-Judge` (`PairRanker`, `Luna-2`, `Jev`, `Trust or Escalate`); and **`F4` Evolving Feedback** (`EvoRubric`, `GenRubric`, `SERPO`, `Self-Rewarding`, `ECHO`, `RQGM`, `Who Grades the Grader` / `Double Ratchet`).

**Manuscript Verification & Cross-Check Notes (`_html.txt` vs. `_pdf.txt`)**:
1. **`436` HTML references vs. `496` PDF references (shifted citation numbers across the entire text)**: In `2611.37168_html.txt` (line 186), LaTeXML fails to render the `forest` LaTeX tree for `Figure 2` (*A Taxonomy of Representative Studies Across Seven Milestones*), emitting the literal placeholder `{forest}`. Because `60` bibliography items are cited *exclusively* inside `Figure 2`, the HTML build omits those `60` entries (`[1]–[436]` in HTML vs. `[1]–[496]` in the `64`-page PDF), shifting almost every bracketed citation index between HTML and PDF (e.g., `Agent-as-a-Judge` is `[434]` in HTML vs. `[494]` in PDF; `FML-Bench` is `[436]` in HTML vs. `[496]` in PDF). All prose claims and `Tables 1–2` match verbatim once mapped by work title.
2. **`Table 1` & `Table 2` exact catalog counts**: `Table 1` (`§10`, PDF p. 24) catalogs **`51` benchmarks and study-specific evaluation protocols** (`9` `Model`, `29` `Harness`, `5` `Environment`, `8` `Improver`). `Table 2` (`§11`, PDF p. 27) catalogs **`45` agent systems and products** across `5` domains (`10` Software Engineering—note `Agentic Harness Engineering [202]` wraps across `2` PDF lines—`13` Autonomous AI Research, `6` Scientific Discovery, `8` Web & Digital Agents, and `8` Open-World & Embodied Agents).

---

## 2. Core Analytical & Empirical Synthesis Findings

### Finding 1: Stronger Successor Agents ($X^{(k+1)}$) Do Not Imply a Stronger Improver ($\mathcal{I}^{(k+1)}$) (`§9.2–9.3`, `Tables 1–2`)
- **Benchmark & system coverage skew**: Across `Table 1`'s `51` evaluation protocols, `16` test only task-level (`T`) gains, `27` test cross-task (`C`) transfer/retention (`2` test `T/C`), and **only `6` (`11.8%`: `HGM`, `STOP`, `Hyperagents`, `AIDE 2`, `MetaRSI`, `RQGM`)** evaluate cross-generation (`G`) progression—with `Table 1`'s caption explicitly warning that even `G`-scoped lineage tracking does not by itself prove stronger improvers. Similarly, in `Table 2` (`45` systems), only **`9` systems (`20.0%`: `SICA`, `DGM`, `Frontis-MA1`, `STOP`, `EvoX`, `Gödel Agent`, `AIDE 2`, `Hyperagents`, `MetaRSI-v1`)** touch `Improver` (`I`) logic at all; the remaining `36` (`80.0%`) update only `O`, `M`, `H`, or `E` under a fixed outer improver.
- **Divergent outcomes under controlled common-start continuations (`§9.3`)**:
  - **`MetaRSI-v1` (`[286]` HTML / `[322]` PDF)**: Comparing a meta-updated improver against its un-updated baseline from the **same starting system** under matched continuation budgets (with meta-update compute counted separately) yields **`+7.2` vs. `+4.9` points** in the second term and **`+26.2` vs. `+20.7` cumulative points** across five terms—yet **marginal per-term gains still diminish along both trajectories**, refuting naive assumptions of accelerating takeoff.
  - **`AIDE 2` (`[276]` HTML / `[311]` PDF)**: Accumulates inner research-agent code rewrites under a fixed outer improver during its main run; when a discovered research agent is tested against the original outer improver from a **common inner-agent starting point** over **`3` `50`-step runs per arm**, final scores converge to **`~0.780` vs. `~0.782` (inconclusive)**—demonstrating that successive task-agent gains can coexist with zero measurable gain in outer improver capability.
  - **Present score vs. lineage potential (`HGM`) & single-run fragility (`Épi-turbo`)**: `HGM` shows current-generation benchmark score diverges from descendant productivity (`Clade-Metaproductivity`), while `§11.2` notes `Épi-turbo`'s `FrontierOR` evaluation relies on `1` run per task/system, precluding statistical attribution.

### Finding 2: Feedback Automation Cascades, Evolving-Judge Drift (`F4`), and Benchmark Leakage (`§7.3–7.4`, `§10.2`)
- **Judge cascade error correlation (`§7.3.1–7.3.3`)**: While `LLM-as-a-Judge` (`JETTS`) achieves competitive candidate reranking, it underperforms process reward models on step-level search and fails at critique-guided refinement in tested workloads; meanwhile, routing uncertain `Decision-Model-as-a-Judge` (`Jev`) verdicts to generative reasoning judges yields limited cascade gains when decision-model and generative-judge errors are **positively correlated** (`Rubric Judges`), and fixed binary probability thresholds underperform calibrated rank/selective-abstention (`Trust or Escalate`) thresholds.
- **Unanchored `F4` evaluator drift (`Who Grades the Grader` / `Double Ratchet`, `RQGM`, `§7.4`, `§10.2`)**: Anchor-removal ablations in `Who Grades the Grader` demonstrate that co-evolving evaluation metrics alongside agent skills can produce downstream skill gains even when the evolved metric itself loses validity—requiring **fixed, non-editable ground-truth reference anchors** (`RQGM`, `Double Ratchet`) whenever rubrics or critics (`F4`) update.
- **Protocol & split leakage (`§10.2`)**: `RSIBench-Data` shares a task subset between checkpoint selection and official evaluation (invalidating held-out generalization claims), `τ-bench` / `τ^2-bench` / `PAHF` rely on AI-simulated user preferences rather than `F1` human steering, and `CHASE` counterfactual tests show that merely sampling fresh tasks fails to eliminate harness **protocol shortcuts**.

### Finding 3: Cross-Generational Misevolution, Contamination Persistence, and Multi-Agent RSI Ceilings (`§12.1–12.5`)
- **Endogenous misalignment & persistent skill/benchmark contamination (`§12.1`)**: `Your Agent May Misevolve` and `SEABench` show locally reward-improving updates across memory, tools, and workflows induce unsafe behaviors on later tasks **even without adversarial inputs**; `SkillJack` shows contaminated interaction traces distilled into reusable skills continue hijacking downstream tasks **even after the raw experiences are deleted**; and `Reflections on Trusting Trust, Revisited` plus `RSI Control` show poisoned benchmarks or next-generation training agents implant unsafe instructions/objectives that survive subsequent clean-benchmark generations—making single-step rollback insufficient without full lineage provenance.
- **Multi-agent social learning vs. independent compute parity (`§12.3`)**: Studies on recursive social improvement (`[125]` HTML / `[139]` PDF) find that inter-agent social learning and experience sharing **do not yet consistently outperform independent single-agent learning under matched resource budgets**, echoing compute-parity bounds across multi-agent systems.

---

## 3. Practical Implications for Agent Engineering

1. **Audit recursion by `What Improves` $\times$ `Who Drives Improve` and test $\mathcal{I}'$ vs. $\mathcal{I}$ from a common $A^{(0)}$**: Never label `O`/`M`/`H` accumulation under a fixed outer loop as recursive improver progress; require common-start, matched-continuation-budget comparisons (`MetaRSI-v1` `+7.2` vs. `+4.9`; `AIDE 2` `0.780` vs. `0.782` null) with meta-optimization compute billed separately and `>= 3` seeds per arm.
2. **Pin external ground-truth anchors whenever rubrics or critics evolve (`F4`) and measure judge error correlation before cascading**: Never promote `F4` rubric/critic revisions on internal score gains or unanchored skill lift alone (`Who Grades the Grader`), and measure joint error correlation between fast `Jev` decision models and slow reasoning judges before deploying confidence cascades.
3. **Track full lineage provenance across skills, memories, and successor improvers**: Because distilled skills (`SkillJack`) and self-edited improvers (`Trusting Trust, Revisited`) retain poisoned behaviors after raw episodes or corrupted benchmarks are removed, pair pre-commit acceptance gating (`rules/recursive-improvement.md`) with lineage-wide dependency graphs so tainted descendants can be quarantined and replayed from clean ancestors.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Make the improvement mechanism part of the agent's editable source"`, `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Anchor verifier-free multidimensional evaluator evolution on construction-defined proxy exams and Nash bargaining with family-level drop floors"`, and `"DON'T: Promote bundled text-space skill edits on aggregate clean validation accuracy alone"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting"`
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"` and `"DON'T: Assume recursive self-improvement is unbounded"`
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Editable-vs-frozen boundary table, `What Improves` / `Who Drives Improve` classification, and common-start improver continuation gates
  - [`skill-library.spec.md`](../specs/skill-library.spec.md) — Provenance-tracked skill extraction, fault-localized rollback, and pre-commit contamination screening
- **Related Skills**:
  - [`hyperagent-self-improvement`](../skills/hyperagent-self-improvement/SKILL.md) — Jointly editable task-agent and meta-agent programs (`HyperAgents`, `improvement@k`)
  - [`algorithmic-design-evaluation`](../skills/algorithmic-design-evaluation/SKILL.md) — Sealed replay and run-side vs. learning-side change classification (`AI4AI-Bench`)
  - [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Bounded-envelope harness evolution keeping graders and splits frozen (`RRSI`)
  - [`online-fer-statistical-acceptance`](../skills/online-fer-statistical-acceptance/SKILL.md) — Overlap-adjusted sequential e-value acceptance under reused validation pools (`TRUST`)
  - [`constructed-exam-nash-evaluator-evolution`](../skills/constructed-exam-nash-evaluator-evolution/SKILL.md) — Anchoring multidimensional evaluator evolution without ground-truth verifiers (`EVA-RSI`)
  - [`feedback-poisoning-skill-promotion-guard`](../skills/feedback-poisoning-skill-promotion-guard/SKILL.md) — Blocking trigger-conditioned backdoor persistence in text-space skill evolution (`SkillOpt`)
  - [`falsification-gated-memory-evolution`](../skills/falsification-gated-memory-evolution/SKILL.md) — Counterfactual probing and runtime violation eviction for persistent agent memory (`FGSE`)
  - [`recursive-self-improvement-loop`](../skills/recursive-self-improvement-loop/SKILL.md) — Outer-vs-inner research-agent rewrite loops (`AIDE^2`)
- **Research Briefs**:
  - [`evolutionary-safety-rsi-taxonomy.md`](evolutionary-safety-rsi-taxonomy.md) — Five risk surfaces, four evaluation units (`state`, `update`, `trajectory`, `lineage`), and frozen-counterfactual safety attribution (`arXiv:2609.31186`)
  - [`is-recursive-self-improvement-safe.md`](is-recursive-self-improvement-safe.md) — Post-takeoff RSI regimes and game-theoretic initiation dynamics
  - [`flex-rsi-frontier-agent-benchmark.md`](flex-rsi-frontier-agent-benchmark.md) — Constructive vs. single-answer frontier RSI scaling and cross-model harness-transfer regressions (`arXiv:2611.08946`)
  - [`recurscibench-scientific-rsi-transfer-benchmark.md`](recurscibench-scientific-rsi-transfer-benchmark.md) — Per-task regressions (`24/24` states regressing on `>= 8/20` tasks) in scientific agent RSI (`arXiv:2611.32508`)
  - [`infrarsi-training-infrastructure-rsi.md`](infrarsi-training-infrastructure-rsi.md) — Receipt-verified multi-GPU training infrastructure RSI (`arXiv:2611.11558`)
  - [`trusting-trust-revisited-poisoned-benchmarks.md`](trusting-trust-revisited-poisoned-benchmarks.md) — Cross-generational persistence of benchmark-poisoned self-modifications (`arXiv:2609.17817`)
  - [`criteria-exposure-verifier-overfitting.md`](criteria-exposure-verifier-overfitting.md) — How verifier-code exposure inflates in-run scores while degrading transfer (`arXiv:2611.08318`)
  - [`self-improving-agent-harnesses-framework.md`](self-improving-agent-harnesses-framework.md) — Modular token-gated harness evolution taxonomy (`arXiv:2611.22299`)

## Sources

- Liu, Z., Feng, Y., Huang, S., Niu, H., Yang, C., Zhang, Y., Yang, C., Chen, W., Zheng, J., Li, J., Zhang, Z., Huang, X., Wang, X., Zhang, Q., & Chang, Y. (2026). *What Improves, Who Drives It: A Roadmap Towards Reliable Recursive Self-Improvement*. `arXiv:2611.37168` (`src:2611-37168v1`). Repository: `https://github.com/DEEP-JLU/Awesome-RSI`.
