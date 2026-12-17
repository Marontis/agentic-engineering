---
name: typed-operator-ir-multi-agent-orchestration
description: >
  Reconcile input-state adaptability with deterministic aggregation fidelity in
  multi-agent decision systems by factoring orchestration into state-conditioned
  specialist DAG instantiation, typed tuple emission, and programmatic synthesis
  over domain-specific deterministic operator primitives, with causal-cutoff
  invariant-replayed pool and IR evolution.
source: "arXiv:2612.23566"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Typed Operator-IR Multi-Agent Orchestration

## When to Use

Use this procedure when coordinating a pool of role-specialized LLM analysts (`technical`, `macro/event`, `risk`, `telemetry`, `anomaly`, `capacity`, or `clinical/domain` specialists) that must emit repeated **quantitative, signed, ordinal, or risk-bounded decisions** across shifting external regimes (market regimes, incident severities, traffic/demand spikes, fraud/risk scoring, dynamic resource allocation) where:

- **Fixed workflows under-/over-cover changing states**, firing redundant specialists during quiet regimes while lacking event- or crisis-specific specialists during regime shifts.
- **LLM moderator / chat-fusion aggregation breaks internal logic fidelity**: delegating specialist synthesis to a free-form `Fusion Agent` or debate moderator makes aggregation implicit, non-reproducible across identical specialist scores, and prone to dropping risk bounds or minority vetoes.
- **Unconstrained generated Python glue code lacks domain invariants**: letting an orchestrator emit arbitrary general-purpose workflow scripts obscures domain roles (`signal` vs. `confidence` vs. `regime`) and trails typed domain operators when heterogeneous entities inhabit different regimes simultaneously.

**Do NOT use when:**
- Your task is **static categorical norm triage** (`{cooperate, refuse, escalate}`) where all policy dimensions fit cleanly inside a single joint rubric (`B2`) or equal-weight `2-of-3` majority vote without regime-dependent numerical sizing: see `"DON'T: Split institutional cooperate-refuse-escalate decisions across specialist roles feeding an LLM synthesizer; prefer unified evaluation and majority voting"` in [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) (`DiscernBench`, `arXiv:2611.28787`).
- You are orchestrating **interactive, human-steered multi-stage document or media asset creation** with surgical post-hoc file wakeups rather than numerical/signal aggregation: use [`../port-contract-manifest-orchestration/SKILL.md`](../port-contract-manifest-orchestration/SKILL.md) (`WeaveMX`, `arXiv:2611.35783`).
- You are combining **discrete closed-class debate hypotheses** across fixed peer debaters with Dempster–Shafer uncertainty masses: use [`../evidential-debate-aggregation/SKILL.md`](../evidential-debate-aggregation/SKILL.md) (`EviMAD`, `arXiv:2612.15896`).

## Core Insight

In `TradingTeam` (`arXiv:2612.23566`, evaluated under a controlled `GPT-5.5`, `temperature = 0`, strict $t - 1$ information-cutoff setup across `5` financial decision benchmarks: `FINSABER` [`5` tickers, `127` days], `TA-Bench` [`3` tickers, `60` days], `InvestorBench` [`7` tickers, `150` days], `FinCon` [`8` tickers, `171` days], and `StockBench` [`20` Dow-30 constituents, `82` days]), factoring multi-agent decision-making into **state-conditioned specialist DAG instantiation (`f_inst`)** followed by **typed domain-operator IR program synthesis (`f_synth`)** outperformed `TradingAgents (GPT-5.5)` and `TradingGroup (GPT-5.5)` across all `5/5` primary benchmark return metrics (`57.2%` vs. `37.8%` / `10.0%` mean CR on `FINSABER`; `33.00%` vs. `12.68%` / `0.25%` mean `sig-CR` on `TA-Bench`; `54.2%` vs. `24.3%` / `12.0%` mean CR on `InvestorBench`; `68.6%` vs. `12.3%` / `5.3%` mean CR on `FinCon`; and `4.77%` RT / `0.0682` Sortino / `-6.4%` MDD vs. `1.1%` / `0.9%` RT on `StockBench`).

Four controlled ablation results (`Tables 6 & 8`, `Figures 4–8`) establish why each structural boundary is load-bearing:
1. **Deterministic typed operator IR beats both LLM fusion prompts and generated general-purpose workflow code**: Replacing the typed operator layer with an LLM fusion agent (`-programmatic` / `Prompt-based Agents Swarm`) caused the steepest collapse on `4/5` benchmarks (`57.2 -> 35.3` `FS`, `33.0 -> 8.6` `TA`, `54.2 -> 33.8` `IB`, `68.6 -> 35.0` `FC`, `4.77 -> 2.18` `SB`). Even against **`Dynamic Workflow`** (which routes specialist outputs through generated general-purpose code using the *exact same* backbone, specialist pool, and prompts, `Fig. 5`), typed domain operators won all `5/5` benchmarks (`57.2` vs. `40.1` `FS`, `33.0` vs. `12.5` `TA`, `54.2` vs. `38.5` `IB`, **`68.6` vs. `42.3` [`+26.3 pp`] `FC`**, `4.8` vs. `2.6` `SB`).
2. **The two-stage split between `f_inst` and `f_synth` is itself load-bearing**: Merging specialist selection and operator composition into a single LLM generation call (`-separation`, `Table 6`) degraded every benchmark (`57.2 -> 47.5` `FS`, `33.0 -> 21.6` `TA`, `54.2 -> 45.4` `IB`, `68.6 -> 41.8` `FC`, `4.77 -> 3.15` `SB`) even though both dynamic team selection and typed IR operators remained active—because conflating *who should analyze the state* with *how signals compute* overloads single-step program synthesis.
3. **Small regime-conditioned teams ($k = 3\text{--}5$) of weakly correlated specialists suffice**: Fixing the roster at design time (`-instantiation`) collapsed heterogeneous `FinCon` by `-43.2 pp` (`68.6 -> 25.4`) and `TA-Bench` by `-20.0 pp` (`33.0 -> 13.0`). Across fixed-size sweeps $k \in \{1, 2, 3, 4, 5\}$ (`Fig. 6`), performance rose steeply from $k = 1 \to 3$ and **saturated by $k = 4\text{--}5$ on all five benchmarks**, while most instantiated specialist pairs maintained weak output correlation ($|r| < 0.5$, `Fig. 8`), making directional-consensus gating (`sign_agree`, **`-13.3` average LOO drop** vs. `-1.7` for `weighted_vote`, `Table 8`) the single highest-leverage primitive.
4. **Online causal-cutoff evolution closes coverage gaps without breaking determinism**: Freezing $(\mathcal{A}^{(0)}, \mathcal{I}^{(0)})$ (`-evolution`) cost `-5.7` (`FS`), `-4.4` (`TA`), `-1.2` (`IB`), **`-23.5` (`FC`)**, and `-0.60` (`SB`), as gated online reflection expanded the specialist pool from `6 -> 11` and the IR primitive catalog from `5 -> 7` (`Fig. 7`).

*(Manuscript verification notes across LaTeXML HTML and the `15`-page PDF of `arXiv:2612.23566`: [1] the entire Appendix [`PDF pp. 10–15`: `Table 7` input-cutoff controls, metric formulas, `Table 8` LOO primitive ablations, `Figs. 6–8` team-size/evolution/correlation studies, `Fig. 9` `82`-day `MSFT` graph trace, and `Figs. 10–13` case studies] and numeric matrices for `Figs. 4–5` appear only in the PDF and are omitted from LaTeXML HTML; [2] while `TradingTeam (GPT-5.5)` beats controlled `GPT-5.5` multi-agent baselines on all `5` suites, uncontrolled historical single-LLM/Buy-&-Hold rows outscore it on `3/7` `InvestorBench` tickers [`MSFT`, `UVV`, `HON`, `Table 3`] and historical `FinCon` outscores it on `4/8` `FinCon` tickers [`AMZN`, `MSFT`, `AAPL`, `COIN`, `Table 4`]; [3] `Fig. 7` reports $|\mathcal{I}|$ growing from `5 -> 7` on `FinCon`, while `§3.3`/`Fig. 2` illustrate evolved primitives `{earn_guard, catalyst_adjust, risk_consensus}` and `Table 8`/`Figs. 10–13` evaluate `{earn_guard, trend_lock}` alongside the `5` initial primitives.)*

## Step-by-Step Procedure

### Step 1: Define the Role-Scoped Specialist Pool and Typed Agent Output Tuple

1. **Seed an orthogonal initial specialist pool $\mathcal{A}^{(0)}$ (`5–6` roles)**:
   - Partition roles along complementary analytical axes rather than redundant paraphrases—for example: primary trend/signal analyst, structural regime classifier, contrarian/mean-reversion analyst, momentum/continuation analyst, tail-risk manager, and volatility/anomaly guard.
2. **Enforce a uniform typed output triple $(\mu_a, c_a, r_a)$ on every specialist node**:
   - Require every invoked specialist $a \in \mathcal{A}_t$ to return a schema-validated tuple alongside any concise upstream context summary $\mathbf{u}_a$:
     - **Signal / action magnitude $\mu_a$**: signed scalar in a bounded domain (e.g., $[-100, +100]$ or $[-1.0, +1.0]$).
     - **Calibrated confidence $c_a \in [0, 1]$**.
     - **Discrete regime tag $r_a \in \mathcal{R}$**: drawn from a closed qualitative enum (e.g., `trend`, `chop`, `catalyst`, `crisis`).
   - Verify specialist complementarity periodically on logged outputs: non-aligned specialist pairs should exhibit Pearson $|r| < 0.5$ (`Technical` vs. `Macro` `+0.22`, `Technical` vs. `Event` `+0.15`), with strong positive/negative correlations restricted to expected domain duals (e.g., `Momentum` vs. `Mean-Reversion` `-0.72`).

### Step 2: Build the Compact Typed Domain-Operator IR ($\mathcal{I}^{(0)}$)

Lift recurring aggregation, gating, and risk-bounding rules out of LLM prompts into deterministic, pure numerical functions whose non-commutative inputs carry explicit **role tags** (`signal`, `confidence`, `regime`, `bounds`):

| Primitive Class | Canonical Signature & Semantics | Why It Beats LLM Fusion (`Table 8` LOO $\Delta_{\mathrm{avg}}$) |
|:----------------|:--------------------------------|:---------------------------------------------------------------|
| **`sign_agree`** | Combine upstream magnitudes when directional polarity concurs (optionally scoped to `(+)` or `(-)`), attenuating or zeroing conflicting noise. | Most load-bearing primitive (**`-13.3` avg drop**; `-28.4 pp` on `FinCon`, `-17.6 pp` on `TA-Bench`)—extracts high-precision consensus from weakly correlated ($|r| < 0.5$) specialists. |
| **`exhaustion` / attenuation guard** | Attenuate or invert continuation signals when overextension / saturation indicators fire (`role=guard` vs. `role=signal`). | Prevents chasing late-cycle extremes (**`-4.7` avg drop**; `-10.7 pp` on `FinCon`). |
| **`clamp`** | Project aggregated scalar output strictly onto $[L, U]$ (symmetric `(-100, +100)`, directional `(0, +100)` / `(-100, 0)`, or `shrink` under elevated risk). | Guarantees hard exposure/action bounds invariants (**`-4.4` avg drop**) that LLM prose moderators violate. |
| **`regime_gate`** | Pass primary `signal` branch downstream only when `regime` input matches declared target set; otherwise route fallback/trim branch. | Isolates regime-specific signals across heterogeneous entities (**`-4.3` avg drop**; `-13.4 pp` on `FinCon`). |
| **`weighted_vote`** | Compute $\sum_i c_i \mu_i / \sum_i c_i$ across peer triples. | Smooth baseline combiner (**`-1.7` avg drop**); keep subordinate to `sign_agree` and `regime_gate` rather than using linear averaging alone. |

### Step 3: Factor Per-Decision Orchestration Into Two Explicit Stages (`f_inst` $\to$ `f_synth`)

Never combine team assembly and operator wiring in a single prompt (`-separation` costs `8.8–26.8 pp` across all benchmarks). At each decision point $t$ with state snapshot $s_t$:

1. **Stage 1 — State-Conditioned Specialist Dependency DAG (`Meta Agent`, $G_t = f_{\mathrm{inst}}(s_t, \mathcal{A})$)**:
   - Inspect $s_t$ (strictly filtered to causal features available at or before cutoff $t - 1$) and select a **compact subset $\mathcal{A}_t \subseteq \mathcal{A}$ of size $k \in [2, 5]$** (targeting $k = 3\text{--}4$ on standard states and scaling up only on volatile/multi-catalyst states, since gains saturate by $k = 4\text{--}5$).
   - Emit $G_t$ as a validated DAG specifying only **who runs** and **which upstream specialist's summary feeds which downstream specialist** (e.g., `Event` / `Macro` context feeding `Risk Manager`), leaving numerical aggregation completely out of $G_t$.
2. **Stage 2 — Typed IR Program Synthesis (`Orchestration Agent`, $\mathrm{Program}_t = f_{\mathrm{synth}}(G_t, s_t, \mathcal{I})$)**:
   - Given fixed $G_t$ and operator catalog $\mathcal{I}$, synthesize $\mathrm{Program}_t = (\mathcal{V}_t, \mathcal{D}_t)$ by preserving all agent-to-agent dependency edges from $G_t$ and inserting deterministic operator nodes $o \in \mathcal{I}$ with explicit ordered, role-labeled data-flow edges terminating in a single distinguished decision output node.
   - Run a **zero-LLM static IR validator** before execution: verify DAG acyclicity, every referenced $a \in \mathcal{A}_t$ and $o \in \mathcal{I}$ exists, every operator port's arity and input types/roles (`signal`, `confidence`, `regime`) typecheck, and a terminal `clamp` or action-space bound wraps the output node.

### Step 4: Execute Topologically With Parallel Specialist Calls and Deterministic Operators

Execute $p_t = f_{\mathrm{exec}}(\mathrm{Program}_t)$ in topological order over $\mathcal{D}_t$:
- **Parallelize independent LLM specialist nodes** within each topological wave (at `temperature = 0` when deterministic replay is required).
- **Fire operator nodes deterministically in host code** (`0` LLM tokens, `0` stochastic fusion variance), logging the full audit tuple $(s_t, G_t, \mathrm{Program}_t, \{(\mu_a, c_a, r_a)\}_{a \in \mathcal{A}_t}, p_t)$ so every output transition traces deterministically to exact specialist triples and operator primitives.

### Step 5: Gate Online Specialist & IR Evolution (`f_evolve`) on Causal Cutoffs and Rolling Replay

When adapting $(\mathcal{A}, \mathcal{I})$ online to recurring regime or domain shifts:

1. **Enforce strict causal information cutoffs**:
   - Complete trace $\tau_t$ only after outcome $y_t$ is realized, and apply candidate $(\mathcal{A}', \mathcal{I}') = f_{\mathrm{evolve}}(\mathcal{T}_{1:t}, \mathcal{A}, \mathcal{I})$ **strictly to future decisions whose information cutoff is at or after every outcome used in the update** (zero look-ahead leakage).
2. **Restrict candidate mutations to three atomic operations**:
   - *Add specialist*: close a recurring coverage gap (e.g., adding an `Event Detective` after macro-catalyst misses or `Sector Rotation` after cross-entity sub-regime confusion).
   - *Retire specialist*: prune a specialist whose daily magnitude stream is persistently redundant ($|r| \to 1$) with an incumbent.
   - *Add typed IR primitive*: codify a recurring domain guard as a pure, role-typed operator (e.g., `earn_guard` earnings-window attenuation, `trend_lock` continuation hold, `risk_consensus` risk-dissent suppression).
3. **Admit updates only through static typechecking, invariant replay, and the single acceptance gate**:
   - Verify the candidate primitive/specialist typechecks cleanly against $\mathcal{I}$, preserves all operator-level range/determinism invariants across a rolling-window replay of recent completed traces, yields non-negative marginal replay return, and satisfies `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (no regression beyond baseline noise margin $\delta$ on protected validation slices, and strict zero-tolerance pass on security/policy boundaries). Otherwise retain $(\mathcal{A}, \mathcal{I})$ unchanged.

## Environment Caveats

- **Adversarial input feeds still require upstream shock damping**: When front-line perception specialists (`news`, `social`, `web` readers) ingest untrusted external text vulnerable to adversarial poisoning, pair typed IR operators (`sign_agree`, `clamp`) with cross-modal provenance corroboration and shock damping (`"DON'T: Allow perception agents to directly feed strategic coordinators without adversarial shock damping"` in [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md))—a coordinated multi-feed spoof can otherwise satisfy `sign_agree` across text-reading specialists.
- **Action-space adaptation belongs in terminal IR bounds, not specialist prompts**: When deploying the same specialist pool across bidirectional (`[-100, +100]`) vs. conservative long-only (`[0, +100]`) or discrete execution protocols (`InvestorBench` vs. `FinCon`), keep specialist semantics unchanged and adapt the terminal `clamp` / execution projection node.
- **Benchmark against single-agent and passive domain baselines per regime**: On strongly trending low-regime-shift assets (`UVV`, `HON` on `InvestorBench`), passive `Buy & Hold` or single-model policies can beat active multi-agent switching; monitor net marginal value over passive/single-call baselines alongside multi-agent peer comparisons.

## Failure Modes

- **Collapsing `f_inst` and `f_synth` into a single LLM prompt (`-separation` trap)**: Drops returns by `8.8–26.8 pp` across all five benchmarks because the generator simultaneously guesses team coverage and operator wiring, producing brittle or shallow programs.
- **Firing every specialist in $\mathcal{A}$ on every decision (`k = |\mathcal{A}|` bloat)**: Beyond $k = 4\text{--}5$, extra out-of-regime specialists inject uninformative noise into `weighted_vote` / `sign_agree` while multiplying LLM call cost (`Fig. 6`).
- **Commutative untyped operator signatures**: Passing raw float arrays into non-commutative gates (`regime_gate`, `exhaustion`) without declared input roles (`signal` vs. `regime` vs. `confidence`) causes argument-order bugs during `f_synth` program generation.
- **Look-ahead timestamp leakage during online `f_evolve` or backtesting**: Admitting an evolved primitive or specialist on day $t$ using multi-day outcome windows $y_{t:t+h}$ that have not closed by day $t$'s cutoff fabricates backtest alpha that vanishes in live deployment.
- **Unbounded IR primitive sprawl**: Accepting ad-hoc one-day primitives without rolling-window invariant replay turns $\mathcal{I}$ into an unmaintainable prompt catalog; a healthy IR plateaus at a compact core (`5 -> 7` primitives over `171` trading days in `Fig. 7`).

## Cross-References

- **Rules**:
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DON'T: Default to a fixed multi-agent topology"`, `"DON'T: Split institutional cooperate-refuse-escalate decisions across specialist roles feeding an LLM synthesizer; prefer unified evaluation and majority voting"`, `"DON'T: Allow perception agents to directly feed strategic coordinators without adversarial shock damping"`, and `"DO: Bound population-simulation LLM deltas with deterministic clamps, snapshot-synchronized group diffusion, and frozen cohort memberships"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Keep deterministic steps in code and explicit graph edges; delegate to LLMs only for reasoning"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Clamp autonomous trigger permission ceilings below interactive tiers and isolate fund-moving actions behind a non-bypassable confirm envelope"` (`Minara Agent`, `arXiv:2612.19065`)
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Skills**:
  - [`../port-contract-manifest-orchestration/SKILL.md`](../port-contract-manifest-orchestration/SKILL.md)
  - [`../evidential-debate-aggregation/SKILL.md`](../evidential-debate-aggregation/SKILL.md)
  - [`../similarity-consensus-subtask-aggregation/SKILL.md`](../similarity-consensus-subtask-aggregation/SKILL.md)
  - [`../subspace-council-global-explorer-fusion/SKILL.md`](../subspace-council-global-explorer-fusion/SKILL.md)

## References

- Zhang, S., Meng, S., & Fan, J. (2026). *TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making*. arXiv:2612.23566 (`src:2612-23566v1`). Code: `https://github.com/ruc-datalab/TradingTeam`.
