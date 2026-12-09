---
name: decompilation-trajectory-skill-distillation
description: >
  Distill reusable constructive modeling and geometric/structural checking skills from
  dual-reviewed clean-room decompilation trajectories (recording failed edits, checks,
  and repairs) and select single-mechanism skill revisions across isolated student trials
  via blind reviewer-rendered artifact rankings without task-specific scalar verifiers
  or weight updates.
source: "arXiv:2612.11310"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Clean-Room Decompilation-Trajectory Skill Distillation with Blind Artifact Ranking

## When to Use

Use this procedure when evolving a portable, model-agnostic `SKILL.md` for constructive coding agents that synthesize complex visual, geometric, CAD, UI, or simulation artifacts (`Blender`, `CadQuery`, `Godot`, `Three.js`, `PyChrono`, SVG/scene code) where:
- You have **unannotated target reference artifacts** (images, videos, or read-only 3D/visual assets, even as few as `7–10` training/validation references) **without tutorials, authoring histories, or ground-truth construction scripts**.
- Single-view or partial observations leave underlying structure ambiguous, so **reference-view matching alone permits hollow/non-manifold geometry** while **intrinsic quality rules alone drift away from the target layout**.
- No cheap, gaming-proof scalar benchmark metric is available for inner-loop skill selection, and you want **zero weight updates** and **zero per-round human rating** toward a high-level user goal $g$ (e.g., preserving multi-view structural quality at lower runtime/cost).

**Do NOT use when:**
- The skill governs usage of an **inspectable local helper-script or CLI wrapper codebase `P`** on unlabeled operational tasks where failure comes from flag/contract mismatch rather than generative construction: use AST-indexed script-to-trace alignment in [`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md) (`VISE`, `arXiv:2611.32480`) instead.
- A fast, **deterministic unit-test, compiler, or symbolic claim verifier** already grades task correctness directly: use [`anti-leakage-sparse-feedback-memory-distillation`](../anti-leakage-sparse-feedback-memory-distillation/SKILL.md) (`ZhuLong-SE`, `arXiv:2611.26912`) or [`role-calibrated-correction-skill-distillation`](../role-calibrated-correction-skill-distillation/SKILL.md) (`SC2SE`, `arXiv:2612.03069`).
- Input tasks or external trajectories come from **untrusted third-party contributors** without backdoor screening: pair single-mechanism skill updates with leave-one-edit-out (`LOEO`) and literal-abstraction guards via [`feedback-poisoning-skill-promotion-guard`](../feedback-poisoning-skill-promotion-guard/SKILL.md) (`SkillOpt`, `arXiv:2611.09348`) and [`hybrid-sandbox-skill-intent-audit`](../hybrid-sandbox-skill-intent-audit/SKILL.md) (`arXiv:2611.10830`).

## Core Insight

Distilling skills from **static reference observations** (`Resource2Skill`, `59.78` Overall) or from **student trial outcomes alone** (`65.25` Overall) misses the decisive procedural knowledge needed for constructive tasks: *how an expert session diagnoses subtle multi-view/structural defects and repairs its own failed intermediate edits*. In `Decompile to Learn` (`arXiv:2612.11310`), first running a long-horizon clean-room decompilation harness (`GPT-6.1 Sol` on `PI` harness) gated jointly by **two independent fresh reviewers** (`Reference-Alignment` + `3D-Quality`) lifted `30`-case reconstruction `Overall` from **`61.63` (`Codex` baseline) to `75.39` (`+13.76` pts, LOO `[+10.43, +15.32]`)**—whereas `3D-Quality` review alone dropped `Match` to `56.72` (`85.18` `Quality`, `70.95` `Overall`) and `Alignment` review alone dropped `Quality` to `73.12` (`61.11` `Match`, `67.12` `Overall`, `Table 3a`).

Feeding just **`7` accepted long-horizon decompilation trajectories** (retaining intermediate failed attempts, agent-written checks, review diagnoses, and repairs) into a **`3`-round single-mechanism distillation loop** (`3` candidates/round ranked blindly by an independent reviewer that renders its own views from anonymized `.blend`/artifact outputs) produced one frozen `SKILL.md` (`silhouette-mechanism-pass`) that improved **all three evaluated target agents across `30` disjoint single-image 3D modeling cases** (`Table 1`, positive across every leave-one-case-out split):
- **`GPT-6 Astra` (`Codex`)**: `Overall` **`61.63 -> 69.99` (`+8.36` pts**, LOO `[+4.99, +9.70]`; `Match` `62.72 -> 67.90` [`+5.18`], `Quality` `60.54 -> 72.08` [**`+11.54`**], `4.70M` tokens, `40.5 min`), outperforming `Resource2Skill` (`59.78`), `Claude Fable 5.2` (`56.17`, `7.41M` tokens), `img2cad` (`52.65`), and `VIGA` (`47.40`, `Table 2e`), and beating **trial-feedback-only skill distillation (`65.25`) by `+4.74` Overall points (`+7.29` `Quality`, `+2.19` `Match`, `Table 3b`)**.
- **`DeepSeek V4.1 Flash` (`DeepSeek Harness`)**: `Overall` **`46.40 -> 50.05` (`+3.65` pts**, LOO `[+0.64, +6.87]`; `Match` `43.02 -> 43.36`, `Quality` `49.77 -> 56.74` [`+6.97`]).
- **`Claude Opus 5.5` (`Claude Code`)**: `Overall` **`54.84 -> 57.95` (`+3.11` pts**, LOO `[+0.72, +4.88]`; `Match` `47.48 -> 49.68`, `Quality` `62.19 -> 66.22` [`+4.03`]).

*Manuscript verification notes (`_html.txt` vs. `_pdf.txt`)*: (1) `§1`, `§3.3`, and `§4.1` state that per-round candidate trials run on "validation cases," whereas `Appendix B` and `Appendix C.1` specify that the `3` rounds of `3`-candidate blind ranking actually executed on the **`7` training images** (scored against native 3D references) while the **`3` kitchen validation images** were reserved strictly for a final `no-skill` vs. `selected-skill` comparison (`10 h` budget)—a split we preserve below so validation never leaks into multi-round search; (2) in `_html.txt`, `LaTeXML` mis-renders `Table 2` cross-references in `Table 1`/`Table 3` captions and `§4.3` prose as `Table 4.1`, whereas `_pdf.txt` prints `Table 2` correctly.

## Step-by-Step Procedure

### Step 1: Collect Clean-Room Decompilation Trajectories Behind Orthogonal Dual Review Gates

Given a small reference set $\{r_1, \dots, r_N\}$ ($N \approx 7\text{--}15$ diverse target observations spanning your target domain's structural regimes):
1. **Enforce clean-room source-only reconstruction in the decompilation harness**: Configure an explicit workspace contract (`AGENTS.md`) restricting reference assets strictly to read-only visual/structural inspection. Forbid importing, copying, or wrapping reference geometry/assets; require the final program $\hat{p}_i$ to rebuild the artifact deterministically **from source code alone in an empty workspace** (using only generic, asset-free geometric primitives).
2. **Require joint approval of the exact same revision by two independent fresh reviewers**: After the modeler runs its `edit -> execute/render -> inspect -> revise` loop, spawn two fresh reviewer instances with zero shared reasoning history (`max` reasoning effort recommended, `Table S1`):
   - **Reference-Alignment Reviewer**: Checks layout, proportions, distinctive silhouette/structure, and appearance fidelity against $r_i$.
   - **Intrinsic Artifact-Quality Reviewer**: Checks off-axis/multi-view structural coherence, physical support/connectivity, and non-degenerate geometry (e.g., manifold interior edges, recessed/hollow cavities rather than flat decals or floating parts).
   Accept $(\hat{p}_i, \tau_i)$ into evidence bank $\mathcal{T}$ **only when both reviewers approve the identical build** and empty-workspace rebuild succeeds.
3. **Preserve complete failure-and-repair trajectories**: Store every intermediate code state, tool call, agent-authored measurement check, failed attempt, reviewer critique, and repair inside $\tau_i$—do not strip failed intermediate edits before distillation.

### Step 2: Propose Single-Mechanism Natural-Language Skill Revisions (`K = 3` per Round)

Across a bounded distillation schedule (`3` rounds sufficed in `arXiv:2612.11310`):
1. **Analyze failure-to-repair transitions under user objective $g$**: Have the distillation agent inspect $\mathcal{T}$ alongside prior-round student execution logs (`DIAGNOSIS.md`) to locate recurring failure mechanisms where one-shot or short-budget target agents fall short of the long-horizon decompilations.
2. **Scope each candidate `SKILL.md` mutation to ONE transferable construction or checking mechanism**: Propose `K = 3` candidates $\{\mathcal{S}_1, \mathcal{S}_2, \mathcal{S}_3\}$ per round, each stating *what procedure to run*, *when it applies (derived strictly from observable input evidence rather than category stereotypes)*, and *how to verify the output before proceeding*. Layer complementary structural mechanisms progressively across rounds rather than rewriting everything at once (as illustrated by `Figs. S2–S3`):
   - **Proportion & negative-space locking before detail**: Write an input-derived ratio and negative-space ledger (bounding dimensions, aisle/gap intervals, opening-to-wall ratios) using a single metric anchor; adjust scene geometry and camera parameters separately (never faking floorplan proportions via lens/FOV tweaks) and verify from a second/elevated view before detailing.
   - **Complete prototype inspection before cloning**: Build one complete family assembly in a shared local coordinate frame (including visible medium-scale subfamilies and supported 3D contents rather than empty shells) and inspect image-matched, reverse, and close-up renders **before** instancing/duplicating copies.
   - **Characteristic silhouette profiles & articulated mechanism frames**: Replace silhouette-altering primitive boxes with extruded/chamfered cross-sections, reproduce only observed open/closed mechanism states, and co-locate hinges and supports in one local coordinate frame so transformations never detach connected parts.

### Step 3: Run Isolated Target-Agent Trials Without Trajectory Leakage

For each candidate skill $\mathcal{S}_k$ on the shared practice/search case batch:
1. Launch **fresh, isolated target-agent sessions** receiving **only** the task reference input, standard runtime tools, and candidate `SKILL.md` $\mathcal{S}_k$—withholding all long-horizon trajectories $\mathcal{T}$, native ground-truth references, reviewer prompts, and distillation `DIAGNOSIS.md` records.
2. Freeze each session's executable source program and rebuilt output artifact (`output.blend` or equivalent executable deliverable), logging crashes, empty outputs, or rebuild failures explicitly as artifact failures.

### Step 4: Rank Anonymized Artifacts via Self-Rendered Blind Tournaments

To select the round winner without brittle task-specific scalar formulas or self-report gaming:
1. **Strip pre-rendered panels and agent narratives**: Pass a **fresh, independent blind reviewer** the ground-truth reference and the **anonymized rebuilt artifacts** for the `K = 3` candidates, the `no-skill` baseline ($\mathcal{S} = \varnothing$), and the Stage-1 `long-horizon decompilation` anchor (`5` anonymized outputs per case). Forbid passing the student agent's own cherry-picked preview renders or completion summaries; require the reviewer to **render/inspect its own standardized and off-axis views directly from the artifact**.
2. **Aggregate pairwise outranking (`Borda`) points and retain strictly improving skills**: Award each candidate `1` point per output it outranks on each case (`0..4` points/case across `5` outputs), breaking ties by fewer artifact/rebuild failures. Reveal candidate identities **only after all case rankings are locked**. Retain the round winner only if it improves over the incumbent under objective $g$, and feed the rankings plus student execution traces into the next round's diagnosis.

### Step 5: Validate on Untouched Held-Out Cases and Gate Promotion

1. Keep your dedicated validation references (`3` held-out cases in `Appendix C.1`) **completely untouched during the multi-round candidate tournament** (`"DO: Separate exploration from evaluation"` and `"DO: Return only accept/reject decisions to the proposer when the acceptance set is reused across rounds"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)), running a final head-to-head `no-skill` vs. `selected-skill` check only after the last distillation round finishes.
2. Before committing $\mathcal{S}^\star$ to your shared skill library or deploying to weaker/cross-family executors, verify leave-one-case-out non-regression across your evaluation suite, check target-executor compatibility (`"DO: Test optimized instructions on other models before assuming they're model-specific"`), and pass $\mathcal{S}^\star$ through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Agent harness & base-model interaction (`Table 1` vs. `Table 2c–d`)**: The same frozen `GPT-6.1 Sol`-distilled skill transferred zero-shot across `GPT-6 Astra` (`Codex`, `+8.36`), `DeepSeek V4.1 Flash` (`DeepSeek Harness`, `+3.65`), and `Claude Opus 5.5` (`Claude Code`, `+3.11`), consistently lifting `Quality` (`+4.03` to `+11.54`) more than `Match` (`+0.34` to `+5.18`). However, host harness choice alone swings baseline performance and cost dramatically: `DeepSeek V4.1 Flash` scored `46.40` Overall in `DeepSeek Harness` (`Table 1`) vs. `60.98` in `Codex` at `14.75M` tokens (`3.86x` `GPT-6 Astra`'s `3.82M`, `Table 2c`), while switching `GPT-6 Astra` from `Codex` (`61.63`, `3.82M` tokens, `25.0 min`) to `PI` reached `65.34` Overall (`70.49` `Match`) using just **`1.60M` tokens** (`46.3 min`, `Table 2d`).
- **Execution backend & geometry-validity trade-offs (`Table 2b`)**: On single-image modeling (`GPT-6 Astra`, `Codex`), `Blender` (`61.63` Overall: `62.72` `Match`, `60.54` `Quality`, `49.65` normalized `IE`) and parametric `CadQuery` (`61.52` Overall: `59.76` `Match`, `63.27` `Quality`, **`96.98` `IE`**) lead `Godot` (`57.54`), `PyChrono` (`56.83`, **`97.29` `IE`** across `26/30` interior-edge-eligible cases), and `Three.js` (`54.50`). Direct mesh construction (`Blender`/`Three.js`) requires explicit non-manifold interior-edge (`IE`) and recessed-surface checks in the skill, whereas CSG/CAD engines (`CadQuery`) enforce manifold solids natively at lower appearance realism (`NIMA` `45.45` vs. `73.77`).
- **Multi-view / video camera-registration overhead & 4D physics limits (`Table 2a`, `§5`)**: Multi-view (`78.32` `CD`, `71.92` `F1@1%`) and video (`69.74` `CD`, `65.29` `F1@1%`) beat single-image inputs (`59.29` `CD`, `50.64` `F1@1%`) on 3D surface geometry, yet score lower on aggregate `Match` (`44.48` and `48.33` vs. `62.72`) because unaligned camera poses crush 2D view-aligned `MS-SSIM`/`LPIPS` (`0.00–22.39`), and `Native 3D` inspection leads `Overall` (`67.16`, `84.05` `Quality`). For 4D dynamic scenes (`Fig. 5`), decompilation fits observed kinematic trajectories rather than underlying physical laws, so programs may not generalize under altered initial conditions or external forces.

## Failure Modes

- **Single-gate decompilation (`Quality-only` vs. `Alignment-only` collapse, `Table 3a`)**: Omitting the `Reference-Alignment` reviewer yields clean meshes that ignore the target (`Match` drops `62.72 -> 56.72`), while omitting the `3D-Quality` reviewer lets the agent game the reference camera view with floating faucets, boxy hidden backsides, and discontinuous surfaces (`73.12` `Quality` / `67.12` `Overall` vs. `79.24` `Quality` / `75.39` `Overall` with both gates).
- **Distilling from trial outcomes or static references without decompilation trajectories (`Table 2e`, `Table 3b`)**: Dropping $\mathcal{T}$ (`+ Skill (no trajectories)`) forfeits **`4.74` Overall points and `7.29` Quality points** (`65.25` vs. `69.99`, shrinking minimum LOO gain from `+4.99` to `+0.29`), while distilling directly from static reference images (`Resource2Skill`) drops `Match` to `45.68` (`59.78` Overall).
- **Letting the blind reviewer grade student-supplied renders**: If candidates submit pre-rendered single-view PNGs or self-assessment summaries, skills evolve camera-aligned facades that hide off-axis geometric defects; the reviewer must render its own multi-angle views from the anonymized artifact.
- **Category-checklist hallucination & camera-lens proportion faking**: Adding mechanisms/props merely because an object category stereotypically has them (rather than visible input evidence) or changing camera focal length instead of fixing floorplan dimensions corrupts `Match`; forbid both explicitly in `SKILL.md`.

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Decompose skills to subtask level"`, `"DO: Write skill bodies as natural-language text, not code"`, `"DO: Evolve skills with stronger models, deploy to weaker ones"`, `"DO: Isolate backend coordinates and asset IDs behind canonical state adapters and factor spatial-layout skills from semantic-content skills"`, `"DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code"`, and `"DO: Calibrate correction-distilled skills to the solver role both before and after library merging while keeping stepwise verifiers skill-blind"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Separate exploration from evaluation"`, `"DO: Use rich rollout feedback for instruction revision, not just scores"`, `"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"`, and `"DO: Enforce independent tester role separation"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Run model-by-harness grids across multi-service delegation suites and separate infra retries, steering compliance, and reticent-user elicitation"`
- **Spec Templates**:
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Trajectory-sourced skill induction, single-mechanism granularity, and admission gating
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Isolating multi-round search trials from final validation and acceptance gates
- **Related Skills**:
  - [`skill-design-methodology`](../skill-design-methodology/SKILL.md) — Subtask-level decomposition and natural-language skill authoring rules (`arXiv:2608.20274`)
  - [`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md) — Verifier-free skill revision when local helper scripts `P` define operational truth (`VISE`, `arXiv:2611.32480`)
  - [`role-calibrated-correction-skill-distillation`](../role-calibrated-correction-skill-distillation/SKILL.md) — Solver-role calibration for stepwise self-correction trajectories (`SC2SE`, `arXiv:2612.03069`)
  - [`visually-grounded-dual-rubric-evolution`](../visually-grounded-dual-rubric-evolution/SKILL.md) — Anchoring generative visual evolution with observable dual rubrics (`PlayCompass`, `arXiv:2611.36378`)
  - [`constructed-exam-nash-evaluator-evolution`](../constructed-exam-nash-evaluator-evolution/SKILL.md) — Pairwise order-controlled perceptual evaluation without task oracles (`EVA-RSI`, `arXiv:2611.23890`)
- **Research Briefs**:
  - [`../../research-briefs/sceneagent-portable-game-scene-generation.md`](../../research-briefs/sceneagent-portable-game-scene-generation.md) — Why declarative asset-retrieval skills alone leave 3D spatial plausibility at `46.2%` without procedural geometry checks (`arXiv:2611.17821`)
  - [`../../research-briefs/embodied-harness-dual-agent-manipulation-self-improvement.md`](../../research-briefs/embodied-harness-dual-agent-manipulation-self-improvement.md) — `GPT-6 Astra` / `Claude Opus 5.5` / `Gemini 4 Argon` / `Qwen3.8-Max` / `DeepSeek-V4.1-Flash` spatial grounding spread (`arXiv:2611.27689`)

## Sources

- Zhou, M., Lin, Y., Yang, Y., Hu, Z., Xu, L., Zhang, F., Cao, X., Liu, J., & Yao, Y. (2026). *Decompile to Learn: Self-Improving 3D Agents via Skill Distillation from Long-Horizon Trajectories*. `arXiv:2612.11310` (`src:2612-11310v1`). Project page: `https://spatiaos.github.io/projects/decompile-to-learn/`.
