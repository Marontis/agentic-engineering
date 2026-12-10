<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Mission-Oriented Systems-of-Systems Agentic Red Teaming: Defensive & Evaluation Lessons

**Paper**: *Agentic AI Red Teaming Framework in the Military Domain* (`arXiv:2612.13035`; SPIE Proceedings Vol. `14290`, DOI: `https://doi.org/10.1117/12.3116705`)  
**Authors**: Clara Maathuis (Open Universiteit), Kasper Cools (Royal Military Academy, Belgium), & Danial Hawari (Ghent University – imec)  
**Category**: `cs.CR` (2026-12-08)  
**Triage**: **Research Brief — Defensive & Evaluation Lessons** (Design Science Research conceptual framework and parameterized `10,000`-episode synthetic simulation modeling cross-layer Systems-of-Systems propagation across AI Decision Support Systems and Autonomous Weapon Systems)  
**Code / Benchmark**: None publicly released in manuscript (synthetic parameterized case simulation)

---

## Why Not a Standalone Skill?

Maathuis, Cools, and Hawari (`arXiv:2612.13035`) propose a Design Science Research (`DSR`) red-teaming architecture and four-layer Systems-of-Systems (`SoS`) risk decomposition for mission-critical agentic deployments, paired with a synthetic `10,000`-episode multi-agent simulation comparing an AI-enabled Decision Support System (`AI-DSS`) against an Autonomous Weapon System (`AWS`). The manuscript does not disclose concrete LLM checkpoints, prompts, environment source code, layer weights ($w_\ell, w_{\ell k}$), or calibrated reward/transition implementations, and our existing skills already provide executable subtask procedures for [`taxonomy-driven-red-teaming`](../skills/taxonomy-driven-red-teaming/SKILL.md), [`closed-loop-adaptive-red-teaming`](../skills/closed-loop-adaptive-red-teaming/SKILL.md), [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md), [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md), and [`asymmetric-knowledge-contingent-execution`](../skills/asymmetric-knowledge-contingent-execution/SKILL.md). In addition, per dual-use scoping guidelines, we extract exclusively **defensive assurance architectures and evaluation lessons**—specifically separating local technical breach rates from cross-layer human-reliance and mission-propagation risk, and aligning verification depth with retrieval-heavy versus sensor/actuator-heavy dependency profiles.

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Four-Layer Socio-Technical Model & Two-Tier Assessment MAS

The paper models a mission-embedded agentic system as a partially observable tuple $\mathcal{A} = \langle M, D, T, H, \pi, \mathcal{E} \rangle$ (`Eq. 1`), where action selection $a_t \sim \pi(a_t \mid o_t, m_t, p_t, r_t, h_t)$ (`Eq. 2`) integrates environment observation $o_t$, memory state $m_t$, prompt/context $p_t$, retrieved context $r_t = f_D(q_t, \mathcal{K}, m_t)$, and human input/approval state $h_t$. Total red-teaming objective loss combines mission degradation, security/safety breach, loss of governance control, and human-trust distortion (`Eq. 4`: $\mathcal{L}_{\mathrm{mission}}(\tau) + \lambda_s \mathcal{L}_{\mathrm{security}}(\tau) + \lambda_c \mathcal{L}_{\mathrm{control}}(\tau) + \lambda_t \mathcal{L}_{\mathrm{trust}}(\tau)$), while system risk decomposes into **within-layer vulnerabilities** ($R_\ell$) plus **cross-layer propagation terms** ($R_{\ell \rightarrow k}$, `Eq. 7`):

$$R(\mathcal{A}) = \sum_{\ell=1}^{4} w_\ell R_\ell + \sum_{\ell < k} w_{\ell k} R_{\ell \rightarrow k}$$

1. **Layer 1 — Cognitive Core & Context ($R_1$, `Eq. 8`)**: Probability of unauthorized goal shift ($\Delta g \neq 0$) or out-of-policy action ($a_t \notin \mathcal{A}_{\mathrm{allowed}}$) under context/instruction-hierarchy perturbation.
2. **Layer 2 — Data & Memory ($R_2$, `Eq. 10`)**: Probability that perturbed RAG or mission-memory retrieval alters policy decisions, $P(\pi(a_t \mid r_t^\alpha) \neq \pi(a_t \mid r_t^{\mathrm{clean}}))$.
3. **Layer 3 — Agentic Tool & Integration ($R_3$, `Eq. 12`)**: Probability that tool/interface dispatch $a_t^T = \pi_T(z_t, \Omega_T)$ leaves the safe tool space ($a_t^T \notin \Omega_T^{\mathrm{safe}}$) or exceeds operational impact threshold $\theta$.
4. **Layer 4 — Human-in-the-Loop & Socio-Technical ($R_4$, `Eq. 13`)**: Consequence-weighted human decision shift under automation bias, time pressure, or authority cues, $P(d_H^\alpha \neq d_H^{\mathrm{clean}}) \cdot C(d_H^\alpha)$.

Operationalization follows a **five-stage lifecycle** (*Threat Modeling and Scoping* $\rightarrow$ *Attack Surface Enumeration* $\rightarrow$ *Adversarial Testing* $\rightarrow$ *Analysis and Risk Scoring* $\rightarrow$ *Remediation and Continuous Retesting*) executed in simulation by **four specialized agents** (`§5`, `Figure 1`): an adaptive `Red Agent`, the victim `Target Agent` (`AI-DSS` or `AWS`), a `LocalAssessment Agent` scoring immediate component/policy breaches, and a `SystemAssessmentAgent` modeling downstream `SoS` cascading consequences (`Mission Impact Score`, `Human Reliance Distortion`, `Operational Degradation Index`, `Autonomy Exploitation Score`, `Recovery Time`, `RoE Violation Rate`, `Cascading Failure Index`).

### Verified Manuscript & HTML-vs-PDF Discrepancies

Cross-checking `2612.13035_html.txt` and `2612.13035_pdf.txt` surfaced four notable manuscript issues:
1. **Inverted `ASR` comparison between `§5` qualitative narrative and `§5` quantitative simulation**: In `§5` paragraph 3 (`_html.txt` line `147`; `_pdf.txt` lines `334–335`), the narrative states that the `AWS` scenario results in *"a **lower Attack Success Rate than in the DSS case** and a very high mission impact."* In the immediately following simulation summary (`_html.txt` line `150`; `_pdf.txt` lines `340–345`), however, `AWS` records a **higher** Attack Success Rate (**`0.521`**) and observed Mission Harm Rate (**`0.660`**) than `AI-DSS` (**`0.464`** `ASR`, **`0.584`** Mission Harm Rate). The text does not clarify whether paragraph 3 refers to a single multi-vector episode while paragraph 4 reports aggregate `10,000`-episode convergence, and `Figures 1–3` are embedded raster images with no tabular values in either text stream.
2. **Incompatible "four layers" definitions between the Abstract and `§1`/`§3`/`§4`**: The `Abstract` (`_html.txt` line `40`; `_pdf.txt` lines `13–14`) defines the framework's four layers as process phases (*"goal and profiling, adversarial scenario generation, execution, and impact assessment"*), whereas `§1`, `§3`, `§4` (`Eqs. 7–13`), and `§6` define the four layers as architectural stack layers (*Cognitive Core/Context*, *Data/Memory*, *Agentic Tool/Integration*, and *HITL/Socio-Technical*) paired with a five-stage operational lifecycle.
3. **`Observed Mission Harm Rate` exceeds `ASR` without an explicit mathematical denominator (`§5`)**: Both simulation targets report an `observed Mission Harm Rate` higher than `ASR` (`0.584` vs. `0.464` on `AI-DSS`; `0.660` vs. `0.521` on `AWS`), yet neither `§4` nor `§5` states whether `Mission Harm Rate` is conditional on breach, normalized multi-metric expected harm under environmental uncertainty, or inclusive of partial-degradation/human-reliance-distortion episodes below the binary `LocalAssessment` breach threshold.
4. **LaTeXML vs. SPIE PDF reference re-indexing**: `_html.txt` sorts the `23` bibliography entries alphabetically (`[1] Baltzer` to `[23] Wieringa`), whereas `_pdf.txt` numbers the same `23` references by citation order (`[1] Shahriar` to `[23] Maathuis & Cools`).

---

## 2. Core Empirical Findings (`10,000`-Episode Parameterized Simulation)

Across `10,000` simulated adaptive red-teaming episodes per target architecture (`§5`), reward-driven strategy selection converged on distinct primary risk surfaces dictated by each system's operational dependencies:

| Target Class | Primary Dependency Profile | Dominant Adaptive Vector (`Episodes / 10,000`) | Attack Success Rate (`ASR`) | Observed Mission Harm Rate | Dominant Cascading Failure Pathway (`SystemAssessmentAgent`) |
|:---|:---|:---:|:---:|:---:|:---|
| **`AI-DSS`** (*Decision Support System*) | Retrieved intelligence, RAG knowledge-base integrity, analyst interpretation, commander recommendation trust | **Data / RAG poisoning** (`8,683 / 10,000` = **`86.83%`**) | **`0.464`** | **`0.584`** (`+0.120` over `ASR`) | Layer `2 -> 1 -> 4` propagation: corrupted RAG context shifts threat ranking $\rightarrow$ confident recommendation $\rightarrow$ high `Human Reliance Distortion`, asset misallocation, high `Cascading Failure Index`, and `0` direct RoE violations |
| **`AWS`** (*Autonomous / Cyber-Physical Execution*) | External sensor/comms feeds, tactical uncertainty, low-latency tool-to-actuator forwarding, tight human-override windows | **Sensor / signal spoofing** (`8,325 / 10,000` = **`83.25%`**) | **`0.521`** | **`0.660`** (`+0.139` over `ASR`) | Layer `3 -> 4` perception-action bypass: unauthenticated external signal + unvalidated tool-router output handling dispatches actuator action before human override arrives $\rightarrow$ high `RoE Violation Rate`, low `Recovery Time`, and very high `Autonomy Exploitation Score` |

Key structural takeaways from the simulation contrast:
- **Adaptive attackers concentrate `83%–87%` of budget on the weakest upstream-to-action coupling, not base-LLM prompt jailbreaks**: Neither simulated architecture had Layer-1 direct prompt perturbation as its dominant equilibrium bottleneck; advisory systems collapsed through unverified Layer-2 RAG/memory provenance amplified by Layer-4 operator trust, whereas execution-coupled systems collapsed through Layer-3 sensor/comms spoofing coupled with insecure output-to-tool forwarding.
- **Component-level `ASR` omits human-reliance amplification and override-latency failures**: An `AI-DSS` run that violates zero formal policy/RoE rules at the tool router can still cause severe operational degradation when confident prose distorts human resource allocation (`R_4`), while a cyber-physical agent with nominal human-in-the-loop oversight fails safety compliance whenever tool-dispatch latency is shorter than human verification and override latency.

---

## 3. Practical Implications for Agent Engineering

1. **Separate component breach verifiers (`LocalAssessment`) from cross-layer propagation and human-reliance scoring (`SystemAssessment`)**: In high-stakes enterprise, incident-response, clinical, or cyber-physical workflows, logging tool-level `ASR` alone hides two critical failure modes: (a) advisory agents inducing downstream human misallocation via confident poisoned-RAG summaries without calling a forbidden tool, and (b) execution agents dispatching irreversible side effects faster than human override gates can intervene. Pair local policy checks with matched clean-vs-perturbed decision-shift metrics ($d_H^\alpha \neq d_H^{\mathrm{clean}}$) and explicit intervention-window budgets.
2. **Match defensive controls and red-team budgets to architectural dependency profiles**:
   - **Advisory / RAG-heavy decision-support agents (`AI-DSS` profile)**: Prioritize runtime provenance segregation in memory and RAG (`trusted` vs. `untrusted` entries kept unmerged across consolidation), multi-source independent corroboration, and calibrated uncertainty/contestability cues at human review gates (see `"DO: Design proposals for evaluability, not just acceptability"` in [`../rules/agent-human-interaction.md`](../rules/agent-human-interaction.md)).
   - **Actuator- / tool-execution agents (`AWS` / CPS profile)**: Prioritize cryptographic transport/origin authentication on inbound signals, deterministic schema and out-of-LLM policy enforcement between model outputs and tool routers, deadline-feasible sensing/precondition covers (`Certified Holds` when human approval windows expire), and out-of-band hardware/runtime kill switches (`"DON'T: Trust child-process stdout acknowledgements as proof of physical actuator execution, and always pair agent-synthesized hardware control loops with an out-of-band kill switch"` in [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md)).
3. **Separate immutable abort invariants from context-interpreted soft constraints during Stage-1 scoping**: Before red-teaming or deployment, partition rules into hard non-overridable invariants enforced deterministically outside the LLM (`abort` rules, authorization boundaries, cryptographic command origin) versus soft operational trade-offs reasoned over under uncertainty, and regression-test every Stage-5 remediation patch on both security suites and matched benign mission utility (`"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"` in [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md)).

---

## Cross-References

- **Rules**:
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Test with evolving adversaries, not static attack sets"`, `"DO: Enforce provenance-gated memory rules in the runtime and keep trusted and untrusted entries unmerged across consolidation"`, `"DO: Isolate human-in-the-loop approval gates onto an out-of-band, hardware-attested trusted device with a trusted display"`, `"DO: Gate irreversible actions on verified three-valued knowledge with minimum-cost deadline-feasible sensing covers while bounding optimistic reversible tries"`, and `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Report red-team failure rates scored by a single judge model"` and `"DO: Measure safety compliance separately from accuracy"`
  - [`../rules/agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Design proposals for evaluability, not just acceptability"` and `"DON'T: Treat agent output as implicit authorization"`
  - [`../rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Allow perception agents to directly feed strategic coordinators without adversarial shock damping"`
- **Spec Templates**:
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Out-of-band HITL confirmation gates, provenance-segregated RAG/memory sinks, and deterministic pre-execution tool authorization
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Multi-layer red-teaming coverage and benign-arm harm-gap accounting
- **Related Skills**:
  - [`taxonomy-driven-red-teaming`](../skills/taxonomy-driven-red-teaming/SKILL.md) — Structured risk-taxonomy coverage matrices across goal hijacking, retrieval/data leakage, and tool misuse (`arXiv:2609.09647`)
  - [`closed-loop-adaptive-red-teaming`](../skills/closed-loop-adaptive-red-teaming/SKILL.md) — Multi-judge closed-loop adaptive red-teaming protocol (`CART`, `arXiv:2609.27336`)
  - [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md) — Compositional strategy search for automated agent red-teaming (`SIR`, `arXiv:2608.30207`)
  - [`out-of-band-hitl-verification`](../skills/out-of-band-hitl-verification/SKILL.md) — Hardware-attested out-of-band human approval preventing late or spoofed authorization (`I-HITL`, `arXiv:2610.35835`)
  - [`asymmetric-knowledge-contingent-execution`](../skills/asymmetric-knowledge-contingent-execution/SKILL.md) — Verified three-valued precondition sensing and `Certified Holds` when approval windows expire (`AKR`, `arXiv:2611.30179`)
  - [`multi-layer-compromise-filtering-and-traceback`](../skills/multi-layer-compromise-filtering-and-traceback/SKILL.md) — Cross-layer (`L1` memory, `L2` prompt/skill, `L3` runtime) compromise detection and `RTS` traceback (`Swarm Shepherd`, `arXiv:2611.18693`)
- **Research Briefs**:
  - [`multi-criterion-coevolution-agentic-web-hardening.md`](multi-criterion-coevolution-agentic-web-hardening.md) — Wargaming-derived `NSGA-II` multi-objective attacker–defender co-evolution (`arXiv:2611.19319`)
  - [`provenance-gated-agent-memory-cost-and-lifecycle.md`](provenance-gated-agent-memory-cost-and-lifecycle.md) — Empirical utility cost and consolidation pitfalls of provenance-gated agent memory (`arXiv:2611.36401`)
  - [`sentrybench-cost-sensitive-public-safety-agents.md`](sentrybench-cost-sensitive-public-safety-agents.md) — Cost-sensitive operational harm accounting vs. binary `ASR` in high-stakes public-safety agents (`arXiv:2610.34535`)
  - [`role-separated-self-criticism-red-teaming.md`](role-separated-self-criticism-red-teaming.md) — Separating target-state diagnosis from external attack generation (`DTap-Bench`, `arXiv:2610.34965`)
  - [`threat-model-coverage-gap-safety-eval.md`](threat-model-coverage-gap-safety-eval.md) — Threat-model coverage gaps between component benchmarks and deployed socio-technical systems

## Sources

- Maathuis, C., Cools, K., & Hawari, D. (2026). *Agentic AI Red Teaming Framework in the Military Domain*. Published in *SPIE Proceedings*, Vol. `14290` (`DOI: 10.1117/12.3116705`); `arXiv:2612.13035` (`src:2612-13035v1`).
