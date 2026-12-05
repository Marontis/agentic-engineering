---
name: subspace-council-global-explorer-fusion
description: >
  Coordinate interactive multi-turn evidence-acquisition teams by partitioning
  specialist agents into disjoint modality action subspaces over shared state,
  running a state-isolated global explorer over the full action space to escape
  local optima, and aggregating ontology-canonicalized candidate hypotheses via
  Reciprocal Rank Fusion rather than group discussion.
source: "arXiv:2611.35332"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Subspace-Partitioned Council and State-Isolated Global Explorer Fusion

## When to Use

Use this procedure when coordinating a multi-agent team for **sequential, budget-constrained active information acquisition and differential diagnosis** (such as interactive clinical workups over EHRs, production SRE root-cause investigation across logs/metrics/traces, multi-source customer or hardware troubleshooting, or repository fault localization) where:
- **Evidence must be queried interactively under a tight step/cost budget** (`<= 6` queries per agent) rather than read from a pre-assembled static prompt, and missing or unperformed probes return explicit empty/unavailable observations (`"That test was not performed"`).
- **Dynamic specialist recruitment (`MedAgents`) or supervisor-guided group discussion (`MAC`) suffers from early hypothesis anchoring**: an ambiguous initial cue causes the team to recruit the wrong domain persona or spend its entire query budget chasing supporting evidence for a premature shared hypothesis while leaving orthogonal evidence modalities untouched.
- **Candidate diagnoses or root-cause hypotheses can be canonicalized into a shared label or ontology space** (e.g., ICD categories, CWE/subsystem IDs, or service-fault codes) so independent ranked lists can be fused deterministically without a prose-synthesizing LLM responder.

**Do NOT use when:**
- All relevant evidence is **already present in context** or retrieved passively mid-trace during open-ended QA: use an external non-answering Challenger with isolated point-to-point specialist channels via [`challenge-aware-knowledge-recruitment`](../challenge-aware-knowledge-recruitment/SKILL.md) (`arXiv:2611.05393`) instead.
- The task is **3-way institutional policy triage (`{cooperate, refuse, escalate}`)** or demographic-sensitive resource allocation: splitting evaluative criteria across specialist personas feeding an LLM synthesizer inflates Over-Escalation Rate `7.5x` (`"DON'T: Split institutional cooperate-refuse-escalate decisions across specialist roles feeding an LLM synthesizer; prefer unified evaluation and majority voting"` in [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md)), and clinical multi-agent consensus amplifies demographic disparities by `+75%` unless terminal counterfactual swap audits are run (`"DON'T: Rely on multi-agent consensus, demographic masking, or per-agent self-debiasing to eliminate demographic triage disparities"` in [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md); see [`../../research-briefs/disparity-laundering-clinical-multi-agent-systems.md`](../../research-briefs/disparity-laundering-clinical-multi-agent-systems.md)).
- You need **security or privacy access control** over underlying tools or patient/customer records: prompt-defined action subspaces guide epistemic exploration only and **never** enforce authorization (`"DON'T: Treat tool hiding, specialist prompts or roster delegation as access control"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)).
- Single-turn query confidence is already calibrated and collaboration can be skipped on easy cases: gate team invocation behind an uncertainty router first (`SMART-Med`, [`../../research-briefs/smart-med-uncertainty-aware-multi-agent-routing.md`](../../research-briefs/smart-med-uncertainty-aware-multi-agent-routing.md)).

## Core Insight

In interactive sequential diagnosis (`STAGE-Med`, `arXiv:2611.35332`, `500` first-day `MIMIC-IV` hospital admission cases on `Qwen2.5-72B-Instruct`, `6`-step per-agent query cap), **unconstrained multi-agent discussion and brute-force scaling both stall below `39%` accuracy**. Role-recruiting `MedAgents` (`30.2%` overall Top-5 accuracy: `37.0%` `ICD-2` across `238` groups, `23.4%` `ICD-3` across `1,910` categories) and supervisor-guided `MAC` (`36.2%` overall at `62,163` tokens/case) both **underperformed single-agent `ReAct` (`37.0%` at `12,347` tokens/case)** because early findings steered subsequent test orders into narrow, self-confirming domains. Meanwhile, quadrupling per-agent steps for three unrestricted agents (`6 -> 24` steps) lifted overall accuracy by only `+2.5` pp (`35.5% -> 38.0%`, `+7.0%` relative) at **`4.4x` token cost (`36,895 -> 162,565` tokens/case)**, adding a fourth unrestricted agent (`Agents x 4`) reached `38.3%` at `+33.3%` token cost (`49,193` tokens/case), and LLM semantic action pruning (`LLM Prune`, `34.5%`) discarded valid early diagnostic directions.

`STAGE-Med` breaks this exploration–anchoring dilemma through **complementary local subspace constraints and state-isolated global exploration**:
1. **Neither pathway suffices alone (`Table 3` ablations)**: Restricting a `3`-agent shared-state `Diagnostic Council` to disjoint domain-guideline subspaces (`Medical History` `36.8%` alone, `Laboratory` `27.8%` alone, `Imaging` `34.9%` alone) improves over `3` unrestricted agents (`38.4%` vs. `35.5%`, `+2.9` pp) by forcing cross-modality coverage, but risks local optima across subspace boundaries. Conversely, a single unconstrained `Global Agent` (`34.5%` alone) underperforms the Council.
2. **State-isolated synergy + Reciprocal Rank Fusion (`Tables 1–3`, `Appendix 1`)**: Running the shared-state `3`-subspace Council **in parallel with an independent-state `Global Agent`** (`S_t^F` isolated from Council state `S_t` during workup) and fusing their `BioLORD`-canonicalized Top-5 rankings via Reciprocal Rank Fusion (`k = 60`) raises overall Top-5 accuracy to **`43.6%` (`53.4%` `ICD-2`, `33.8%` `ICD-3`)** at **`26,583` tokens/case** (`25,148` input, `1,435` output)—beating Council-only by **`+5.2` pp (`+13.5%` relative)**, Global-only by **`+9.1` pp (`+26.4%` relative)**, `Agents x 4` by **`+5.3` pp (`+13.8%` relative) with `46.0%` fewer tokens**, `Agents x 3 (24 steps)` by **`+5.6` pp (`+14.7%` relative) with `83.6%` fewer tokens**, `MAC` by **`+7.4` pp (`+20.4%` relative) with `57.2%` fewer tokens**, `LLM Prune` by **`+9.1` pp (`+26.4%` relative)**, `MIRA` by **`+9.8` pp (`+29.0%` relative)**, and `MedAgents` by **`+13.4` pp (`+44.4%` relative)** (one-sided exact McNemar $p \le 4.5 \times 10^{-3}$ across all `18` `ICD-2`/`ICD-3` baseline comparisons in `Appendix 1`). *(Manuscript verification note: the abstract's `"27%"` average relative gain corresponds to the `4`-method subset `{MIRA +29.0%, MAC +20.4%, MedAgents +44.4%, Agents x 3 (24 steps) +14.7%}` whose mean is `27.14%`, whereas the mean relative gain across all `9` `Table 1` baselines is `25.36%` [`23.68%` across the `8` active interactive baselines]; in `Table 2`, `Chief Complaint Only` [`287 + 32 = 319` vs. `318`] and `MIRA` [`22,591 + 1,291 = 23,882` vs. `23,883`] differ by `1` token due to independent rounding of per-case averages.)*

## Step-by-Step Procedure

### Step 1: Partition the Evidence-Acquisition Space by Domain Priors, Not Semantic Similarity

1. **Decompose the candidate query space $\mathcal{A}^{\mathrm{all}}$ into $C$ orthogonal evidence-modality subspaces** ($\mathcal{A}_C = \bigsqcup_{c=1}^{C} (\{c\} \times \mathcal{X}_c) \subseteq \mathcal{A}^{\mathrm{all}}$, typically $C = 3$) grounded in established domain investigation workflows rather than ad-hoc persona titles or online LLM semantic pruning (`LLM Prune` drops `ICD-2` coarse-direction accuracy from `53.4%` to `42.0%`—matching zero-interaction `Chief Complaint Only`—because semantic similarity to an ambiguous initial symptom prunes away discriminating cross-modality checks):
   - *Clinical diagnosis* (`Balogh et al.` diagnostic framework): `History / Symptoms` ($\mathcal{X}_H$), `Laboratory Assays` ($\mathcal{X}_L$), `Diagnostic Imaging` ($\mathcal{X}_I$).
   - *Production SRE / incident diagnosis*: `Application & Error Logs` ($\mathcal{X}_L$), `Time-Series Metrics & Saturation` ($\mathcal{X}_M$), `Distributed Traces & Deployment/Config Diffs` ($\mathcal{X}_T$).
   - *Software repository root-cause localization*: `Static AST / Callgraph Inspection` ($\mathcal{X}_S$), `Runtime / Test-Harness Reproduction` ($\mathcal{X}_R$), `Git Blame / Recent Commit History` ($\mathcal{X}_G$).
2. **Enforce terse, single-query action emission**: Configure every querying agent prompt to emit **only** the single most discriminating next query or order within its allowed space (`"Reply with ONLY the order or history question... nothing else"`, prohibiting verbose inline chain-of-thought chatter in shared transcripts). In `STAGE-Med`, terse action prompts hold total output generation across the entire 4-agent team to **`1,435` tokens/case** (vs. `6,044` in conversational `MAC` and `2,229` in `Agents x 4`).
3. **Keep authorization server-side**: Treat prompt-level subspace instructions strictly as search-diversification priors; enforce read/query permissions and rate/step caps deterministically in the query gateway (`../../rules/agent-sandbox-safety.md`).

### Step 2: Run the Shared-State Subspace Council Under a Tight Step Cap

1. **Initialize the Council shared ledger $S_0 = (G_0 = \emptyset, O_0 = \emptyset, \hat{y}_{0,(k)} = \emptyset, B)$**: Store only the verified initial problem brief $B$ (e.g., admission chief complaint + demographics, or initial alert + service metadata), the deduplicated set of already-issued queries $G_t$, objective returned observations $O_t$, and the current compact Top-$k$ differential list $\hat{y}_{t,(k)}$ ($k = 5$).
2. **Execute bounded subspace-constrained acquisition (`<= 6` steps per specialist)**:
   - At each step, specialist $c$ conditions on $(S_t, \mathcal{X}_c)$ to issue one non-duplicate query $a^{t,c} \in \mathcal{X}_c \setminus G_t$.
   - Append $(a^{t,c}, o^{t,c})$ to $(G_{t+1}, O_{t+1})$ and refresh the Council's concise comma-separated Top-$k$ candidate list $\hat{y}_{t+1,(k)}$ from the updated transcript.
   - Because each specialist can *read* cross-modality observations in $O_t$ and current hypotheses in $\hat{y}_{t,(k)}$ but **cannot abandon its own modality $\mathcal{X}_c$**, an abnormal finding in one modality triggers targeted corroborating/falsifying checks in the other modalities rather than pulling every agent into the same narrow sub-tree.
3. **Return objective findings only—never hallucinate missing evidence**: In the environment gateway or simulator, return objective measurements/descriptions when present and a deterministic `"Not performed / Not available"` sentinel when absent; strip pre-baked downstream conclusions or ground-truth labels (`Appendix 3–4`).

### Step 3: Run One State-Isolated Global Explorer in Parallel

1. **Instantiate an independent workspace $S_t^F = (G_t^F, O_t^F, \hat{y}_{t,(k)}^F, B)$ seeded only with $B$**: Do **not** expose the Council's shared transcript $O_t$ or intermediate differential $\hat{y}_{t,(k)}$ to the Global Explorer during evidence acquisition.
2. **Grant full action-space access ($a^t \in \mathcal{A}^{\mathrm{all}}$) under the same `<= 6`-step budget**:
   - Prompt the Global Explorer as an independent investigator free to request *any* modality—including residual categories outside $\bigsqcup_c \mathcal{X}_c$ (such as microbiology cultures, physical exams, or auxiliary telemetry in `Figure 1a` $\mathcal{X}_{\mathrm{Other}}$)—while forbidding duplicate queries within $G_t^F$.
   - Maintaining state independence ($S_t^F \perp S_t \mid B$) ensures that even if the Council's shared differential $\hat{y}_{t,(k)}$ anchors on a misleading early observation, the Global Explorer pursues an uncontaminated cross-modal trajectory and produces an independent ranked list $\hat{y}_{T,(k)}^F$.

### Step 4: Canonicalize Free-Text Hypotheses and Aggregate via Reciprocal Rank Fusion

1. **Map free-text candidates into a canonical ontology before aggregation**: Free-text LLMs phrase identical diagnoses or root causes differently (`"acute transmural MI"` vs. `"ST-elevation myocardial infarction"`). Embed each entry in $\hat{y}_{T,(k)}$ and $\hat{y}_{T,(k)}^F$ with a domain semantic encoder (`BioLORD-2023` for ICD categories in clinical tasks, or your canonical component/fault taxonomy index) and map each string to its nearest canonical category ID $d$ at the target decision granularity.
2. **Score every unique canonical candidate via deterministic Reciprocal Rank Fusion (`RRF`, $k_{\mathrm{RRF}} = 60$)**:
   $$\phi(d) = \frac{\mathbb{I}\!\left(d \in \hat{y}_{T,(k)}\right)}{60 + r_{\mathrm{Council}}(d)} + \frac{\mathbb{I}\!\left(d \in \hat{y}_{T,(k)}^F\right)}{60 + r_{\mathrm{Global}}(d)}$$
   where $r_{\mathrm{Council}}(d), r_{\mathrm{Global}}(d) \in \{1, \dots, k\}$ denote the 1-based rank of candidate $d$ in each pathway's canonicalized Top-$k$ list (retaining the highest rank if two synonyms inside one list map to the same canonical ID).
3. **Select the Top-$k$ candidates sorted by $\phi(d)$ descending**: Candidates independently corroborated by *both* the structured Council and the unconstrained Global Explorer rise automatically to the top without requiring a multi-round debate or LLM tie-breaker. If you tune subspace definitions, step budgets, or prompts across iterations, pass any persistent harness update through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Ontology canonicalization requirement**: `RRF` requires that synonymous hypotheses from the Council and Global pathways collide on the same canonical identifier $d$. In domains without a standardized taxonomy like `ICD-9`/`ICD-10` + `BioLORD`, build a deterministic alias/component normalization table (or exact fault-module path mapping) first; otherwise lexical variants split RRF mass across duplicate entries.
- **Evaluated backbone and case-prevalence scope**: `STAGE-Med` was evaluated on a single dense `72B` backbone (`Qwen2.5-72B-Instruct`) over `500` frequency-weighted **common-pool** `MIMIC-IV` admissions ($w_S \le \bar{w}$ inverse-label-frequency filter, first-day EHR window; rare diseases $w_S > \bar{w}$ were excluded in `Appendix 7`). On ultra-rare presentations where guideline modalities return normal values, consider allocating `1–2` extra steps to the unconstrained Global Explorer while monitoring token cost.
- **Interactive simulator benchmark hygiene (`Appendix 2–4`)**: When evaluating this procedure against retrospective ticket/EHR archives via an LLM examiner, strip ground-truth diagnosis/root-cause names **twice** (at database retrieval and via a post-generation redaction filter, omitting subjective `"impression / suspicious for"` conclusions) and audit leakage across both routine modality queries and adversarial elicitation probes (`STAGE-Med` cut literal leakage from `2.8%` [`14/500`] to `1.6%` [`8/500`] overall and `1.0%` [`4/400`] on non-adversarial probes, with the remaining `8` cases being findings whose literal name is the diagnosis, such as fractures or syncope).
- **Concurrent deployment data movement**: Sharing $S_t$ across Council turns re-reads patient/incident context repeatedly (`25,148` input tokens vs. `1,435` output tokens per case—`94.6%` input-bound). Cache immutable prefix blocks (`B` + static instructions) via [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) under concurrent load.

## Failure Modes

- **Coupling the Global Explorer into the Council's shared state $S_t$**: Letting the Global Agent read $\hat{y}_{t,(k)}$ mid-episode destroys pathway independence and reintroduces the exact shared-hypothesis herding seen in `MAC` (`36.2%`) and `Agents x 4` (`38.3%`). Keep $S_t^F$ strictly isolated until terminal `RRF`.
- **Replacing domain-prior subspaces with LLM semantic action pruning (`LLM Prune`)**: Pruning candidate actions by semantic similarity to the initial complaint drops coarse category accuracy (`ICD-2`) by **`-11.4` pp (`53.4% -> 42.0%`)** because cross-system causes often require tests semantically distant from the presenting symptom.
- **Deploying the Subspace Council without the Global Explorer (or vice versa)**: A `3`-specialist Council alone stalls at `38.4%` (`-5.2` pp below `STAGE-Med`) when cross-modal clues span subspaces or require actions in $\mathcal{A}^{\mathrm{all}} \setminus \mathcal{A}_C$, while the Global Explorer alone stalls at `34.5%` (`-9.1` pp).
- **Allowing conversational multi-agent debate or verbose rationales inside query turns**: Replacing single-order outputs + deterministic `RRF` with supervisor-guided discussion (`MAC`) inflates token consumption **`2.34x` (`62,163` vs. `26,583` tokens/case)** while losing **`-7.4` pp (`36.2%` vs. `43.6%`)** overall accuracy.

## Cross-References

- **Rules**:
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DON'T: Default to a fixed multi-agent topology"`, `"DON'T: Assume multi-agent debate eliminates shared misconceptions"`, `"DO: Trigger mid-trace retrieval and specialist recruitment via an external non-answering Challenger with isolated channels"`, `"DON'T: Rely on multi-agent consensus, demographic masking, or per-agent self-debiasing to eliminate demographic triage disparities"`, and `"DON'T: Split institutional cooperate-refuse-escalate decisions across specialist roles feeding an LLM synthesizer; prefer unified evaluation and majority voting"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Treat tool hiding, specialist prompts or roster delegation as access control"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Multi-agent topology selection and compute-parity validation
  - [`../../specs/adk-agentic-workflow.spec.md`](../../specs/adk-agentic-workflow.spec.md) — Parallel branch execution and deterministic join/fusion nodes
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Leakage-audited simulator benchmarks and token-efficiency gates
- **Related Skills**:
  - [`challenge-aware-knowledge-recruitment`](../challenge-aware-knowledge-recruitment/SKILL.md) — Mid-trace retrieval and isolated specialist recruitment for static-context medical/scientific reasoning (`arXiv:2611.05393`)
  - [`dual-role-model-harness-coevolution`](../dual-role-model-harness-coevolution/SKILL.md) — Co-evolving clinical SQL/EHR views and action-balanced verification (`MedicalRSI`, `arXiv:2611.26806`)
  - [`necessary-tool-evidence-path`](../necessary-tool-evidence-path/SKILL.md) — Eliminating redundant queries by aligning pre-call intent with explicit evidence gaps (`NTEP`, `arXiv:2609.03493`)
  - [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) — Preserving KV-cache prefixes across input-heavy (`94.6%` input token) multi-step loops (`ContextPipe`, `arXiv:2609.00749`)
- **Research Briefs**:
  - [`../../research-briefs/smart-med-uncertainty-aware-multi-agent-routing.md`](../../research-briefs/smart-med-uncertainty-aware-multi-agent-routing.md) — Selective uncertainty-gated multi-agent collaboration (`arXiv:2610.33544`)
  - [`../../research-briefs/muffin-asynchronous-shared-memory-buffer.md`](../../research-briefs/muffin-asynchronous-shared-memory-buffer.md) — Shared-state memory buffers outperforming conversational debate at lower token cost (`arXiv:2610.31355`)
  - [`../../research-briefs/disparity-laundering-clinical-multi-agent-systems.md`](../../research-briefs/disparity-laundering-clinical-multi-agent-systems.md) — Counterfactual demographic auditing at terminal clinical decision boundaries (`arXiv:2610.38215`)
  - [`../../research-briefs/pace-multi-agent-compute-parity-synthesis.md`](../../research-briefs/pace-multi-agent-compute-parity-synthesis.md) — Benchmarking multi-agent architectures against step- and token-scaled baselines (`arXiv:2611.17610`)

## Sources

- Li, W., Pu, Z., Zhang, M., & Mao, H. (2026). *STAGE-Med: A Multi-Agent Framework for Interactive Medical Diagnosis Based on Structured Action Spaces and Global Exploration*. `arXiv:2611.35332` (`src:2611-35332v1`).
