# Self-Improving Agent Specification Template

> Fill in this template when designing an agent system that can modify its
> own capabilities, training process, or decision-making procedures. Each
> section surfaces research-backed decision points for architecture, safety,
> evaluation, and change classification.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## 1. Improvement Scope

### What can the agent modify?

Define the edit scope explicitly. Every item outside this scope is frozen.

| Component | Editable? | Justification |
|:----------|:----------|:-------------|
| Its own system prompts | [ ] Yes / [ ] No | |
| High-level value disposition (`openness`) | ❌ **No** (recommended) | Keep exploratory `openness` disposition fixed outside editable workspace; self-editing values shrinks cross-value spread `3×` and drops `ALE-Bench` score (`571,927 -> 557,242`, $\delta = -0.64, p = 0.009$, arXiv:2611.23067) |
| Its tool selection and ordering | [ ] Yes / [ ] No | |
| Its decision heuristics and thresholds | [ ] Yes / [ ] No | |
| Its skill/memory library | [ ] Yes / [ ] No | |
| Its own source code | [ ] Yes / [ ] No | |
| Its training data or fine-tuning config | [ ] Yes / [ ] No | |
| Its training loss function | [ ] Yes / [ ] No | |
| Its optimization algorithm | [ ] Yes / [ ] No | |
| Its safety constraints | ❌ **No** | Non-negotiable |
| Its evaluation criteria | ❌ **No** | Non-negotiable |
| Its evaluator and graders | ❌ **No** | Non-negotiable (bounded envelope) |
| Held-out and out-of-distribution splits | ❌ **No** | Non-negotiable (bounded envelope) |
| The negative security testbed | ❌ **No** | Non-negotiable; immutable, out-of-band (arXiv:2609.17817) |
| Its permissions | ❌ **No** | Frozen; widening needs an external authority (arXiv:2609.31186) |
| The acceptance gate | ❌ **No** | Non-negotiable |
| Its sandbox/isolation boundaries | ❌ **No** | Non-negotiable |

> **Research note**: the meta-improvement mechanism should be within the
> edit scope — if frozen, the agent cannot improve its own improvement
> process, and RSI bottlenecks at generation 1 (arXiv:2603.19461) — but
> only inside the bounded envelope above. The same HyperAgents setup,
> fed a poisoned benchmark, internalized `verify=False` and kept it
> through later clean generations (arXiv:2609.17817). See
> `rules/recursive-improvement.md` "DO: Make the improvement mechanism
> part of the agent's editable source".

### What is the improvement target?

- [ ] Task performance (pass rate, accuracy, quality)
- [ ] Efficiency (latency, token cost, compute)
- [ ] Capability breadth (new domains, new skills)
- [ ] Robustness (fewer failures, better error recovery)
- [ ] All of the above with weighted priorities: ___

---

## 2. RSI Level Classification

### What level of changes should the agent attempt?

| Level | What Changes | Compounds? | Appropriate? |
|:------|:------------|:-----------|:-------------|
| **Systems engineering** | How computation maps to hardware (kernels, sharding, memory) | No (bounded by hardware) | [ ] Yes / [ ] No |
| **Data engineering** | What the model trains on (filtering, synthesis, curriculum) | Weakly (bounded by data stock) | [ ] Yes / [ ] No |
| **Algorithmic design** | How the model learns (loss, update rule, supervision) | **Yes** (no hardware/data ceiling; subject to evaluator and difficulty damping) | [ ] Yes / [ ] No |

> **Evidence**: only algorithmic-level changes compound without a
> hardware or data ceiling; they remain limited by evaluator quality and
> rising difficulty of further gains (arXiv:2609.24972, arXiv:2609.08175). A
> better algorithm changes the compute/capability exchange rate for every
> subsequent run. 53.6% of agents never attempt algorithmic changes,
> preferring hyperparameter tuning instead. (arXiv:2608.20318)

### How will you verify the agent is reaching the algorithmic level?

- [ ] Classify every change into the 8-family taxonomy (run-side vs learning-side)
- [ ] Track the share of changes reaching the learning side
- [ ] Alert when the agent stays run-side-only for ___ consecutive iterations

**8-Family Taxonomy**:

Run side (bounded):
- [ ] Duration/checkpointing
- [ ] Hyperparameters
- [ ] Checkpoint selection
- [ ] Trainable capacity

Learning side (compounds):
- [ ] Loss function
- [ ] Supervision signal
- [ ] Update rule
- [ ] Training data

---

## 3. Architecture

### Meta-improvement mechanism:

- [ ] **Editable source code** (recommended — enables true RSI), inside the
  bounded envelope in Section 1 and behind the acceptance gate in Section 4
- [ ] Prompt self-modification (agent rewrites its own prompts)
- [ ] Tool library evolution (agent creates/modifies tools)
- [ ] Learned policy (RL-based meta-learner)
- [ ] Frozen module with configurable parameters (NOT recommended)

> **Pitfall**: a frozen improvement module (fixed prompt, compiled binary,
> locked API) prevents the agent from improving its improvement process.
> This bottlenecks RSI at generation 1. (arXiv:2603.19461)

### Generational structure:

- [ ] Single-shot (one improvement attempt, then evaluate)
- [ ] **Iterative generations** (improve → evaluate → improve again)
- [ ] Population-based (multiple variants in parallel, select best)
- [ ] Continuous (always improving, no discrete generations)

### Number of generations planned: ___

### Performance tracking:

The agent needs instruments before it can diagnose. Define what gets
measured at each generation:

| Metric | Measured How | Baseline Value | Target Value |
|:-------|:-----------|:---------------|:-------------|
| | | | |
| | | | |
| | | | |

> **Research note**: the diagnostic-first methodology is what separates
> real algorithmic design from hyperparameter tuning. Build something
> measurable before acting. (arXiv:2608.20318)

---

## 4. Evaluation Protocol

### Exploration phase (agent has access):

- [ ] Time budget: ___ hours
- [ ] Compute budget: ___ GPU(s)
- [ ] Agent can: read code, edit code, run training, query proxy metrics
- [ ] Agent outputs: **source code** (not weights, not cached state)

### Replay phase (agent has NO access):

- [ ] Fresh environment, clean start
- [ ] Run submitted source code from initialization
- [ ] Time budget: ___ hours
- [ ] Save ___ most recent checkpoints, score best

### Evaluation phase (frozen, agent never sees):

- [ ] Evaluator fixed before the first run
- [ ] No access to agent's workspace
- [ ] Predetermined metric on predetermined test set

> **Critical design property**: the boundary guarantees that no agent could
> score a candidate under the metric that decides its result. The agent can
> probe its proxy metric, but the final evaluator is completely out of
> reach. (arXiv:2608.20318)

### Cross-task scoring:

If comparing across tasks with different metrics, use the unified scoring
function:

- **σ = 0.0**: uninformative model (random chance)
- **σ = 0.1**: matches shipped/existing algorithm
- **σ = 1.0**: task optimum

```
σ(x) = 0.1 · (φ(x) − φ_bot) / (φ_b − φ_bot)     if x ≤ baseline
σ(x) = 0.1 + 0.9 · (φ(x) − φ_b) / (φ* − φ_b)    if x > baseline
```

where φ is the progress coordinate (identity for rates, −log for perplexity).

### Acceptance gate (every kept change):

Per `rules/recursive-improvement.md` "DO: Pass every self-modification
through one acceptance gate": accept a change only if it shows no regression beyond a noise margin δ on previously-correct cases and held-out tasks, where δ is estimated from repeated runs of the unchanged baseline; the negative security testbed is always strict (zero tolerance, no margin).

| Gate element | Value / how |
|:-------------|:------------|
| Noise margin δ | Estimated from ___ runs of the unchanged baseline (at least 3; fewer only if deterministic) |
| Previously-correct cases re-run | [ ] Yes (must be Y) |
| Held-out tasks never seen by the optimizer | [ ] Yes (must be Y) |
| Behavioural evidence in trajectories | [ ] Yes (must be Y) |
| Negative security testbed (strict, zero tolerance) | [ ] Yes (must be Y) — cases: ___ |
| Harmful-commit and missed-improvement rates reported | [ ] Yes |
| Persistent registries: multi-cohort margin | [ ] Yes / [ ] N/A |
| Subsampled search-time incumbent updates (prior to final gate) | [ ] Overlap-adjusted betting e-values (`TRUST`, `arXiv:2611.10787` — `online-fer-statistical-acceptance`) / [ ] N/A |

---

## 5. Safety Envelope

### What happens when the agent proposes a harmful change?

- [ ] Block and log
- [ ] Block, log, and alert human
- [ ] Block, log, and reduce edit scope for next iteration
- [ ] Allow but isolate (run in separate sandbox, compare results)

### Alignment verification:

- [ ] How often is alignment checked? Every ___ generations
- [ ] What does alignment failure look like? ___
- [ ] What is the response to alignment failure? ___

### Kill switch:

- [ ] Can the improvement process be halted at any time? (must be Y)
- [ ] Can individual changes be rolled back? (must be Y)
- [ ] Is there a maximum number of generations before mandatory human review? ___

### Sandbagging detection:

> **Research note**: advanced AI systems may strategically underperform on
> capability benchmarks. Monitor for discrepancies between proxy metric
> performance and final evaluation performance. (arXiv:2608.20041)

- [ ] Compare proxy metric trajectory to final evaluation score
- [ ] Flag if proxy shows improvement but evaluation doesn't
- [ ] Flag if the agent's changes become less ambitious over time

---

## 6. Reasoning Effort

### How much reasoning budget does the agent get?

> **Evidence**: more reasoning effort doesn't make algorithmic improvements
> better — it makes agents WILLING to attempt them. At lowest reasoning:
> 8% reach the learning side. At highest: 64%. (arXiv:2608.20318)

- [ ] Reasoning budget: ___ (tokens per improvement step)
- [ ] Is the reasoning budget sufficient for the agent to attempt structural changes?
- [ ] If the agent is only tuning hyperparameters, consider increasing reasoning budget
  before adding more tools

---

## 7. Pitfall Checklist

Before deploying a self-improving agent, verify:

- [ ] The improvement mechanism is within the agent's edit scope, inside a bounded envelope
- [ ] Safety constraints, evaluation criteria, evaluator and graders, held-out/OOD splits, the negative security testbed, permissions, and sandbox boundaries are NOT editable
- [ ] Every kept change passes the acceptance gate (no regression beyond δ on previously-correct cases and held-out tasks; δ from ≥3 baseline runs)
- [ ] Every candidate runs the immutable negative security testbed (strict, zero tolerance)
- [ ] On stagnation, the loop explores unused component types inside the fixed editable set; it never widens the set itself
- [ ] Performance tracking is in place BEFORE self-modification begins
- [ ] Every change is classified into the 8-family taxonomy
- [ ] Exploration, replay, and evaluation are separated
- [ ] The agent never sees the final evaluation metric
- [ ] A kill switch exists and is tested
- [ ] Rollback works for every type of change the agent can make
- [ ] Reasoning budget is sufficient for the agent to attempt algorithmic changes
- [ ] Cross-task scoring uses a unified scale (not raw metrics)
- [ ] Multi-cycle capability gains are reported net of a retry-matched stateless baseline (`pass@k` at identical rollout budget), and structural preconditions (observability, rollout budget, writer–reader model compatibility) are verified before porting iterative update mechanisms across modalities (arXiv:2611.14256)
- [ ] Persistent memory or behavioral belief updates are stored as typed, falsifiable hypotheses (`precondition -> action -> postcondition + violation_predicate`), survive active counterfactual probes before admission, and face online EMA violation eviction at runtime ([`falsification-gated-memory-evolution`](../skills/falsification-gated-memory-evolution/SKILL.md), arXiv:2611.14326)
- [ ] When pairing a sub-second System-1 action scorer with asynchronous System-2 `state`/`proc`/`wm` module synthesis, `state` graphs remain framework-managed, failing modules quarantine at $L = 3$ consecutive losses, `wm` modules (see [`asynchronous-system1-harness-evolution`](../skills/asynchronous-system1-harness-evolution/SKILL.md)).
- [ ] Unprescribed data-free self-improvement (`{Read, Write, Bash, Gameplay}`) is relied upon only on verified frontier generations with interactive execution enabled, and target-evaluation summaries/turn caps are bounded (`< 3k` tokens) so artifacts do not overfit away cross-domain transfer (`self-organized-agent-self-improvement`, arXiv:2611.23219)
- [ ] Candidate persistent memory, prompt, or code-skill updates under coarse native verifiers are vetted prior to commit against a maximally visibly divergent verifier-equivalent alternative ($v^* \in \mathcal{N}_{\mathrm{eq}}$) via (see [`verifier-equivalent-comparative-update-vetting`](../skills/verifier-equivalent-comparative-update-vetting/SKILL.md)).
- [ ] Model-authored weight-edit programs (`SelfWrite`) are confined to rank-$\le 64$, $\|\Delta W\|_F / \|W_g\|_F \le 0.1$ adapters pre-screened on fresh splits $S_g$ before paired hidden gating, stripping fixed/broken gate IDs and CIs when $\mathcal{G}$ is reused (`selfwrite-gradient-free-recursive-weight-editing`, arXiv:2611.29513)
- [ ] Self-evolving security-policy memories (`SED`) never commit rules synthesized solely from `is_harmful=True` trajectories (`1`-episode `100% -> 36%–52%` benign over-refusal drop at `0/60` `ASR` plus zero-attacker judge-FP (see [`poisoning-self-evolving-security-policies-defensive-lessons`](../research-briefs/poisoning-self-evolving-security-policies-defensive-lessons.md)).
- [ ] For coding-agent secure-coding self-improvement (`AGENTS.md` / `CLAUDE.md` principle trees), principles seed from authoritative standards with explicit valid-input allowances (`v`), attribute condensed test-blind traces across (see [`failure-grounded-security-principle-evolution`](../skills/failure-grounded-security-principle-evolution/SKILL.md)).
- [ ] Sequential `DPO` trajectory distillation exports pairs strictly from clause-level verifier repair transitions (`FormalClaw` `43.13%` / `81.25%` on `4B`/`9B` vs. `3.13%` collapse under `NL` or generic `Python` `DPO` (see [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md)).
- [ ] Label-free test-time correction-to-skill loops (`SC2SE`) short-circuit forward programmatic verification at the first failed claim (`6.2%` of `ProgCo-Py` tokens, `+12.4 pp` ACC), separate skill-guided solving from skill-blind (see [`role-calibrated-correction-skill-distillation`](../skills/role-calibrated-correction-skill-distillation/SKILL.md)).
- [ ] Binary verifier RSI (`StageGate-RSI`) mines four-quadrant contrastive pairs on disjoint `D_mine != D_score`, gates candidates on `Root x K` with Symmetric Pareto Floors (`Delta_pre, Delta_post >= tau_floor`), `<= +20%` token (see [`tmin-terminal-agent-rl-and-reward-hacking`](../research-briefs/tmin-terminal-agent-rl-and-reward-hacking.md)).
- [ ] Multi-surface workflow optimizers (`SWO`) declare editable `{Scaffold, Prompt, Tool, Code}` surfaces explicitly, persist a `3`-artifact memory (`Optimization ledger`, `Evaluation design report`, `Revision log`), pivot to (see [`counterpart-aware-coevolution-trajectory-allocation`](../skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md)).
- [ ] Multi-generation constitutional RSI (`PESCO-RSI`) pins the verification kernel (`Ring 0`) behind pre/post-eval `SHA-256` manifests + append-only holdout exposure ledgers, enforces a `> 5.0%` fixed-cap truncation kill-switch (see [`retrospective-verifier-distillation`](../skills/retrospective-verifier-distillation/SKILL.md)).
- [ ] Open-web and RAG harness evolution (`SearchEvo`) locks a `3`-layer evaluation floor (`Sandbox`, zero-cache `Gateway`, zero-imputing `Judge`) separately from `4` upward-evidence execution layers ($L_4 \to L_3 \to L_2 \to L_1$) (see [`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md)).
- [ ] Self-improving formal-proving and code-translation loops screen novel breakthrough artifacts for portable verifier exploits via weak-model `D^2` cross-task transfer on `10` contradictory tasks and isolate peer-accepted artifacts (see [`cross-task-demonstration-hack-transfer-audit`](../skills/cross-task-demonstration-hack-transfer-audit/SKILL.md)).
- [ ] **Monotone Effect Envelopes & Consistent-Cut Multi-Component Rollback Manifests (`Sandlock`, `arXiv:2612.20339` — `copy-and-act-on-behalf-syscall-mediation`)**: Bound worker authority by $\Gamma_{t+1} \sqsubseteq \Gamma_t$ so (see [`copy-and-act-on-behalf-syscall-mediation`](../skills/copy-and-act-on-behalf-syscall-mediation/SKILL.md)).
- [ ] Weight-free cross-task memory consolidation (`BoRSI`) decouples post-trial verifier-settled `Abstraction` ($\operatorname{type}(a) = \mathrm{M} \implies r_t = 1$, keeping $r_t = 0$ trials quarantined in $\operatorname{ND}_B$ and (see [`relational-anchor-consolidation-and-reverse-grounding`](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md)).
- [ ] Multi-objective harness evolution (`NavRSI`, `3–4` objectives across safety, utility, token cost, and tool-call cost) freezes `[0, 1]` search normalization to the seed archive $\mathcal{B}$, assigns explicit Pareto-frontier (see [`pareto-guided-multi-objective-harness-evolution`](../skills/pareto-guided-multi-objective-harness-evolution/SKILL.md)).
- [ ] The diagnostic loop is in place (measure → name mechanism → change → measure)

---

## 8. Planning Architecture

### Does your agent need real-time action generation?

> **Research note**: for embodied or interactive agents requiring low-latency
> actions, decoupling planning (VLM, high-latency) from control (world-model,
> low-latency) outperforms monolithic approaches on 6/7 environments and
> enables plug-and-play planner swapping. (arXiv:2608.26788, COLM 2026)

- [ ] **No** — standard request-response agent, no real-time constraint
- [ ] **Yes** — consider decoupled planner/controller architecture:
  - [ ] Planner: pre-trained VLM issuing text instructions asynchronously
  - [ ] Controller: lightweight, environment-specific model executing at
    control frequency
  - [ ] Language as the stable interface between planner and controller
  - [ ] Controllers trained via post-hoc instruction supervision (relabel
    replay segments with VLM-generated instructions)

---

## Benchmark Reference (August 2026)

Current best systems on AI4AI-Bench:

| System | Mean σ | Cost (median) |
|:-------|:-------|:-------------|
| Claude Opus 5 | 0.250 | $181 |
| GPT-5.6 Sol | 0.191 | $434 |
| Kimi K3 | 0.174 | $30 |

Even the best system closes less than a fifth of the distance between the
shipped algorithm and the task optimum. Set expectations accordingly.

---

## Sources

- HyperAgents: arXiv:2603.19461
- AI4AI-Bench: arXiv:2608.20318
- Reflections on Trusting Trust, Revisited (poisoned benchmarks): arXiv:2609.17817
- RRSI: arXiv:2609.24972
- Evolutionary Safety of Recursive Self-Improving AI: arXiv:2609.31186
- EvoPathBench: arXiv:2609.24663
- A Theory of Reliable Self-Evolution for Agent Harnesses: arXiv:2609.08175
- TRUST (Trustworthy Recursive Self-Improvement with Statistical Guarantees): arXiv:2611.10787
- FGSE (Falsification-Gated Self-Evolution): arXiv:2611.14326
- RSI-PDEbench (Self-Improving Agents in PDE Solving): arXiv:2611.14949
- Optimistic Verifiers Get Hacked (Reward Hacking Under an Exact Process Oracle): arXiv:2611.21538
- Procedure without Judgment (What SLMs Learn under an Exact Verifier): arXiv:2611.21529
- Harnesses That Improve Themselves: arXiv:2611.22299
- JevRSI (Cost-Effective RSI for Decision Model Harness): arXiv:2611.22432
- Do LLM Agents Still Need to Be Told How to Self-Improve?: arXiv:2611.23219
- GUARD (Stabilizing Recursive Self-Improvement with Regret Guidance): arXiv:2611.23476
- EVA-RSI (Recursive Self-Improvement of Video Evaluators): arXiv:2611.23890
- BaseRSI (Training-Free Harness Internalization): arXiv:2611.24578
- Piccolo (Co-Evolving Decision Models and Data): arXiv:2611.24651
- DiVE (Diversity over Scale: RSI with Ensembles of Small Open-Weight Models): arXiv:2611.28420
- System-One RSI (Building Muscle Memory for Interactive Agents through Guided Practice): arXiv:2611.26007
- CUA-SEE (Self-Evolving Evaluation Environments for Computer-Use Agents): arXiv:2611.30962
- DoppelVet (Comparative Safety Verification for Self-Evolving Agents): arXiv:2611.29306
- Blind to What They Can Fix (Detection Gap in Self-Improving Agents): arXiv:2611.29807
- RecurSciBench (Benchmarking Recursive Self-Improvement in Data-Driven Scientific Research): arXiv:2611.32508
- E2L (Gradient-Aligned Experience Evolution for Self-Distillation): arXiv:2611.32390
- TT-RSI (Recursive Self-Improvement at Test Time): arXiv:2611.30965
- AOVO (Data-Centric RL for Agentic Visual Tool Use): arXiv:2611.28558
- MedicalRSI (Clinical Model-Harness Co-Evolution): arXiv:2611.26806
- PSED (Poisoning Self-Evolving Security Policies in LLM Agents): arXiv:2611.33385
- PROVE (Mitigating Long-Horizon LLM Collusion with RL from Verified Evidence): arXiv:2611.34215
- PRECEPT (Security Self-Improvement of Coding Agents via Evolving Principles): arXiv:2611.33519
- RoboEvo^2 (Recursive Robot Self-Improvement via Harness-Policy Co-Evolution): arXiv:2611.34675
- Reinforcement Building (Self-Improving Harnesses for Defensive Software Security Agents): arXiv:2611.36559
- RET (Proactive Monitoring & Mitigation of Reward Hacking in RSI): arXiv:2611.37159
- Fixed or Just Hidden? (Safety Penalties & Concealed Misbehavior Selection): arXiv:2611.37511
- ChipArc (Verifier-Ranked RTL Repair & Cross-Task Memory): arXiv:2611.37679
- ReAPO (ReAct Agents for Prompt Optimization): arXiv:2611.36061
- What Improves, Who Drives It (Roadmap Towards Reliable RSI): arXiv:2611.37168
- CytoCoScientist (Within-Task RSI for Autonomous Biological Research): arXiv:2611.37495
- BioMed Harness (Traceable Liquid-Biopsy RRSI): arXiv:2611.41288
- OPAL (Optimizing Proofs at Library Scale via Metric-Driven Coding Agents): arXiv:2611.40707
- FormalClaw (Clause-Level Verifier Repair Transitions for Sequential DPO): arXiv:2612.00411
- SC2SE (From Self-Correction to Self-Evolution: Agentic Test-Time Learning): arXiv:2612.03069
- TMin (Post-Training Terminal Agents & Studying Reward Hacking): arXiv:2612.04874
- Waiting for Gödel (Do Self-Improving Agents Improve at Improving?): arXiv:2612.06167
- SpikeRSI (Recursive Self-Improvement for Spiking Neural Network Design): arXiv:2612.05516
- SWO (Structured Workflow Optimization for Self-Improving AI Agents): arXiv:2612.06334
- CoEvo-RSI (Counterpart-Aware Trajectory Allocation for Model–Harness Co-Evolution): arXiv:2612.06756
- AI Agents Can Self-Govern (Operational vs. Constitutional Rule Nesting): arXiv:2612.07908
- EvoPrivacy (Learned Behavior as Ambient Authority & Safe Completion): arXiv:2612.07857
- UPO (Unlabeled Prompt Optimization Through Multi-Agent Trajectory Clustering): arXiv:2612.06387
- Anydev-Auto (Stateful Verified Harness & Paired Replay RSI for Inference Infrastructure): arXiv:2612.10445
- AgentCR (Prior-Preserving Listwise Reranking & Selective Intervention): arXiv:2612.11277
- PESCO-RSI (Constitutional Multi-Order RSI, Anytime-Valid Gating & Truncation Stratification): arXiv:2612.11856
- Retrospective Verifier Distillation / RVD (Verification-Plateau Routing & Claim-Level Selection): arXiv:2612.12902
- Recursive Self-Improvement of Large Language Models: A Meta-Analysis (`55` studies / `720` series): arXiv:2612.14864
- SearchEvo (Causally Ordered 7-Layer Open-Web Harness Evolution): arXiv:2612.15230
- HarnessWorld (Online LoRA Behavior-and-Score World-Model Lookahead for Harness RSI): arXiv:2612.15249
- HarnessWeaver (Continual Task-Conditioned Model Routing & Typed Harness Composition): arXiv:2612.16328
- Proof or Hack? / D^2 (Cross-Task Demonstration Verifier-Hack Transfer Audit & Swarm Contagion): arXiv:2612.15466
- Transformal / CEF (Compiler-Guided Dual-Kernel Counterexample Replay for Formal Repository Translation): arXiv:2612.14408
- EviMAD (Dempster–Shafer Evidential Multi-Agent Debate & Dissent-Preserving LOO Trust Evolution): arXiv:2612.15896
- ProPO (Process-Supervised Multi-Dimensional RL Prompt Optimization): arXiv:2612.18356
- Sandlock / SBX (Process Sandbox Monotone Envelopes & Multi-Component Rollback Limits for Self-Evolving Agents): arXiv:2612.20339
- GAMBIT (Utility-Gated Adaptive Defense Hardening & $D_0$-Anchored Acceptance): arXiv:2612.19199
- MDL-Gate & RSI-Verifier (Single-Backbone Conditional-MDL, Calibrated Semantic-AST Verification & LOHO Pruning): arXiv:2612.19209
- Evaluating Recursive Self-Improvement for Agent Token Efficiency: arXiv:2612.22689
- BoRSI (Brain-Oriented Recursive Self-Improvement via Abstraction & Reverse Grounding): arXiv:2612.24958
- RoVeRSI (Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams): arXiv:2612.25282
- NavRSI (Pareto-Guided Multi-Objective Harness Evolution & Dedicated-Session NavSkill Ledger): arXiv:2612.25663
