---
name: relational-anchor-consolidation-and-reverse-grounding
description: >-
  Consolidate verifier-settled execution episodes into role-based relational
  Experience Anchors (`Abstraction`) and instantiate a sparse, conflict-bounded
  subset into current task bindings and a Working Memory action capsule (`Reverse
  Grounding`) without modifying frozen solver weights. Use when evolving cross-task
  agent experience across software engineering, terminal/CLI workflows, multi-hop
  QA, or stateful API environments where raw trajectory injection causes context
  interference and token bloat. Derived from BoRSI (arXiv:2612.24958).
---

# Relational Anchor Consolidation & Reverse Grounding (`BoRSI`)

> **Source**: `src:2612-24958v1` — Yang et al., *BoRSI: Brain-Oriented Recursive Self-Improvement for Agents* (arXiv:2612.24958, Dec 2026)

## When to Use

- **Cross-task weight-free agent evolution** where a frozen LLM solver executes multi-step software repair, CLI/terminal operations, multi-hop retrieval QA, or multi-app API workflows under an independent outcome verifier $V(q_t, y_t)$.
- **Preventing context bloat and surface-cue contamination**: Appending raw prior episodes (`w/o Abstraction`) or dumping the full consolidated memory store (`w/o Grounding`) degrades held-out completion by up to `-26.00` and `-16.67` percentage points respectively while inflating inference tokens up to `4.55x` (`HotpotQA` `1.85M` vs. `8.42M`) and `1.88x` (`AppWorld` `12.08M` vs. `22.71M`).
- **Low-budget single-pass consolidation**: When counterfactual multi-rollout hypothesis probing (`FGSE`, `20–40` extra probe runs per candidate in [falsification-gated-memory-evolution](../falsification-gated-memory-evolution/SKILL.md)) is too costly and you need deterministic, verifier-settled consolidation from a single pass over designated training tasks (`0.090B` total `FlashRSI` construction tokens vs. `>= 0.217B` for prompt/harness search baselines).

## When NOT to Use

- **Tasks lacking an independent outcome or environment verifier**: `Abstraction` requires an external verifier $V(q_t, y_t)$ (test suite, sandbox state diff, exact-match oracle, or tool-execution check) to settle pending intervention receipts before promoting positive patterns; for grader-free streams without answer keys, use two-layer execution-plus-checklist gating ([regret-guided-continual-harness-evolution](../regret-guided-continual-harness-evolution/SKILL.md)).
- **Unverified cross-executor transfer on fragile shell/CLI tasks**: Freezing Experience Anchors extracted by one solver (`DeepSeed-V4.1-flash`) and injecting them directly into a different solver (`Step-5`) transferred positively on `HotpotQA` (`+20.33` pp), `AppWorld` (`+6.00` pp), and `DeepSWE` (`+3.33` pp), **but regressed `Terminal-Bench 2.0` by `-13.33` pp (`76.67% -> 63.33%`, 95% CI `[-26.67, -3.33]`)**. Re-validate or re-extract anchors per target executor on brittle interactive CLI suites.
- **Same-task retry indexing without structural abstraction**: If you only need lightweight within-run attempt deduplication and sanitized cross-task patch history on small hardware suites, compare against [verifier-ranked-repair-cross-task-memory](../verifier-ranked-repair-cross-task-memory/SKILL.md).

---

## Core State Architecture

Maintain an immutable, content-addressed experience snapshot across tasks $t$:

$$K_{t-1} = (\mathcal{E}_{t-1},\, \mathcal{S}_{t-1},\, \mathcal{R}_{t-1})$$

- **$\mathcal{E}_{t-1}$ (Typed Episode Ledger)**: Diagnosed trials $e_i = (q_i, \tau_i, y_i, v_i, p_i, j_i)$ decomposed into content-addressed typed atoms `{P, R, F, S, M}` (`Problem/Context`, `Reasoning/Hypothesis`, `Failure/Counterexample`, `Check/Observation`, `Intervention`).
- **$\mathcal{S}_{t-1} = \mathcal{S}^{\mathrm{pre}} \cup \mathcal{S}_{t-1}^{\mathrm{dom}}$ (Schema & Anchor Store)**:
  - $\mathcal{S}^{\mathrm{pre}}$: Domain-level prerequisite invariants (interface/protocol rules) carried on a dedicated channel so domain anchor budgets never crowd out baseline environment contracts.
  - $\mathcal{S}_{t-1}^{\mathrm{dom}}$: Role-based **Experience Anchors** $z = \langle g, \rho, \iota, a, b, E^+, E^-, u \rangle$.
- **$\mathcal{R}_{t-1}$ (Relational Index)**: Typed edges `{supports, contradicts, generalizes, refines, co_retrieves}` linking episodes and anchors across capability–locus buckets.

Partition tasks strictly into an authorized consolidation split $Q_+$ and a frozen evaluation split $Q_-$. On $Q_-$, enforce $K_t \equiv K_{t-1}$ (zero writes during held-out evaluation).

---

## Step-by-Step Procedure

### Phase 1: Runtime Execution & Receipt Emitting (`D -> M -> V -> C`)

1. **Read-only Reverse Grounding (detailed in Phase 2 below)**: Before calling the frozen solver $\pi_\theta$, construct the task's **Working Memory capsule** $w_t = \langle \mathcal{S}^{\mathrm{pre}}, C_t, \mathcal{H}_t, \tilde{e}_t \rangle$ containing prerequisite rules $\mathcal{S}^{\mathrm{pre}}$, the instantiated **CoT Action** $C_t = \langle \eta_t, \boldsymbol{a}_t, B_t, b_t, \nu_t \rangle$ (`mode`, `3–5` bound action steps, partial role binding $B_t$, active boundary guards $b_t$, and `2–4` verification checks $\nu_t$), the active hypothesis ledger $\mathcal{H}_t$, and at most one optional gated episodic hint $\tilde{e}_t$.
2. **Evidence-gated phase transitions**: Guide the trajectory through four explicit runtime phases $\phi_j \in \{\mathrm{D}, \mathrm{M}, \mathrm{V}, \mathrm{C}\}$:
   - **`D` (Diagnose)**: Localize the active capability, failure mode, and causal locus against concrete observations before editing state.
   - **`M` (Materialize)**: Apply the bound action pattern $\boldsymbol{a}_t$ while respecting boundary conditions $b_t$.
   - **`V` (Verify)**: Run the `2–4` checks $\nu_t$; if any check yields a counterexample, transition **`V -> D`** (retracting the invalidated assumption in $\mathcal{H}_t$) rather than blindly retrying or closing.
   - **`C` (Close)**: Emit final output $y_t$ only after checks pass or the attempt budget expires, recording **pending receipts** $p_t$ linking every active anchor $z \in Z_t$ and episodic hint $\tilde{e}_t$ to the trial.

### Phase 2: Reverse Grounding (`G1–G5`, Read-Time Task Instantiation)

When a new task $q_t$ (with observable Turn-0 workspace/schema cues $x_t$) arrives, never dump $\mathcal{S}_{t-1}^{\mathrm{dom}}$ or raw trajectories into the prompt. Run five read-only steps:

1. **`G1` — Build the Situation Graph $g_t = (\boldsymbol{\alpha}_t, \Lambda_t, \Gamma_t, \mathcal{I}_t)$**:
   - Extract task entities/ cues $\mathcal{X}(q_t, x_t)$, estimate capability weights $\boldsymbol{\alpha}_t$, candidate causal loci $\Lambda_t$, structural constraints $\Gamma_t$, and unresolved information gaps $\mathcal{I}_t$.
   - Lock the primary capability/locus hypothesis once anchored so transient mid-turn noise does not thrash retrieval; allow hypothesis switching only when an explicit contradicting observation triggers retraction (`V -> D`).
2. **`G2` — Select a Sparse, Conflict-Bounded Anchor Set $Z_t \in \mathfrak{Z}_t$**:
   - Score candidate domain anchors $z \in \mathcal{S}_{t-1}^{\mathrm{dom}}$ by structural cue match $s_t(z)$ against $(q_t, g_t)$, applying an explicit penalty $-\lambda_{\mathrm{unverified}}(z)$ to `provisional` or `unverified` anchors and treating `diagnostic guard` anchors strictly as negative boundary constraints.
   - Maximize total net utility over feasible subsets $\mathfrak{Z}_t$ enforcing three hard caps:
     - **Total anchor cap**: $|Z_t| \le 3$.
     - **Relevance floor**: $s_t(z) \ge \theta$ for every $z \in Z_t$.
     - **Per-bucket diversity cap**: $N_c(Z_t) \le 2$ anchors per `(capability, causal locus)` bucket $c$, preventing redundant near-duplicate heuristics from monopolizing working memory.
3. **`G3` — Attach Bounded Contrastive Provenance (`<= 1` Support + `<= 1` Contradiction)**:
   - For each selected anchor $z \in Z_t$, traverse $\mathcal{R}_{t-1}$ to attach at most **one** supporting episode summary ($e^+ \in E_z^+$) and at most **one** contradicting/boundary episode summary ($e^- \in E_z^-$), strictly **excluding the current task ID** ($q \neq q_t$) and deduplicating across $Z_t$.
4. **`G4` — Partial Role Binding ($B_{t,z}: \rho_z \rightharpoonup \mathcal{X}(q_t, x_t)$) & Optional Episodic Proposal Gate**:
   - Bind each abstract role $r \in \rho_z$ to concrete entities, files, endpoints, or variables in $\mathcal{X}(q_t, x_t)$. **Prune any unbound optional roles and any action steps depending on unbound roles** rather than letting the solver hallucinate missing targets; compile the surviving steps into `3–5` concrete plan steps $\boldsymbol{a}_t$ and `2–4` verification checks $\nu_t$.
   - **Conditional Episodic Fallback**: Keep raw episodic hints empty ($\tilde{e}_t = \varnothing$) whenever $Z_t$ covers the primary capability with weight $\ge 0.35$. Open a bounded episodic fallback pool (`<= 8` ranked prior episodes: top candidate $c_t^+$ contrasted against runner-up hard negative $c_t^-$) **only** when (a) no anchor clears $\theta$, (b) primary capability weight $< 0.35$, or (c) exact-task continuation evidence remains unresolved.
   - **Strict Judge Gate**: Score $(q_t, g_t, c_t^+, c_t^-)$ with a lightweight frozen classifier/judge at `temperature = 0` (e.g., `Qwen3-1.7B`) outputting JSON `{decision e, support p_s, compatibility p_c, conflict p_¬}`. Admit $\tilde{e}_t = c_t^+$ **if and only if**:

     $$e = \text{proposal} \;\land\; m = \frac{p_s + p_c}{2} \ge 0.55 \;\land\; p_s \ge 0.50 \;\land\; p_c \ge 0.60 \;\land\; p_\neg \le 0.55 \;\land\; \mu = p_c - \max(p_\neg,\, 1 - p_s) \ge 0.05$$

     Give this judge **zero authority** over anchor retrieval, reranking, or post-trial verification, and fail closed ($\tilde{e}_t = \varnothing$) on any malformed JSON output.
5. **`G5` — Assemble Working Memory Capsule $w_t$**:
   - Package $w_t = \langle \mathcal{S}^{\mathrm{pre}}, C_t, \mathcal{H}_t, \tilde{e}_t \rangle$ cleanly separated from raw scratchpad logs and invoke the solver.

### Phase 3: Abstraction (`A0–A3`, Post-Trial Verifier-Settled Consolidation)

Run `Abstraction` **only** when $q_t \in Q_+$:

1. **`A0` — Delexicalize & Quarantine Unverified Interventions**:
   - Evaluate $(q_t, y_t)$ with the independent verifier $V(q_t, y_t) = (r_t, s_t^+, s_t^-, c_t)$, where $r_t \in \{0, 1\}$ is terminal task verification and $(s_t^+, s_t^-)$ measure partial progress and regressions/penalties.
   - Decompose the diagnosed trace into content-addressed typed atoms `{P, R, F, S, M}` stripped of task-specific literals, enforcing the hard invariant:

     $$\operatorname{type}(a) = \mathrm{M} \implies r_t = 1$$

     Failed or incomplete attempts ($r_t = 0$) may emit `F` (`Failure/Counterexample`) and `S` (`Check/Observation`) atoms, and may remain in a **task-local nondominated quarantine buffer** $\operatorname{ND}_B$ over $(s^+, s^-)$ solely for same-task continuation, **never** as verified cross-task `M` interventions.
2. **`A1` — Settle Pending Receipts**:
   - Resolve every pending receipt in $p_t$ against $V(q_t, y_t)$: append task $q_t$'s episode ID to $E_z^+$ if $z$ was active in a verified pass ($r_t = 1$), or to $E_z^-$ if $z$'s preconditions matched while execution hit a verified failure or counterexample ($r_t = 0$), updating $\mathcal{R}_t$ edges (`supports` vs. `contradicts`).
3. **`A2` — Relational Grouping & 8-Field Experience Anchor Extraction**:
   - Bucket settled episodes by relational key $k = (\text{capability},\, \text{failure mode},\, \text{causal locus})$.
   - Synthesize or refine an 8-field **Experience Anchor** $z = \langle g, \rho, \iota, a, b, E^+, E^-, u \rangle$:
     - $g$ (**Applicability Cues**): Structural features shared by **`>= 2` distinct source tasks**, explicitly filtering out generic prompt-template boilerplate and source task/repo/user identifiers.
     - $\rho$ (**Abstract Roles**): Typed placeholders (e.g., `target_endpoint`, `caller_module`, `pagination_cursor`) completely free of source literal names.
     - $\iota$ (**Causal Invariant**): Why the failure occurs and what domain invariant must hold.
     - $a$ (**Action Pattern**): Role-parameterized repair/execution steps.
     - $b$ (**Boundary Conditions**): Explicit counter-indications derived from $E^-$ where applying $a$ causes harm.
     - $E^+, E^-$ (**Settled Provenance Sets**): Distinct supporting and contradicting episode references.
     - $u$ (**Deterministic Epistemic Status**): Computed strictly from **distinct task counts** $n^+ = |\operatorname{tasks}(E^+)|$ and $n^- = |\operatorname{tasks}(E^-)|$:
       - `transferable`: $n^+ \ge 3$ and $n^- = 0$
       - `validated`: $n^+ \ge 2$ (with $n^- > 0$ captured in boundary $b$)
       - `provisional`: $n^+ = 1$
       - `diagnostic guard`: $n^+ = 0$ and $n^- > 0$ (encodes **restrictions/boundaries only**, never positive action steps)
       - `unverified`: $n^+ = 0$ and $n^- = 0$
4. **`A3` — Digest-Gated Immutable Snapshot Commit & Outer Acceptance Deferral**:
   - Compute the canonical SHA-256 snapshot digest $\sigma(K')$. Commit $K_t \leftarrow K'$ only when $q_t \in Q_+ \land \sigma(K') \neq \sigma(K_{t-1})$.
   - Before promoting a consolidated snapshot $K_T$ into a persistent production harness or shared deployment baseline, pass $K_T$ through `"DO: Pass every self-modification through one acceptance gate"` in [recursive-improvement.md](../../rules/recursive-improvement.md) (verifying improvement exceeds the baseline noise margin $\delta$ across held-out tasks and `0` regressions on strict negative security testbeds).

---

## Empirical Validation & Caveats (`arXiv:2612.24958`)

- **Cross-domain gains at lower evolution token cost (`Tables 1–3`)**: With frozen `DeepSeed-V4.1-flash`, single-pass `BoRSI` consolidation (`57` `DeepSWE`, `150` `HotpotQA`, `90` `AppWorld`, `44` `Terminal-Bench 2.0` training tasks) distilled `9–10` anchors per benchmark (`4.89x–16.67x` task-to-anchor compression, `100.00%` held-out test coverage, `7.00x–71.25x` average reuse per active domain anchor) and lifted held-out performance across all four suites:
  - `DeepSWE v1.1` (`56` held-out): **`83.93%`** (`+19.64` pp over `64.29%` original harness; `83.19%` across all `113` tasks and `82.46%` vs. `57.89%` on the `57`-task retention split, beating `RRSI` `75.00%`, `OPRO` `73.21%`, `EvoPrompt` `71.43%`, `Meta-Harness` `60.71%`, `SkillOpt` `58.93%`, and `ACE` `53.57%`).
  - `AppWorld` (`168` held-out): **`94.64%`** (`+29.16` pp over `65.48%` original at `0.020B` evolution tokens, beating `ACE` `91.67%` [`0.036B`], `SkillOpt` `91.67%` [`0.293B`], `Meta-Harness` `88.10%`, and `RRSI` `84.52%`).
  - `Terminal-Bench 2.0` (`30` held-out): **`76.67%`** (`+10.00` pp over `66.67%` at `0.069B` evolution tokens, tying `EvoPrompt` at `5.4x` fewer evolution tokens [`0.069B` vs. `0.373B`]).
  - `HotpotQA` (`300` held-out): **`68.00%`** EM (`+7.00` pp over `61.00%` at `0.001B` evolution tokens).
- **Why both halves are mandatory (`Table 5`)**:
  - Removing `Abstraction` (injecting chronological raw episodes) dropped `AppWorld (50)` **`94.00% -> 68.00%` (`-26.00` pp)**, `DeepSWE (30)` `86.67% -> 76.67%` (`-10.00` pp; note `Full BoRSI` `DS-30` included extra retries on `6` failed issues raising `24/30` [`80.00%`] to `26/30` [`86.67%`]), `Terminal-Bench (30)` `76.67% -> 66.67%` (`-10.00` pp), and `HotpotQA` `68.00% -> 62.67%` (`-5.33` pp) while raising inference tokens.
  - Removing `Reverse Grounding` (injecting the full anchor store) dropped `DeepSWE (30)` **`86.67% -> 70.00%` (`-16.67` pp)** and `Terminal-Bench (30)` `76.67% -> 73.33%` (`-3.34` pp, `53.55M -> 79.68M` tokens), and consumed **`46.8%` more inference tokens on `AppWorld (50)` (`22.71M` vs. `12.08M`)** and **`4.55x` more inference tokens on `HotpotQA` (`8.42M` vs. `1.85M`)**.

## Failure Modes to Avoid

1. **Promoting unverified or partial repairs as cross-task `M` interventions**: Violating $\operatorname{type}(a) = \mathrm{M} \implies r_t = 1$ leaks plausible-sounding broken fixes across tasks. Keep $r_t = 0$ rollouts quarantined inside $\operatorname{ND}_B$ (same-task only) or encode them strictly as `diagnostic guard` boundary warnings ($b$).
2. **Allowing source-task literals inside roles $\rho$ or cues $g$**: If an anchor retains repository paths, table names, or single-task surface strings ($< 2$ distinct tasks), `G4` partial role binding misfires on lookalike tasks. Enforce `>= 2`-task structural support for `validated` promotion and source-name-free roles.
3. **Giving the lightweight episodic fallback judge (`G4`) retrieval or verification power**: A compact `1.7B` classifier can filter noisy episodic fallback pairs under strict margin thresholds ($\mu \ge 0.05, p_\neg \le 0.55$), but using it to override `V(q_t, y_t)` or rerank primary anchors reintroduces judge-gaming drift.
4. **Blindly transferring CLI/shell anchors across solver model families**: Always run a held-out transfer check on the target model before deploying frozen anchors across executors (`+20.33` pp `HotpotQA` vs. `-13.33` pp `Terminal-Bench` on `Step-5`, `Table 4`).

## Related Skills & Rules

- [falsification-gated-memory-evolution](../falsification-gated-memory-evolution/SKILL.md) — Higher-cost (`20–40` counterfactual probe rollouts + online EMA violation eviction) behavioral hypothesis gating when spurious correlation risk warrants active probe execution (`FGSE`, `arXiv:2611.14326`).
- [verifier-ranked-repair-cross-task-memory](../verifier-ranked-repair-cross-task-memory/SKILL.md) — Lightweight same-task-excluded sanitized attempt-index prepending for multi-attempt hardware repair (`ChipArc`, `arXiv:2611.37679`).
- [anti-leakage-sparse-feedback-memory-distillation](../anti-leakage-sparse-feedback-memory-distillation/SKILL.md) — Verdict-anchored contradiction/error write routing and names-only/on-demand memory loading (`ZhuLong-SE`, `arXiv:2611.26912`).
- [recursive-improvement.md](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`.
