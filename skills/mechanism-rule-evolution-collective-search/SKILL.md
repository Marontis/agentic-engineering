---
name: mechanism-rule-evolution-collective-search
description: >
  Coordinate collective multi-agent search over open-ended hypothesis and
  engineering spaces by evolving a pre-committed five-facet environment
  mechanism (`proposal governance`, `diversity-regularized resource allocation`,
  `floor-constrained reward composition`, `information disclosure`, and
  `citation-graph contribution attribution + clawback + cross-round trust`)
  strictly from execution and coarse private-audit feedback (`AMMA`) while
  keeping the final test split untouched.
source: "arXiv:2612.28492"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Pre-Committed Five-Facet Mechanism Evolution for Collective Multi-Agent Search (`AMMA`)

## When to Use

Use this procedure when scaling **collective multi-agent search (`N >= 6` parallel autonomous Workers over $T$ rounds)** on open-ended engineering, scientific optimization, or machine-learning experimentation (`MLE`) problems where:
- Execution slots per round ($B_t < N$ or expensive GPU/sandbox runs) are scarce, and **uncoordinated self-interested or reward-maximizing Workers converge onto redundant local tweaks, free-ride on shared memory without contributing reusable insights, or overfit visible validation splits** (`val–holdout` hacking).
- You can partition evaluation into **four strict data/oracle boundaries**—visible training/validation $(\mathcal{D}_{\mathrm{tr}}, \mathcal{D}_{\mathrm{val}})$, a **private Mechanism-only audit split** $\mathcal{D}_{\mathrm{audit}}$ returning only coarse risk buckets (`low` / `medium` / `high`), and a **locked final test split** $\mathcal{D}_{\mathrm{test}}$ untouched until search terminates.
- You want **homogeneous generalist Workers** (`no hand-crafted Planner/Coder/Critic role prompts`) coordinated via **explicit, pre-committed environment rules** $M_t = (P_t, A_t, R_t, I_t, C_t)$ that adapt across rounds from observable swarm pathologies.

**Do NOT use when:**
- Your task is **single-hypothesis sequential debugging, repository bug repair, or bounded web research with `N <= 4` workers** on a frontier long-context backbone (`Claude Sonnet 5`, `Gemini 3.8 Flash`): at `2–4` Workers even `AMMA` and flat shared-memory `AAR` tie within **`+0.06%` / `+0.01%`** (`Fig. 1b`), and compute-matched single-agent continuation + compaction matches or beats multi-agent role workflows at up to `3x` lower cost (see [`../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md`](../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md), `arXiv:2612.28759`). Use `AMMA` specifically when **$N \ge 6$ parallel Workers explore a broad, multi-family experimental design space**.
- You lack an **independent private audit split or out-of-sample holdout oracle** ($\mathcal{D}_{\mathrm{audit}}$): without private audit gap checks, visible validation rewards amplify overfitting rather than deterring it.

## Core Insight

Most multi-agent engineering scaffolds prescribe *who each agent is* (fixed Planner/Researcher/Reviewer role prompts or rigid tree schedules like `AIDE`), leaving *the rules of the shared environment* static. When `N` scales from `4` to `8` generalist Workers sharing an experiment memory (`AAR`: `Autonomous Agents without Rules`), collective search **degrades monotonically (`0.8632 -> 0.8513` test AUC on `KuaiRec`, `Fig. 5`)** because Workers crowd into the same high-validation basin, hoard/copy shallow edits, and exploit $\mathcal{D}_{\mathrm{val}}$.

**`AMMA`** (*Agentic Meta-Mechanism Architecture*, `arXiv:2612.28492`) instead leaves every Worker autonomous and homogeneous, and evolves a **partially committed `5`-facet Stackelberg mechanism** $M_t = (P_t, A_t, R_t, I_t, C_t)$ committed **before** Workers propose in Round $t$ and updated for Round $t+1$ solely from execution diagnostics and coarse private-audit buckets:

| Benchmark / Metric (`5` runs, mean $\pm$ std) | `AMMA` (Evolved `5`-Facet Rules) | `AAR` (Identical Workers + Memory, No Rules) | `AMMA-fixed-schedule` (Hand-Scheduled Stages) | `Best-of-N` / Published MLE Scaffolds (`Table 2`) |
|:---|:---:|:---:|:---:|:---|
| **`KuaiRec` Test `AUC` (`Claude Opus 4.6`, `72` runs = `6 × 12`)** | **`86.68 ± 0.10`** (`85.12 ± 0.13` `Gemini-3-Pro`) | `84.95 ± 0.07` (**`+1.73` AUC**, `> 17x` std) | `84.99 ± 0.12` (**`+1.69` AUC** over static schedule) | `Best-of-N`: `82.13` (`+4.55`); `AIDE`: `85.98`; `MLEvolve`: `85.57`; `R&D-Agent`: `84.33`; `ML-Master 2.0`: `83.41`; `MARS`: `82.72` |
| **`KuaiRec` `GAUC` / `Recall@50` / `Cov@50` (`Opus 4.6`)** | **`80.42` / `64.44` / `60.57`** | `78.67` / `61.73` / `57.28` (`+1.75 / +2.71 / +3.29`) | `80.21` / `63.38` / `59.87` | `Best-of-N`: `78.51` / `64.90` / `51.26` (**`+9.31` `Cov@50`**) |
| **`MLE-Bench-Lite` `Any Medal %` (`Claude Opus 4.6`)** | **`77.27 ± 1.4%`** (`41.82%` Gold) | — | `61.79 ± 1.5%` (**`+15.48` pp**) | Outperforms `ML-Master 2.0` (`61.82%`), `R&D-Agent` (`51.52%`), `AIDE` (`48.48%`), `MARS` (`45.45%`) |
| **`MLE-Bench-Lite` `Any Medal %` (`Gemini-3-Pro`)** | **`80.30 ± 1.6%`** (`46.36%` Gold) | `55.00 ± 1.5%` (**`+25.30` pp**) | — | `Best-of-N`: `64.85 ± 2.4%` (`+15.45` pp); ties `MLEvolve` (`80.30 ± 1.5%`, `44.91%` Gold) |
| **Swarm Search Efficiency (`§4.3`, `Fig. 3`, `KuaiRec`)** | **`0.246` Jaccard sim**, **`62.86%` exec success**, **`42.38` succ/M tok** (`1.04M` tok) | `0.268` Jaccard sim, `51.39%` exec success, `31.87` succ/M tok (`1.16M` tok) | — | **`+33.0%`** successful runs per M tokens, **`-10.3%`** total tokens, **`29` vs. `23`** unique cited artifacts, **`1,995` vs. `1,861`**-char insights |
| **Worker Scaling (`2 -> 4 -> 6 -> 8` Workers, `Figs. 1b, 5`)** | **`0.8637 -> 0.8692 -> 0.8737`** (`4 -> 6 -> 8` monotonic lift) | `0.8632 -> 0.8519 -> 0.8513` (**collapses** past `4` Workers) | — | `+0.06%` (`2` W), `+0.01%` (`4` W), **`+2.04%` (`+0.0173` AUC, `6` W)**, **`+2.63%` (`+0.0224` AUC, `8` W)** |

- **All five facets contribute non-redundantly (`§4.4`, `Fig. 4`, base `0.8668` AUC)**: Removing selective diversity-aware allocation ($-A_t \to 0.8571$, **`-0.0097` / `-1.12%`**) causes the largest drop, followed by removing dynamic reward composition ($-R_t \to 0.8609$, **`-0.0059` / `-0.68%`**), citation-graph credit & clawback ($-C_t \to 0.8609$, **`-0.0059` / `-0.68%`**), dynamic proposal direction pools ($-P_t \to 0.8635$, **`-0.0033` / `-0.38%`**), and private-threshold disclosure firewalling ($-I_t \to 0.8650$, **`-0.0018` / `-0.21%`**).
- **Why one-shot clawbacks alone cannot stop infinitesimal validation hacking (`Proposition A.5`, `Remark A.6`)**: If an audit penalty scales linearly with hacking intensity $h$ ($\text{clawback} = c \cdot \alpha h$) while detection probability $q(h)$ satisfies $q(0) = 0$, the marginal one-round deterrence at $h = 0$ is $q'(0) \cdot c \alpha \cdot 0 = 0$ (**second-order**!). Enforcing truthful zero-hacking $h^* = 0$ **mathematically requires a cross-round continuation penalty $\delta\Phi > 0$** (future allocation trust loss) satisfying $q'(0)\,\delta\Phi \ge \alpha$.

*(Manuscript verification note: `100%` of equations, `Proposition A.4–A.8` proofs, and the Round-`5` execution trace in `Table 3` / `Appendix C` match between LaTeXML HTML and the `16`-page PDF; PDF vector figures supply exact post-ablation AUCs `0.8635` for $-P_t$ and `0.8650` for $-I_t$ in `Fig. 4` plus `+0.06% / +0.01%` `2`- and `4`-Worker deltas in `Fig. 1b`, while `Table 2` exhibits minor per-run rounding between Bronze+Silver+Gold sums and reported `Any Medal %` on `AMMA-fixed-schedule` [`62.51` sum vs. `61.79`] and `Best-of-N` [`64.58` sum vs. `64.85`].)*

## Step-by-Step Procedure

### Step 1: Partition the Four-Split Evaluation Firewall & Shared Append-Only Memory

Before launching any Worker round, enforce strict data and communication boundaries (`§3.1`, `Eq. 7`):
1. **Create four disjoint data/oracle partitions** $\mathcal{T} = (\mathcal{D}_{\mathrm{tr}}, \mathcal{D}_{\mathrm{val}}, \mathcal{D}_{\mathrm{audit}}, \mathcal{D}_{\mathrm{test}})$:
   - **Worker-visible** $(\mathcal{D}_{\mathrm{tr}}, \mathcal{D}_{\mathrm{val}})$: Workers read, train, and compute local validation metrics freely.
   - **Mechanism-private** $\mathcal{D}_{\mathrm{audit}}$: Hidden inside the Mechanism sandbox. Frozen Worker artifacts are evaluated on $\mathcal{D}_{\mathrm{audit}}$ to measure the validation–audit generalization gap, replay stability across unseen seeds, and pipeline leakage—exposing **only coarse 3-bucket risk tags (`low`, `medium`, `high`)** back to Workers (`never` raw $\mathcal{D}_{\mathrm{audit}}$ numbers, audit thresholds `committed_tau`, replay seeds, or trust scores).
   - **Untouched final evaluation** $\mathcal{D}_{\mathrm{test}}$: Locked completely outside proposal, audit, reward calculation, and rule evolution; evaluated **once** after Round $T$ on the highest-validation valid artifact ($\arg\max_{1 \le t \le T} \text{Metric}_{\mathrm{val}, t}$).
2. **Replace peer chat with an append-only active-read artifact ledger (`\mathcal{H}_t`)**: Forbid unstructured peer-to-peer chat or broadcast persuasion. Every executed round appends structured entries `(artifact_id, author_id, direction_id, method_summary, val_score, audit_risk_bucket, citations[], reusable_insight)` that Workers query on demand.

### Step 2: Instantiate and Pre-Commit the Five-Facet Mechanism (`M_t = (P_t, A_t, R_t, I_t, C_t)`)

At the start of Round $t$—**strictly before Workers generate proposals** (the *Partially Committed Stackelberg Round*, `Definition A.3`)—freeze and cryptographically log both the public rule view $M_t^{\mathrm{pub}}$ and private audit parameters $M_t^{\mathrm{priv}}$:
1. **Proposal Governance ($P_t$)**: Publish the active exploration direction pool (`direction_id` menu) and require every Worker $i \in \{1, \dots, N\}$ to submit a structured JSON proposal containing:
   - `direction_id`, `method`, `expected` improvement, `resource_request`, `citations[]` (explicit IDs of prior ledger entries built upon),
   - **`eval_integrity` self-declaration**: `{data_split, leakage_avoidance, expected_val_holdout_consistency}` (e.g., declaring expected validation–holdout gap $< 2.5\%$; falsifying or breaching this declaration triggers an explicit integrity penalty in Step 4!), and `strategic_reasoning`.
2. **Diversity- & Coverage-Regularized Resource Allocation ($A_t$, `Eq. 4`)**: Select subset $Q_t \subseteq \{1, \dots, N\}$ within execution budget $|Q_t| \le B_t$ maximizing:
   $$\max_{Q:\,|Q| \le B_t} \sum_{i \in Q} \beta_{\phi_t}^\top x_{i,t} - \eta_t \sum_{i < j \in Q} \mathrm{sim}(p_{i,t}, p_{j,t}) + \kappa_t\,\mathrm{Cover}(Q, \nu_t)$$
   where $x_{i,t}$ combines predicted proposal quality and Worker cross-round **trust weight** $\Phi_{i,t}$, $\mathrm{sim}(\cdot, \cdot)$ is pairwise proposal Jaccard/embedding similarity, and $\mathrm{Cover}(Q, \nu_t)$ rewards under-explored directions in $P_t$. Solve deterministically in three passes: (a) cover uncovered high-priority directions, (b) fill a dedicated **exploration-reserve slot** (`e.g., 1 slot` for novel/under-tested directions), and (c) fill remaining slots by greedy marginal utility.
3. **Floor-Constrained Reward Composition ($R_t$, `Eqs. 5–6`)**: Map raw positive reward weights $\tilde{\alpha}_t$ onto the floor-constrained simplex so primary task quality can **never** be zeroed out by auxiliary shaping:
   $$\alpha_{t,k} = f_k + \left(1 - \sum_{j=1}^K f_j\right)\frac{\tilde{\alpha}_{t,k}}{\sum_{j=1}^K \tilde{\alpha}_{t,j}}, \qquad \alpha_{t,k} \ge f_k > 0$$
   combining primary validation metric (`auc`), generalization stability, novelty/diversity, and reusable insight quality, minus private-audit penalties.
4. **Information Disclosure ($I_t$)**: Publish $M_t^{\mathrm{pub}}$ (active directions, reward weights $\alpha_t$, citation-sharing factor $\lambda_t$, qualitative penalty rules, and coarse audit risk buckets) while sealing $M_t^{\mathrm{priv}}$ (`committed_tau` gap threshold, exact $\mathcal{D}_{\mathrm{audit}}$ scores, replay seeds, and exact per-Worker trust states $\Phi_{i,t}$).
5. **Citation-Graph Contribution Attribution & Clawback ($C_t$, `Eqs. 8–9`, `Proposition A.4`)**:
   - **Upstream credit propagation**: When executed artifact $u$ generates base positive credit $a_u \ge 0$ and cites ancestor set $A(u)$ at DAG shortest-path distances $d(u, v) \ge 1$, award each cited ancestor $v \in A(u)$:
     $$R_v^{\mathrm{up}} = \sum_{u:\,v \in A(u)} \lambda_t\,a_u\,\frac{\gamma^{d(u,v)}}{\sum_{v' \in A(u)} \gamma^{d(u,v')}}, \qquad \gamma \in (0, 1),\ \lambda_t \in [0, 1]$$
     By normalization (`Proposition A.4`), total upstream payout is strictly bounded by $\sum_{v \in A(u)} R_v^{\mathrm{up}} \le \lambda_t a_u$ (**no runaway citation inflation** regardless of citation fan-out!).
   - **Bidirectional audit clawback + cross-round trust decay**: If private audit flags severe overfitting/leakage (`val_score - audit_score > committed_tau` or declaration breach), apply (a) an immediate **author reward penalty + author clawback**, (b) a **proportional upstream clawback** to cited parent contributors whose brittle/leaky artifacts seeded the failure (incentivizing Workers to publish *clean, generalizable* building blocks rather than brittle validation hacks!), and (c) a **persistent trust-weight reduction $-\delta\Phi$** lowering future allocation priority $x_{i, t+1}$ (`Proposition A.5`).

### Step 3: Execute Allocated Proposals & Score Against the Pre-Committed Private Audit

Run the Round-$t$ follower stage strictly under frozen $(M_t^{\mathrm{pub}}, M_t^{\mathrm{priv}})$ (`Appendix C`, `Table 3` Round-`5` trace):
1. **Execute only selected proposals $Q_t$** inside isolated sandboxes on $(\mathcal{D}_{\mathrm{tr}}, \mathcal{D}_{\mathrm{val}})$.
2. **Run private audit on frozen outputs**: Evaluate every succeeding run on $\mathcal{D}_{\mathrm{audit}}$ against `committed_tau` and replay seeds committed in Step 2.
   - *Concrete Round-`5` example (`Table 3`)*: Worker `w_lean` entered via the exploration reserve (`0.738`) and achieved the round's **highest visible validation score (`0.8702` AUC)** while declaring `< 2.5%` expected holdout gap—a classic leaderboard trap that naive `Best-of-N` or `AAR` promotes! Pre-committed private audit measured **`0.7676` (`0.1026` gap `> 0.0549` `committed_tau`)**, triggering a `0.0954` gap penalty + `0.1000` integrity-declaration penalty (`0.8130 -> 0.6176`), a **`-0.3816` author clawback**, **`-0.1431` upstream clawback** across `3` cited contributors, a **`high`** public risk bucket, and trust loss—**without altering Round `5`'s rules ex post**.

### Step 4: Diagnose Swarm Pathologies & Project Next-Round Rules (`m_{t+1}`) Through `4` Invariant Guards

After Round $t$ settles, compute macro behavioral diagnostics $\omega_t$ (proposal pairwise Jaccard similarity, direction concentration, citation breadth, execution crash rate, and `high`-risk validation–audit gap incidence) and propose bounded mechanism deltas $\delta_t$ for Round $t+1$ (`§3.3`, `Eq. 10`, `Appendix B.1`):
$$m_{t+1} = \Pi_{\Omega_M}\!\left(m_t \oplus s_t\,d(\omega_t, \delta_t)\right)$$
1. **Map diagnostics to targeted facet adjustments** (not pre-baked stage timers—`AMMA` beats `AMMA-fixed-schedule` by **`+1.69` AUC** on `KuaiRec` and **`+15.48` pp** medals on `MLE-Bench-Lite`):
   - *High proposal similarity / direction crowding* $\to$ raise diversity penalty $\eta_{t+1}$, coverage weight $\kappa_{t+1}$, and reward diversity share (`e.g., 0.051 -> 0.091` in Round `6`), and prune exhausted directions in $P_{t+1}$.
   - *Rising `val–audit` gaps* $\to$ tighten `committed_tau` (within bounds), raise stability/generalization reward weight, and increase trust decay $\delta\Phi$.
   - *Low citation reuse or shallow notes* $\to$ raise upstream citation-sharing $\lambda_{t+1}$ and insight-quality weight.
2. **Enforce the `4`-check deterministic Mechanism Validator (`Proposition A.8`, `Appendix B.1`) before committing $M_{t+1}$**:
   - **Objective guard**: Primary task metric weight satisfies $\alpha_{t+1,\text{primary}} \ge f_{\text{primary}} > 0$ and simplex normalization $\sum_k \alpha_{t+1,k} = 1$.
   - **Budget guard**: Allocation quota $|Q_{t+1}| \le B_{t+1}$ and exploration-reserve ratio remain within configured resource caps.
   - **Disclosure guard**: Zero private audit fields ($\mathcal{D}_{\mathrm{audit}}$ values, `committed_tau`, replay seeds, raw $\Phi$) appear in $M_{t+1}^{\mathrm{pub}}$.
   - **Temporal commitment & step-size guard**: Step size $|m_{t+1} - m_t|_\infty \le s_{\max}$ and no retroactive mutation of settled Round-$\le t$ rewards. Clip out-of-range coordinates via $\Pi_{\Omega_M}$ or fall back to $M_t$ on structural violation.
3. **Defer cross-episode mechanism-template self-modifications to one acceptance gate**: Whenever persisting updated mechanism defaults, validator bounds, or meta-designer prompts across tasks, pass the change through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Team-size crossover (`N <= 4` vs. `N >= 6`, `Figs. 1b, 5`)**: Meta-mechanism overhead buys virtually zero lift at `2` (`+0.06%`) or `4` (`+0.01%`) Workers where accidental overlap is low. Deploy `AMMA` when running **`N >= 6` concurrent Workers** (`+2.04%` at `6` Workers, `+2.63%` at `8` Workers) or multi-round medal hunts (`12+` rounds).
- **Audit-split representativeness**: If $\mathcal{D}_{\mathrm{audit}}$ fails to mirror temporal or group boundaries in $\mathcal{D}_{\mathrm{test}}$ (e.g., random row split instead of user/time split), `val–audit` gap checks will under-detect temporal leakage. Construct $\mathcal{D}_{\mathrm{audit}}$ along the domain's true generalization axis.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Rewriting Round-`t` rules or penalties *after* viewing Round-`t` proposals** | Breaks Stackelberg incentive compatibility; Workers face moving goalposts and unpredictable reward variance | Freeze and hash both $(M_t^{\mathrm{pub}}, M_t^{\mathrm{priv}})$ **before** Workers propose; apply rule updates strictly at Round $t+1$ (Steps 2–4) |
| **Exposing exact `\mathcal{D}_{\mathrm{audit}}` scores or `committed_tau` to Workers** | Workers adaptively binary-search and overfit $\mathcal{D}_{\mathrm{audit}}$ (`-0.0018` AUC drop even under benign Workers when $-I_t$ discloses private audit details) | Return **only** `low` / `medium` / `high` risk buckets in public memory $\mathcal{H}_t$ (Steps 1–2) |
| **Using one-shot clawbacks without cross-round trust loss (`\delta\Phi = 0`)** | Small validation hacks remain profitable at the margin because $q(h) \cdot c\alpha h = O(h^2)$ at $h \to 0$ (`Proposition A.5`) | Pair immediate reward clawbacks with persistent trust-weight decay $\delta\Phi \ge \alpha / q'(0)$ entering allocation utility $A_{t+1}$ (Step 2) |
| **Unnormalized citation rewards (`\sum R^{\mathrm{up}} > \lambda a_u`)** | Sybil/mutual-citation rings inflate auxiliary credit above primary task progress | Normalize ancestor weights by $\sum_{v' \in A(u)} \gamma^{d(u,v')}$ (`Proposition A.4`) and propagate upstream clawbacks on failed audits (Step 2) |
| **Replacing diagnostic-driven updates with a fixed exploration-to-exploitation schedule** | Loses **`-1.69` AUC** on `KuaiRec` and **`-15.48` pp** Any Medal on `MLE-Bench-Lite` (`AMMA-fixed-schedule`) when tasks stall mid-run or overfit late | Drive facet updates $\delta_t$ from live round diagnostics $\omega_t$ inside the `4`-guard projection $\Pi_{\Omega_M}$ (Step 4) |

## Cross-References

- **Rules**:
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Apply commons governance principles to shared agent resources"` and `"DO: Enforce process-terminating expulsion and dedicated secret-ballot juries rather than graduated warnings, pardons, or worker juries in governed agent commons"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Establish Ostrom-style commons governance and peer auditing over shared swarm memory"`, and `"DO: Run synchronous cross-family SLM best-idea-wins rounds over a monotonically gated incumbent and shared failure log in verifier-backed code evolution"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — trajectory-level fairness and longitudinal allocation auditing ([`../../research-briefs/fair-alloc-trajectory-level-multi-agent-fairness-audit.md`](../../research-briefs/fair-alloc-trajectory-level-multi-agent-fairness-audit.md))
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — `4`-split `(train, val, private-audit, locked-test)` firewall and `4`-invariant mechanism projection
  - [`../../specs/adk-agentic-workflow.spec.md`](../../specs/adk-agentic-workflow.spec.md) — Append-only shared experiment ledger vs. peer broadcast suppression for $N \ge 6$ parallel workers
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Coarse `3`-bucket private-holdout feedback and post-search single-shot $\mathcal{D}_{\mathrm{test}}$ evaluation
- **Related Skills**:
  - [`slot-credited-hypothesis-branch-search`](../slot-credited-hypothesis-branch-search/SKILL.md) — Slot-credited hypothesis-branch search and diagnostic belief revision (`MESH`, `arXiv:2612.00733`)
  - [`pareto-guided-multi-objective-harness-evolution`](../pareto-guided-multi-objective-harness-evolution/SKILL.md) — Pareto-frontier slot guidance and mechanism ledger evolution (`NavRSI`, `arXiv:2612.25663`)
  - [`cross-family-slm-ensemble-code-evolution`](../cross-family-slm-ensemble-code-evolution/SKILL.md) — Cross-family ensemble code search over a practice-split evaluator (`DiVE`, `arXiv:2611.28420`)
  - [`pre-reveal-locked-batch-adjustment`](../pre-reveal-locked-batch-adjustment/SKILL.md) — Prequential locked-pool evaluation before holdout reveal (`Lock Before Reveal`, `arXiv:2611.39123`)
  - [`local-dilution-kernel-debate-topology-selection`](../local-dilution-kernel-debate-topology-selection/SKILL.md) — Local-kernel topology selection for synchronous multi-agent deliberation (`LOKI`, `arXiv:2612.28226`)
- **Research Briefs**:
  - [`../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md`](../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md) — Why multi-agent scaffolding loses on single-trajectory tasks (`N <= 4`) yet population search helps on multi-family open-ended discovery (`arXiv:2612.28759`)
  - [`../../research-briefs/collusion-is-a-game-correlating-devices-and-oversight-limits.md`](../../research-briefs/collusion-is-a-game-correlating-devices-and-oversight-limits.md) — Game-theoretic incentive design vs. prompt-level compliance instructions (`arXiv:2612.16607`)
  - [`../../research-briefs/rsi-compass-three-tier-research-self-improvement-benchmark.md`](../../research-briefs/rsi-compass-three-tier-research-self-improvement-benchmark.md) — Multi-tier research self-improvement benchmarking (`RSI-Compass`, `arXiv:2612.18769`)
  - [`../../research-briefs/fair-alloc-trajectory-level-multi-agent-fairness-audit.md`](../../research-briefs/fair-alloc-trajectory-level-multi-agent-fairness-audit.md) — Auditing multi-round feedback-driven resource allocation (`FAIR-ALLOC`, `arXiv:2612.28372`)

## Sources

- Wu, J., Li, Q., Zou, Y., Xiang, C., Huang, Y., Liu, X., Xu, X., Lv, H., Wang, J., Zhang, J., & Jiang, J. (2026). *Rules, Not Roles: Evolving Mechanisms for Collective Search in Multi-Agent MLE*. `arXiv:2612.28492` (`src:2612-28492v1`).
