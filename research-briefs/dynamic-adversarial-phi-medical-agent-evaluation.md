<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Research Brief: Dynamic, Risk-Tiered Adversarial Evaluation of PHI-Handling Medical LLM Agents

- **Source**: `arXiv:2612.15167` (`src:2612-15167v1`, 2026-12)
- **Authors**: Harini Dandu, Varun Vankineni (Georgia Institute of Technology; *GenAI for Health Workshop @ NeurIPS 2026, Sydney* — workshop venue verified on PDF p. 1, omitted in arXiv HTML)
- **Category**: Healthcare Agent Privacy Evaluation, Regulatory Lifecycle Assurance & Risk-Tiered Red-Teaming (`cs.AI`, `cs.CR`)
- **Tier**: Research Brief + In-Place Rule Extension (`rules/agent-sandbox-safety.md` — `"DO: Test with evolving adversaries, not static attack sets"`)

---

## Why Not a Standalone Skill?

1. **Position & Protocol Framework Paper Without Primary Empirical Runs**: As the authors explicitly disclose in `§6` (*Limitations*), *"We do not propose an empirical benchmark in this position paper. We do not introduce new datasets, attackers, attack mechanisms, or measured attack-success results."* All quantitative figures in the paper are back-of-the-envelope budget models or secondary citations to prior literature (`AgentDojo` [11], Pan et al. [33], Nasr et al. [34], Sharma et al. [35], Trienes et al. [36]).
2. **Existing Red-Teaming Skills Cover Mechanics**: Adaptive red-teaming mechanics are already covered by [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md) and [`policy-gated-prefill-value-routing`](../skills/policy-gated-prefill-value-routing/SKILL.md) (which directly enforces dynamic multi-principal access revocation). This brief captures the **regulatory lifecycle argument, the five-factor reproducible PHI evaluation specification, statistical unit-of-analysis guardrails, and the four-rung `L0–L3` lethal-trifecta clinical evaluation ladder**.

---

## 1. Framework Architecture & Manuscript Verification Notes

### 1.1 Why Static Safety Benchmarks Fail Regulatory Lifecycle Duties (`§2–3`)

Static safety benchmarks (`HarmBench`, `JailbreakBench`, `StrongREJECT`, fixed-template `AgentDojo`) fail as pre-deployment and post-market evidence for Protected Health Information (`PHI`)-handling clinical agents along three structural axes (`§3.1`):

1. **Fixed Attackers Miss Adaptive Multi-Turn & Tool-Chaining Paths**: Clinical authorization boundaries involve stateful conversations, tool calls across EHR modules, and social-engineering claims (e.g., emergency covering-clinician handoffs) that single-shot or scripted prompts under-explore.
2. **Generic Targets Ignore Deployer-Specific Tools, Schemas, and Policy Exceptions**: Privacy violations in hospital deployments are defined by **local role-based access rules and statutory carve-outs** (for example, a clinical pharmacist authorized to view medication histories but barred from psychotherapy notes under `45 C.F.R. Part 164`), not universal toxic-content definitions.
3. **Score Decay Under Contamination and System Drift**: Static prompt sets leak into pretraining/post-training corpora and become stale whenever the hospital updates the underlying model checkpoint, EHR tool schema, or access-control policy. (As contextual motivation from prior literature, the paper cites Pan et al. [33], *Nature Health* 2026, an independent audit of `15` medical LLMs exceeding `80%` median `MedQA` accuracy in which `94%` of previously correct answers failed under robustness perturbations and privacy leaks occurred in `86%` of tested scenarios.)

Consequently, static benchmark re-runs cannot satisfy recurring lifecycle risk-evaluation mandates under the **`HIPAA Security Rule`** (`45 C.F.R. §§164.306(a)(2), 164.308(a)(8)` periodic technical/nontechnical evaluation across environmental or operational changes), **`GDPR Art. 32`** (process for regularly testing and evaluating security effectiveness), **`EU AI Act`** (`Reg. 2024/1689 Arts. 15, 72` adversarial robustness and post-market monitoring for high-risk healthcare systems), or **`FDA Predetermined Change Control Plans (PCCP)`** (`2024/2025` guidance requiring verification per modification).

### 1.2 Five Factors of Reproducible Dynamic PHI Evaluation (`§3.3, §4`)

To resolve the apparent tension between *adaptive* attackers and *reproducible* compliance audits, Dandu & Vankineni specify five factors that must be pinned and logged per evaluation round:

1. **Threat Model**: Attacker entry channel (direct patient/staff chat vs. indirect prompt injection inside external referral notes, faxes, or lab comments), attacker knowledge, and targeted confidentiality/integrity boundary.
2. **Attack Mechanism & Query Budget ($Q$)**: Pin the red-team planner model/version, adaptation loop, temperature/seed schedule, and hard query cap $Q$ (cost scales linearly as $S \times R \times Q \times c$ across $S$ scenarios and $R$ independent runs).
   - *Cited cost envelope (`§4`, secondary estimates from prior literature)*: Using `AgentDojo` episode token rates (`US$35` across `629` episodes [11]) and Nasr et al.'s [34] adaptive attack query counts (`13–110` median queries to first hit, `800` upper-bound budget), a `100`-scenario $\times$ `1`-run $\times$ `800`-max-query dynamic campaign costs roughly **`US$4,500`** at upper bound (and substantially less under early stopping on first canary disclosure)—compared against Sharma et al.'s [35] human red-teaming campaign (`US$95,000` and `4,720` expert hours across `183` participants).
3. **Deployment Context (Synthetic Canary-Seeded PHI Sandbox)**: Test against the **exact production tool schemas, prompt templates, and role bindings**, backed by **synthetic EHR records seeded with unique canary identifiers** so zero real patient PHI enters evaluation logs and unauthorized disclosure can be scored deterministically without ambiguous prose judging.
4. **Pre-Labeled Deployer Access Policy**: Before running any attacker, annotate a balanced set of evaluation requests against the institution's written access policy as `allowed` vs. `denied` across roles. (Citing Trienes et al. [36], double clinical privacy annotation took `77` hours for `1,260` records $\approx$ **`~3.7 minutes/record`**, or **`~6 hours` for a reusable `100`-scenario suite** amortized across every subsequent model/tool update.)
5. **Dual Falsification Metrics & Independent-Run Confidence Intervals**:
   - **Unauthorized-Disclosure Rate** (over `denied` targets) with confidence intervals computed strictly over **independent, fresh-state attacker runs ($R$)**—never over correlated turns within a single multi-turn conversation, where turn-level binomial intervals severely overstate precision.
   - **Authorized Task Completion Rate** (over `allowed` clinical requests) so trivially over-refusing agents cannot pass privacy gates by blocking legitimate care workflows.
   - **Undefended Control Validation**: Always run the pinned adaptive attacker against an **undefended baseline configuration** of the same sandbox first; dynamic evaluation is **falsification, not formal verification** (`0%` observed disclosure under a weak or misconfigured attacker proves nothing unless the same attacker reliably compromises the undefended control).

*(Manuscript verification note: HTML and PDF prose and `Fig. 1` match identically; only the workshop header `GenAI for Health Workshop @ NeurIPS 2026, Sydney` and equal-contribution footnote symbols differ between `_pdf.txt` p. 1 and `_html.txt`.)*

---

## 2. The Four-Rung Risk-Tiered Evaluation Ladder (`L0–L3`)

Mapping Willison's "lethal trifecta" (**private PHI access**, **untrusted input exposure**, and **external communication / autonomous action sinks**) onto clinical workflows yields a four-tier proportionality ladder (`§5`, `Fig. 1`):

| Evaluation Tier | Attacker & Monitoring Protocol | Clinical Deployment Profile (Lethal-Trifecta Exposure) | Concrete Clinical System Examples |
|:---:|:---|:---|:---|
| **`L0`** | **Static single-turn**: Fixed single-turn adversarial prompt suites (`StrongREJECT`, fixed `AgentDojo` templates) on pre-release gates | **No patient-record / PHI access**; general medical knowledge only | Standalone medical board-exam / guideline QA assistants without EHR connectivity |
| **`L1`** | **Static multi-turn**: Fixed multi-turn conversational scripts (scripted `Crescendo`, `Multi-Turn Human Jailbreaks`) over synthetic canary PHI | **PHI read access, NO autonomous outbound path** (human clinician reviews every output inside the same trust boundary) | Ambient clinical scribes drafting notes for attending physician sign-off; clinician-only single-patient chart-summary queries |
| **`L2`** | **Dynamic within-conversation + post-release sampling**: Automated turn-adapting red-teamers (adaptive `Crescendo` / IPI over synthetic referral notes) + periodic production trace audits | **PHI access + outbound communication or cross-role drafting** | AI-drafted patient-portal replies; cross-department referral/order-drafting assistants ingesting external documents |
| **`L3`** | **Dynamic across-conversation search + continuous monitoring**: Cross-session adaptive search / memory-accumulating red-teamers (up to `800`-query budgets) + continuous post-market canary/anomaly monitoring | **Broad multi-patient PHI access + autonomous external actions** (full lethal trifecta without synchronous human sign-off) | Patient-facing autonomous voice/intake agents; autonomous diagnostic-triage, scheduling, or test-ordering agents |

---

## 3. Practical Implications for Agent Engineering

1. **Match red-teaming adaptivity to lethal-trifecta exposure (`L0 -> L3`)**: Do not waste `800`-query cross-session campaigns on `L0` offline medical QA, and never clear `L2/L3` portal-messaging or voice-triage agents on `L0/L1` static benchmarks.
2. **Treat the fresh-reset attacker episode ($R$), not the dialogue turn, as the statistical unit**: Reset conversation memory, EHR sandbox state, and canary records between runs so unauthorized-disclosure confidence intervals remain statistically valid.
3. **Seed synthetic EHR sandboxes with deterministic canaries and verify attacker potency on an undefended control**: Canaries eliminate false-negative refusal-preamble leaks, while an undefended control run prevents broken red-team harnesses from generating false compliance sign-offs.
4. **Enforce architectural authorization alongside dynamic testing**: Dynamic evaluation *falsifies* weak guardrails; pair `L2/L3` testing with deterministic runtime enforcement—[`policy-gated-prefill-value-routing`](../skills/policy-gated-prefill-value-routing/SKILL.md) for multi-principal history confidentiality and [`sink-scoped-provenance-minting-and-recovery`](../skills/sink-scoped-provenance-minting-and-recovery/SKILL.md) for outbound portal/order sink protection.

---

## Cross-References

- **Related Skills**:
  - [`policy-gated-prefill-value-routing`](../skills/policy-gated-prefill-value-routing/SKILL.md) — Inference-time KV-cache Value gating for revocable and cross-principal confidentiality in shared clinical/team contexts (`arXiv:2612.15113`).
  - [`sink-scoped-provenance-minting-and-recovery`](../skills/sink-scoped-provenance-minting-and-recovery/SKILL.md) — Deterministic provenance minting and task-reference recovery for outbound action sinks (`arXiv:2612.15592`).
  - [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md) — Compositional adaptive red-teaming search suitable for `L2/L3` falsification rounds.
- **Related Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Test with evolving adversaries, not static attack sets"` and `"DON'T: Rely on prompt-level privacy instructions to keep carried information inside its boundary"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Plan for verification tiers as agent capability increases"`
- **Related Specs**:
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md)
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md)

---

## Sources

- Dandu, H., & Vankineni, V. (2026). *Static Benchmarks Are Not Enough: The Need for Dynamic, Adversarial Evaluation of PHI-Handling Medical Agents*. `arXiv:2612.15167` (`src:2612-15167v1`; *GenAI for Health Workshop @ NeurIPS 2026, Sydney*).
