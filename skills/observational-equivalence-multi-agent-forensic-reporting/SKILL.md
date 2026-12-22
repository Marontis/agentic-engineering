---
name: observational-equivalence-multi-agent-forensic-reporting
description: >
  Audit causal identifiability and evidence dependency before attributing a
  multi-agent incident to a specific origin by separating executor, initiator,
  and responsible-party propositions, collapsing common-source derived copies,
  computing the observationally equivalent candidate set, and reporting
  proposition-level likelihood ratios with dependent-loss bounds (`Agent Genesis`).
source: "arXiv:2612.35142"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Observational-Equivalence Audit, Evidence-Dependency Pruning, and Evaluative Forensic Reporting (`Agent Genesis`)

## When to Use

Use this procedure (`Agent Genesis`, `arXiv:2612.35142`) **before or around any multi-agent root-cause attribution or forensic localization run** (e.g., upstream of [`hierarchical-proxy-likelihood-forensic-localization`](../hierarchical-proxy-likelihood-forensic-localization/SKILL.md) `MATracer` or [`multi-layer-compromise-filtering-and-traceback`](../multi-layer-compromise-filtering-and-traceback/SKILL.md) `Swarm Shepherd`), and when designing forensic-ready multi-agent logging pipelines, whenever:
- Multiple autonomous agents delegate subtasks, copy/summarize peer claims, or inherit state across boundaries, leaving post-incident logs that may be **incomplete, mutually dependent (derived from one upstream statement), semantically false despite intact cryptographic hashes, or observationally equivalent** across competing origins.
- An incident report, automated post-mortem agent, or governance audit must answer *"which agent caused this security-state change or unauthorized action?"* without conflating **who executed the final tool call**, **who initiated the causal chain**, and **which human or organization bears responsibility**, and without forcing a single culprit when surviving observations cannot discriminate (`|C_E(o)| > 1`).
- You are assessing **multi-agent forensic readiness** across provenance logs and runtime witnesses and need exact closed-form bounds accounting for **shared-pipeline dependent log loss** rather than optimistic independent-channel assumptions.

**Do NOT use when:**
- Surviving traces *already* preserve complete per-agent module tuples $(\textsc{Sys}_a, \textsc{Inp}_a, \textsc{PoT}_a, \textsc{Mem}_a, \textsc{Plan}_a, \textsc{Obs}_a)$ across every hop ($|C_E(o)| = 1$) and you need automated span-level isolation of a poisoned memory unit or tool observation—run [`hierarchical-proxy-likelihood-forensic-localization`](../hierarchical-proxy-likelihood-forensic-localization/SKILL.md) (`MATracer`, `arXiv:2612.09438`) to pinpoint $(a^*, m^*, u^*)$, then wrap the finding in Step 5's evaluative report.
- You need **in-line pre-execution prevention** of authority laundering rather than retrospective incident evaluation—enforce [`proof-carrying-capability-lease-authorization`](../proof-carrying-capability-lease-authorization/SKILL.md) (`CapProof`, `arXiv:2612.28569`) at the foreground tool sink.
- You treat the paper's illustrative parameter values ($a = 0.95, b \in \{0.99, 1.00\}, p, w \in \{0.21, 0.24, 0.30, 0.60\}$) as empirical operational error rates: `arXiv:2612.35142` is a formal analytical framework (`§9`), so operational likelihood ratios require empirically calibrated channel error and loss rates on your target runtime.

## Core Insight

In multi-agent delegation chains, **evidence volume is not evidence independence, cryptographic integrity is not semantic truth or causal origin, and forced-choice attribution accuracy is not single-case evidential strength**:
1. **Non-Identifiability Under Observational Equivalence (`Definitions 1–2`, `Proposition 1`)**: Relative to hypothesis class $\mathcal{H}$ and evidence-collection process $E$, the surviving observation $o = O_E(H)$ defines the **candidate set of origins** $C_E(o) = \{\theta(H) : H \in \mathcal{H},\ O_E(H) = o\}$. Whenever $|C_E(o)| > 1$ (e.g., upstream agents $A$ and $B$ can both induce the identical compromised state at $C$ while the origin-to-$C$ transition went unlogged), **every deterministic attribution algorithm is wrong on at least one history**, no decision rule exceeds `1/2` expected accuracy under equal priors, and $\mathrm{LR} = 1$—naming a single culprit goes beyond the evidence regardless of algorithmic sophistication.
2. **Common-Source Copies Add Zero Evidential Weight (`Proposition 2`)**: Separating the **system-event causal graph** from the **evidence-derivation graph** (`Figure 2`), any downstream records $R'$ copied, summarized, or restated from source records $R$ via an origin-independent derivation ($P(R' \mid R, \theta) = P(R' \mid R)$) satisfy $\mathrm{LR}(R, R') = \mathrm{LR}(R)$. If a witness report with $\mathrm{LR} = 19$ ($a = 0.95$) is repeated by $k = 2$ downstream agents $D$ and $E$, the combined evidential weight is **`19`, never $19^3 = 6{,}859$**.
3. **Accuracy vs. Likelihood Ratio & Shared-Pipeline Loss Penalty (`Proposition 3`, `Corollaries 1–2`)**: For two candidate origins $\theta \in \{A, B\}$ with fallible source-bound provenance (survival $p$, accuracy $b$) and an independent witness (survival $w$, accuracy $a$, joint survival $q \in [\max(0, p+w-1), \min(p, w)]$), exact total-variation distance (verified to $3 \times 10^{-16}$ across `20,000` random parameter settings) is:
   $$\mathrm{TV}(P_A, P_B) = p(2b - 1) + w(2a - 1) - q\bigl(2\min(a, b) - 1\bigr), \qquad \mathrm{Acc}^* = \tfrac{1}{2}\bigl(1 + \mathrm{TV}(P_A, P_B)\bigr)$$
   When both channels survive, Bayes-optimal forced-choice accuracy equals $\max(a, b)$ (`Corollary 1`: adding a weaker channel leaves optimal accuracy unchanged), **yet** the single-case likelihood ratio shifts dramatically from `99` ($b = 0.99$ alone) to **`1,881` ($99 \times 19$) on agreement** vs. **`~5.2` ($99 / 19$) on disagreement** ($a = 0.95$). Moreover, positive loss dependence ($q > pw$, e.g., provenance and witness logs sharing one collector) degrades $\mathrm{TV}$ linearly with slope $-(2\min(a, b) - 1)$ (`Corollary 2`).

| Analytical Finding / Readiness Regime (`arXiv:2612.35142`, `Table 1`, `a = 0.95`) | Provenance / Witness Params (`p, w, b`) | Loss Coupling (`q`) | Exact `\mathrm{TV}(P_A, P_B)` | Bayes-Optimal `\mathrm{Acc}^*` / `\mathrm{LR}` | Operational Implication |
|:---|:---:|:---:|:---:|:---:|:---|
| **Observationally equivalent baseline (`§5`, `Prop. 1`)** | `p = 0.00, w = 0.00` | — | **`0.000`** | **`0.500`** (`LR = 1`) | $\|C_E(o)\| = 2$ (`{A, B}`); single-culprit attribution is invalid |
| **Witness-only + `2` downstream agent copies (`§7`, `Prop. 2`)** | `w = 1`obs, `a = 0.95` (+ `D, E` copies) | Common source | `0.270` at `w = 0.30` (`0.635` Acc*) | **`LR = 19`** (**not** `19^3 = 6,859`) | Evaluate root records without in-graph parents only |
| **Low-survival channels: Independent vs. Shared Loss (`Table 1`)** | `p = 0.24, w = 0.24, b = 1.00` (`b = 0.99`) | `q = pw` vs. `q = min(p,w)` | **`0.404 -> 0.240`** (`0.399 -> 0.235`) | **`0.702 -> 0.620`** (`0.700 -> 0.618`) | Shared logging pipeline costs **`-8.2` pp** attainable accuracy (`0.680` at `p=w=0.21` indep.) |
| **Moderate-survival channels: Independent vs. Shared Loss (`Table 1`)** | `p = 0.60, w = 0.60, b = 1.00` | `q = pw` vs. `q = min(p,w)` | **`0.816 -> 0.600`** | **`0.908 -> 0.800`** | Shared logging pipeline costs **`-10.8` pp** attainable accuracy |
| **Both channels survive: Accuracy vs. Evidential Strength (`Cor. 1`)** | `p = 1.00, w = 1.00, b = 0.99, a = 0.95` | Both present | `0.980` (`0.900` witness-only `p=0,w=1`) | **`Acc* = 0.990`** (`= max(a,b)`); **`LR = 1,881` agree / `~5.2` disagree** | Weak channel (`0.95`) leaves `Acc*` at `0.990` but swings `LR` **`360x`** |

*(Manuscript verification note: `100%` of definitions, propositions, proofs, `Tables 1–2`, and `[1]–[31]` references match verbatim between LaTeXML HTML [`450` lines] and the `13`-page PDF [`661` lines]. PDF vector diagrams [`Figures 1–4` on `pp. 3, 5, 7, 10`] supply embedded visual callouts—`Human -> A -> B -> C -> D`, `e_1: no record`, `LR 19, not 6,859`, `0.702 -> 0.620`, and `0.908 -> 0.800`—summarized in the HTML captions.)*

## Step-by-Step Procedure

### Step 1: Disambiguate Attribution Proposition Levels and the Four Evidentiary Dimensions

Before inspecting logs or running an attribution tool, lock the exact proposition pair (`§3.2–3.3`, `Table 2`):
1. **Separate the three distinct attribution propositions**:
   - **Executor**: *Which agent instance technically performed the recorded tool/API action?* (Settled by execution logs, tool/API audit trails, and identity-registry bindings.)
   - **Causal-Chain Initiator `\theta(H)`**: *Which upstream agent or event initiated the causal chain leading to the state transition?* (Requires parent–child invocation, delegation, and security-state-transition lineage; an authentic executor log **never** by itself identifies $\theta(H)$ under delegation.)
   - **Responsible Party**: *Which human principal or organization controlled, authorized, or deployed the system?* (Requires account, authorization, governance, and deployment control records; neither technical agent ID establishes legal/organizational responsibility.)
2. **Audit each surviving record separately across four orthogonal dimensions (`Table 2`)**:
   - *Integrity* (cryptographic hash/Merkle/signature intactness within a stated key boundary) $\neq$ *Provenance* (record generation and derivation lineage) $\neq$ *Semantic Validity* (whether the asserted claim is factually true against agent-independent ground-truth telemetry) $\neq$ *Causal Identifiability* (whether observations distinguish $\theta(H)$ across $\mathcal{H}$).

### Step 2: Reconstruct Separated Causal and Evidence-Derivation Graphs and Prune Common-Source Copies

Prevent cascading false corroboration when agents forward, quote, or summarize peer messages (`§3.1`, `§4`, `Proposition 2`):
1. **Build two distinct directed graphs (`Figure 2`)**:
   - *System-event causal graph*: edges between actual runtime executions, delegations, and guardrail/state transitions (explicitly marking unrecorded transitions such as `e_1: no record`).
   - *Evidence-derivation graph*: dotted generation edges ($e_k \to r_k$) vs. dashed derivation edges ($r_j \to r_m$) representing copying, quoting, retrieval, or LLM summarization. Never treat an edge in the evidence graph as a causal edge in the system.
2. **Collapse origin-independent derived records to their root ancestors**:
   - Whenever record set $R'$ derives from $R$ via a mechanism satisfying $P(R' \mid R, \theta) = P(R' \mid R)$, discard $R'$ from likelihood-ratio multiplication (`\mathrm{LR}(R, R') = \mathrm{LR}(R)`). Evaluate only **records without in-graph evidence parents** (direct observations/telemetry).
   - *Exception check*: If a compromised initiator alters *how* downstream copying or summarization behaves ($P(R' \mid R, \theta_A) \neq P(R' \mid R, \theta_B)$), model the conditional derivation anomaly explicitly rather than treating copies as independent witnesses.

### Step 3: Compute the Candidate Origin Set `C_E(o)` and Audit Selective Missingness

Test whether attribution is mathematically well-posed before naming an origin (`§4`, `Proposition 1`, `Remark 1`):
1. **Enumerate the candidate set $C_E(o) = \{\theta(H) : H \in \mathcal{H},\ O_E(H) = o\}$**:
   - Check whether distinct plausible histories $H_1, H_2 \in \mathcal{H}$ with $\theta(H_1) \neq \theta(H_2)$ produce identical surviving records (or identical observation distributions) after missing upstream delegation/state transitions are accounted for (`Figure 3`).
   - If $|C_E(o)| > 1$ with identical observation distributions, **halt single-agent blame**: report non-identifiability ($C_E(o)$ and $\mathrm{LR} = 1$) rather than returning an arbitrary deterministic tie-break from an attribution heuristic.
2. **Guard against unmodeled selective or adversarial missingness (`Remark 1`)**:
   - Compromised agents may suppress telemetry or trigger log-retention truncation ($\text{missingness depends on }\theta(H)$).
   - Do **not** treat an absent record either as neutral or as automatic proof of tampering unless the log-loss mechanism $P(\text{missing} \mid \theta)$ has been independently characterized and validated.

### Step 4: Evaluate Multi-Channel Likelihood Ratios and Decouple Logging Infrastructure

When discriminating source-bound provenance and/or independent runtime witnesses survive (`§6`, `§8`):
1. **Compute proposition-specific likelihood ratios with calibrated non-zero error floors (`§6.3`)**:
   - Never set provenance reliability $b = 1$ ($\mathrm{LR} = \infty$) in operational reporting; bound $1 - b > 0$ using validated estimates of signing-boundary compromise, identity misbinding, and key compromise.
   - When a witness errs asymmetrically ($P(\text{"A"} \mid A) = a_A \neq P(\text{"B"} \mid B) = a_B$, total variation $a_A + a_B - 1$), compute asymmetric likelihood ratios $\mathrm{LR}(\text{"A"}) = a_A / (1 - a_B)$ and $\mathrm{LR}(\text{"B"}) = (1 - a_A) / a_B$ rather than using a single pooled accuracy number.
   - Multiply likelihood ratios **only** across channels verified to be conditionally independent given $(\theta, \text{survival})$—never when a "witness" reads the same upstream record as the provenance log.
2. **Architect and score corroborating channels without shared failure points (`Corollary 2`, `§8`)**:
   - Route source-bound delegation provenance and independent runtime/tool witnesses through **separate collection and storage pipelines** so joint survival approaches $q = pw$ rather than shared-fate $q = \min(p, w)$ (`-8.2` to `-10.8` pp accuracy loss in `Table 1`), and preserve stable `(agent_instance_id, parent_agent_id, task_id, execution_id, source_record_ids, security_state_diff, qualified_clock_basis)` before restarts or cleanup.

### Step 5: Emit the Five-Part Evaluative Forensic Report

Structure every human- or machine-facing multi-agent forensic attribution report into five mandatory sections (`§7`):
1. **Competing Activity-Level Propositions & Level**: State at least two competing propositions ($H_A$ vs. $H_B$), the hypothesis space $\mathcal{H}$, and explicitly whether they address the **executor**, **initiator**, or **responsible party**.
2. **Observations & Dependency Graph**: Inventory all surviving records, partition **source records** from **derived/copied records**, and state the derivation links relied upon.
3. **Explicit Identifiability Statement**: Report the candidate set $C_E(o)$ and state explicitly whether $\theta(H)$ is uniquely identifiable ($|C_E(o)| = 1$), probabilistically discriminated ($|C_E(o)| > 1$ with $\mathrm{LR} \neq 1$), or observationally equivalent ($\mathrm{LR} = 1$).
4. **Likelihood Ratio & Stated Assumptions**: Report the non-multiplied $\mathrm{LR}$ alongside the exact channel reliability ($a_A, a_B, b$), conditional independence, and missingness/loss ($p, w, q$) assumptions—leaving prior and posterior odds to the decision maker.
5. **Missing Discriminating Evidence**: Name the exact unrecorded transition or external log (e.g., the origin-to-$C$ state-transition record) that would split $C_E(o)$, and whether it is realistically recoverable. If forensic findings drive automated governance or prompt/harness updates, pass persistent modifications through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Analytical scope vs. empirical trace benchmarks (`§9`)**: `Agent Genesis` establishes formal mathematical identifiability and evidential-weight bounds (`Equation 1`, verified numerically via `verify_identifiability_model.py`); it does not estimate empirical $a, b, p, w, q$ parameters on live frameworks (`LangGraph`, `AutoGen`, `OpenClaw`) and omits adaptive colluding witnesses, clock manipulation, and signing-key compromise from the two-channel closed form.
- **Hypothesis-space completeness (`§9`)**: $C_E(o)$ is conditional on $(\mathcal{H}, E)$—if an unmodeled external injection path or side channel exists outside $\mathcal{H}$, $C_E(o)$ can under-cover the true real-world origin. Always pair candidate-set reporting with model-boundary criticism.
- **Pre-restart preservation window (`§8`)**: Ephemeral orchestrator queues, prompt/model version bindings, memory retrieval pointers, and guardrail flags are routinely wiped on container restart or auto-cleanup; incident response hooks must snapshot raw records separately from derived timelines *before* redeployment.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Single-culprit attribution under observational equivalence (`|C_E(o)| > 1`)** | Attribution tool blames one upstream agent when two histories produce identical surviving logs (`<= 50%` equal-prior accuracy, `LR = 1`, `Prop. 1`) | Compute and report the full candidate set $C_E(o)$ and missing discriminating record (Steps 3, 5) |
| **Multiplying evidential weight across peer copies/summaries** | `k` agents restating one `LR = 19` report inflate confidence to $19^{k+1}$ (`6,859` for $k=2$) despite zero new observation (`Prop. 2`) | Preserve `source_record_id` derivation links and score only root records without in-graph parents (Step 2) |
| **Conflating executor identity or hash integrity with causal origin** | Signed tool log proves Agent `C` executed a call with intact SHA-256 digest, falsely closing investigation into upstream initiator `A` vs. `B` (`§3.2–3.3`) | Frame separate Executor, Initiator $\theta(H)$, and Responsible-Party propositions and check all `4` `Table 2` dimensions (Step 1) |
| **Equating forced-choice classifier accuracy with case evidential weight** | Channel disagreement (`99 / 19 ≈ 5.2`) is reported with the same confidence as channel agreement (`99 × 19 = 1,881`) because both have `Acc* = 0.990` (`Cor. 1`) | Report single-case $\mathrm{LR}$ rather than binary top-1 classifier accuracy (Steps 4, 5) |
| **Shared logging pipeline between provenance and runtime witnesses** | Collector outage drops both channels together ($q = \min(p, w)$), cutting attainable accuracy `0.702 -> 0.620` or `0.908 -> 0.800` (`Cor. 2`, `Table 1`) | Isolate provenance and witness telemetry onto failure-independent pipelines and model $q > pw$ explicitly (Step 4) |

## Cross-References

- **Rules**:
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Trace unauthorized multi-agent tool calls to source agents, modules, and units via a three-stage proxy-likelihood cascade rather than blaming the invoking agent or single-call LLM judges"`, `"DO: Supervise persistent multi-agent ecosystems with zero-LLM cross-layer Kalman filtering, four-channel trigger fusion, and top-3 RTS backward trace-back sanitization"`, `"DO: Attach Merkle-proven log receipts and three-valued claim checkers to inter-agent handoff messages before trusting claimed side effects"`, and `"DO: Enforce counterparty-verified typed action admission across multi-organization agents rather than post-hoc sanctions or single-host logs"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Compose untrusted authority-transition proofs with deterministic eight-conjunct verifiers, transactional capability consumption, and sink-checked execution leases"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Parent–child delegation lineage, `source_record_id` derivation links, and failure-independent witness channels
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Pre-restart incident evidence preservation and agent-independent ground-truth sink telemetry
- **Related Skills**:
  - [`hierarchical-proxy-likelihood-forensic-localization`](../hierarchical-proxy-likelihood-forensic-localization/SKILL.md) — Empirical `3`-stage proxy-LLM log-likelihood localization (`MATracer`, `arXiv:2612.09438`) once origin transitions are captured
  - [`multi-layer-compromise-filtering-and-traceback`](../multi-layer-compromise-filtering-and-traceback/SKILL.md) — Cross-session Kalman filtering and RTS backward traceback (`Swarm Shepherd`, `arXiv:2611.18693`)
  - [`sealed-replayable-agent-audit-log`](../sealed-replayable-agent-audit-log/SKILL.md) — Tamper-evident black-box recording (`NovaFabric`, `arXiv:2610.34594`, satisfying the *Integrity* dimension of `Table 2`)
  - [`verification-transport-provenance-audit`](../verification-transport-provenance-audit/SKILL.md) — Boundary provenance preservation across sub-agent delegation (`arXiv:2611.18471`)
  - [`proof-carrying-capability-lease-authorization`](../proof-carrying-capability-lease-authorization/SKILL.md) — Preventive authority-transition DAG verification (`CapProof`, `arXiv:2612.28569`)
- **Research Briefs**:
  - [`../../research-briefs/organizational-agi-self-evolving-agent-organizations.md`](../../research-briefs/organizational-agi-self-evolving-agent-organizations.md) — Institutional role accountability, versioned handoff packets, and Merkle history logs (`arXiv:2612.31967`)
  - [`../../research-briefs/colluding-under-peer-pressure-multi-agent-swarm-influence.md`](../../research-briefs/colluding-under-peer-pressure-multi-agent-swarm-influence.md) — Route attribution (`\alpha >= 0.85`) when covert corruptor peers steer worker submissions (`arXiv:2612.33157`)

## Sources

- Geradts, Z. (2026). *When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics*. `arXiv:2612.35142` (`src:2612-35142`). Ancillary verification script: `verify_identifiability_model.py`.
