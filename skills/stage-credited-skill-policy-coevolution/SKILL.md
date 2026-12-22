---
name: stage-credited-skill-policy-coevolution
description: >
  Co-evolve a shared multimodal or reasoning policy alongside a persistent
  cross-sample skill library by filtering retrieval on discrete structural state,
  branching over K policy-selected skills (with explicit null fallback) across G
  optional-guidance rollouts, and routing token-masked GRPO advantages separately
  to between-branch selection, within-branch utilization, and delayed-reuse skill
  evolution (`Skill-pi`).
source: "arXiv:2612.32245"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Stage-Credited Skill–Policy Co-Evolution for Self-Improving Multimodal Reasoning

## When to Use

Use this procedure (`Skill-pi`) when post-training an open-weight multimodal or reasoning model (`SFT` or verifiable-reward `RL` via `GRPO`/`DAPO`/`GSPO`) to self-improve from its own rollouts without stronger teacher trajectories, especially when:
- **Trajectory-only self-improvement plateaus inside the model's initial success region**: Standard `STaR` / `ReSTEM` / `RFT` / `R3V` loops repeatedly resample instance-bound rationales on already-solvable tasks while leaving `0 / 5` persistently failing tasks unrecoverable.
- **Top-1 embedding retrieval causes negative transfer (`6.3%–8.7%` harm rate)**: Semantically similar problems often differ in required givens, visual configuration, or operation (`perception` vs. `reasoning`), requiring structural pre-filtering plus a learned policy selection step that can abstain (`selected_skill_id = null`) and treat retrieved skills as optional, evidence-checked guidance.
- **One shared backbone executes skill selection, utilization, and reflection/evolution**, requiring **stage-masked credit assignment** so execution noise does not corrupt selection gradients and post-rollout skill proposals receive non-zero credit from *subsequent cross-query reuse* rather than zero-gradient source-task scores.

**Do NOT use when:**
- **Tasks lack verifiable answer or execution checks** ($r_{i,k,g} \in \{0, 1\}$): `Skill-pi`'s branch advantages and empirical skill utilities ($u_j$) rely on reliable verifier rewards (`§5`, `Appendix F`); for unverified tool-bearing text skills, use [`tool-implementation-grounded-skill-revision`](../tool-implementation-grounded-skill-revision/SKILL.md) (`VISE`, `arXiv:2611.32480`).
- **Model weights are closed/frozen and bottlenecks lie in external reference databases or containerized tools**: Use [`two-level-plugin-infrastructure-self-evolution`](../two-level-plugin-infrastructure-self-evolution/SKILL.md) (`med-e1`, `arXiv:2612.35112`) or [`relational-anchor-consolidation-and-reverse-grounding`](../relational-anchor-consolidation-and-reverse-grounding/SKILL.md) (`BoRSI`, `arXiv:2612.24958`) for weight-free harness/memory evolution (note `Table 13`: freezing policy weights while evolving only `Skill-pi`'s library yields `+1.5` pp [`60.1% -> 61.5%`] vs. `+5.4` pp [`60.1% -> 65.5%`] under joint skill–policy co-evolution).
- **Failures stem from raw perceptual blindness or missing factual knowledge** absent from both the backbone and solved sibling instances: Cross-instance strategy skills recover reasoning-operation errors (`Case Studies E.1–E.3`) but cannot perceive invisible details or invent external facts (`Appendix F`).

## Core Insight

Standard outcome-supervised `GRPO` over skill-conditioned trajectories ($A_{i,k,g}^{\mathrm{flat}}$) conflates **which skill was chosen** with **how well that skill was executed**, while rewarding a post-attempt skill-reflection prompt $\tilde{s}_i$ with its own source-task outcome $R(\mathcal{O}_i)$ produces an **identically zero expected policy gradient** because $R(\mathcal{O}_i)$ is already fixed in the reflection's conditioning history ($\mathbb{E}_{e_i \mid h_i}[R(\mathcal{O}_i)\nabla_\theta \log \pi_\theta(e_i \mid h_i)] = 0$, `Eq. 32`).

**`Skill-pi`** (`arXiv:2612.32245`) resolves both bottlenecks while preventing single-sample memorization:
1. **Two-Stage Cross-Sample Skill Induction (`|\mathcal{U}(\mathcal{G}_j)| \ge m = 5`)**: Successful trajectories never enter the persistent library directly (`sample-level` skills plateau `-3.7%` lower; `m = 1` loses `-1.7%`). Delexicalized local observations $\ell_{i,k} = (b_{i,k}, p_{i,k})$ are grouped by exact discrete visual state $v_i = (\text{domain}, \text{pattern}, \text{operation})$ and question cosine $\ge \tau_{\mathrm{grp}} = 0.80$, inducing a persistent skill $s_j = (v_j, \delta_j, \rho_j, u_0)$ **only** when $\ge 5$ unique problems share a consistent strategy (`<NO_SKILL/>` otherwise).
2. **Exact Orthogonal Selection/Utilization Decomposition + Delayed Reuse Evolution Credit (`Appendix D.1`)**: Over $K = 2$ policy-selected skill branches $\times\ G = 8$ rollouts/branch ($KG = 16$), centered task reward decomposes exactly as $r_{i,k,g} - \mu_i = (\bar{r}_{i,k} - \mu_i) + (r_{i,k,g} - \bar{r}_{i,k})$ (`Eq. 28`). Routing separately normalized advantages via token masks $\mathcal{M}^{\mathrm{sel}}, \mathcal{M}^{\mathrm{util}}, \mathcal{M}^{\mathrm{evo}}$ credits selection by **between-branch mean**, utilization by **within-branch residual**, and buffered evolution proposals by **subsequent cross-query EMA reuse utility** $\hat{u}_i = u_{j(i)}$ (`38.4% -> 76.3%` monotonic reuse success across utility quartiles, `Fig. 4b`).

| Benchmark / Ablation Suite (`arXiv:2612.32245`) | Baseline / Control | `Skill-pi` Result | Efficiency / Diagnostic Gain |
|:---|:---:|:---:|:---|
| **Controlled SFT (`SLAKE`, `VQA-RAD`, `Geo3K`, `Qwen2.5-VL-3B / 7B`, `Table 1`)** | `SFT-Seed`: `52.21% / 62.20%`; `VISTA` (Iter 3, `8.3K` samples): `65.87% / 68.87%` | **`67.33%` (`+15.12`) / `69.92%` (`+7.72`)** (`Skill-pi-SFT` Iter 3, **`2.7K`** samples) | **`3x` evolutionary efficiency** (Iter 1 `64.06% / 67.40%` beats `ReSTEM` & `R3V` Iter 3); **`2.7x` data efficiency** (`7.6K -> 3.2K -> 2.7K` vs. `12.4K` baseline mean; `-67.5%` vs. `VISTA` R3) |
| **`0/5` Unguided-Failure Recovery (`Fig. 4a`) & Utility Monotonicity (`Fig. 4b`)** | `0.00%` unguided (`5/5` initial failures) | **`25.79%` mean `Pass@5` recovery** (`29.53%` `SLAKE`, `25.39%` `VQA-RAD`, `22.46%` `Geo3K`) | Pre-reuse utility quartiles `[0, 0.25) -> [0.75, 1.00]` predict **`38.4% -> 49.4% -> 63.1% -> 76.3%`** subsequent success |
| **Full `7`-Benchmark Multimodal Suite (`Qwen2.5-VL-7B` / `Qwen3-VL-8B`, `Tables 2, 3, 9`)** | `Qwen2.5-VL-7B`: `58.3%` (`No-skill GRPO`: `62.4%`, `Vision-SR1`: `63.2%`, `ThinkLite-VL`: `62.9%`); `Qwen3-VL-8B-TIR`: `71.3%` | **`Skill-pi-7B`: `65.5%` (`+7.2` Base / `+3.1` `No-skill GRPO`)**; **`Skill-pi-8B`: `75.4%` (`+5.1` Base / `+4.1` TIR)** | Retrieval `Off` at test time still reaches **`64.3%`** (`+1.9` over `No-skill GRPO`); retrieval `On` adds **`+1.2` pp** across all `7` suites (`Table 9`); `DAPO` reaches **`65.9%`**, `GSPO` **`65.2%`** (`Table 10`) |
| **Credit Assignment & Selection Strategy Ablations (`Tables 4, 6, 7`)** | `Flat GRPO`: `63.6%`; `Shared Adv.`: `64.2%`; `Util-Only`: `63.9%`; `Random` / `Top-1 Sim` / `No Vis-Filter`: `61.8% / 63.4% / 64.1%` | **`Stage-Specific + Policy Selection`: `65.5%`** (`62.8%` Guided Success, `66.1%` Selection Quality) | Cuts **Harm Rate** on unguided-solvable queries **`8.7%` (Random) / `6.3%` (Top-1 Sim) / `5.5%` (No Filter) `-> 3.2%`**; w/o Sel/Util/Evo loses `-2.6 / -3.2 / -2.8` pp |
| **Library Consolidation & Compute Scaling (`Tables 8, 12, 13`, `Fig. 3`)** | Sample-level skills: `-3.7%`; Trajectory memory: `-5.3%`; Policy-only / Library-only: `64.2% / 61.5%` | **`65.5%` at Round 3 (`1,039` skills)**; peaks at **`66.2%` (Rounds 6 & 8)**, `66.0%` at Round 10 (`1,077` skills) | Non-monotonic consolidation (`837 -> 946 -> 928 -> 1,039` via adds/merges/removals); total GPU-hours **drop `-7.3%` (`63.2 -> 60.6 -> 58.6` GPU-h)** as rollouts shorten `735 -> 648` tokens |

*(Manuscript verification note: All `13` tables [`Tables 1–13`] and `35` equations match verbatim between LaTeXML HTML [`2,087` lines] and the `44`-page PDF [`2,523` lines]. LaTeXML HTML omits all `8` boxed System Prompts [`PDF pp. 18, 26–29`], leaves `Appendix E.1–E.3` Case Studies as empty headings [`HTML lines 2029–2033` vs. `12` full pages of JSON skill cards and `<think>/<answer>` traces on `PDF pp. 33–44`], drops inline figure/table cross-reference numbers, and omits vector plot labels [`893`/`995` intermediate skill counts in `Fig. 3b`, `38.4%–76.3%` utility bars in `Fig. 4b`].)*

## Step-by-Step Procedure

### Step 1: Assign Canonical Structural States and Induce Cross-Sample Initial Skills

Prevent instance-specific leakage during seed library construction $\mathcal{S}^{(0)}$ (`§3.1–3.2`, `Appendices C.1–C.2`):
1. **Classify each task into a fixed discrete structural tuple $v_i = (\text{domain}_i, \text{pattern}_i, \text{operation}_i)$**:
   - Use a closed taxonomy with deterministic tie-breaking precedence: e.g., for multimodal tasks, `domain` $\in \{\text{mathematical, chart\_document, medical, general}\}$, `task_pattern` ordered strictly by precedence $\text{solve} > \text{compare} > \text{measure} > \text{count} > \text{classify} > \text{identify}$, and independent `operation_type` $\in \{\text{perception, reasoning}\}$.
2. **Separate local delexicalized observation extraction from group-level induction**:
   - Partition verified successful seed trajectories by exact $v_i = v_{i'}$ and question-embedding similarity $\cos(E_q(q_i), E_q(q_{i'})) \ge \tau_{\mathrm{grp}}$ ($\tau_{\mathrm{grp}} = 0.80$).
   - Extract a transient local record $\ell_{i,k} = (b_{i,k}, p_{i,k})$ (`<successful_behavior>`, `<transferable_principle>`) from each solved trace, explicitly stripping all sample-specific entities, numbers, labels, multiple-choice letters, and final answers.
   - Run group-level induction **only** on groups spanning $|\mathcal{U}(\mathcal{G}_j)| \ge m$ unique samples ($m = 5$; singleton $m = 1$ loses `-1.7%` and $m = 10$ over-prunes by `-1.0%`, `Fig. 5b`). Require `<NO_SKILL/>` whenever no specific, non-generic strategy recurs across distinct samples; otherwise store $s_j = (v_j, \delta_j, \rho_j, u_0 = 0.50)$.

### Step 2: Pre-Filter by Structural State and Sample $K$ Policy-Selected Branches With `null` Abstention

Never inject the top-1 dense-embedding match directly into reasoning (`§3.2`, `Appendix B.2`, `Appendix C.3`):
1. **Enforce structural compatibility before semantic Top-$L$ retrieval**: Restrict candidates to $\mathcal{C}_i^{(t)} = \{s_j \in \mathcal{S}^{(t)} \mid v_j = v_i\}$, prompt the shared policy to summarize the *required capability* $z_i$ without solving the task, and retrieve $\mathcal{B}_i^{(t)} = \operatorname{Top}_{L}(\cos(E(z_i), E(\delta_j)))$ ($L = 5$).
2. **Sample $K$ distinct policy applicability rankings with explicit `null` fallback ($K = 2$)**:
   - Conditioned on $(x_i, v_i, \mathcal{B}_{i,k}^{(t)})$ (removing previously picked skill IDs for $k > 1$), have the policy emit `{"ranking": [...], "selected_skill_id": "<id> or null"}`, checking whether visual layout, available givens, and reasoning operation genuinely match.
   - Map `"null"` to $s_{i,k}^* = \varnothing$ (an unguided reasoning branch).
3. **Sample $G$ optional-guidance utilization rollouts per branch ($G = 8$, $KG = 16$ total)**:
   - Pass only $(\delta_{i,k}^*, \rho_{i,k}^*)$ as **optional advice**—explicitly instructing the policy to verify the strategy against visible evidence, ignore conflicting steps, and never mention the skill card in `<think>`/`<answer>`—and score each rollout via the deterministic task verifier $r_{i,k,g} = \mathcal{V}(\operatorname{Ans}(\tau_{i,k,g}), a_i) \in \{0, 1\}$.

### Step 3: Reflect Over Complete $K \times G$ Outcome Sets and Buffer Proposal Provenance

Generate evolution proposals without contaminating the skill store with failed heuristics (`§3.2`, `Appendix C.4`):
1. **Generate one post-attempt reflection $\tilde{s}_i$ over all $KG$ outcomes $\mathcal{O}_i = \{(s_{i,k}^*, \tau_{i,k,g}, r_{i,k,g})\}$**: Contrast the $K$ selected branches, successful trajectories, and remaining failure gaps to decide whether to reinforce, revise, or expand a capability. **Never treat failed trajectories as positive evidence** (use failures solely to bound applicability or identify missing steps).
2. **Record behavior-policy log-probabilities and gate buffer admission on $\max_{k,g} r_{i,k,g} = 1$**:
   - Store the generated reflection tokens $\mathcal{M}_i^{\mathrm{evo}}$ and their exact generating-policy token log-probabilities $\pi_{\mathrm{beh},i}$ for delayed off-policy importance weighting (`Eq. 34`).
   - Admit $(x_i, \mathcal{O}_i, \tilde{s}_i)$ into the persistent accumulation buffer $\mathcal{E}^{(t)}$ **iff** at least one rollout succeeded ($\max_{k,g} r_{i,k,g} = 1$), including previously `0 / 5` unresolved queries newly recovered by skill transfer (`25.79%` recovery rate).

### Step 4: Consolidate Multi-Sample Skill Groups and Track Per-Query Reuse Utility

Evolve $\mathcal{S}^{(t)} \to \mathcal{S}^{(t+1)}$ via selective consolidation rather than monotonic append-only growth (`§3.3.2`, `Appendices B.8.2, C.4`):
1. **Update reused skill utilities once per query interaction**: Whenever an existing skill $s_j$ is selected on a query, average its $G = 8$ branch rewards $\bar{r}_j^{(\ell)} = \frac{1}{G}\sum_{g=1}^G r_{j,\ell,g}$ and update its EMA utility **once per skill–query interaction** (not per rollout):
   $$u_j^{(\ell)} = (1 - \alpha)u_j^{(\ell - 1)} + \alpha\,\bar{r}_j^{(\ell)}, \qquad \alpha = 0.10,\ u_0 = 0.50$$
2. **Consolidate buffered proposals once unique-sample support reaches $m = 5$**: Group $\mathcal{E}^{(t)}$ by $(v_i, \cos \ge 0.80)$; for groups with $\ge 5$ unique samples, run Step 1's group-level induction (`<NO_SKILL/>` if inconsistent), add new skills or merge/refine compatible entries ($\ge 0.80$ refinement similarity) while pruning low-utility redundant entries (`Table 12`: `16–33` removals and `21–47` merges per round stabilize library size at `~1,039–1,084` skills), and **preserve provenance links $j(i)$** from all contributing proposals through merges.

### Step 5: Optimize the Shared Policy With Stage-Masked Three-Group `GRPO` Advantages

Apply each advantage strictly to the token span $\mathcal{M}^c$ of the decision stage that caused it (`§3.3`, `Appendix D.1`):
1. **Compute decoupled branch-selection, within-branch utilization, and cross-group delayed evolution advantages**:
   $$A_{i,k}^{\mathrm{sel}} = \frac{\bar{r}_{i,k} - \mu_i^{\mathrm{sel}}}{\sigma_i^{\mathrm{sel}} + \eta}, \qquad A_{i,k,g}^{\mathrm{util}} = \frac{r_{i,k,g} - \bar{r}_{i,k}}{\sigma_{i,k} + \eta}, \qquad A_i^{\mathrm{evo}} = \frac{u_{j(i)} - \mu_{\mathcal{H}}^{\mathrm{evo}}}{\sigma_{\mathcal{H}}^{\mathrm{evo}} + \eta}$$
   where $\mu_i^{\mathrm{sel}} = \frac{1}{K}\sum_{k=1}^K \bar{r}_{i,k}$ compares the $K = 2$ selected branches on query $i$; $\bar{r}_{i,k} = \frac{1}{G}\sum_{g=1}^G r_{i,k,g}$ isolates execution variance across the $G = 8$ rollouts sharing skill $s_{i,k}^*$; and $\mathcal{H}$ batches linked proposals across **different construction groups** whose consolidated skills $j(i)$ have accumulated post-construction reuse feedback (proposals still buffered or awaiting reuse are excluded rather than assigned noisy zero-feedback targets).
2. **Optimize the weighted stage-masked clipped surrogate (`Eqs. 6, 34–35`)**:
   $$\mathcal{J}(\theta) = \mathcal{J}_{\mathrm{GRPO}}^{\mathrm{util}} + \lambda_{\mathrm{sel}}\mathcal{J}_{\mathrm{GRPO}}^{\mathrm{sel}} + \lambda_{\mathrm{evo}}\mathcal{J}_{\mathrm{GRPO}}^{\mathrm{evo}} - \beta D_{\mathrm{KL}}(\pi_\theta \,\|\, \pi_{\mathrm{ref}})$$
   using $(\lambda_{\mathrm{sel}}, \lambda_{\mathrm{evo}}, \beta, \epsilon) = (0.3, 0.5, 0.001, 0.20)$ (compatible with `GRPO`, `DAPO`, or `GSPO`, `Table 10`, with `LoRA` `r = 64, \alpha = 128` on `q/k/v/o_proj` at LR `1e-6` after cold-start `SFT`).
3. **Gate checkpoint and library retention**: Monitor held-out validation across evolution rounds (`performance peaks around Rounds 6–8` at `66.2%`, `Table 12`) and pass every promoted `(policy, skill_library)` pair through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **SFT-only fallback when RL compute is unavailable (`Table 1`)**: If on-policy `VERL` + `vLLM` `GRPO` (`~58.6–63.2` `A800` GPU-h/round on `47K` queries) exceeds budget, running the identical `Skill-pi` cross-sample skill construction, selection, and guided-sampling loop with **backbone-only `SFT` (`Skill-pi-SFT`)** still delivers `3x` evolutionary and `2.7x` data efficiency, shrinking retained training trajectories each round (`7.6K -> 3.2K -> 2.7K`) as already-mastered patterns consolidate into skills.
- **Inference with vs. without test-time skill retrieval (`Table 9`)**: Co-evolution internalizes most gains directly into policy weights (`64.3%` with retrieval `Off` vs. `62.4%` `No-skill GRPO`), while keeping frozen-library `1`-skill retrieval `On` at deployment adds another **`+1.2` pp (`65.5%`)** across every benchmark—toggle test-time retrieval based on serving latency budgets.
- **Auxiliary weight sensitivity (`Appendix B.5`, `Fig. 5c–d`)**: Over-weighting selection ($\lambda_{\mathrm{sel}} > 0.3$) or evolution ($\lambda_{\mathrm{evo}} > 0.5$) degrades final reasoning accuracy; keep $\lambda_{\mathrm{sel}} \approx 0.3$ and $\lambda_{\mathrm{evo}} \approx 0.5$ subordinate to $\mathcal{J}_{\mathrm{util}}$ (`1.0`).

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Flat trajectory-level `GRPO` across mixed skill branches** | Drops `7`-benchmark accuracy `-1.9` pp (`65.5% -> 63.6%`) and Selection Quality `-4.4` pp (`66.1% -> 61.7%`, `Table 6`) by penalizing good execution under a weak skill and rewarding sloppy execution under an easy skill | Decompose centered reward into between-branch $A_{i,k}^{\mathrm{sel}}$ and within-branch $A_{i,k,g}^{\mathrm{util}}$, masked to their respective generated tokens (Step 5) |
| **Crediting skill-evolution reflections with source-task rewards** | Source-task outcome $R(\mathcal{O}_i)$ is constant given reflection history $h_i$, yielding zero expected policy gradient (`Eq. 32`) and `-1.7` pp loss when $\lambda_{\mathrm{evo}} = 0$ (`Table 4`) | Retain proposal tokens + behavior log-probs in a provenance buffer and assign $A_i^{\mathrm{evo}}$ from **subsequent cross-query EMA reuse utility** across distinct construction groups (Steps 3–5) |
| **Single-sample skill distillation ($m = 1$) or raw trajectory memory** | Leaks sample-specific entities/answers and plateaus `-3.7%` (sample-level skills) to `-5.3%` (trajectory memory) below group-level abstraction (`Fig. 3a, c`, `Fig. 5b`) | Strip entities/values/answers into transient local observations and require $|\mathcal{U}(\mathcal{G}_j)| \ge 5$ unique structurally matched problems before inducing a skill (Step 1) |
| **Direct Top-1 cosine retrieval without structural filter or `null` abstention** | Injects visually/operationally incompatible skills, nearly doubling **Harm Rate** (`6.3%` Top-1 / `5.5%` no visual filter vs. `3.2%`) and losing `-1.4` to `-2.1` pp accuracy (`Table 7`) | Pre-filter by discrete visual state $v_j = v_i$, allow policy `selected_skill_id = null` abstention, and frame skills as optional advice overridable by image evidence (Step 2) |
| **Append-only library growth beyond capability saturation** | Redundant or noisy skills accumulate over `10` rounds, increasing retrieval competition without accuracy gains (`Appendix F`, `Table 12`) | Merge compatible refinements ($\ge 0.80$ cosine), prune low-utility skills (`16–33`/round), and stop or checkpoint via sequential validation gating around Rounds `6–8` (Steps 4–5) |

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Decompose skills to subtask level"`, `"DO: Write skill bodies as natural-language text, not code"`, `"DON'T: Score by semantic relevance alone and pack by top-k"`, `"DON'T: Assume more skills always helps"`, and `"DO: Calibrate correction-distilled skills to the solver role both before and after library merging while keeping stepwise verifiers skill-blind"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Co-evolve shared-weight Improver and Solver roles via case-balanced counterfactual harness advantage rather than freezing either role"`, `"DO: Attest environment-gateway action dispatch and sanitize skill libraries and policy checkpoints together in co-evolving RL"`, and `"DO: Consolidate verifier-settled episodes into role-parameterized relational anchors and reverse-ground a conflict-bounded subset per task"`
- **Spec Templates**:
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Structural applicability metadata $v_j$, `null`-capable policy selection, and non-monotonic utility-driven consolidation
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Stage-masked RL credit assignment and joint `(policy, library)` checkpoint gating
- **Related Skills**:
  - [`two-level-plugin-infrastructure-self-evolution`](../two-level-plugin-infrastructure-self-evolution/SKILL.md) — Weight-free full-stack plugin + containerized reference-service evolution with outer strategy proposers (`med-e1`, `arXiv:2612.35112`)
  - [`dual-role-model-harness-coevolution`](../dual-role-model-harness-coevolution/SKILL.md) — Shared-weight `Improver` + `Solver` counterfactual harness `GRPO` (`MedicalRSI`, `arXiv:2611.26806`)
  - [`role-calibrated-correction-skill-distillation`](../role-calibrated-correction-skill-distillation/SKILL.md) — Solver-role skill calibration and post-merge deduplication (`SC2SE`, `arXiv:2612.03069`)
  - [`procedural-family-skill-consolidation`](../procedural-family-skill-consolidation/SKILL.md) — Consolidating related skills into procedural families (`SkillGLoW`, `arXiv:2609.02217`)
  - [`relational-anchor-consolidation-and-reverse-grounding`](../relational-anchor-consolidation-and-reverse-grounding/SKILL.md) — Multi-task delexicalized `Experience Anchors` (`>= 2` tasks) for frozen-weight solvers (`BoRSI`, `arXiv:2612.24958`)
  - [`verifiable-advancement-experiential-rl`](../verifiable-advancement-experiential-rl/SKILL.md) — Transition-indexed `GRPO` credit for cross-episode textual experience (`VEL`, `arXiv:2612.18128`)
  - [`reflection-anchored-process-reward-selective-repair`](../reflection-anchored-process-reward-selective-repair/SKILL.md) — Selective multimodal self-repair `SFT` + `GRPO` (`ReFactor`, `arXiv:2612.30972`)
- **Research Briefs**:
  - [`../../research-briefs/coevo-policy-aware-context-evolution.md`](../../research-briefs/coevo-policy-aware-context-evolution.md) — Why co-evolving persistent context and policy weights outperforms fixed-context RL
  - [`../../research-briefs/evera-data-free-verifiable-experience-self-evolution.md`](../../research-briefs/evera-data-free-verifiable-experience-self-evolution.md) — Data-free unified multimodal self-evolution via externally verified one-step reference-risk teaching gain (`EVERA`, `arXiv:2612.35248`)

## Sources

- Miao, P., Chen, X., Wang, Y., & Peng, Y. (2026). *Skill-$\pi$: Skill-Policy Co-Evolution for Self-Improving Multimodal Reasoning*. `arXiv:2612.32245` (`src:2612-32245`).
