---
name: visually-grounded-dual-rubric-evolution
description: >
  Co-evolve interactive visual software artifacts (playable games, multi-screen UIs, programmatic
  animations) alongside their improvement rubric by pairing a fixed brief-derived anchor rubric
  for core repairs with per-round frame-grounded observable targets ranked via task-disjoint
  contrastive theme priors and refreshed through showcase replay demos.
source: "arXiv:2611.36378"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Visually Grounded Dual-Rubric Evolution for Interactive Artifact Generation

## When to Use

Use this procedure when running multi-round training-free coding self-improvement to build or polish **interactive visual artifacts** (2D/3D engine games, multi-view web/GUI applications, interactive data stories, or programmatic animations) where:
- Initial coding-agent builds satisfy basic mechanics (`69.5/100` in `GameCraft-Bench`) yet stall on visual presentation (`50.8/100`) and experiential depth (`47.7/100`), and **fixed upfront rubrics written solely from the text brief miss emergent visual opportunities** as screens evolve.
- Bounded sandbox replay recordings (e.g., `20 s` automated traces) **reliably witness screen-level presentation and UI feedback (`82%` observable) but censor deep, late-stage content states (`62%` insufficient evidence)**, causing inner-loop VLM rejection gates to discard genuine visual improvements.
- You have a disjoint pool of previously scored tasks or artifact versions from which you can distill **reusable, task-disjoint contrastive design priors** (`(g^+, g^-)` score-gap themes) without touching target evaluation rubrics.

**Do NOT use when:**
- You are evolving **text-space system prompts or reusable `SKILL.md` instructions** without rendering interactive visual artifacts: use [`dense-rubric-skill-evolution`](../dense-rubric-skill-evolution/SKILL.md) (`SkillLift`, `arXiv:2609.15396`) or [`regret-guided-continual-harness-evolution`](../regret-guided-continual-harness-evolution/SKILL.md) (`GUARD`, `arXiv:2611.23476`).
- Your bottleneck is **fine-tuning the weights of a standalone perceptual VLM reward judge** whose temporal blind spots corrupt downstream RL: use [`constructed-exam-nash-evaluator-evolution`](../constructed-exam-nash-evaluator-evolution/SKILL.md) (`EVA-RSI`, `arXiv:2611.23890`).
- A sandboxed VLM is **cropping, zooming, or masking static images for visual QA** rather than editing executable rendering code: use [`visual-evidence-workspace`](../visual-evidence-workspace/SKILL.md) (`arXiv:2609.24362`).
- Success depends on **hidden backend mutations or sub-millimeter contact physics** invisible in rendered frames (`"DO: Audit outcome observability, rollout scarcity, and structural preconditions before porting iterative multimodal improvement mechanisms, and subtract stateless retry baselines"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)): add privileged state/assertion instrumentation or runtime state injection before proposing dynamic targets on those axes.

## Core Insight

In `PlayCompass` (`arXiv:2611.36378`), evaluating `58` multi-round runs across `29` `GameCraft-Bench` Godot tasks exposed a `3.4x` observability asymmetry in `20 s` gameplay replays: an internal VLM reviewer lacked sufficient evidence ($\varnothing$) on **`62%` of content-target checks versus only `18%` of art-and-presentation checks**—and making targets more specific **worsened** $\varnothing$ rates from `15% / 52%` to **`31% / 76%`**. Worse, gating round-level candidate retention on VLM rubric checks + bidirectional pairwise comparisons (`Evolving-Verify`) **discarded rejected art-round builds that had actually gained `+3.7` official points (`95% CI [2.6, 5.0]`, `18` rounds)**, versus `+0.1` points (`[-2.2, 2.2]`, `37` rounds) on rejected content builds (`Figure 5`).

By (1) locking mandatory brief requirements in a **fixed anchor rubric** ($\mathcal{R}_0$) that prioritizes repairs while proposing up to `4` per-round **frame-grounded targets** ($\mathcal{T}_r$) strictly in replay-observable categories, (2) ranking open targets with a **frozen `23`-theme contrastive library** ($\Theta$) distilled from `90` `(g^+, g^-)` pairs across `23` disjoint public tasks, and (3) keeping build-and-runtime-valid inner candidates (`0.48M` vs. `1.39M` verification tokens) while scripting **showcase replay demos** + `4`-frame peak pixel-delta **motion strips** for the next round, `PlayCompass` (`GPT-5.6-sol` across all roles, `3` rounds, `20-min` Codex budget/round) improved **`55/55` `GameCraft-Bench` tasks** from `52.6` (`Native`) to **`66.6` (`+14.0` pts**; `+10.0` pts `[7.8, 12.4]` over `Native+Demos` `56.5`, where showcase demos alone added `+4.0` pts `[2.8, 5.3]`). Against matched `Fixed-Verify` (`61.2`), `PlayCompass` gained **`+5.4` points (`95% CI [3.1, 7.9]`, `40/0/15` W/T/L**, led by Art & Presentation **`+10.8` pts** `[57.3 -> 68.1]`; **`+6.0` pts `[2.8, 9.7]` on the `26` untouched non-design tasks**; `+5.2` pts `[0.2, 10.2]` on `12` functionality-heavy `SWE-Game` tasks) while cutting median billable tokens by **`32%` (`1.77M` vs. `2.62M`, `1.7 h` vs. `2.5 h`)**, winning **`25 of 30` blind human video comparisons (`25/3/2`, `88/23/9` votes, $p = 5.6 \times 10^{-6}$, Krippendorff's $\alpha = 0.78$)**, and outperforming official `RSIGame` by **`+11.7` pts `[8.6, 15.1]`** and `RGC` by **`+12.5` pts `[9.4, 15.7]`** on the `24`-task ablation suite (`Table 3`). *(Manuscript verification notes: `2611.36378_html.txt` omits teaser `Figure 1`—breaking `Figure 4`'s `"Figure 1b"` cross-reference into bare `"b"`—and omits `Figure 5`'s numeric bar labels [`+4.0, +2.0, +5.5, +3.7, +0.1`], both verified in `2611.36378_pdf.txt`; `Table 3` compares single-run component ablations against `PlayCompass = 66.4` and main-run external loops against `PlayCompass = 67.0`; cross-family re-judging in `Table 2` compresses the `+5.4` `GPT-5.6` lead to `+3.3 [0.9, 5.8]` on `Gemini-2.5-Flash` and `+2.3 [-0.02, 4.7]` on `Gemini-3-Flash` while preserving significant art gains.)*

## Step-by-Step Procedure

### Step 1: Distill and Freeze a Task-Disjoint Contrastive Theme Library ($\Theta$) Offline

Before touching any evaluation task, extract transferable visual/experiential priors from public tasks strictly disjoint from your deployment/evaluation split (`"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)):
1. **Pair divergent versions within the same source task**: Collect pairs $p = (g^+, g^-)$ on the same brief whose quality scores differ by a meaningful margin ($\ge 5$ points on a `100`-point scale; `90` pairs across `23` tasks sufficed in `PlayCompass`). Retain up to `3` criterion-level positive gaps per pair weighted by category weight $w_k$, together with evaluator rationales for both versions.
2. **Cluster into domain/genre-tagged themes with clipped empirical priors**: Group recurring gap mechanisms into compact, genre-tagged themes (`~20–25` themes) without task-specific nouns or verifier literals. Compute each theme $h$'s priority multiplier relative to its category baseline $\mathcal{M}_k$:
   $$\theta(h) = \operatorname{clip}_{[0.5,\, 1.5]}\!\left(\frac{\operatorname{mean}_{p \in \mathcal{M}_h} \Delta_k(p)}{\operatorname{mean}_{p \in \mathcal{M}_k} \Delta_k(p)}\right)$$
3. **Validate directionality and freeze $\Theta$**: Confirm on held-out source pairs that extracted themes align with higher-scoring versions (`19/24` pairs vs. `1/24` under swapped rationales in `PlayCompass`; `39%` vs. `24%` runtime target achievement at `0.08` vs. `0.14` TF-IDF similarity to hidden rubrics), then freeze $\Theta$ across all target runs.

### Step 2: Derive the Fixed Anchor Rubric ($\mathcal{R}_0$) and Round-Zero Evidence Package ($E_0$)

Given the initial working build and input traces $(g_0, \mathcal{D}_0)$ plus user brief $b$:
1. **Extract invariant brief requirements ($\mathcal{R}_0$, $\le 16$ atomic criteria)**: Map every explicit requirement in $b$ to an evaluation category (e.g., core mechanics, functional visuals, content depth, presentation) and tag brief-mandatory and core-mechanics items as $\mathcal{R}_0^{\mathrm{core}}$. Never mutate or prune $\mathcal{R}_0$ across rounds.
2. **Seed deterministic replay probes ($P$) and lightweight state-driven exploration ($\Pi_r$)**: Script `~4` brief-derived probe traces $P$ replayed identically on every build, plus a fast scripted player policy that reads runtime state to generate `~6` exploration episodes $\Pi_r$ at zero per-action LLM cost. Keep internal state telemetry strictly out of reviewer evidence so grading remains anchored to rendered user-visible behavior.

### Step 3: Re-Ground Observable Target Proposals ($\mathcal{T}_r$) on Every Retained Build's Frames

At the start of each round $r \in \{1, \dots, R\}$ (`R = 3` is a strong default), evolve $\mathcal{T}_r$ from the newly rendered evidence $E_{r-1}$—never from a one-shot static target list (`ours-static-rubric` lost `-4.8` points `[-7.7, -2.0]` overall and `-7.1` in art, no better than `ours-no-evolution` at `-4.7`):
1. **Feed bounded rendered frames + motion strips to the Proposer and VLM Reviewer**: Sample at most `24` representative frames per call (out of `~700` captured frames, prioritizing showcase frames and **`4`-frame motion strips**—the `4` consecutive frames with peak pixel delta in each showcase clip) alongside runtime logs. Removing visual frames (`ours-text-feedback`) drops all four categories (`-6.1` pts overall `[-8.6, -3.6]`).
2. **Scope new proposals ($\mathcal{N}_r$, $\le 4$/round) strictly to replay-observable categories**: Propose concrete onscreen improvements matching $b$, visible frame gaps, and genre-matched themes $h_t \in \Theta$ **only** for categories verifiable within short normal-play recordings (such as visual hierarchy, sprite/scene art, HUD clarity, and motion feedback). Exclude debug overlays, test-only hooks, and feature removals; leave deep multi-stage content to $\mathcal{R}_0$ unless state-injection probes reach those states.
3. **Deduplicate, verify with ternary evidence-citing verdicts, and rank top-$K$ open targets**:
   - Drop any proposal whose word-level Jaccard similarity to $\mathcal{R}_0 \cup \mathcal{T}_{r-1} \cup \mathcal{F}_{r-1}$ is $\ge \delta = 0.5$.
   - Score each criterion in $\mathcal{R}_0$ and open/new target $t \in \mathcal{C}_r$ via lean VLM review returning $y(t; E_{r-1}) \in \{\textsf{pass}, \textsf{fail}, \varnothing\}$, requiring cited frame IDs or log lines for every $\textsf{pass}$ or $\textsf{fail}$.
   - Move `pass` targets permanently into fulfilled highlights $\mathcal{F}_r = \mathcal{F}_{r-1} \cup \{t : y(t; E_{r-1}) = \textsf{pass}\}$ (do not waste tokens re-checking them in later rounds), and retain the top $K = 8$ unfulfilled targets ranked by:
     $$\psi(t) = \theta(h_t)\, w_{k_t}\, \gamma(t), \qquad \gamma(t) = \begin{cases} 1.0, & y(t; E_{r-1}) = \textsf{fail}, \\ 0.7, & y(t; E_{r-1}) = \varnothing, \end{cases}$$
     with $\theta(h_t) = 1.0$ for untagged proposals.

### Step 4: Execute Repair-First Alternating Development Under Onscreen Acceptance Contracts

1. **Select round direction ($d_r$)**: If any mandatory/core criterion $c \in \mathcal{R}_0^{\mathrm{core}}$ is marked `fail`, set $d_r = \textsf{repair}$ immediately. Otherwise, alternate extensions across eligible categories (`art` when $n_{\textsf{art}}(r) \le n_{\textsf{content}}(r)$, else `content`; falling back to the other eligible category or deepening passed criteria if neither has `fail`/`\varnothing` items).
2. **Compile an onscreen acceptance contract (`3–8` checks)**: Have the Designer convert selected criteria $\mathcal{R}_r^\star \subseteq \mathcal{R}_0 \cup \mathcal{T}_r$ into `3–8` explicit checks, **each specifying both the expected onscreen visual outcome and the exact input trace that reaches it**.
3. **Run bounded sandboxed coding + QA trace replay**: Let the coding agent edit an isolated copy of $g_{r-1}$ and author one QA trace per check across up to `3` sub-sessions within a fixed wall-clock cap (e.g., `20 min`). After each session, an independent QA runner builds the artifact, replays the QA traces, and labels each check `done`, `not done`, or `not visible`, halting early once all checks hit `done` or edits plateau (`"DO: Balance repair cycles with concrete capability increments"` and `"DO: Enforce independent tester role separation"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md)).

### Step 5: Retain Build-Valid Inner Revisions, Refresh Showcase Demos ($\mathcal{D}_r$), and Gate Release

1. **Use deterministic build/runtime retention inside partial-observability inner rounds**: Set $g_r = \tilde{g}_r$ whenever $\tilde{g}_r$ compiles/launches cleanly, replays valid traces without runtime crashes, and changes the project hash ($g_r \neq g_{r-1}$); otherwise retain $g_{r-1}$ and reuse $(\mathcal{D}_{r-1}, E_{r-1})$. Do **not** discard build-valid inner visual revisions via uncalibrated VLM pairwise rejection when short replays suffer high $\varnothing$ rates.
2. **Script showcase demos ($\mathcal{D}_r$) and cross-version matched replays ($\bar{\mathcal{D}}_{r-1}$)**: For every newly retained $g_r$, have a Presenter script up to `5` showcase traces (trace `1` covering the core interaction loop; traces `2–5` demonstrating up to `6` fulfilled/targeted highlights in normal use) and replay the prior build's first `3` showcase traces ($\bar{\mathcal{D}}_{r-1}$) on $g_r$ under identical inputs so the next `Evolve` pass directly witnesses visual deltas.
3. **Pass the final artifact and any library update through the outer acceptance gate**: Inner-loop build retention governs *search-time candidate progression*; before promoting the final artifact $(g_R, \mathcal{D}_R)$ to production or updating $\Theta$, pass it through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (verifying zero regression beyond baseline noise margin $\delta$ across $\ge 3$ baseline runs on protected functional suites, strict zero tolerance on negative security testbeds, and cross-family judge / human spot-checks).

## Environment Caveats

- **Replay horizon vs. deep-state reachability (`20 s` ceiling)**: On `55` `GameCraft-Bench` tasks, content-depth gains over `Fixed-Verify` were small (`+1.7` pts, `95% CI [-0.9, 4.3]`) because `20 s` recordings from a fresh boot rarely reach second arenas or late-stage unlocks (`62%` $\varnothing$). To extend evolving target proposals to deep content or multi-step workflows, pair `Observe` with deterministic save-state snapshots or runtime state injection so replays start directly inside the target state.
- **Same-family evaluator compression**: When both development roles (`GPT-5.6-sol`) and the primary rubric scorer (`GPT-5.6`) belong to the same model family, absolute score deltas (`+5.4 [3.1, 7.9]`) are larger than under cross-family judges (`Gemini-2.5-Flash`: `+3.3 [0.9, 5.8]`, `36/1/18`; `Gemini-3-Flash`: `+2.3 [-0.02, 4.7]`, `33/0/22`, which scored all builds higher and compressed top-end spread). Always include cross-family judges or blinded human comparisons (`25/3/2`) when auditing open-ended visual gains (`"DON'T: Trust single-score LLM-as-judge evaluations"` in [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md)).
- **Scenario-max demo sensitivity**: Whenever a downstream evaluator takes the **maximum** across submitted demo traces for scenario-specific criteria, improved showcase demos alone lift measured scores (`+4.0` pts `[2.8, 5.3]` for `Native+Demos` on unchanged $g_0$). Always replay a shared round-zero trace on both initial and final builds (`Figure 4` control) to verify that visual gains reside in the artifact rather than demo curation alone.

## Failure Modes

- **One-shot static target generation (`ours-static-rubric`)**: Proposing improvement targets once from round-zero frames without re-grounding on $E_{r-1}$ after each build loses **`-4.8` overall points (`-7.1` art points)**—performing identically to proposing zero targets (`-4.7` overall, `-6.8` art)—because early layout repairs invalidate initial visual targets.
- **Over-specifying deep-state targets under short replays**: Writing hyper-specific dynamic targets for late-game or multi-step states without state-reaching probes jumps reviewer `insufficient evidence` rates from **`52%` to `76%`** (`15% -> 31%` on art), starving prioritization signal.
- **Inner-loop VLM pairwise rejection gating (`Evolving-Verify` / `RSIGame` freeze)**: Requiring VLM rubric confirmation + bidirectional pairwise wins before continuing to round $r + 1$ rejects **`+3.7`-pt official art gains**, slashes achieved targets from `4.0` (`65.9%`) to `1.0` (`25%`) per run, costs **`-6.4` overall points (`-10.8` art)**, and nearly triples verification token spend (`1.39M` vs. `0.48M`); under strict self-gating, `RSIGame` kept its untouched round-zero build on **`16 of 24` (`66.7%`) tasks**.
- **Text-only refinement without rendered frames (`ours-text-feedback`)**: Feeding runtime logs, state dumps, and source code without screenshots/motion strips degrades **all four** evaluation dimensions (`-4.1` mechanics, `-6.7` content depth, `-6.6` functional visuals, `-6.0` art; `-6.1` overall), because layout collisions, z-order occlusion, and unreadable contrast never surface in stdout logs.

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Balance repair cycles with concrete capability increments"`, `"DO: Enforce independent tester role separation"`, `"DO: Measure acceptance-gate errors in both directions"`, `"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"`, and `"DO: Audit outcome observability, rollout scarcity, and structural preconditions before porting iterative multimodal improvement mechanisms, and subtract stateless retry baselines"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Decompose evaluations into atomic checklist items"` and `"DON'T: Trust single-score LLM-as-judge evaluations"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Bound the search space of harness self-evolution"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Dual anchor/evolving rubric scoping, partial-observability inner retention vs. outer acceptance gating, and task-disjoint theme libraries
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Shared-input replay controls (`Native+Demos` baseline separation) and cross-family VLM judge panels
- **Related Skills**:
  - [`dense-rubric-skill-evolution`](../dense-rubric-skill-evolution/SKILL.md) — Bilevel zero-rollout surrogate rubric optimization for text-space skill prompts (`SkillLift`, `arXiv:2609.15396`)
  - [`constructed-exam-nash-evaluator-evolution`](../constructed-exam-nash-evaluator-evolution/SKILL.md) — Weight-level VLM evaluator evolution via construction-defined directional exams and Nash drop floors (`EVA-RSI`, `arXiv:2611.23890`)
  - [`regret-guided-continual-harness-evolution`](../regret-guided-continual-harness-evolution/SKILL.md) — Two-layer sandbox execution + `Turn-0` checklist gating when external graders are absent (`GUARD`, `arXiv:2611.23476`)
  - [`contrastive-meta-skill-harness-evolution`](../contrastive-meta-skill-harness-evolution/SKILL.md) — Offline contrastive prior distillation paired with bounded online adaptation (`Meta^2`, `arXiv:2611.05139`)
  - [`visual-evidence-workspace`](../visual-evidence-workspace/SKILL.md) — Bounded-slot visual artifact ledger for sandboxed VLM visual reasoning (`arXiv:2609.24362`)
- **Research Briefs**:
  - [`../../research-briefs/harness-of-harness-autonomous-development.md`](../../research-briefs/harness-of-harness-autonomous-development.md) — Multi-role Planner/Developer/Tester separation and repair-vs-increment scheduling (`arXiv:2609.01481`)
  - [`../../research-briefs/criteria-exposure-verifier-overfitting.md`](../../research-briefs/criteria-exposure-verifier-overfitting.md) — Why cross-task priors must remain strictly disjoint from hidden benchmark verifiers (`arXiv:2611.08318`)
  - [`../../research-briefs/self-evolving-multimodal-agents-cross-scenario-survey.md`](../../research-briefs/self-evolving-multimodal-agents-cross-scenario-survey.md) — Outcome-observability gates across multimodal generation and interactive environments (`arXiv:2611.14256`)
  - [`../../research-briefs/sceneagent-portable-game-scene-generation.md`](../../research-briefs/sceneagent-portable-game-scene-generation.md) — Canonical state adapters for portable multi-backend game scene synthesis

## Sources

- Zhai, F., Chen, S., Huang, T., & Zhu, L. (2026). *PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics*. `arXiv:2611.36378` (`src:2611-36378v1`). Project page: `https://fuxiangzhai.github.io/PlayCompass/`.
