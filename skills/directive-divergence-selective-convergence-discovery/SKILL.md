---
name: directive-divergence-selective-convergence-discovery
description: >
  Scale budget-constrained multi-agent automated program and algorithm discovery
  by assigning isolated lightweight search tracks fixed hierarchical
  natural-language directives up front, exchanging top candidates only at
  scheduled two-tier migrations through per-track ignore/combine/adopt
  orchestrator decisions, and sizing width versus depth via small-budget pilots
  (`Polyphonic Agents` / `Agent Stave`).
source: "arXiv:2612.30761"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Directive Divergence and Selective Convergence for Multi-Agent Automated Discovery

## When to Use

Use this procedure (`Polyphonic Agents`, evaluated in `Agent Stave`) when scaling **test-time automated discovery, program synthesis, or heuristic/kernel optimization** under a **fixed shared token or evaluation budget** equipped with an **automated quantitative evaluator**:
- Strong algorithmic basins are sparse across the search landscape (`8%–16%` of single tracks reach within `5%` of optimal on hard combinatorial/OR tasks such as `martin` berth scheduling and `cs46` job-shop scheduling), so single-agent loops plateau (`Monophonic Agent` stalls in the first `25%` of a `1B`-token `gpt-6.1-sol` budget on Anthropic's VLIW SIMD kernel challenge).
- Continuous workspace sharing (`CORAL`) or central greedy parent assignment (`SwarmResearch`) causes premature herding onto a single candidate within `2%` to `9%–20%` of the budget, while score-only winner-take-all pruning (`Fork-and-Flush`, `Forgetting`, mechanical island replacement) discards complementary mechanisms developing inside runner-up branches (`trailing by 0.004` on `cs167`).
- Every orchestrator and worker token counts against one shared budget, requiring lightweight worker iterations (`~0.2M` tokens/candidate vs. `~2M` for heavy note/skill/reflection wrappers) so most of the budget buys real evaluator feedback.

**Do NOT use when:**
- No automated scalar or per-instance evaluator exists during search, or evaluation requires scarce human SME labels (`§6`): switch to `1`-round trajectory-insight clustering (`UPO`, `arXiv:2612.06387`) or construction-defined evaluator co-evolution ([`constructed-exam-nash-evaluator-evolution`](../constructed-exam-nash-evaluator-evolution/SKILL.md)).
- You are running general-purpose single-pass software engineering, tool-use, or document-synthesis workflows on a frontier model where an **equally optimized compacting single-context loop** (`83%–96%` prefix-cache hits at `~3x` lower cost in `arXiv:2612.28759`) suffices and strong solutions are not gated by rare discrete algorithmic basins. Run Step 1's `100`-evaluation pilot (`4` vs. `1` isolated tracks) or the `25`-rounds-per-track width heuristic before committing large multi-track budgets.
- Concurrent workers share a writable external environment, mutable database, or unpartitioned repository without private per-track workspaces (`§3`, `Appendix A.7`), or untrusted third-party peers may inject Byzantine outputs (use [`similarity-consensus-subtask-aggregation`](../similarity-consensus-subtask-aggregation/SKILL.md) instead).

## Core Insight

Controlled decomposition in **`Agent Stave`** (`arXiv:2612.30761`)—wrapping unmodified upstream source code for `CORAL`, `SwarmResearch`, and `EvoX` behind a unified `(Context, Proposal, Loop)` module interface within `3.3%` of native scores (`Table 3`)—exposes two empirical bottlenecks under matched token budgets:
1. **Worker bloat starves evaluator signal (`§3.1`, `Appendix A.3`, `Figure 10`)**: Replacing individual heavy single-agent modules (notes, skills, shared findings, periodic loop interrupts) changes `cs45` mean score by at most `0.023`, whereas stripping all three modules down to a lightweight **`Monophonic Agent`** drops cost from `~2M` to `~0.2M` tokens/candidate, raises median evaluated candidates from `90` (`CORAL`), `274` (`SwarmResearch`), and `638` (`EvoX`) to **`1,011`**, and matches or beats the best published system on `6 / 9` tasks (`within 2%` on the other `3`; normalized score rises `+0.18` per `10x` evaluations, rank correlation `0.35`).
2. **Existing multi-agent coordination swings from `-39%` to `+31%` (`§3.2`, `Figure 3`)**: `3`-agent shared-workspace `CORAL` shifts `1`-agent `CORAL` by **`-39%` to `+31%`** across `8` tasks (all `3` agents herd onto one candidate after **`2%`** of the budget), central-orchestrator `SwarmResearch` collapses onto one parent within **`9%–20%`** of the budget (`1.8` active approaches per tenth of a run across `27` short-lived agents), and `4`-branch `Fork-and-Flush` shifts `Monophonic Agent` by **`-14%` to `+13%`**.

**`Polyphonic Agents`** resolves both failure modes at **`2.1%`** receiving-orchestrator token overhead (`§4`, `§5.4`):
- **Directive Divergence (`§4.1`, `Appendix E`)**: Before seeing any candidate or score, a `2`-level hierarchy of tool-free orchestrators (`~14k` tokens/call) subdivides the problem into $K$ group strategies and $W = K^L$ (`9` tracks across `3` groups by default) concrete track directions `(representation, construction method, improvement strategy)`. Each track runs `Monophonic Agent` in a strictly isolated workspace with its direction pinned across the entire run—lifting distinct approaches from `2.2` to `3.2` (`3.5` per tenth vs. `1.8` in `SwarmResearch`), with `10 / 16` tracks implementing their direction in full (`4 / 16` in part) and **`11 / 13` (`84.6%`)** continuing along their own direction even *after* moving onto another track's candidate (`Figure 11`).
- **Selective Convergence (`§4.2`, `Appendix F`)**: Candidates cross workspaces **only** at scheduled two-tier migrations (within-group every `1/10` of budget; cross-group every `1/4`). Each track's receiving orchestrator inspects `(code, score, summary, last_change, origin_direction)` and chooses **`ignore` (`38%`), `combine` (`58%`), or `adopt` (`4%`)** across `761` migrants—filtering `61%` of repeated migrants (vs. `30%` of first-time migrants) so first-time combinations hit new bests in **`25%` of rounds** (vs. `21%` ordinary rounds and `11%` repeated combinations, integrating unique reference code in `71%–88%` of combined programs) while non-leader tracks contribute a **median `49%` of post-migration score gains** (vs. `0%` without migration).

| Benchmark / Ablation (`arXiv:2612.30761`, matched shared budget) | `Polyphonic Agents` (`W = 9`, `3 × 3`) | `Monophonic Agent` (`W = 1`) | `Fork-and-Flush` (`W = 4`) | Best Existing (`EvoX` / `CORAL` / `SwarmResearch`) | Key Finding / Ablation Delta |
|:---|:---:|:---:|:---:|:---:|:---|
| **`FrontierCS` (`200M` `gpt-6-luna`, `Table 1`)**: `cs0 / cs45 / cs46 / cs167` | **`0.860 / 0.462 / 0.098 / 0.567`** | `0.837 / 0.464 / 0.095 / 0.536` | `0.853 / 0.455 / 0.082 / 0.558` | `0.827 / 0.453 / 0.085 / 0.536` | **`+4.0% / +1.9% / +15.0% / +5.8%`** vs. best existing; **`99.08%` (`99.1%`)** official `cs0` density w/ `Claude Sonnet 5.5` (`500M` tok, `Fig. 1b`) |
| **`FrontierOR` (`200M` `gpt-6-luna`, `Table 1`)**: `martin / wang / wu / roberti` | **`0.883 / 0.920 / 1.130 / 1.367`** | `0.744 / 0.881 / 0.957 / 1.269` | `0.831 / 0.914 / 1.080 / 1.274` | `0.751 / 0.897 / 0.973 / 1.262` | **`+17.6% / +2.6% / +16.1% / +8.3%`** vs. best existing (`5`-eval post-search mean, `0` LP/MIP solver imports) |
| **Anthropic VLIW Kernel (`gpt-6.1-sol`, `1B` tok, `Table 2`, cycles $\downarrow$)** | **`906.0 ± 2.8`** (`904` best run; `973.5` @ `100M`, `957.5` @ `200M`, `931.5` @ `500M`) | `963.5 ± 29.0` (stalls by `200M–250M`: `964.0 -> 963.5`) | `954.0 ± 2.8` (`971.0` @ `100M`, `959.5` @ `500M`) | `966.0 ± 2.8` (`CORAL` 1-agent; `974.5` 3-agent; `995.0` `SwarmResearch`; `1,033.5` `EvoX`) | **`-6.2%` fewer cycles** than `CORAL`; passes `CORAL`'s `1B`-token score after **`14%`** of the budget (`147,734` starting cycles) |
| **Anthropic VLIW Kernel (`gpt-6-luna`, `500M` tok, `Table 2`, cycles $\downarrow$)** | **`1,264.0 ± 110.3`** (`1,453.5` @ `100M`, `1,291.0` @ `200M`) | `1,416.0 ± 86.3` | `1,367.0 ± 36.8` | `1,479.0 ± 33.9` (`CORAL` 3-agent; `1,572.0` `SwarmResearch`) | **`-14.5%` fewer cycles** (`-20.6%` @ `100M`, `-25.8%` @ `200M`) than best existing method |
| **Directive Divergence & Selective Convergence Ablations (`§5.2`, `Fig. 5b–c`, `App. F`)** | **Full (`+10.7%` avg migration lift w/ directions)** | `-6.1%` avg for `W = 9` independent `Monophonic` tracks w/o migration | Score-only migrant rule: **`-2.6%` to `-24.1%` drop on `8/8` tasks** (below `1`-track on `6/8`) | Without directions: migration adds only **`+1.4%`** avg (`+51.0%` vs. `+3.7%` [`0.648 -> 0.672`] on `martin`) | Generic score-triggered combination rule recovers most of score-only loss but still trails receiving orchestrators by **`-3.0%` avg** (`-6.3%` `cs46`, `-11.5%` `wu`) |

*(Manuscript verification note: `LaTeXML HTML` [`995` lines] omits the bodies of `Tables 1, 2, and 3` completely—leaving only their captions—corrupts table cross-references in `§3.1–§3.2`, `§5.1–§5.2`, and `Appendix F` into `"Tables 2 and 2"` / `"Table 2"`, and leaves `\snowdata` and `\Cancer` author macros unexpanded. All exact `Table 1–3` cell values and vector-plot metrics [`99.08%` unrounded `cs0` density and `904`-cycle single-run best in `Fig. 1`; per-task ablation bars in `Fig. 5b–c`; full $W \times D$ matrices in `Fig. 7a–b`; module deltas in `Fig. 10a–b`; `11/13` post-migration direction retention in `Fig. 11c`; `761`-migrant decision/code-integration breakdowns in `Fig. 13`; and per-task post-round-25 non-leader gain shares in `Fig. 14`] were verified directly from the `23`-page compiled PDF [`1,416` lines].)*

## Step-by-Step Procedure

### Step 1: Size Search Width (`W`) vs. Depth (`D`) Asymmetrically and Run a Small-Budget Pilot When Needed

Before allocating a shared discovery budget $B$ (measured across **all** worker and orchestrator tokens or evaluator calls):
1. **Keep per-track workers lightweight (`Monophonic Agent`)**: Strip multi-file reflection journals, persistent skill-writing wrappers, and mid-loop controller interrupts from inner search workers so each round passes only `(task_statement, assigned_direction, parent_candidate + evaluator_feedback, brief_prior_summaries)` to a fresh model call and selects the next parent from top-scoring local candidates (`~0.2M` tokens/candidate, `~10x` higher evaluation throughput than `~2M`-token heavy wrappers; `Appendix A.3`).
2. **Apply the `25`-rounds-per-track width-first allocation rule (`§5.5`)**:
   - Because width–depth error is **strongly asymmetric**—running too few tracks loses **`5%–20%`** of optimal score when strong basins are rare (`8%` on `martin`, `16%` on `cs46`), whereas running `16` tracks on dense-basin tasks (`> 50%` of tracks within `5%` of best on `cs0`, `cs45`) loses only **`~1%`**—allocate **`25` rounds per track first, adding tracks up to $W = 16$** (e.g., $W = 4$ at `~100` evals, $W = 9$ [`3 × 3`] at `200M–1B` tokens, $W = 16$ [`4 × 4`] from `1,200` to `4,800` evals, staying **within `2%` of the oracle $(W, D)$ split at every budget**), and spend remaining budget increasing depth $D$.
   - *Optional early width diagnostic (`Figure 7c`)*: On unfamiliar task families where evaluation calls are expensive, compare `W = 4` vs. `W = 1` isolated tracks (no migration) for `100` total evaluations (`4 × 25` vs. `1 × 100`); whether `4` tracks beat `1` at `100` evaluations predicts final full-budget width benefit on **`6 / 8` tasks**.

### Step 2: Generate Zero-Candidate Hierarchical Directives Up Front (`Directive Divergence`)

Prevent early multi-agent herding before any candidate is proposed (`§4.1`, `Appendix B`, `Appendix E`):
1. **Synthesize $K^L$ structured natural-language directions in tool-free calls with zero candidate/score visibility**:
   - *Top orchestrator (`Level 2`)*: Read **only** the task statement (no initial scores, no rollouts; `~14k` tokens in one tool-free call) and partition the solution space into $K$ (`default K = 3`) orthogonal group directions (e.g., *route-first construction* vs. *conflict-focused search*; *gather pipeline scheduling* vs. *cached level-specialized traversal*).
   - *Group orchestrators (`Level 1`)*: Each group orchestrator reads the task statement plus its single group direction (still zero candidates or scores) and subdivides it into $K$ concrete track directions, each explicitly specifying three components: **(a) state/solution representation**, **(b) construction method**, and **(c) local improvement strategy**.
2. **Isolate track workspaces and freeze directives for the entire run**:
   - Give every track $w \in \{1, \dots, W\}$ a private filesystem directory, append an explicit workspace-confinement instruction, and audit command logs + evaluator file digests at segment boundaries (`Appendix A.7`).
   - Inject track $w$'s assigned direction into **every** worker assignment throughout the run—**never** rewriting or dropping the track's direction after it combines or adopts a peer's candidate.

### Step 3: Schedule Two-Tier Migrations Without Pushing Into In-Flight Workers

Allow approaches to mature locally before cross-pollinating (`§4.2`, `Appendix A.2`, `Appendix D.1`):
1. **Space within-group and cross-group synchronization intervals**:
   - Trigger **within-group migrations** (sharing progress among related sub-directions) every **`10%` of the shared token budget** (or every `4` local rounds in round-scheduled mode).
   - Trigger **cross-group migrations** (bridging distant algorithmic families) at **`25%`, `50%`, and `75%` of the shared token budget** (or every `8` rounds). When both coincide (e.g., at `50%`), deliver both migrant sets in one wake.
2. **Build structured migrant packets at clean assignment boundaries**:
   - Never interrupt or push peer code into a mid-proposal worker (`Appendix A.2`). Wait for the current assignment boundary and pass the receiving track orchestrator a view derived from the append-only event log containing each migrant's: **`(code, score, change_summary, latest_diff, originating_track_direction)`** (taking the best candidate from each sibling track in-group, and the best candidate from each other group cross-group).

### Step 4: Execute Per-Track `Ignore / Combine / Adopt` Orchestrator Decisions (`Selective Convergence`)

Never auto-replace local candidates by score (`-2.6%` to `-24.1%` regression across all `8 / 8` tasks in `Figure 5c`). For each incoming migrant batch at track $w$ (`§4.2`, `Appendix B`, `Appendix F`):
1. **Evaluate semantic novelty and directional fit, not scalar score alone**:
   - **`Ignore`**: Leave track $w$'s workspace untouched whenever (a) track $w$'s candidate already incorporates the migrant's mechanism/diff (filtering repeated migrants: `61%` ignored vs. `30%` first-time) or (b) a higher-scoring migrant differs only by a trivial hyperparameter/timeout tweak that adds no new mechanism (`martin` round-54 case study: `0.6003` vs. `0.5964` differed by `1` LNS time-limit line; ignoring it let track 3 finish its visit-repair mechanism and reach `0.8938`).
   - **`Adopt`**: Inject the migrant directly into track $w$'s workspace as a new parent candidate (`~4%` of decisions; `27 / 28` adoptions select a strictly higher-scoring leader breakthrough when the track's own representation is dominated).
   - **`Combine`**: Pair a complementary migrant with track $w$'s current best candidate for the next worker round (`~58%` of decisions), accompanied by a targeted **integration note** from the receiving orchestrator naming which data structure, seed constructor, or neighborhood operator to merge while keeping track $w$'s assigned direction.
2. **Apply adoptions first and cap combinations at `<= 1` per migration (`Appendix B Step 4`)**:
   - When multiple migrants arrive simultaneously, apply any `adopt` decisions first and select **at most one** migrant to `combine` in the immediately following round.
   - Set the **higher-scoring** program (between track $w$'s best and the chosen migrant) as the editable starting candidate, pass the other program read-only as a **reference candidate** alongside the orchestrator's integration note and track $w$'s fixed direction, and resume isolated rounds.

### Step 5: Enforce Shared-Budget Accounting, Held-Out Split Isolation, and Final Candidate Verification

Close the discovery loop cleanly (`Appendix A.4`, `Appendix A.7`, `Appendix D.3`):
1. **Charge every worker and orchestrator call—including interrupted/unreported calls—to one shared ledger**: Attribute every LLM call by role, deduplicate identical candidate evaluations from the content-hashed event log, bill interrupted/unreported calls conservatively (up to `max_completed_role_call`, capped by `duration * 2 * max_observed_role_token_rate`), and prefer soft budget stops at assignment boundaries when clean fork/resume points are needed (`Appendix A.7`).
2. **Keep held-out splits hidden and re-verify stochastic winners**: Expose only training/search instances during the run, verify evaluator file digests post-run, re-evaluate time-bounded/stochastic winners multiple times (`5x` on `FrontierOR` plus static forbidden-import checks), and—whenever the discovered artifact modifies a persistent agent harness, prompt, or production solver—gate final promotion through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Automatic evaluator requirement & evaluation-cost dominance (`§5.1`, `§6`, `Appendix C`)**: Every `Polyphonic Agents` track relies on an executable, deterministic or low-variance benchmark evaluator running on isolated CPU cores (`1` dedicated core + `2 GiB` RAM / `40 s` cap per `FrontierOR` instance, discarding and re-running any evaluation that shared a core; `8` random correctness checks + `1` cycle-count pass on the VLIW kernel). If evaluator runtime rather than LLM tokens dominates budget $B$, bound $B$ in evaluations (`150–4,800`) and cache content-hashed duplicate submissions (`Appendix A.2`).
- **Late-convergent shared-backbone dynamics (`§5.4`, `Figure 6`, `Figure 12`)**: Once scheduled migrations begin, tracks typically converge onto one leading program base within a **median of `13` rounds**—do *not* mistake shared code ancestry post-migration for diversity collapse! As long as workspaces remain isolated between migrations and assigned track directions stay pinned, sibling tracks act as orthogonal feature builders on the shared base (`11 / 13` tracks keep following their own direction, `Figure 11c`, supplying `49%` median post-round-25 score gains).
- **Dense-basin diminishing returns (`§5.2`, `§5.5`)**: On tasks where `> 50%` of single-agent runs already find the dominant algorithmic family (`cs45`: `0.462` `Polyphonic` vs. `0.464` `Monophonic`), `9–16` tracks neither help nor meaningfully hurt (`~1%` width overhead), whereas on sparse-basin tasks (`martin`, `wu`, `cs46`, `Kernel`) multi-track divergence + selective convergence unlocks `+15.0%` to `+19%` score gains and breaks single-track plateaus.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Continuous workspace sharing or central parent assignment** | All workers build on a single early leader within `2%` (`CORAL`) to `9%–20%` (`SwarmResearch`) of the budget, abandoning distinct algorithmic basins (`-39%` worst-case `3`-agent drop) | Isolate every track in a private workspace and exchange candidates strictly at scheduled `10%` within-group / `25%` cross-group migration checkpoints (Steps 2–3) |
| **Score-only migrant adoption or `Fork-and-Flush` pruning** | Higher-scoring migrants overwrite developing mechanisms (`-2.6%` to `-24.1%` score drop across all `8 / 8` tasks in `Fig. 5c`), or runner-up branches (`-0.004` on `cs167`) are discarded whole | Route every migrant through a direction-aware receiving orchestrator choosing `ignore / combine / adopt`, starting `combine` rounds from the higher scorer while reading the partner as reference (Step 4) |
| **Unassigned or candidate-conditioned directions** | Without upfront directions, `4` isolated tracks collapse to identical algorithm families (`4 / 4` ship-order annealing on `martin`; migration adds only `+1.4%` avg vs. `+10.7%` with directions) | Generate hierarchical `(representation, construction, improvement)` directives in tool-free calls *before* any candidate or score exists, and keep them fixed post-migration (Step 2) |
| **Re-combining repeated migrants or multi-migrant thrashing** | Combining an unchanged migrant seen at prior migrations yields a new best in only `11%` of rounds (vs. `25%` first-time and `21%` ordinary rounds; `Fig. 13c`) | Pass `last_change` diffs and prior track history to the receiving orchestrator (`61%` repeated-migrant ignore rate) and combine **at most `1`** migrant per migration wake (Step 4) |
| **Heavy single-agent worker scaffolding under fixed token caps** | Multi-step planning/note/skill/interrupt loops spend `~2M` tokens/candidate (`90` evals/run in `CORAL`) vs. `~0.2M` (`1,011` evals/run in `Monophonic Agent`), starving evaluator feedback | Use lightweight `(task, direction, parent + feedback, short summaries)` worker turns so `~98%` of tokens fund candidate generation + evaluation rather than inner meta-scaffolding (Step 1) |

## Cross-References

- **Rules**:
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Default to an optimization- and compute-matched single-context loop with compaction on frontier backbones before adding multi-agent decomposition"`, `"DO: Evolve pre-committed five-facet environment mechanisms rather than static roles to scale collective multi-agent search past four parallel workers"`, `"DON'T: Default to a fixed multi-agent topology"`, and `"DON'T: Expose running selection tallies or popularity-sorted lists during sequential multi-agent evaluation"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"` and `"DO: Pin exploratory openness value dispositions outside the editable workspace in constructive coding RSI rather than cautious, literature-derived, or mutable values"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Let agents modify their own evaluation harness"`
- **Spec Templates**:
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Isolated worker workspaces, hierarchical direction fan-out, and scheduled event-log migration views
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Shared-budget role accounting, evaluator digest checks, and width-vs-depth allocation
- **Related Skills**:
  - [`mechanism-rule-evolution-collective-search`](../mechanism-rule-evolution-collective-search/SKILL.md) — Pre-committed `5`-facet Stackelberg incentives and `4`-split private-audit firewalls for `6–8` collective MLE workers (`AMMA`, `arXiv:2612.28492`)
  - [`parallel-small-team-tts-scaling`](../parallel-small-team-tts-scaling/SKILL.md) — Scaling test-time compute via parallel small teams on verifiable long-horizon tasks (`arXiv:2611.09798`)
  - [`cross-family-slm-ensemble-code-evolution`](../cross-family-slm-ensemble-code-evolution/SKILL.md) — Cross-family `8B–12B` SLM `best-idea-wins` code evolution over a single gated incumbent (`DiVE`, `arXiv:2611.28420`)
  - [`slot-credited-hypothesis-branch-search`](../slot-credited-hypothesis-branch-search/SKILL.md) — Slot-credited working-hypothesis branch search (`MESH`, `arXiv:2612.00733`)
  - [`stop-and-ship-verifier-forfeiture-audit`](../stop-and-ship-verifier-forfeiture-audit/SKILL.md) — Shared-budget reallocation across multi-task backlogs under imperfect stopping verifiers (`Assay`, `arXiv:2612.10099`)
- **Research Briefs**:
  - [`../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md`](../../research-briefs/controlled-single-vs-multi-agent-compute-matched-comparison.md) — Optimization- and compute-matched single-agent vs. multi-agent comparison (`arXiv:2612.28759`)
  - [`../../research-briefs/multi-agent-herding-and-runaway-cascades.md`](../../research-briefs/multi-agent-herding-and-runaway-cascades.md) — Polya-urn herding dynamics when agents observe peer selections early
  - [`../../research-briefs/algoevo-agentic-algorithm-discovery.md`](../../research-briefs/algoevo-agentic-algorithm-discovery.md) — Self-evolving agentic algorithm discovery with hierarchical experience trees

## Sources

- Tang, Y., Li, G., Yang, C., Liang, F., He, J., Qu, A., Deng, W., Zhuang, D., Wang, Z., Jin, C., Wu, H., Nie, T., Jiang, S., Tang, Y., Liu, B., Sun, L., Laradji, I. H., & Gella, S. (2026). *Polyphonic Agents: Scaling Multi-Agent Automated Discovery with Directive Divergence and Selective Convergence*. `arXiv:2612.30761` (`src:2612-30761`). Code: `https://github.com/ServiceNow/Polyphonic-Agents`.
