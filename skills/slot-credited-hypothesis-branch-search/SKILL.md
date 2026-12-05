---
name: slot-credited-hypothesis-branch-search
description: >
  Wrap score-driven candidate search with persistent working-hypothesis slots,
  slot-bound Thompson-sampling budget allocation against an unmodified search
  delegation arm, bounded multi-step branch commitment, and periodic cross-slot
  diagnostic belief revision so failed and delegated executions refine active
  hypotheses rather than stalling at score-only plateaus.
source: "arXiv:2612.00733"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Slot-Credited Hypothesis-Branch Search for Iterative Artifact Discovery

## When to Use

Use this procedure when running an iterative propose–implement–evaluate discovery or optimization loop over executable artifacts (machine-learning pipelines, code repositories, algorithmic heuristics, game-playing policies, or reinforcement-learning training scripts) under a finite evaluation budget $T$ where:
- Every evaluation returns both a scalar validation score $s_v \in \mathbb{R}$ and **diagnostic execution feedback $f_v$** (tracebacks, timeouts, train-vs-validation loss gaps, per-stage metrics, or match logs), and **score-only controllers (`MCTS`, `AB-MCTS-A`, hill-climbing, graph search) plateau mid-run** because scalar scores conflate broken hypotheses with fixable implementation bugs.
- Promising structural interventions frequently **crash or underperform on their first implementation** (missing imports, uncalibrated schedules, mis-set thresholds) and require `2+` consecutive local refinements before crossing the incumbent bar.
- Evidence produced on one search branch or score-driven rollout can **confirm, narrow, or refute untested hypotheses targeting other candidates** elsewhere in the search tree.

**Do NOT use when:**
- Candidate executions mutate live external systems without a replayable evaluator or isolated sandbox: enforce [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) (`"DO: Snapshot before uncertain commands"`) first.
- You are running a **single-lineage prompt or scaffold edit loop** without a branching candidate tree or multi-arm execution budget: use [`belief-calibrated-scaffold-optimization`](../belief-calibrated-scaffold-optimization/SKILL.md) (`BCO`, `arXiv:2609.01861`) for lightweight world-model calibration instead.
- A single evaluation already tests each strategy noiselessly and scalar scores alone point directly to the global optimum (such as tit-for-tat copying in `Battle of the Sexes`, where `AB-MCTS-A` reached the `1.440` optimal payoff directly while `MESH` averaged `1.246`), or when zero-LLM trivial structural baselines haven't been checked first (`"DO: Benchmark code-evolving and optimizer loops against non-LLM trivial structural competitors, fit stacked heads at the deployment gap, and keep LLM structure search low-dimensional"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md); see [`../../research-briefs/ts-rsi-trivial-competitor-program-vs-structure-search.md`](../../research-briefs/ts-rsi-trivial-competitor-program-vs-structure-search.md)).
- Only raw benchmark test split scores or hidden verifier predicates exist without a separate validation split: never expose private test evaluators or hidden rubric code to the reviser (`"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"` and `"DO: Separate exploration from evaluation"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)).

## Core Insight

Changing the topology of a score-driven search controller (linear hill-climbing, fixed-branching `MCTS`, debug-routed `AIRA`, cross-branch graph `MLEvolve`, or adaptive-branching `AB-MCTS-A`) changes which baseline leads on individual tasks (`AB-MCTS-A` on `13/19`, `MLEvolve` on `4/19`) **without moving their shared stagnation plateau**: across `8` `MLE-bench` Kaggle competitions (`Claude Sonnet 5` workers, `40–50` executions/run, `3` seeds), all five score-driven controllers clustered within **`0.179–0.196` median normalized score** (`0.167–0.192` QWK on `aptos2019`), stalling by execution `18` on three of four profiled competitions.

In `MESH` (`arXiv:2612.00733`), pairing score-driven low-level search (`AB-MCTS-A`) with co-evolving explicit beliefs lifted `MLE-bench` median normalized score from **`0.191` (`AB-MCTS-A`) / `0.196` (`MLEvolve`) to `0.259`** (`IQM` `0.203 -> 0.253`; `aptos2019` QWK **`0.192 -> 0.297`**), raised overall `19`-task `IQM` (`11` `MLGym` tasks on `gpt-5-mini` at `T = 16` + `8` `MLE-bench` competitions on `Claude Sonnet 5`) from **`0.445` to `0.463`** (`Mean` `0.457 -> 0.490`, optimality gap `0.543 -> 0.510`), and won **`17 of 19` tasks (`8/8` on `MLE-bench`, mean rank `1.26` vs. `2.74` for `AB-MCTS-A`)** while adding **only one LLM call every $\nu$ executions** (zero LLM calls in budget allocation). On `4` shared-seed `MLE-bench` runs (`166` total evaluations: `4` starter roots, `23` delegated executions, `139` belief-directed executions across `67` branches), belief-directed executions earned **`139/162` (`85.8%`)** of post-root budget and improved the incumbent **`29.5%` (`41/139`) of the time—`3.0x` `AB-MCTS-A` (`9.9%`) and `3.4x` delegated action-`0` runs (`8.7%`, `2/23`)**—driving **`>= 84%`** of incumbent gains and realizing **`76%` of total progress in the second half of the budget** (vs. `<= 48%` for any baseline, with success-rate advantage widening from **`2.2x` in the first half to `5.4x` in the second**). Critically, **`16 of 41` (`39.0%`) improving branches succeeded only after a failed first execution** (`22.2%` [`16/72`] post-failure recovery rate, `> 2x` `AB-MCTS-A`), and ablating mechanism/expectation fields (`−Representation`), multi-step commitment (`−Commitment`, $L = 1$), or periodic revision (`−Evolution`) forfeited **`54%`, `43%`, and `32%`** of the gain over `AB-MCTS-A` on `CIFAR-10-L1` and **`22%`, `0.2%`, and `59%`** on `Colonel Blotto`.

## Step-by-Step Procedure

### Step 1: Maintain $K$ Persistent Hypothesis Slots Coupled to Provenance-Logged Tree Nodes

Keep candidate history in a single rooted search tree $\mathcal{D}_t$ (rooted at evaluated starter artifact $v_0$ with validation score $s_{v_0}$ and diagnostics $f_{v_0}$) shared with a low-level score-driven search controller (such as `AB-MCTS-A` or `MCTS`):
1. **Allocate $K$ persistent slots** $B_t = (\beta_1, \dots, \beta_K)$, initialized empty at $t = 1$ so the first $\nu$ post-root executions delegate to low-level search to gather initial evidence.
2. **Enforce a 4-tuple working-hypothesis schema** $\beta_k = (\tau_k, m_k, \delta_k, e_k)$ per occupied slot:
   - **Target $\tau_k \in V_t$**: Exact node ID of a previously evaluated candidate in $\mathcal{D}_t$ to branch from (allowing evidence from one branch to retarget an earlier clean checkpoint in another branch).
   - **Mechanism $m_k$**: Concise causal interpretation of prior observations citing the specific node IDs supporting it (e.g., why validation accuracy dropped or why training underfits).
   - **Directive $\delta_k$**: Concrete intervention instruction passed to the Scientist/Implementer workers $\Pi = (\pi_{\mathrm{sci}}, \pi_{\mathrm{impl}})$.
   - **Expected outcome $e_k$**: Falsifiable directional prediction on validation score and diagnostic signals (e.g., *"both training and validation loss decrease without timeout"*).
3. **Log full provenance on every tree node**: Record `(parent_id, action_k, slot_id, active_belief_snapshot, s_u, f_u)` on every evaluated child $u$ so outcomes are always audited against the exact prediction $e_k$ they tested, including invalid/crashed runs (which receive the task's fallback failure score rather than being discarded).

### Step 2: Bind Bandit Credit to Slots—Never to Reworded Belief Text—Against a Search Delegation Arm

Whenever no branch is currently open ($k_{\mathrm{open}} = \bot$), select the next action from $\mathcal{A}_t = \{0\} \cup \{k \in \{1,\dots,K\} : \text{slot } k \text{ holds a belief}\}$ with **zero LLM calls**:
1. **Include unmodified low-level search as reference arm $k = 0$**: Choosing $k = 0$ delegates a single execution to the underlying score-driven controller with empty directive $\delta = \emptyset$, ensuring every hypothesis slot must earn budget against unconstrained search and keeping unexplored tree regions active.
2. **Track slot-owned per-execution statistics $(N_k, S_k, \Sigma_k)$**: For each arm $k \in \{0,\dots,K\}$, track executions consumed $N_k$, incumbent-improving executions $S_k$, and cumulative positive incumbent gain $\Sigma_k$. **Bind $(N_k, S_k, \Sigma_k)$ to slot $k$ across belief edits**: overwriting $(\tau_k, m_k, \delta_k, e_k)$ during revision leaves $(N_k, S_k, \Sigma_k)$ intact so the reviser cannot reset a poor track record by paraphrasing or swapping hypotheses.
3. **Sample expected gain per execution via scaled Thompson sampling**: Draw
   $$\theta_k \sim \operatorname{Beta}(1 + S_k,\; 1 + N_k - S_k), \qquad \bar{r}_k = \frac{\rho + \Sigma_k}{1 + S_k}, \qquad k_t = \arg\max_{k \in \mathcal{A}_t} \theta_k \bar{r}_k$$
   with pseudo-observation prior $\rho > 0$ (breaking ties by slot index). Because $\theta_k \bar{r}_k$ estimates expected improvement *per execution*, multi-step branches compete on equal footing with single-step delegations while underperforming slots decay smoothly without hitting zero probability, allowing a later revised belief in that slot to recover.

### Step 3: Execute Bounded $L$-Step Commitment Branches Through the Low-Level Search Interface

When Thompson sampling selects hypothesis slot $k \ge 1$, open a branch ($k_{\mathrm{open}} \leftarrow k$, $P \leftarrow ()$, $F_{\mathrm{open}} \leftarrow F_t$ where $F_t = \max_{v \in V_t} s_v$ is the current valid incumbent):
1. **Step 1 of the branch**: Expand target $\tau_k$ under directive $\delta_k$ through the low-level search's native node-registration and back-propagation interface so low-level tree statistics stay consistent and all belief-generated nodes remain expandable by arm `0`.
2. **Steps $2 \dots L$ (iterative local repair and refinement)**: If the latest candidate $u$ crashed (invalid) or scored $\le F_{\mathrm{open}}$ while $|P| < L$ (and total budget $t < T$ remains), keep $k_{\mathrm{open}} = k$ and expand **the latest branch node $u$ itself** (passing $u$'s code, diagnostic traceback/metrics $f_u$, and the slot's current $\delta_k$) so workers debug imports, timeouts, or hyperparameter scales on the same intervention rather than starting over from $\tau_k$.
3. **Close, credit, and check slot retirement**: Close the branch immediately when a **valid** candidate achieves $s_u > F_{\mathrm{open}}$, or when $|P| = L$ (or budget $T$ ends). Credit slot $k$ with $R(P) = \max(\{0\} \cup \{s_v - F_{\mathrm{open}} : v \in P_{\mathrm{val}}\})$ over $|P|$ executions ($N_k \mathrel{+}= |P|$; if $R(P) > 0$, $S_k \mathrel{+}= 1$ and $\Sigma_k \mathrel{+}= R(P)$, whereas for arm `0`, $N_0 \mathrel{+}= 1$ and $r_0 = [s_u - F_t]_+$). Only if slot $k$ completes $N_{\mathrm{retire}}$ closed branches with $S_k = 0$ do you **retire** the slot—clearing its belief and statistics so the next revision can seed a fresh line of inquiry.

### Step 4: Run Joint Cross-Slot Evidence Revision Every $\nu$ Executions with Syntactic Gate Checks

Whenever $\nu$ divides $t - 1$, invoke the high-level reviser $\mathcal{U}(B_t^-, \mathcal{C}_t)$ once over a compact summary $\mathcal{C}_t$ of the task, slot records $(N_k, S_k, \Sigma_k)$, and all nodes in $\mathcal{D}_t$ (parent, slot/belief provenance, score, and concise diagnostic summary):
1. **Separate three failure regimes by comparing $(s_u, f_u)$ against $e_k$**:
   - *Implementation fault* (crash, import error, timeout): keep $m_k$ or switch $\tau_k$ to a clean ancestor and tighten $\delta_k$ away from the brittle dependency (e.g., replacing unavailable `torchvision.models` with an in-file `ResNet` lifted `CIFAR-10` from crash to `0.7276`, `+0.1864` over $F_{\mathrm{open}} = 0.5412$).
   - *Partial directional progress* (diagnostics move toward $e_k$ without beating $F_{\mathrm{open}}$, or isolate one sub-component regression): narrow $\delta_k$ while preserving the working part of the branch (`kuzushiji`: `0.0379 -> 0.0158 -> 0.1188`).
   - *Mechanism falsification or cross-slot preemption* (diagnostics contradict $e_k$, or a delegated arm-`0` node near-duplicates an untested slot directive with negligible `+0.0014` gain as on `aptos2019`): rewrite $m_k$ and $\delta_k$, retarget $\tau_k$, or mark the slot `dropped` before it wastes executions.
2. **Validate each proposed slot update syntactically before in-place installation**:
   - Verify $\tau_k$ is an existing node ID in $\mathcal{D}_t$.
   - Verify both $m_k$ and $\delta_k$ are non-empty (unless the slot is explicitly marked `dropped`, which empties the slot, closes any open branch on it, and removes it from $\mathcal{A}_t$ while preserving $(N_k, S_k, \Sigma_k)$).
   - **Discard—do not auto-repair—any malformed slot proposal**, leaving that slot's prior valid belief unchanged, and log the full revision diff and rationale. If a revision occurs mid-branch, apply the updated $\delta_{k_{\mathrm{open}}}$ on the branch's next execution.

### Step 5: Select Validation-Best Artifact and Gate Persistent Promotion

1. Track search incumbents strictly on **validation metrics** (never private test splits). At budget exhaustion $T$, select $\arg\max_{v \in V_T^{\mathrm{val}}} s_v$.
2. If the discovered code, pipeline, or policy will modify a persistent agent harness, production repository, or shared skill/tool registry, pass the candidate through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (verifying zero regression beyond baseline noise margin $\delta$ from $\ge 3$ baseline runs on protected/held-out suites and strict zero tolerance on the immutable negative security testbed).

## Environment Caveats

- **Manuscript hyperparameter note (`arXiv:2612.00733v1`)**: While `Algorithm 1` defines $(K, L, \nu, \rho, N_{\mathrm{retire}})$ and `§5.1`/`Appendix A.6` specify frozen workers (`gpt-5-mini` on `MLGym` at $T = 16$; `Claude Sonnet 5` on `MLE-bench` at $T = 40\text{--}50$), a feedback annotator, and reviser $\mathcal{U}$, `v1` does not tabulate the exact numerical constants used for $(K, L, \nu, \rho, N_{\mathrm{retire}})$ or state whether $\mathcal{U}$ and the annotator use the same model as the workers (`Figure 1` depicts $K = 3$ slots, `Figure 3c` notes a slot refuted $5\times$, and `Table 4`/`Appendix A.5` freeze `−Evolution` *"after execution 5"*, consistent with $\nu \approx 4\text{--}5$ including root $v_0$, $K \approx 3\text{--}4$, and $L \approx 2\text{--}3$ given `139` executions across `67` branches $\approx 2.07$ avg steps/branch). Tune $(K, L, \nu)$ to your budget $T$ on a dev task (e.g., $K = 3\text{--}4$, $L = 2\text{--}3$, $\nu = 4\text{--}5$, $N_{\mathrm{retire}} = 2\text{--}3$, and $\rho$ set to a small typical improvement step on the validation scale).
- **Seed-aggregation difference between `Table 1` and `Table 4`**: `Tables 1–2` report `3`-seed means (`CIFAR-10-L1`: `AB-MCTS-A = 0.789`, `MESH = 0.831`; `Battle of the Sexes`: `1.440` vs. `1.246`), whereas `Table 4` (`Appendix A.5`) reports best-of-`3`-seed `[0, 1]`-mapped scores from an independent ablation batch (`CIFAR-10-L1`: `0.7693` vs. `0.8292`; `Battle of the Sexes`: `0.7197` vs. `0.7222`), and `§5.4` prose lists ablation losses in `(−Commitment, −Representation, −Evolution)` order (`43%, 54%, 32%` on `CIFAR-10-L1`) while `Table 4` orders columns `(−Representation, −Commitment, −Evolution)`.
- **Task-dependent module payoff**: Multi-step commitment ($L > 1$) is decisive when interventions require iterative code/pipeline debugging (`CIFAR-10-L1`: $L = 1$ forfeits `43%` of gain) but near-neutral when a single clean function already tests the policy (`Colonel Blotto`: $L = 1$ forfeits `0.2%`, while freezing belief evolution forfeits **`59%`**).

## Failure Modes

- **Resetting credit when rewriting hypotheses**: Attaching $(N_k, S_k, \Sigma_k)$ to each new belief ID instead of the persistent slot $k$ lets an optimistic LLM reviser endlessly re-pitch stalled directions with fresh Beta priors; keep statistics strictly slot-bound until $N_{\mathrm{retire}}$ zero-gain branches trigger retirement.
- **Directive-only slots without mechanism $m$ and expected outcome $e$ (`−Representation`)**: Storing $(\tau_k, \delta_k)$ task directives without explicit causal mechanisms and falsifiable predictions forfeits **`22%` (`Colonel Blotto`) to `54%` (`CIFAR-10-L1`)** of `MESH`'s gain over `AB-MCTS-A` because non-improving outcomes cannot be separated into bug fixes vs. refuted mechanisms.
- **Single-step branch abandonment ($L = 1$, `−Commitment`)**: Returning control to score-only search after one crashed or uncalibrated attempt discards **`16/41` (`39.0%`)** of eventually improving `MLE-bench` branches and forfeits **`43%`** of `CIFAR-10-L1` gains.
- **Freezing initial hypotheses (`−Evolution`)**: Stopping belief updates after the initial exploration window forfeits **`32%` (`CIFAR-10-L1`) to `59%` (`Colonel Blotto`)** of gains—missing late-run breakthroughs like `aptos2019`, where the largest jump followed **seven consecutive revisions recording refuted hypotheses**.

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Maintain explicit, persistent world models of causal hypotheses during scaffold optimization"`, `"DO: Build a diagnostic instrument before acting"`, `"DO: Separate exploration from evaluation"`, and `"DO: Share MCTS exploration counts across semantically equivalent reasoning branches while keeping empirical branch values separate, and audit tree branching width first"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Separate persistent knowledge from executable skills"` and `"DON'T: Assume recursive self-improvement is unbounded"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Exploration-vs-evaluation separation, diagnostic instrumentation, and acceptance gating
- **Related Skills**:
  - [`belief-calibrated-scaffold-optimization`](../belief-calibrated-scaffold-optimization/SKILL.md) — Persistent causal hypothesis world-model calibration for single-lineage scaffold optimization (`BCO`, `arXiv:2609.01861`)
  - [`hypergraph-augmented-mcts`](../hypergraph-augmented-mcts/SKILL.md) — Cross-branch decision-group value priors for replayable trajectory MCTS (`HyperMCTS`, `arXiv:2609.33920`)
  - [`mcts-full-harness-optimization`](../mcts-full-harness-optimization/SKILL.md) — Execution-driven MCTS over multi-file agent harnesses (`HarnessFlow`, `arXiv:2611.06254`)
  - [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md) — Counterfactual falsification probes and violation eviction for persistent behavioral hypotheses (`FGSE`, `arXiv:2611.14326`)
  - [`verifier-ranked-repair-cross-task-memory`](../verifier-ranked-repair-cross-task-memory/SKILL.md) — Retaining non-improving attempt records and clean-workspace restarts in iterative synthesis (`ChipArc`, `arXiv:2611.37679`)
- **Research Briefs**:
  - [`../../research-briefs/algoevo-agentic-algorithm-discovery.md`](../../research-briefs/algoevo-agentic-algorithm-discovery.md) — Paradigm-specific skill hubs and experience trees in automated algorithm discovery (`arXiv:2609.15820`)
  - [`../../research-briefs/cytocoscientist-within-task-biological-rsi.md`](../../research-briefs/cytocoscientist-within-task-biological-rsi.md) — Within-task scientific RSI with revisable epistemic timeline states (`arXiv:2611.37495`)
  - [`../../research-briefs/recurscibench-scientific-rsi-transfer-benchmark.md`](../../research-briefs/recurscibench-scientific-rsi-transfer-benchmark.md) — Per-task win/loss variance across scientific RSI states (`arXiv:2611.32508`)

## Sources

- Tang, S., & Lan, T. (2026). *MESH: Co-Evolving Beliefs and Solutions for Recursively Self-Improving Discovery*. `arXiv:2612.00733` (`src:2612-00733v1`).
