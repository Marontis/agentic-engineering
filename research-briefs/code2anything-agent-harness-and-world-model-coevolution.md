<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Code2Anything: Executable World-Model & Agent-Harness Co-Evolution, Trace-Prediction Fault Attribution & $2 \times 2$ Crossed Evaluation

> **Source**: *Code2Anything: Agent Harness and World Model Co-Evolution* — Ziyang Xu, Wei Wu, Zeyu Zhang, Ling Shao, & Hao Tang (arXiv:2612.32888) (`src:2612-32888`)  
> **Category**: `cs.AI` (*International Journal of Computer Vision* submission, 2026-12-20)  
> **Triage**: **Research Brief** (systematic `193`-work survey and formal co-evolution evaluation framework annotating `93` world-modeling studies, `131` self-improvement studies, and `62` benchmarks across `7` evaluation dimensions)  
> **Code & Annotations**: `https://github.com/AIGeeksGroup/Code2Anything`

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2.5/3` (`7/10`) — formalizes trace-prediction alignment $D_k = \{\mathrm{align}(\tau_a, \hat{y}_a)\}$, selective component diagnosis $S \subseteq \{W_k, H_k\}$ with unresolved-evidence fallback $\bot$, the $2 \times 2$ crossed attribution matrix $J_{ij} = J(W_i, H_j)$ with interaction contrast $I_{WH} = (J_{11} - J_{10}) - (J_{01} - J_{00})$, and quantitative meta-annotations across `193` deduplicated OpenAlex/arXiv works (`Figures 3–4`, `Tables 1–4`).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `Code2Anything` is a **literature survey and experimental design framework** rather than a validated empirical system with new benchmark rollouts (the authors explicitly highlight that whether observations collected by a revised harness improve subsequent world-model revisions enough to change independent downstream decisions remains an **open untested question** across all `193` surveyed papers, `Abstract`, `§§1.1, 5.5, 7.5`). Concrete executable world-model lookahead and harness-evolution subtasks are already captured in standalone skills such as [`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md) (`HarnessWorld`, `arXiv:2612.15249`) and [`world-model-trust-gating`](../skills/world-model-trust-gating/SKILL.md).
- **Utility Score**: `2.5 × 1.5 = 3.75 / 9 < 6` (`7 × 4 = 28 / 100 < 60`). Distilling `Code2Anything` as a Research Brief + `recursive-improvement.md` evaluation/attribution rule preserves its $2 \times 2$ crossed co-evolution protocol, trace-vs-prediction diagnostic split, and `193`-study coverage gaps without wrapping a survey taxonomy as a pseudo-procedure.

---

## Core Concept

When an embodied, GUI, or simulation agent predicts an action outcome $\hat{y}_a$ from an executable world model $W_k = \mathrm{Run}_e(P, \gamma)$ (`transition` $T_\phi$, `observation` $O_\psi$, `reward` $R_\rho$; `Equations 2–4`) and observes a divergent outcome $\tau_a$ under runtime harness $H_k$ (`Prepare_{H_k}` / `Record_{H_k}`, `Equation 1`), terminal task failure alone cannot distinguish **faulty world dynamics** (e.g., wrong drawer slide axis after a firm grasp) from **faulty harness execution or observation** (e.g., missed gripper contact, stale state before motion settles, or rendering lag in an executable-neural hybrid world).

**`Code2Anything`** (`Figures 1–2, 7, 10`, `§§2–6`) unifies code-driven world modeling (`state/belief prediction`, `environment construction`, `observation generation`; `Table 3`) and self-evolving agent harnesses around three formal distinctions:
1. **Runtime Retry vs. Persistent Component vs. Updater Evolution (`§§2.3, 5.4`, `Equation 5`)**: Distinguishes within-episode replanning under fixed $(W_k, H_k)$ from retained cross-episode revisions $H_{k+1} = \mathrm{Accept}(H_k, U_k(H_k, D_k))$ and true narrow-sense RSI where the **update proposer $U_k$ itself** is revised and evaluated by the quality and cost of *subsequent* edits across independent later tasks.
2. **Trace-Aligned Selective Component Diagnosis & Interface-Checked Replay (`§5.5`, `Equation 6`, `Figure 10`)**: Aligns each executed action's trace segment and prediction $D_k = \{\mathrm{align}(\tau_a, \hat{y}_a) : (\tau_a, \hat{y}_a) \in \mathcal{E}_k\}$ under goal $g$ and prior replay cases $C$ to select $S \subseteq \{W_k, H_k\}$:
   - Verified action execution + contradicted state transition $\implies W_k \in S$;
   - Execution, grounding, timing, or verification fault $\implies H_k \in S$;
   - Unresolved ambiguity ($\bot$) $\implies$ acquire an additional diagnostic view/contact check within budget (or carry $(W_k, H_k)$ forward unchanged if $S = \varnothing$);
   - Retain $(W_{k+1}, H_{k+1})$ only when state/action interfaces remain compatible (accounting explicitly for any state-propagation adapter) and replay passes on both $D_k$ and prior cases $C$.
3. **$2 \times 2$ Crossed World–Harness Attribution & Twin-Model Observation Isolation (`§§6.2, 7.5`, `Equation 7`, `Figure 11`)**: Evaluates all four interface-compatible pairs $(W_i, H_j)$ ($i, j \in \{0, 1\}$) under matched tasks, sensors, feedback, and total budgets (separately tracking **development** vs. **deployment** tokens, wall time, simulated steps, physical resets, and human interventions) to separate world-only gain $\Delta_W = J_{10} - J_{00}$, harness-only gain $\Delta_H = J_{01} - J_{00}$, additive margin over the better single edit $J_{11} - \max(J_{10}, J_{01})$, and true **co-evolution synergy**:
   $$I_{WH} = (J_{11} - J_{10}) - (J_{01} - J_{00})$$
   plus a **twin-world-model delayed-observation control** (`§7.5`: updating two identical copies of $W_0$ from the same action traces while granting only one copy access to the diagnostic observation added by $H_1$, then testing predictions and decisions on independent downstream tasks).

---

## Key Findings

### 1. Quantitative Landscape Across `193` Annotated Works (`§2.4`, `Figures 3–4`, `PDF pp. 5–6`)

Deduplicating OpenAlex, arXiv, and publisher records yielded `193` primary works clustered via Ward linkage over length-normalized title/abstract TF–IDF vectors into `12` topic clusters (`Figure 4`). Manual mechanism annotation (`Figure 3`, `PDF p. 5`) reveals sharp empirical skews:
- **World Representations $\times$ Roles (`93` papers, `Figure 3a`)**:
  - `Executable programs`: `8` prediction, `22` environment construction, `13` observation generation;
  - `Geometry / graphs`: `0` prediction, **`24` construction**, `13` observation;
  - `Neural / latent`: **`18` prediction**, `2` construction, **`19` observation**;
  - `Executable-neural hybrids`: `2` prediction, `7` construction, `9` observation;
  - `Symbolic domains`: `3` prediction, `0` construction, `0` observation.
- **Feedback Sources $\times$ Update Targets (`131` self-improvement papers, `Figure 3b`)**:
  - Most studies update `Policy / planner` (`28` Environment, `16` Simulation, `9` Verification, `5` Model critique, `3` Human, `3` Stored data, `1` Unspecified) or `Harness / workflow` (`29` Verification, `20` Environment, `6` Model critique, `3` Simulation, `3` Stored data, `3` Unspecified, `1` Human), followed by `Skills / tools` (`14` Environment, `7` Verification, `3` Simulation, `2` Critique, `1` Human), `World knowledge` (`16` Environment, `5` Simulation, `4` Stored data, `3` Verification, `2` Critique), and `Experience memory` (`12` Environment, `7` Critique, `2` Verification, `1` Stored data).
  - **`Explicit updater` (revising the improvement procedure $U_k$ itself) is the rarest target in the literature**: appearing in only **`7` cell annotations** (`5` `Verification`, `1` `Environment`, `1` `Model critique`, and `0` across `Simulation`, `Human`, or `Stored data`).

### 2. Missing Return Path & Confounded Co-Evolution Claims (`§§5.3–5.5, 6.2`)

- **No Surveyed Study Isolates the `Harness Observation -> World Model -> Downstream Task` Return Path (`§5.5`)**:
  - Existing world–agent loops close feedback through **policy rollouts** (`VLAW`, `World-VLA-Loop`, `CoMAP`) or hold the agent fixed while adapting the predictor (`RSI-Anything` on `CodeContests`: `+2.0` pp hidden-test pass rate over a fixed predictor under identical coder and candidate budget; on `MiniWoB++` checkboxes both policy and world model change together without isolating observation collection), while `HELIX` stops its reported evaluation at the verified training-record export boundary (`§5.5`, `§6.2`).
  - Companion `Code2RSI` (`Hu et al., 2026`, `arXiv:2611.40749`, previewed in `PDF Figure 6d`, `p. 9`) couples inner-loop world-program repair with outer-loop construction-harness evolution—lifting `GPT-6-Astra` Dynamic IoU **`0.355 -> 0.584`** and trajectory DTW **`0.734 -> 0.901`** on dynamic scene reconstruction—while showing that higher aggregate verification scores still fail to guarantee improved physical-criterion fidelity when the verifier omits explicit contact/physics checks.
- **Three Evaluation Confounds Highlighted Across the Harness-Evolution Literature (`§§6.2–6.4, 7.2–7.4`)**:
  1. **Initial-harness gains vs. matched-budget test-time scaling (`§6.2`)**: `Self-Harness` beats its initial harness $H_0$, yet under matched compute and feedback budgets (`Wang et al., 2026` [`arXiv:2607.12227`]), automatic harness evolution **fails to beat parallel sampling / sequential refinement test-time scaling baselines on `Terminal-Bench 2.1`** and shows limited generalization (outperforming search only in long-horizon game settings).
  2. **Producer–consumer non-monotonicity (`§§5.3, 6.2`)**: Disentangling the model *generating* a harness update from the model *using* it (`Lin et al., EMNLP 2026`; `HarnessDev`, `arXiv:2609.01437`) shows update quality does **not** track base `L0` task-solving ability and update benefit is **non-monotonic across model tiers**—echoing `R^3`'s `L0–L1` rank reversal ([`r3-three-role-weight-space-improver-evolution.md`](r3-three-role-weight-space-improver-evolution.md)).
  3. **Misdiagnosed `"Phantom Guardrails"`, `123`-round robotics stalls & source-access leaks (`§§6.3, 7.2, 7.4`)**: Harnesses can retain fixes for failures that never occurred (`Phantom Guardrails`, `arXiv:2607.13083`); across `123` robotics skill-discovery rounds (`arXiv:2609.31760`), relational-perception and early-skill faults still blocked tasks despite passing local checks; `Kepler` (`arXiv:2610.00834`) documented agents reconstructing hidden `ARC-AGI-3` control conditions via exposed source files; and target-domain development budgets (`50` target-domain iterations in `HyperAgents` math-grader transfer vs. `18` vs. `30` prompts in `Voyager` golden-sword skill reuse) constitute **target-time adaptation** even when model weights stay frozen.

### 3. Seven-Dimension Gap Across `62` Benchmarks (`§6.1`, `Table 4`)

Auditing `62` benchmarks (`15` world/visual, `13` embodied, `14` digital/tool-use, `20` continual/harness) across `Visual`, `Physics`, `Execution`, `Task`, `Generalization`, `Retention`, and `Resources` (`Table 4`) shows that **zero benchmarks (`0 / 62`) measure all seven dimensions**: world/visual suites (`4DCodeBench`, `WorldSolver`, `Video2World`) test `Visual + Physics + Execution + Resources` without closed-loop `Retention`, whereas continual/harness suites (`SEAGym`, `GDPevo`—the most complete at `4 / 7`: `Task + Generalization + Retention + Resources`) omit `Visual` and `Physics` fidelity entirely (`SkillLearnBench` and `EvoCodeBench` add `Execution` for `4 / 7`).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`3,221` lines) against the `30`-page Springer `IJCV` PDF (`3,676` lines) surfaced four notable HTML-vs-PDF differences:
1. **`Figure 3` Quantitative Heatmap Counts & `Figure 6` Embedded Paper Pages Present Only in PDF (`PDF pp. 5, 9`)**: `html.txt` omits all numeric cell counts from `Figure 3(a)` (`93` papers) and `Figure 3(b)` (`131` papers), as well as the embedded vector manuscript excerpts in `Figure 6(a–d)` (`Code2Worlds` `P_dyn` objective, `Code2Worlds-2` `CoACD 0.05` concavity / `24`-piece cap & `5 cm` `MuJoCo` settling, `Code2Games` `4`-agent `Unreal Engine 5` pipeline, and `Code2RSI` `GPT-6-Astra` `0.355 -> 0.584` Dynamic IoU / `0.734 -> 0.901` DTW metrics).
2. **Broken LaTeXML Figure Reference & Checkmark Glyph Substitution**: `HTML line 89` renders `\ref{fig:overview}` as `Figure Code2Anything: Agent Harness and World Model Co-Evolution` instead of `Figure 1` (`PDF p. 2`), renders a stray `∎` symbol above the HTML title (`line 31`), and renders every `pifont` `\ding{51}` checkmark (`✓` in `PDF Tables 3–4`, `pp. 7, 17`) as the digit `3` in `HTML Tables 3–4`.
3. **Permuted `2026a–j` Citation Suffixes Between LaTeXML and Springer `spbasic`**: Because LaTeXML sorts same-surname `2026` entries differently from compiled BibTeX `spbasic`, citation letters permute systematically between HTML and PDF—e.g., `Self-Harness` (`arXiv:2606.09498`) is `Zhang et al., 2026a` in HTML vs. `Zhang et al, 2026b` in PDF; `Code2Worlds-2` (`arXiv:2610.17651`) is `2026b` (HTML) vs. `2026a` (PDF); `Code2Worlds` is `2026h` (HTML) vs. `2026i` (PDF); `DarwinX` is `2026i` (HTML) vs. `2026h` (PDF); `GRADRobot` / `CODESKILL` swap `Li et al., 2026b/a` (HTML) vs. `2026a/b` (PDF); `WorldSolver` / `SEA-Eval` swap `Jiang et al., 2026b/a` (HTML) vs. `2026a/b` (PDF); `ConfAL-WM` / `World-VLA-Loop` swap `Liu et al., 2026d/e` (HTML) vs. `2026e/d` (PDF); and `Rethinking the Evaluation of Harness Evolution` (`arXiv:2607.12227`), `RADAR`, and `RAW-Dream` rotate across `Wang et al., 2026h/i/j` (HTML) vs. `2026i/j/h` (PDF). Always cite by system name + arXiv ID rather than bare author-year letter.
4. **Source License Metadata**: The arXiv submission carries `CC BY-NC-SA 4.0` (`HTML line 27`); this brief is an independent analytical synthesis licensed `CC BY 4.0` per repository policy.

---

## Relevance to Praxis

- **Co-Evolution Attribution & Matched-Budget Rule (`recursive-improvement.md`)**: Operationalizes the $2 \times 2$ crossed `(W_i, H_j)` evaluation matrix ($I_{WH}$), trace-vs-prediction diagnostic routing (preventing `"Phantom Guardrails"` or blaming world dynamics for unverified command dispatch / rendering lag), matched-budget test-time scaling baselines, and explicit accounting of target-time harness adaptation and state-adapter overhead.
- **Bridges World-Model & Harness Skills**: Connects [`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md), [`world-model-trust-gating`](../skills/world-model-trust-gating/SKILL.md), [`harness-tampering-audit`](../skills/harness-tampering-audit/SKILL.md), and [`stage-targeted-experimental-harness-evolution`](../skills/stage-targeted-experimental-harness-evolution/SKILL.md) under one diagnostic attribution contract.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Screen candidate harness edits via online-updated multi-step behavior-and-score lookahead before real task execution"`, `"DO: Pair embodied VLA action chunks with RGB-D world-model variable-prefix review, online forecast-drift interrupts, and arm-only IK wrist refinement"`, `"DO: Benchmark multi-round research self-improvement on fresh-reset targets with direct Round-2 DiD controls, and prefer advisory skill distillation over code-committed harnesses across target scale-ups"`, and `"DO: Pass every self-modification through one acceptance gate"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Audit self-improving agent modifications along functional role and integrity obligation axes"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Isolate multi-hour RSI benchmark grading in reference-free containers, publish axis profiles across time-and-effort sweeps, and probe trajectories for example hardcoding"`
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — $2 \times 2$ `(world_model, harness)` crossed attribution, development-vs-deployment cost ledgers, and target-time adaptation disclosure
- **Related Skills**:
  - [`online-world-model-harness-lookahead`](../skills/online-world-model-harness-lookahead/SKILL.md) — Online `LoRA` behavior-and-score lookahead screening for harness RSI (`HarnessWorld`, `arXiv:2612.15249`)
  - [`world-model-trust-gating`](../skills/world-model-trust-gating/SKILL.md) — Confidence and reliability gating over world-model rollouts
  - [`stage-targeted-experimental-harness-evolution`](../skills/stage-targeted-experimental-harness-evolution/SKILL.md) — Separating discovery-planning harness edits from replayed predictive-model edits (`RAS`, `arXiv:2612.33746`)
  - [`harness-tampering-audit`](../skills/harness-tampering-audit/SKILL.md) — Auditing harness edits that alter measurement or evaluation recording (`arXiv:2609.00069`)
  - [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Proposal and selection regularization under reused validation sets (`RRSI`, `arXiv:2609.24972`)
- **Research Briefs**:
  - [`auraworld-self-evolving-code-to-world-harness.md`](auraworld-self-evolving-code-to-world-harness.md) — Self-evolving code-to-world construction harnesses (`AuraWorld`, `arXiv:2612.26709`)
  - [`physevolve-executable-world-self-evolution.md`](physevolve-executable-world-self-evolution.md) — `MuJoCo` counterfactual margin gating in physical world self-evolution (`PhysEvolve`)
  - [`world-model-predictive-paths-agents.md`](world-model-predictive-paths-agents.md) — Co-updating planner and world-model transition memories
  - [`r3-three-role-weight-space-improver-evolution.md`](r3-three-role-weight-space-improver-evolution.md) — Producer-vs-solver `L0–L1` rank reversal (`R^3`, `arXiv:2612.35479`)

## Sources

- Xu, Z., Wu, W., Zhang, Z., Shao, L., & Tang, H. (2026). *Code2Anything: Agent Harness and World Model Co-Evolution*. `arXiv:2612.32888` (`src:2612-32888`). Code & literature annotations: `https://github.com/AIGeeksGroup/Code2Anything`.
