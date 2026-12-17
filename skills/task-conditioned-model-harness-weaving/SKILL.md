---
name: task-conditioned-model-harness-weaving
description: >
  Adapt weight-free agent systems continually across heterogeneous task streams
  by pairing a fast task-time Weaver that composes pre-execution-routed models
  with up to eight typed Living Pool harness components against a slow
  between-round loop that quarantines infra faults, validates all three
  counterfactual adaptation surfaces (model-only, harness-only, joint) on
  cached source failures plus withheld native peers, induces playbooks strictly
  from verified executions, retires stale assets, and reports first-encounter
  transfer separately from within-batch recovery.
---

> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

# Task-Conditioned Model–Harness Weaving

Continual weight-free self-improvement streams routinely fail when they restrict adaptation to **one surface** or **one global incumbent**: **harness-only** evolution (`Dynamic Cheatsheet`, `ACE`, global prompt/memory accumulation) spends `3x` extra replay tokens trying to scaffold around hard reasoning capacity ceilings on olympiad-grade tasks, whereas **model-only** routing pays frontier-model prices on tasks where a lightweight `9B` executor succeeds once paired with a targeted loop guard or format processor—and unverified global memory bloat causes negative within-batch interference on previously solved task families.

This procedure (`HarnessWeaver`, `arXiv:2612.16328`) treats **scoped `(executor, typed harness components)` assemblies**—not global prompt rewrites or standalone routers—as the unit of continual adaptation across two decoupled timescales:
1. **Fast task-time loop (`Weaver`)**: Reads a frozen round snapshot $\bar{H}_t$ and de-identified pre-execution task features $\phi(x_i)$ to assemble an executor $m_i$ and `<= 8` typed components across `8` fixed lifecycle hooks, weighted by Beta-smoothed, token-penalized empirical reliability.
2. **Slow between-round loop (`Auditor -> Attributor -> Three-Surface Evolver -> Paired Peer Validator -> Lexicographic Gate`)**: Quarantines infrastructure/protocol faults, tests **all three counterfactual surfaces (`model-only`, `harness-only`, `joint`)** per failure cluster against cached source failures **and** withheld same-family native peers under hard resource caps, induces exact-assembly `Playbooks` strictly from verified executions, retires losing or idle assets, and separates prequential **first-encounter transfer ($\Delta_{\mathrm{FE}}$)** from **within-batch recovery ($\Delta_{\mathrm{WB}}$)** before gating persistent pool commits.

## When to Use

- Operating a continual agent service over heterogeneous multi-domain or mixed-difficulty task streams (e.g., interactive embodied/CLI control mixed with competition math, SQL, or multi-step reasoning) where a tiered pool of frozen open-weight and API executors (`9B` default up to `27B`/`Flash`/`Pro` tiers) is available.
- Replacing uncurated global memory/cheatsheet accumulation or arbitrary LLM-authored Python harness patches with safe, composable, lifecycle-governed components (`prompt blocks`, `skills`, `processors`, `tool toggles`).
- Auditing continual self-improvement claims where repeated passes over batches would otherwise conflate same-task retry memorization ($\Delta_{\mathrm{WB}}$) with genuine prospective transfer to unseen batches ($\Delta_{\mathrm{FE}}$).

Do **not** expose task IDs, raw historical problem texts, or post-execution labels to the task-time `Weaver`, do **not** allow the `Evolver` to synthesize `Playbooks` directly without verified execution evidence, and do **not** promote pool snapshots to shared production registries without passing `"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../../rules/recursive-improvement.md).

## Why It Works

Evaluated across `ALFWorld` (`134` `valid_unseen` tasks: `70` evolution in `20/20/20/10` batches $\times 5$ rounds, `20` read-only dev, `44` withheld native peers) and `Omni-MATH` (`100` evolution in `5 × 20` batches $\times 5$ rounds, `20` read-only dev, `458` withheld native peers; default `Qwen3.5-9B` executor escalating across `Qwen3.8-27B`, `Qwen3.7-Flash`, `Qwen-Long`, `GLM-5.3-Flash`, `Qwen3.8-Flash`, `DeepSeek-V4-Flash`, and restricted `DeepSeek-V4-Pro`; `arXiv:2612.16328`, `Tables 1–5, 8, 13–18`):

- **Large prospective first-encounter transfer (`+25.3` pts) and within-batch recovery (`+16.4` pts)**: Macro first-encounter accuracy rose from **`31.5%` (frozen pre-run $H_0$: `50.0%` ALFWorld, `13.0%` Omni-MATH) to `56.8%` (`58.6%` ALFWorld [`+8.6`], `55.0%` Omni-MATH [`+42.0`]; Batches `2–5` Omni-MATH gained `+60, +75, +30, +45` pts on first sight)** and reached **`73.2%` final-round accuracy (`81.4%` ALFWorld [`+22.9` $\Delta_{\mathrm{WB}}$], `65.0%` Omni-MATH [`+10.0` $\Delta_{\mathrm{WB}}$])**, beating single-pass `Dynamic Cheatsheet` (`31.4%` macro) by **`+25.4` pts** and `ACE` (`39.1%` macro) by **`+17.7` pts** while lifting fixed read-only dev accuracy `70% -> 75%` (`ALFWorld`) and `40% -> 90%` (`Omni-MATH` R24).
- **Beats protocol-matched `Harness-only` and `Model-only` specialization at `-8.1%` to `-65.5%` lower total token spend (`Tables 3, 16–17`)**:
  - On `ALFWorld`, `Full HarnessWeaver` (`58.6%` FE / `81.4%` Final, `33.3M` total tokens including `40.8%` replay + `4.1%` evolution) beat `Harness-only` (`54.3% / 62.9%`, `36.2M` tokens, **`-8.1%` fewer tokens**) and `Model-only` (`48.6% / 75.7%`, `24.6M` tokens, **`+10.0` FE / `+5.7` Final pts**).
  - On `Omni-MATH`, `Full HarnessWeaver` (`55.0%` FE / `65.0%` Final, `15.8M` total tokens: `82.0%` task, `10.3%` replay, `7.6%` evolution) beat **both** `Harness-only` (`11.0% / 9.0%`, `45.6M` tokens — **`-65.5%` fewer tokens** and `+44.0 / +56.0` pts) and `Model-only` (`47.0% / 56.0%`, `20.2M` tokens — **`-21.9%` fewer tokens** and `+8.0 / +9.0` pts), while fixed-executor crossed replay on `25` unseen `ALFWorld` cooling tasks (`Table 5`) lifted `Qwen3.8-27B` `68% -> 72%` (`+4` pts) and `Qwen3.7-Flash` `52% -> 60%` (`+8` pts) with executor held constant.
- **Withheld native-peer replay, admission gating, and KPI weighting each prevent regression and token waste (`Table 18`)**: Dropping native-peer checks (`Source-Only Validation`) cut `Omni-MATH` first-encounter accuracy **`55.0% -> 45.0%` (`-10.0` pts) while spending `+8.1%` more tokens** on unproductive downstream replay; removing empirical reliability KPIs (`Outcome-Agnostic Selection`) dropped macro accuracy `56.8%/73.2% -> 52.4%/68.4%`; skipping the Gate (`Unconditional Admission`) caused **negative within-batch interference on `ALFWorld` (`71.4%` FE degrading `-4.3` pts to `67.1%` Final, `-14.3` pts vs. gated `81.4%`, at `+15.6%` higher task tokens)**; and lifecycle management retired `21/33` narrow `ALFWorld` playbooks and `7/12` routes (`-6.4%` `Omni-MATH` tokens vs. `Persistent Retention`).

## Procedure

### Step 1: Constrain the `Living Pool` to Typed Hook Components and Weave Task-Conditioned Assemblies (`Fast Loop`)

Freeze round-start pool snapshot $\bar{H}_t$ for the entire task batch so mid-batch tasks never experience order-dependent state mutation. Restrict all pool assets to **structured, non-arbitrary artifacts** across `8` fixed execution hooks (`pre_task`, `context_build`, `pre_model`, `post_model`, `pre_tool`, `post_tool`, `pre_finish`, `post_task`):

- **`4` Typed Harness Component Classes**: (1) `Prompt blocks` (scoped role/constraint clauses), (2) `Skills` (stepwise domain procedures), (3) `Processors` (parameterized pre-registered transforms such as output parsers, loop detectors, or scratchpad formatters—**never** arbitrary LLM-generated `exec()` Python code), and (4) `Tool toggles` (allow/deny/argument-guard switches).
- **Coordination Assets**: Scoped `Routing rules` mapping pre-execution signatures to an executor tier $m \in \mathcal{M}$, and exact-assembly `Playbooks` bundling a verified `(executor, component_subset)` tuple.

For each incoming task $x_i$:
1. Extract a **de-identified pre-execution feature profile** $\phi(x_i)$ (domain/modality family, action-space signature, structural complexity cues, required output contract—excluding task IDs, raw historical prompts, and ground-truth labels).
2. Score matching `ACTIVE` and `PROBATION` assets by **Beta`(1, 1)`-smoothed, token-penalized empirical reliability**:
   $$\omega_t(a) = \frac{w_a + 1}{n_a + 2} \cdot \left(1 + \frac{h_a}{4000}\right)^{-1}$$
   where $w_a / n_a$ are cumulative verified wins/trials and $h_a$ is the asset's context/token overhead.
3. Have the `Weaver` either dispatch a matching high-$\omega_t$ `Playbook` directly or compose a task-specific assembly $(m_i, C_i)$ capped at **`|C_i| <= 8` conflict-free components**, defaulting to the base executor unless a verified routing rule or playbook justifies escalation.

### Step 2: Quarantine Infrastructure Faults Before Clustering Behavioral Failures (`Slow Loop — Audit & Attribution`)

At round end, run an **Evidence Auditor** over all batch traces before invoking attribution or evolution:

- **Partition faults (`E_t^quar` vs. `E_t^beh`)**: Route transient API timeouts, transport disconnects, sandbox crashes, and malformed judge responses into a quarantine ledger $E_t^{\mathrm{quar}}$ for operational retry—**never** pass quarantined traces to the `Evolver`, or the pool will accumulate superstitious prompt/routing patches for network blips.
- **Cluster reproducible behavioral failures (`G_k`)**: Group clean failed trajectories $E_t^{\mathrm{beh}}$ by `(failure_stage, failure_mechanism)` (e.g., `pre_finish` premature answer format error vs. `pre_model` multi-step combinatorics capacity breakdown). Retain clusters with **support `>= 2` tasks** (or singleton failures with attribution confidence **`>= 0.9`**).
- **Treat causal labels as hypotheses, not permission gates**: Have the `Attributor` tag each failure (`harness_limited`, `model_limited`, `both`, or `uncertain`) to guide proposal drafting, **without** letting that tag block alternative counterfactual surfaces.

### Step 3: Propose and Replay All Three Counterfactual Surfaces Against Source Failures and Withheld Native Peers

For every active failure cluster $G_k$, require the `Cluster Evolver` to generate three minimal counterfactual candidates (`playbook_ops = 0`—playbooks cannot be proposed directly):
1. **`Model-only` candidate**: Executor routing rule upgrade holding incumbent harness components fixed.
2. **`Harness-only` candidate**: `1–2` typed component additions/edits on the base/current executor.
3. **`Joint` candidate**: Coupled executor tier shift + typed harness component adjustment tailored to that executor's formatting/control habits.

Validate every candidate $c$ via **Paired Replay** on two disjoint sets:
- **Cached source failures `S(c)`**: The cluster's failed tasks from the current batch (testing targeted repair: rescues $R_S$, net gain $\Delta_S$).
- **Withheld same-family native peers `P(c)`**: Unseen tasks matching the cluster's pre-execution family signature $\phi$ held outside the evolution batch (testing transfer and non-interference: non-regression $R_P$).

Enforce **hard resource-ratio caps** relative to the baseline replay before admission:
- **Harness-only edits**: Token ratio $\rho_T \le 1.25$ and latency/step ratio $\rho_L \le 1.5$.
- **Model-only & joint edits**: Token ratio $\rho_T \le 2.0$, latency ratio $\rho_L \le 3.0$, generation-call ratio $\rho_G \le 3.0$, plus explicit per-tier API cost ceilings (restricting top-tier `Pro` models to verified high-difficulty signatures).

### Step 4: Gate Lexicographically, Induce Execution-Verified Playbooks, Manage Lifecycles, and Separate `Delta_FE` from `Delta_WB`

1. **Two-tier admission + lexicographic selection (`Psi(c)`)**:
   - Admit a candidate directly to **`ACTIVE`** only when it rescues source failures **and** holds non-regressive on non-empty native peers ($R_S = 1 \wedge R_P = 1 \wedge |\mathcal{P}(c)| > 0$).
   - Admit to **`PROBATION`** when source gain is strictly positive ($N_S \ge 1, \Delta_S > 0$) without peer confirmation yet, rejecting all other candidates.
   - Across the three counterfactual surfaces for cluster $G_k$, pick the winner via **lexicographic key $\Psi(c)$**: rank empirical validation evidence (`ACTIVE` tier, peer rescues, source rescues, zero regressions) strictly ahead of resource/token tie-breakers so a cheaper candidate never overrides a more reliable repair (`harness-only` wins ties when accuracy is equal).
2. **Induce `Playbooks` strictly from verified executions and enforce lifecycle retirement**:
   - Extract an exact-assembly `Playbook` **only** after a specific `(m, C)` tuple succeeds repeatedly on verified executions—never as free-form text advice.
   - Promote `PROBATION -> ACTIVE` after **`>= 2` online wins with `>= 0.50` win rate**; demote `ACTIVE -> PROBATION` after **`>= 3` losses with `< 0.35` win rate`**; and transition assets to **`RETIRED`** after **`8` consecutive unselected rounds** (or repeated probation losses) to keep `Weaver` context lean.
3. **Report prequential first-encounter transfer (`Delta_FE`) separately from within-batch recovery (`Delta_WB`)**:
   - Never report only pooled micro-average stream accuracy (`74.0%` micro-average on `ALFWorld` obscures `58.6%` first-encounter transfer vs. `81.4%` Round-5 recovery). Always evaluate every newly arriving batch $B_b$ at Round `1` against the frozen pre-run baseline $H_0$ on that exact batch ($\Delta_{\mathrm{FE}}$), track Round-$R$ minus Round-1 gain ($\Delta_{\mathrm{WB}}$), and monitor a read-only dev slice without feeding its outcomes into pool updates.
4. **Final deployment acceptance gate**: Before persisting an evolved `Living Pool` snapshot as a new production baseline, run **"DO: Pass every self-modification through one acceptance gate"** in [`recursive-improvement.md`](../../rules/recursive-improvement.md) across held-out tasks, previously-correct anchors, and the zero-tolerance negative security testbed.

## Key Failure Modes & Guardrails

- **Trusting LLM failure attribution as a routing permission gate**: Single-pass LLM attribution frequently mislabels reasoning-ceiling failures as prompt/harness bugs (`Omni-MATH` `Harness-only` burned `45.6M` tokens—`2.9x` `Full`—while degrading `11.0% -> 9.0%`) or escalates models where a typed loop/parser processor suffices. Always test all three counterfactual surfaces and let paired replay decide.
- **Source-only replay without withheld native peers**: Validating edits only on the failed tasks that inspired them (`Source-Only Validation`) admits narrow overfitted rules that drop unseen first-encounter accuracy by `-10.0` pts (`55.0% -> 45.0%`) and *increase* total token spend (`+8.1%`) via downstream failures.
- **Unconditional asset admission or immortal retention**: Admitting unverified reflections/playbooks reverses within-batch learning (`ALFWorld` `71.4% -> 67.1%`, `-4.3` pts $\Delta_{\mathrm{WB}}$ at `+15.6%` execution tokens), while omitting `8`-round idle retirement bloats `Weaver` selection prompts with narrow one-off playbooks (`21/33` `ALFWorld` playbooks warranted retirement).
- **Task-ID or post-outcome leakage into `Weaver` features**: Keying playbooks on benchmark IDs or problem literals fakes within-batch recovery while yielding zero transfer; enforce de-identified pre-execution structural features $\phi(x_i)$.

## Source & Related Artifacts

- **Primary Source**: *HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing* (Xiaoqian Zhang, Jiacheng Yao, Pujun Zheng, Chenyang Gu, Yufeng Duan, Guoxiu He, `arXiv:2612.16328`).
- **Related Rules**:
  - [`recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Route alternating model-harness co-evolution trajectories via null-corrected counterpart behavioral change and intervention-calibrated failure attribution"`, and `"DO: Pair validation-gated harness self-improvement with dense scale feedback on constructive tasks, and evolve harnesses per model rather than transferring a stronger model's harness"`
  - [`skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"`
- **Related Skills**:
  - [`regret-guided-continual-harness-evolution`](../regret-guided-continual-harness-evolution/SKILL.md) — Turn-0 signature playbook routing and `Soft-HURT` `[iff]` gating (`GUARD`, `arXiv:2611.23476`)
  - [`counterpart-aware-coevolution-trajectory-allocation`](../counterpart-aware-coevolution-trajectory-allocation/SKILL.md) — Alternating weight + harness trajectory routing (`CoEvo-RSI`, `arXiv:2612.06756`)
  - [`causally-ordered-layered-harness-evolution`](../causally-ordered-layered-harness-evolution/SKILL.md) — Bottom-up 4-layer causal diagnosis behind locked evaluation floors (`SearchEvo`, `arXiv:2612.15230`)
  - [`online-world-model-harness-lookahead`](../online-world-model-harness-lookahead/SKILL.md) — Multi-step virtual `(behavior, score)` lookahead screening (`HarnessWorld`, `arXiv:2612.15249`)
