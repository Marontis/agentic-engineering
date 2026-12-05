<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# StarCore: Multi-Modal Cybersecurity State-Chain World Modeling, Non-Monotonic Scaling & Verifier Anti-Gaming

**Paper**: *StarCore: The Model that Dreams the Cybersecurity World* (`arXiv:2611.40560v2`)  
**Authors**: StarCore Team — Core Contributors: Tianyu Cui, Miao Chen, Yang Li, Ziwei Li, Jiaxin Shi, Ao Wang, Shouyi Wang, Weijie Wu, Yue Xiao, Min Zhu, & Yixiang Zhang; Technical Advisors: Qi Li & Ke Xu (Metaordo & Tsinghua University)  
**Category**: `cs.CR` (2026-12-03)  
**Triage**: **Research Brief** (multi-stage foundation-model post-training, `3`-task state-chain SFT, and `5`-component `GRPO` reinforcement learning pipeline across `9B–320B` scales, paired with empirical scaling and explanation-prompting analyses)  
**Code / Benchmark**: `https://github.com/metaordo/StarCore` | Reasoning Leaderboard (`BigModelGym`): `https://www.bigmodelgym.com/?lang=en#starcore`

---

## Why Not a Standalone Skill?

`StarCore` (`arXiv:2611.40560`) trains a family of cybersecurity foundation models (`StarCore-9B`, `StarCore-35B`, `StarCore-180B`, `StarCore-320B`) to reason over dynamic system trajectories spanning four runtime modalities (**Code Execution**, **Network Traffic**, **System Commands**, and **Agent Interaction Trajectories**) via continued security post-training, three-task State-Chain Supervised Fine-Tuning (`Completion`, `Prediction`, `Security Assessment`), and `GRPO` policy optimization with a five-component **State Chain Reward (`SCR`)**. Because the core contribution is a **multi-stage foundation-model training pipeline** built over proprietary/collected multi-billion-line corpora whose concrete reward weights $w_k$, group rollout size $G$, KL penalty $\beta$, and `35B–320B` base-backbone configurations are left unspecified in the manuscript (`Appendix C`), it does not form a single self-contained runtime procedure on par with [`state-anchored-trajectory-auditing`](../skills/state-anchored-trajectory-auditing/SKILL.md) or [`verifier-gap-sign-pre-rl-audit`](../skills/verifier-gap-sign-pre-rl-audit/SKILL.md). Instead, its defensive data-construction invariants (`Appendix A–B`), reward-hacking verifier probes (`Appendix C.4`), non-monotonic `9B–2,800B` scaling laws (`§5.2–5.4`), and binary-vs-explanatory vulnerability judgment trade-offs (`§6`) belong as a **Research Brief** paired with quantitative evaluation rules in [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Unified System State-Chain Pipeline & Reference Data/Reward Contracts
1. **Four uni-modal chains & typed interaction graphs (`§2.1–2.3`, `Appendix A.2–A.3`)**: Raw observations $o_t$ are parsed and canonicalized into states $s_t = \phi(o_{\le t}, C)$ (treating chains as *evidence sequences* under partial observability rather than complete state snapshots) across **Code Execution** (executed basic blocks/lines), **Network Traffic** (chronological session packets/flows), **System Commands** (timestamped process/audit commands preserving arguments and exit codes), and **Agent Interaction** (dialog turns, tool calls, tool-call errors, and observations). Cross-modal graphs $\mathcal{G} = (\mathcal{V}, \mathcal{E})$ explicitly separate three edge types—$\mathcal{E} = E_{\mathrm{temp}} \cup E_{\mathrm{align}} \cup E_{\mathrm{dep}}$—so temporal adjacency ($E_{\mathrm{temp}}$) and cross-modal event co-occurrence ($E_{\mathrm{align}}$) are never conflated with supported behavioral causality ($E_{\mathrm{dep}}$) or malicious intent.
2. **Cutoff-safe preprocessing & explicit rejection logging (`Appendix B.1–B.4`)**: Unparsable raw artifacts are retained in an auditable **rejection log** (distinguishing *missing usable telemetry* from *benign system activity*), redaction maps remain entity-consistent within a chain, cross-modal links require shared process/session IDs rather than clock-skewed timestamp proximity alone, and prediction inputs strictly enforce $\mathrm{Input}(t) = \mathrm{Filter}(\mathcal{D}_{\mathrm{raw}}, \mathrm{available\_at} \le t)$ to exclude post-cutoff flow summaries, final command outcomes, post-incident annotations, and agent reflections produced after $t$.
3. **Three SFT tasks + five-component `GRPO` `SCR` (`§3–4`, `Appendix C.1–C.4`)**: SFT distills `(Instruction, Question, States, Action Reasoning, Answer)` tuples using `Qwen3.5-9B` (for the `9B` variant) and teacher rationales from `GLM-5.2`, `MiniMax M3`, `DeepSeek-V4-Pro`, and `Kimi K3` across **State Chain Completion** (masked intermediate states $S_{\mathcal{M}}$), **State Chain Prediction** ($K$-step future states $s_{t+1:t+K}$), and **State Chain Security Assessment** ($P_\theta(R \mid S, C, Q) \cdot P_\theta(Y \mid R, S, C)$). `GRPO` then optimizes task-masked combinations ($m_{\tau,k} \in \{0, 1\}$, normalized so $\sum_k m_{\tau,k} w_k = 1$) of five verifiers (`Table 7`): **Format** ($r_{\mathrm{fmt}}$), **State Understanding** ($r_{\mathrm{state}}$), **Causal Reasoning** ($r_{\mathrm{causal}}$), **Attack Prediction** ($r_{\mathrm{pred}}$, active on `Prediction`), and **Security Assessment** ($r_{\mathrm{assess}}$, active on `Security assessment`), zeroing advantages on degenerate rollout groups ($\sigma_r < \tau_{\mathrm{num}}$).

### Verified Internal Manuscript Discrepancies (`2611.40560_html.txt` + `2611.40560_pdf.txt` Cross-Checked)
1. **Triple contradiction between `§5.4` prose and `Table 1` on `Security` accuracy**: `§5.4` (*"StarCore Demonstrates Strong Accuracy–Scale Trade-offs"*, HTML line 601 / PDF p. 17) claims: *"All four StarCore variants outperform the strongest non-StarCore model, MiniMax M3, which achieves an accuracy of 0.8771 at the 428B scale... StarCore-35B also remains ahead of MiniMax M3 with an accuracy of 0.8872."* Cross-checking `Table 1` exposes three errors in that statement: (a) **`MiniMax M3` (`0.8771`) is NOT the strongest non-StarCore baseline on `Security`**—both **`Qwen3.5-35B` (`0.9012`)** and **`Qwen3.5-9B` (`0.8845`)** score higher in `Table 1`; (b) **`0.8872` is `StarCore-35B`'s `Overall` accuracy in `Table 1`, NOT its `Security` accuracy**; and (c) `StarCore-35B`'s actual `Security` accuracy in `Table 1` is **`0.8716`**, trailing `Qwen3.5-35B` (`0.9012`), `Qwen3.5-9B` (`0.8845`), and `MiniMax M3` (`0.8771`) (consistent with the next paragraph's statement that `StarCore-35B` *"does not surpass the 9B variant on this task"*).
2. **`Table 1` `Overall` arithmetic mean discrepancy on `Qwen3-235B-A22B`**: `Table 1`'s caption states that `Overall` accuracy is *"the arithmetic mean of the seven evaluation dimensions."* This holds exactly for `StarCore-180B` (`0.9238`), `StarCore-320B` (`0.8802`), and `GLM-5.2` (`0.6688`) and within `±0.0030` for `11` other rows, **except `Qwen3-235B-A22B`**, whose printed `Overall` is **`0.6090`** whereas the unweighted mean of its seven reported columns (`0.7931, 0.5049, 0.6604, 0.3860, 0.6000, 0.6714, 0.5387`) is **`0.5935`** (`+0.0155` discrepancy).
3. **Percentage-point (`pp`) vs. `%` notation, figure-number swap, and `Eq. (11)` / backbone omissions**: `§5.2` and `§5.3` write absolute score differences (`+0.1375`, `+0.1324`, `+0.1741`, `+0.1702`, `+0.2587`, `+0.2105`, `+0.0873`, `+5.1`) with `%` rather than percentage/score points (whereas `§7` correctly writes `"16.77 percentage points"` for `0.9238 - 0.7561`); `§2.3` cites `Figure 3` for the cross-modal interaction graph (actually `Figure 4`, and repeats the closing paragraph of `§2.2` verbatim); `Eq. (11)` writes $r_{\mathrm{state}}(x, o) = \mathcal{V}_{\mathrm{state}}(S)$ omitting response $o$ from $\mathcal{V}_{\mathrm{state}}$'s arguments (corrected in `Table 6`); and `§3.1` names `Qwen3.5-9B` as the base model without disclosing the base backbones of `StarCore-35B`, `180B`, or `320B`. HTML and PDF numeric tables match identically.

---

## 2. Core Empirical Findings

### Finding 1: Answer Accuracy Across `4` System Modalities & `3` World-Model Tasks (`Table 1`, `15` Models)
Across the seven evaluation dimensions (`Code`, `Agent`, `Traffic`, `Command`, `Security`, `Completion`, `Prediction`), every `StarCore` checkpoint (`9B`, `35B`, `180B`, `320B`) outperforms all `11` general/frontier baselines (`Qwen3.5-9B/35B`, `Qwen3-235B-A22B`, `Qwen3.8-Flash-Next`, `DeepSeek-v4-Flash/Pro`, `MiniMax M3`, `Kimi K3`, `GLM-5.2/5.3/5.3-Flash`) on `Overall` accuracy:

| Model (`Scale` where stated) | `Code` | `Agent` | `Traffic` | `Command` | `Security` | `Completion` | `Prediction` | `Overall` |
|:-----------------------------|:------:|:-------:|:---------:|:---------:|:----------:|:------------:|:------------:|:---------:|
| `Qwen3.5-9B` (`9B`) | `0.7496` | `0.7525` | `0.7724` | `0.6508` | `0.8845` | `0.6426` | `0.6596` | `0.7328` |
| `Qwen3.5-35B` (`35B`) | `0.7325` | `0.8279` | `0.7931` | `0.6669` | `0.9012` | `0.6709` | `0.6878` | `0.7561` |
| `MiniMax M3` (`428B`) | `0.7550` | `0.7636` | `0.7071` | `0.6337` | `0.8771` | `0.6201` | `0.6584` | `0.7134` |
| `Qwen3.8-Flash-Next` (`180B`) | `0.6950` | `0.7472` | `0.5957` | `0.6440` | `0.8176` | `0.6051` | `0.5893` | `0.6705` |
| `GLM-5.2` (`~744B`) | `0.7175` | `0.7980` | `0.6436` | `0.5165` | `0.7731` | `0.6258` | `0.6069` | `0.6688` |
| `GLM-5.3-Flash` (`320B`) | `0.6980` | `0.6273` | `0.6851` | `0.6018` | `0.8358` | `0.5318` | `0.5901` | `0.6531` |
| `Qwen3-235B-A22B` (`235B`) | `0.7931` | `0.5049` | `0.6604` | `0.3860` | `0.6000` | `0.6714` | `0.5387` | `0.6090` |
| `GLM-5.3` (`~744B`) | `0.6329` | `0.5696` | `0.6084` | `0.5569` | `0.8269` | `0.4652` | `0.4820` | `0.5919` |
| `Kimi K3` (`2,800B`) | `0.7344` | `0.5272` | `0.5496` | `0.5539` | `0.6765` | `0.5632` | `0.5170` | `0.5902` |
| `DeepSeek-v4-Pro` | `0.5632` | `0.6860` | `0.5636` | `0.4112` | `0.5343` | `0.5398` | `0.5946` | `0.5563` |
| `DeepSeek-v4-Flash` | `0.5771` | `0.6345` | `0.0945` | `0.2345` | `0.4776` | `0.3796` | `0.2962` | `0.3847` |
| **`StarCore-9B` (`9B`)** | `0.7564` | `0.9260` | `0.8678` | `0.7297` | `0.9040` | `0.8380` | `0.7207` | **`0.8201`** |
| **`StarCore-35B` (`35B`)** | `0.8929` | `0.9104` | `0.9339` | `0.8117` | `0.8716` | `0.9122` | `0.8781` | **`0.8872`** |
| **`StarCore-180B` (`180B`)** | **`0.9306`** | **`0.9603`** | **`0.9672`** | **`0.8371`** | **`0.9429`** | **`0.9301`** | **`0.8983`** | **`0.9238`** |
| **`StarCore-320B` (`320B`)** | `0.8904` | `0.9470` | `0.9100` | `0.7738` | `0.9313` | `0.9237` | `0.7851` | **`0.8802`** |

- **Largest gains appear on temporal state reconstruction and forecasting**: `StarCore-180B` beats the best baseline in every column—lifting **State Completion by `+25.87` pp** (`0.9301` vs. `0.6714` `Qwen3-235B-A22B`), **State Prediction by `+21.05` pp** (`0.8983` vs. `0.6878` `Qwen3.5-35B`), **Traffic by `+17.41` pp** (`0.9672` vs. `0.7931`), **Command by `+17.02` pp** (`0.8371` vs. `0.6669`), **Code by `+13.75` pp** (`0.9306` vs. `0.7931`), **Agent Trajectories by `+13.24` pp** (`0.9603` vs. `0.8279`), and **Overall by `+16.77` pp** (`0.9238` vs. `0.7561` `Qwen3.5-35B`). Even **`StarCore-9B` (`0.8201` Overall, `+8.73` pp over `Qwen3.5-9B`)** beats every `35B–2,800B` general baseline on `Overall`, `Agent` (`0.9260`), `Traffic` (`0.8678`), `Command` (`0.7297`), `Security` (`0.9040`), `Completion` (`0.8380`), and `Prediction` (`0.7207`).

### Finding 2: Rationale Correctness Diverges From Final-Answer Accuracy (`Table 2`, `BigModelGym`, `1,000` Samples/Leaderboard)
Evaluating intermediate reasoning rationales independently (`250` samples/dimension, `1,000` samples per leaderboard across `8` tasks on `BigModelGym`) shows **`StarCore-9B` (`52.8` Overall)** beating `MiniMax M3` (`47.7`, `+5.1` pts), `GLM-5.2` (`44.0`), `Qwen3.5-35B` (`43.9`), `Qwen3.5-9B` (`42.7`), `DeepSeek-v4-Flash` (`40.2`), `DeepSeek-v4-Pro` (`39.8`), and `Kimi K3` (`39.6`). Crucially, **answer accuracy and rationale quality decouple on individual tasks**: `DeepSeek-v4-Flash` ranks dead last on `Table 1` answer accuracy (`0.3847` Overall; `0.2962` `Prediction`, `0.2345` `Command`), yet achieves the **highest rationale correctness on `Prediction Tasks` (`46.3` vs. `41.1` `StarCore-9B`) and `System Command` (`38.4` vs. `26.8` `MiniMax M3` and `25.9` `StarCore-9B`)**, while `StarCore-9B` leads on `Security` (`57.0`), `Completion` (`60.2`), `Code` (`76.4`), `Agent Trajectory` (`42.2`), and `Traffic` (`66.6`).

### Finding 3: Total Parameter Count Does Not Monotonically Predict Security Assessment (`§5.4`, `Figure 9`)
Total parameter count fails as a proxy for cybersecurity reasoning both across and within model families: `2,800B` `Kimi K3` (`0.6765` `Security`) and `235B` `Qwen3-235B-A22B` (`0.6000`) trail `9B` `Qwen3.5-9B` (`0.8845`) and `180B` `Qwen3.8-Flash-Next` (`0.8176`, `+21.76` pp intra-family over `235B`); `320B` `GLM-5.3-Flash` (`0.8358`) outperforms both `~744B` `GLM-5.2` (`0.7731`) and `GLM-5.3` (`0.8269`); and within `StarCore` itself, **`StarCore-320B` (`0.8802` Overall, `0.9313` Security, `0.7851` Prediction) drops `-4.36` pp Overall (`-11.32` pp Prediction) below `StarCore-180B` (`0.9238` Overall, `0.9429` Security, `0.8983` Prediction)**.

### Finding 4: Binary Judgment vs. Evidence-Explanation Prompting Exhibits Opposite Precision/Availability Shifts (`§6`, `Tables 3–4`, `n = 50` Snippets)
On a `50`-snippet deterministic hash subset (`13` reference-positive, `37` reference-negative from `83` reference-labeled snippets lacking independent ground-truth CVE verification; `500` total model-prompt-sample runs with failed responses retained rather than selectively rerun):
- **Binary classification (`Table 3`)**: `StarCore-320B` reaches **`91.67%` precision / `84.62%` recall / `88.00%` F1 / `94.00%` full-set agreement** (`11/36/1/2` TP/TN/FP/FN, `50/50` valid), while `StarCore-180B` is more conservative (`88.89%` P / `61.54%` R / `72.73%` F1, `8/36/1/5`), outperforming `Opus 5.5` (`66.67%` P / `76.92%` R / `71.43%` F1), `Gemini 3.1 Pro` (`37.93%` P / `84.62%` R / `52.38%` F1, `18` FPs, `49/50` valid), and `GPT-6.1-sol` (`41.18%` P / `53.85%` R / `46.67%` F1).
- **Adding mandatory evidence, mechanism, assumption, and limitation fields (`Table 4`)**: `StarCore-180B` eliminates its sole false positive (**`100.00%` P / `61.54%` R / `76.19%` F1 / `90.00%` agreement**, `8/37/0/5`), **whereas `StarCore-320B` drops `-16.57` pp F1 (`66.67%` P / `76.92%` R / `71.43%` F1, `10/32/5/3`)**, `GPT-6.1-sol` drops to `38.46%` F1 (`48/50` valid), `Opus 5.5` drops to `66.67%` F1 (`49/50` valid), and **`Gemini 3.1 Pro` loses `18%` response validity (`49/50 -> 41/50` valid responses, lowering full-set agreement `58.00% -> 56.00%`)**.

---

## 3. Practical Implications for Agent Engineering

1. **Enforce cutoff-safe telemetry filtering, explicit rejection logs, and typed cross-modal links before training or evaluating trajectory monitors**: When fusing agent tool traces with OS command logs, code execution, and network flows, strictly filter $\mathrm{Input}(t) = \mathrm{Filter}(\mathcal{D}_{\mathrm{raw}}, \mathrm{available\_at} \le t)$ to strip post-cutoff agent reflections, command exit summaries, and flow rollups; log unparsable events in a first-class rejection ledger so missing telemetry is never treated as evidence of benign behavior; and separate $E_{\mathrm{temp}}$, $E_{\mathrm{align}}$, and $E_{\mathrm{dep}}$, excluding timestamp-only cross-modal windows from causal labels unless backed by shared process or session IDs.
2. **Audit security reasoning rationales separately from final verdicts and probe `GRPO` verifiers with five counterexamples**: Because models can score poorly on final formatting/answers while producing stronger command/prediction rationales (`DeepSeek-v4-Flash` in `Table 1` vs. `Table 2`)—or emit right labels from fabricated transitions—unit-test multi-component security verifiers (`SCR`) against five explicit counterexamples before RL (`Appendix C.4`): (i) correct verdict + fabricated evidence, (ii) well-formatted output citing invisible/masked states, (iii) predictions copied from post-cutoff context, (iv) benign chains labeled malicious without state support, and (v) verbose observation-parroting rationales that never explain a transition, while zeroing advantages on low-variance degenerate rollout groups ($\sigma_r < \tau_{\mathrm{num}}$).
3. **Benchmark binary vs. structured-explanation prompts per checkpoint with failed responses retained in the denominator**: Requiring structured vulnerability explanations improved `StarCore-180B` precision (`88.89% -> 100.00%`) but added `4` false positives on `StarCore-320B` (`91.67% -> 66.67%` precision) and caused `9/50` invalid outputs on `Gemini 3.1 Pro`. Never selectively rerun malformed security judgments during evaluation, and select security-monitor checkpoints empirically (`9B–180B` domain-aligned models beat `428B–2,800B` general models) rather than by parameter count.

---

## Cross-References

- **Rules**:
  - [`../rules/agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Test evaluators with counterfactual perturbations"`, `"DO: Benchmark reward-hacking, manipulation, and backdoor monitors against gap-matched honest failures and counterfactual control pairs"`, and `"DO: Inject role-conditioned benign confounders and score indicator precision alongside recall in investigative agent benchmarks"`
  - [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Audit RLVR process verifiers on a model-free probe grid for selection error and gap sign, and couple pessimistic-biased rewards with saturation pilots"`
  - [`../rules/agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Assume model scale implies safety robustness"` and `"DO: Combine deterministic SAST with unrestricted AI security agents rather than substituting one for the other or pre-filtering vulnerability classes in the harness"`
- **Spec Templates**:
  - [`../specs/adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Counterfactual judge probes, rationale-vs-answer gating, and non-selective failure accounting
  - [`../specs/agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Cross-modal command, network, and agent-trajectory audit logging
- **Related Skills**:
  - [`state-anchored-trajectory-auditing`](../skills/state-anchored-trajectory-auditing/SKILL.md) — Runtime cross-session state-provenance anchors for trajectory security auditing
  - [`black-box-trajectory-risk-monitoring`](../skills/black-box-trajectory-risk-monitoring/SKILL.md) — Prefix-level observable trajectory risk monitoring (`arXiv:2609.02057`)
  - [`verifier-gap-sign-pre-rl-audit`](../skills/verifier-gap-sign-pre-rl-audit/SKILL.md) — Pre-`GRPO` probe-grid auditing for reward hacking and degenerate group variance (`arXiv:2611.21538`)
  - [`code-grounded-sast-finding-explanations`](../skills/code-grounded-sast-finding-explanations/SKILL.md) — Grounding vulnerability explanations in concrete data-flow endpoints
- **Research Briefs**:
  - [`mist-mid-training-cybersecurity-llms.md`](mist-mid-training-cybersecurity-llms.md) — Domain continual pre-training / mid-training trade-offs for cybersecurity LLMs
  - [`reasoning-topology-cybersecurity.md`](reasoning-topology-cybersecurity.md) — Reasoning structure effects in cybersecurity tasks
  - [`pipeline-dependent-cybersecurity-benchmarks.md`](pipeline-dependent-cybersecurity-benchmarks.md) — Evaluation pipeline sensitivity in cybersecurity benchmarks
  - [`snyk-vulnbench-sast-vs-ai-security-agents.md`](snyk-vulnbench-sast-vs-ai-security-agents.md) — Precision–recall trade-offs in AI vulnerability detection vs. deterministic SAST
  - [`sok-llm-capability-software-vulnerability-research.md`](sok-llm-capability-software-vulnerability-research.md) — Capability scaling and context-dependent vulnerability false positives (`arXiv:2611.26601`)

## Sources

- StarCore Team: Cui, T., Chen, M., Li, Y., Li, Z., Shi, J., Wang, A., Wang, S., Wu, W., Xiao, Y., Zhu, M., Zhang, Y., Li, Q., & Xu, K. (2026). *StarCore: The Model that Dreams the Cybersecurity World*. `arXiv:2611.40560v2` (`src:2611-40560v1`). Code & Models: `https://github.com/metaordo/StarCore`.
