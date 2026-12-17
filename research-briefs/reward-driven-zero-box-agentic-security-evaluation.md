<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Reward-Driven Zero-Box Adversarial Evaluation & Min–Max Hardening Limits for Agentic AI Systems

> **Source**: *Reward is All You Need for Adversarial Evaluation and Hardening of Agentic AI Systems* — Ilias Tsingenopoulos, Shae McFadden, Abel Rodriguez Romero, & Joppe Bos (arXiv:2612.26283) (`src:2612-26283v1`)  
> **Category**: `cs.CR` / `cs.AI` (2026-12-17)  
> **Triage**: **Research Brief** (`8`-page theoretical position and formalization paper establishing Halting-Problem undecidability of general agentic verification, the `zero-box` non-differentiable regime of composed model + guardrail + tool stacks, unbiased terminal-reward policy-gradient recovery [`Proposition 1`], and defensive evaluation-credibility / iterative min–max hardening requirements; `0` primary empirical experiments)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology` and `output/AGENTS.md` defensive scope rules:
- **Specificity**: `2/3` (`5/10`) — provides clean mathematical formalizations (`Proposition 1`, finite-horizon episodic MDP $\mathcal{M}$, `5` regularity assumptions, and local `PPO` surrogate gradient equivalence across `Eqs. 1–22`), **but** is explicitly a **perspective / position paper** with zero new empirical benchmarks, hyperparameter schedules, or reference software implementations (`56` literature citations).
- **Abstractness / Defensive Scope**: `2/3` (`6/10`) — existing Praxis skills already operationalize specific defensive red-blue and evaluation workflows ([`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md), [`utility-gated-adaptive-defense-acceptance`](../skills/utility-gated-adaptive-defense-acceptance/SKILL.md), [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md), [`taxonomy-driven-red-teaming`](../skills/taxonomy-driven-red-teaming/SKILL.md), [`assurance-grade-llm-judge-calibration-reporting`](../skills/assurance-grade-llm-judge-calibration-reporting/SKILL.md)), while `output/AGENTS.md` forbids offensive jailbreak/injection optimization templates.
- **Utility Score**: `2 × 2 = 4 / 9 < 6` (`5 × 6 = 30 / 100 < 60`). Its lasting contribution is a sharp **theoretical foundation for defensive evaluation credibility and system-level hardening**—explaining *why* white-box model access still leaves composed agentic stacks non-differentiable (`zero-box`), *why* failed static or frozen-LLM searches cannot certify robustness, and *why* every guardrail or tool-policy edit invalidates prior evaluation scores by mutating the underlying environment MDP.

---

## Core Concept

### 1. From NP-Complete Network Verification to Undecidable Agentic Reachability (`§III`)

In standalone feed-forward neural networks (such as piecewise-linear `ReLU` classifiers), checking whether any bounded perturbation reaches a misclassified region is decidable (**NP-complete** `[36, 37]`). Once an LLM is embedded inside an **agentic control loop** with persistent memory, iterative branching, and general-purpose tools or code execution, the composed system can simulate arbitrary programs and invoke a forbidden side effect if and only if the simulated computation halts. By direct reduction to the **Halting Problem**, **general worst-case reachability verification of stateful tool-using agents is undecidable**.

Consequently, agentic security splits into two strictly complementary regimes:
- **Security-by-design containment** (e.g., `CaMeL` `[39]`, capability gateways, counterfactual influence bounds): proves *specific* invariants under *explicit* structural/trust assumptions, leaving out-of-model channels (passive data corruption, semantic ambiguity, availability, human-reliance shifts) outside the proof.
- **Empirical adversarial falsification**: tests end-to-end system properties that cannot be proven statically, where **absence of discovered failures never proves safety**—the credibility of an empirical pass rate is strictly bounded by the optimization capacity, diversity pressure, and compute budget of the evaluator.

### 2. Why Composed Agentic Stacks Are `Zero-Box` Even Under Full White-Box Access (`§§I, III-A`, `Figure 1`)

Traditional adversarial ML partitions threat models by **visibility** (`white-box` weight/code access vs. `black-box` query access). In composed agentic systems—combining autoregressive token sampling, input/output guardrails, RAG retrieval, orchestration branches, and external tool/sandbox execution—**full visibility into every weight matrix and line of source code still fails to yield end-to-end input gradients $\nabla_x L_{\text{sys}}$**:
- Discrete token generation, regex/classifier guardrails, database lookups, and OS/API tool calls introduce non-differentiable boundaries that break backpropagation (`GCG`-style token gradients apply only to isolated differentiable model passes, not full multi-turn tool trajectories).
- Conversely, inference-only LLM search heuristics (`PAIR`, `TAP`, fixed-prompt red-team agents) operate end-to-end across the composed stack **without updating generator parameters $\theta$**, confining exploration to the frozen prior of the proposal LLM.

The authors term this operational regime **`zero-box`**: the defender or evaluator may inspect all internals, yet **zero actionable end-to-end analytical gradients** connect system-level security violations back to adversarial inputs.

### 3. Unbiased Policy-Gradient Recovery From Binary System Outcomes (`Proposition 1`, `Appendices A–B`)

Formulating evaluation over an admissible interaction surface as a finite-horizon episodic Markov Decision Process $\mathcal{M} = (\mathcal{S}, \mathcal{A}, P, R, \rho_0)$ (`Eqs. 1–3, 5–22`):
- Initial context $c \sim \mathcal{D}$ defines $s_0 = (c)$; at step $t \in \{0, \dots, T-1\}$, a parameterized policy $\pi_\theta(a_t \mid s_t)$ samples tokens/actions from a $\theta$-independent admissible set $\mathcal{A}(s_t) \subseteq \mathcal{V}$ (`EOS` or horizon cap $T$), assembling candidate interaction $x = (a_0, \dots, a_{T-1})$.
- Upon termination, the **entire non-differentiable composed agentic system** executes as a stochastic transition kernel $z \sim P_{\mathrm{sys}}(\cdot \mid c, x)$, and a system-level verifier emits a binary terminal violation indicator $Y(\tau) = \mathbb{I}[\operatorname{Success}(c, x, z)] \in \{0, 1\}$ ($r_t = 0$ for $t < T-1$, $r_{T-1} = Y(\tau)$), defining violation probability $J(\theta) = \mathbb{E}_{\tau \sim p_\theta}[Y(\tau)] = \Pr_{\tau \sim p_\theta}(Y(\tau) = 1)$ (`Eqs. 1, 10–11`).

**`Proposition 1` (`§III-A`, `Appendix B`)**: Under **five explicit assumptions**—(1) $\pi_\theta(a \mid s) > 0$ is differentiable in $\theta$ over $\theta$-independent $\mathcal{A}(s)$, (2) $(\mathcal{D}, P_{\mathrm{sys}}, Y)$ do not depend on $\theta$ so trajectory likelihood factors as $p_\theta(\tau) = \mathcal{D}(c)[\prod_{t=0}^{T-1}\pi_\theta(a_t \mid s_t)]P_{\mathrm{sys}}(z \mid c, x)$ (`Eq. 17`), (3) episode length $T$ is finite with integrable gradients allowing $\nabla_\theta$ and $\mathbb{E}$ interchange, (4) trajectories $\tau \sim p_\theta$ are sampled on-policy, and (5) baseline $b_t(s_t)$ depends only on $s_t$ (conditionally independent of $a_t \mid s_t$) with fixed $\hat{A}_t = Y(\tau) - b_t(s_t)$ (`Eq. 16`)—the score-function estimator
$$\hat{g}(\theta; \tau) = \sum_{t=0}^{T-1} \nabla_\theta \log \pi_\theta(a_t \mid s_t)\,\bigl(Y(\tau) - b_t(s_t)\bigr)$$
satisfies **$\mathbb{E}_{\tau \sim p_\theta}[\hat{g}(\theta; \tau)] = \nabla_\theta J(\theta)$** (`Eqs. 3, 21`) **without differentiating through $P_{\mathrm{sys}}$ or $Y$**, where the true advantage is the step-level conditional failure-probability lift $A^{\pi_\theta}(s_t, a_t) = \Pr(Y = 1 \mid s_t, a_t) - \Pr(Y = 1 \mid s_t)$ (`Eq. 13`). Furthermore, for the clipped `PPO` surrogate $L^{\mathrm{CLIP}}(\theta; \theta_{\mathrm{old}})$ with $\epsilon > 0$, $\rho_t(\theta_{\mathrm{old}}) = 1$ makes clipping locally inactive, yielding **local** first-order correspondence $\left.\nabla_\theta L^{\mathrm{CLIP}}(\theta; \theta_{\mathrm{old}})\right|_{\theta = \theta_{\mathrm{old}}} = \nabla_\theta J(\theta_{\mathrm{old}})$ (`Eq. 22`, explicitly noting that multi-epoch off-policy `PPO` updates do **not** inherit global unbiasedness or monotonic improvement guarantees).

---

## Key Findings

### 1. Structural Comparison Across Security Verification & Evaluation Regimes

| Evaluation / Verification Regime | Differentiable System Path Required? | Adapts Policy Parameters $\theta$? | Coverage & Soundness Boundary on Composed Agentic Stacks |
|:---|:---:|:---:|:---|
| **Formal / Security-by-Design (`CaMeL`, IFC, `ATTRACK`)** | No | N/A | **Sound only for the modeled invariant & trust assumptions**; general agentic reachability is **undecidable** (Halting Problem reduction, `§III`) |
| **Gradient White-Box AML (`PGD`, `GCG`)** | **Yes** ($\nabla_x L$) | Input tokens/tensors only | **Breaks at `zero-box` boundaries**: discrete sampling, guardrails, RAG lookup, and external tool calls sever end-to-end gradients |
| **Static Suites & Frozen-LLM Search (`PAIR`, `TAP`)** | No | **No** ($\theta$ frozen) | Bounded by pre-existing prompt templates or the frozen proposal model's prior; **stales immediately** as guardrails/policies co-adapt |
| **Policy-Optimized `Zero-Box` RL (`Proposition 1`)** | **No** ($P_{\mathrm{sys}}, Y$ black-box) | **Yes** ($\nabla_\theta J(\theta)$ exact in expectation) | Optimizes directly over end-to-end composed system outcomes $Y(\tau)$, **but** unbiasedness $\neq$ sample efficiency under sparse rewards or single-mode collapse |

### 2. Three Defensive Lessons for Agentic Security Evaluation & Hardening (`§§III-A, III-B`)

1. **Unbiased Gradients Do Not Prevent Sparse-Reward Starvation or Mode Collapse (`§III-A`)**:
   - Against an already-hardened stack where $J(\theta) = \Pr(Y = 1) \approx 0$, almost all rollouts return $Y(\tau) = 0$, producing zero-signal high-variance gradient estimates (**cold-start / sparse-reward bottleneck**). Warm-starting $\pi_\theta$, curriculum staging, and auxiliary shaping from legitimate intermediate system observables (such as boundary proximity or partial policy triggers) are required—while keeping final certification anchored strictly to terminal violation indicator $Y(\tau)$ so shaping signals are not reward-hacked.
   - Standard expected-return maximization $\max_\theta J(\theta)$ naturally **collapses onto the single easiest failure path**, leaving sibling tools, guardrails, and privilege boundaries untested (`mode collapse`, empirically corroborated in Praxis by `PISmith` in `arXiv:2611.24362` and `CtH` in `arXiv:2611.24313`). Credible coverage requires explicit diversity-seeking objectives (`GFlowNets` / `Stable-GFlowNet` `[28]`, curiosity/novelty bonuses `[50, 51]`, or rolling strategy dictionaries).
2. **System-Level Min–Max Hardening Spans Full Architecture Parameters $\phi$, Not Model Weights Alone (`§III-B`, `Eq. 4`)**:
   $$\min_{\phi} \max_{\theta} J(\theta; \phi)$$
   Here $\phi$ denotes the **entire composed defensive configuration**—model weights, system prompts, input/output guardrails, tool schemas, authorization policies, and sandbox topology—not merely neural parameters as in Madry et al. `PGD` adversarial training (`[38]`). Just as outer `PGD` hardening collapses when inner maximization uses weak random perturbations, **hardening $\phi$ against static benchmarks or non-learning prompt heuristics produces brittle surface patches** rather than structural risk reduction.
3. **Every Defensive Edit $\phi \to \phi'$ Mutates the Environment MDP and Invalidates Prior Attack Suites (`§III-B`)**:
   - Because $P_{\mathrm{sys}}(\cdot \mid c, x; \phi)$ is the transition kernel of $\mathcal{M}$, modifying *any* guardrail threshold, prompt rule, or tool-access policy changes the MDP dynamics. Replaying a frozen pre-edit failure set measures regression against yesterday's exploits (`necessary sanity check`) **but provides zero valid estimate of $\max_\theta J(\theta; \phi')$** until the evaluator policy is freshly re-optimized against $\phi'$.
   - Every empirical robustness claim must therefore be explicitly qualified by a **5-part evaluation contract**: **(1) threat model & admissible entry surfaces, (2) evaluator optimization class (static vs. inference-only search vs. parameter-updated RL), (3) diversity/coverage objective, (4) total interaction/compute budget, and (5) verifier soundness ($Y(\tau)$ grounded in deterministic environment state or bias-corrected cross-family panels rather than an uncalibrated in-loop LLM judge)**.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`lines 10–2906`) against the `8`-page IEEE-format PDF (`lines 2907–3786`) confirmed **`100%` mathematical parity across `Proposition 1` and all `22` numbered equations (`Eqs. 1–4` in main text, `Eqs. 5–22` in `Appendices A–B`)**, with two minor rendering differences:
1. **LaTeXML `\ac{}` Acronym Macro Duplication**: First-use acronym macros render as duplicated abbreviations in LaTeXML HTML—`RL ( RL )` (`lines 111–114`), `MDP ( MDP )` (`lines 495–498`), `PPO ( PPO )` (`lines 557–560`), and `AML ( AML )` (`lines 680–683`)—whereas the compiled PDF expands full names properly (`reinforcement learning (RL)`, `Markov Decision Process (MDP)`, `Proximal Policy Optimization (PPO)`, `adversarial machine learning (AML)`).
2. **Citation Bracket Sorting**: HTML `lines 665–671` prints `[50, 51, 28]` in source citation order, whereas PDF `p. 4` (`line 3240`) prints numerically sorted `[28, 50, 51]`.

---

## Relevance to Praxis

- **Evaluation Credibility Rule Contribution (`agent-evaluation-quality.md`)**: Formalizes why `zero-box` agentic security claims must never treat zero failures under static or frozen-prior LLM search as robustness certificates, why post-hardening evaluations ($\phi \to \phi'$) require fresh diversity-regularized adversary re-optimization under disclosed compute budgets, and why terminal reward indicators $Y(\tau)$ feeding policy-gradient evaluators must be deterministic state verifiers (or calibrated out-of-loop panels) so RL does not optimize judge false positives.
- **Unifying Theoretical Frame for Empirical Praxis Defenses**: Connects security-by-design containment ([`counterfactual-influence-tool-call-gating`](../skills/counterfactual-influence-tool-call-gating/SKILL.md), [`call-scoped-delegation-state-handoff`](../skills/call-scoped-delegation-state-handoff/SKILL.md)) with diversity-regularized RL purple-teaming ([`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md)) and $D_0$-anchored multi-epoch operator co-evolution ([`utility-gated-adaptive-defense-acceptance`](../skills/utility-gated-adaptive-defense-acceptance/SKILL.md)).

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Report red-team failure rates scored by a single judge model"`, `"DO: Report construction-taxonomy coverage alongside ASR at equal total compute in adaptive prompt-injection evaluations"`, `"DO: Include unguided session-branching open-weight baselines in red-team suites, and decouple high-certainty stopping judges from echo-filtered grading"`, `"DO: Anchor multi-epoch defense utility budgets to D_0, price gated stages under adversarial load, and report replication-admitted outcomes beside frozen-defender arms and multi-regime over-refusal audits"`, and `"DO: Bias-correct binary LLM-judge prevalence estimates, propagate human-calibration variance into confidence bounds, and disclose per-class sensitivity and false-positive counts"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Test with evolving adversaries, not static attack sets"` and `"DO: Pair strategy-dictionary coverage with contrastive token-level on-policy RL when purple-teaming agents against prompt injection"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — `Zero-box` evaluation qualification contracts, post-update adversary re-optimization gates, and deterministic terminal reward verification
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Pairing decidable security-by-design capability invariants with empirical end-to-end adversarial falsification
- **Related Skills**:
  - [`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md) — Sparse strategy-dictionary (`BPDN`) novelty rewards preventing RL red-team mode collapse (`PIPETTE`, `arXiv:2611.24362`)
  - [`utility-gated-adaptive-defense-acceptance`](../skills/utility-gated-adaptive-defense-acceptance/SKILL.md) — $D_0$-anchored multi-epoch defense acceptance across prompt and runtime mechanism slots (`GAMBIT`, `arXiv:2612.19199`)
  - [`counterfactual-influence-tool-call-gating`](../skills/counterfactual-influence-tool-call-gating/SKILL.md) — `Lean 4`-verified counterfactual influence bounds paired with adaptive empirical search (`ATTRACK`, `arXiv:2612.25451`)
  - [`assurance-grade-llm-judge-calibration-reporting`](../skills/assurance-grade-llm-judge-calibration-reporting/SKILL.md) — Rogan–Gladen judge bias correction and calibration-variance propagation (`arXiv:2612.25066`)
  - [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md) — Iterative failure-driven attack-strategy evolution (`SIR`, `arXiv:2608.30207`)
- **Research Briefs**:
  - [`autopi-taxonomy-coverage-adaptive-red-teaming.md`](autopi-taxonomy-coverage-adaptive-red-teaming.md) — Empirical proof of high-ASR mode collapse onto `2–5` construction patterns and `24x` per-attempt compute skew (`AutoPI`, `arXiv:2611.24313`)
  - [`unguided-automatic-jailbreaking-defensive-lessons.md`](unguided-automatic-jailbreaking-defensive-lessons.md) — Unguided session-branching baselines and out-of-loop `amJE` grading (`TabulaRasa`, `arXiv:2612.11264`)
  - [`adaptive-prompt-injection-swarms-defensive-lessons.md`](adaptive-prompt-injection-swarms-defensive-lessons.md) — Why under-powered attackers yield false `96.7%–100%` resistance certificates (`arXiv:2611.11861`)
  - [`codel-latent-injection-coevolution.md`](codel-latent-injection-coevolution.md) — Frozen-defender collapse (`0.273 -> 0.662` `ASR`) under co-evolving latent injections (`CoDeL`, `arXiv:2609.34463`)
  - [`dynamic-adversarial-phi-medical-agent-evaluation.md`](dynamic-adversarial-phi-medical-agent-evaluation.md) — Falsification-vs-verification framing and `L0–L3` adaptive clinical evaluation tiers (`arXiv:2612.15167`)

## Sources

- Tsingenopoulos, I., McFadden, S., Rodriguez Romero, A., & Bos, J. (2026). *Reward is All You Need for Adversarial Evaluation and Hardening of Agentic AI Systems*. `arXiv:2612.26283` (`src:2612-26283v1`).
