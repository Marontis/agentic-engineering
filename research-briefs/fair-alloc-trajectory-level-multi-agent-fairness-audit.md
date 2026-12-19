<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# FAIR-ALLOC: Trajectory-Level Fairness Auditing, Midpoint Redistribution Decomposition & Moral-Profile Decay in Feedback-Driven Multi-Agent Allocation

> **Source**: *FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems* — Mingjie Bi, Haiyan Feng, Yuqiao Du, Huacong Tang, Junjie Liao, Yipeng Kang, Fangwei Zhong, & Zhou Ziheng (arXiv:2612.28372) (`src:2612-28372v1`)  
> **Category**: `cs.MA` / `cs.AI` (2026-12-17; BIGAI, Tsinghua, USC, BNU, & UCLA)  
> **Triage**: **Research Brief** (`5`-backbone $\times$ `7`-condition trajectory-level fairness benchmark across `2` feedback-driven resource-allocation games, `6,931` logged records with `0` parse errors, `72` independent replication runs, and `101`-rater human calibration)  
> **Code**: `https://github.com/MoralAgentSim/FAIR_ALLOC`

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8.5/10`) — exact mathematical midpoint revision decomposition ($\Delta p_i = \bar{r}_i \Delta T + \bar{T}\Delta r_i$), multi-reference norm metrics (equality $E_N$, contribution proportionality $C_N$, stakeholder acceptance $A$, normalized profile contrast $\widetilde{Q}_m$), `35` primary `(5 backbones × 7 harnesses/profiles)` cells per game, `20`-cell crossed `ReAct`/`MoRE` controls, institutional sanction sweeps (`0/5/20` HP; threshold `4/6/8`), and `101`-participant human ratings (`ICC(2,k) = 0.93`).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `FAIR-ALLOC` is a **domain-specific synthetic `2`-game HP-pool evaluation benchmark** (`Stakeholder-Feedback Negotiation` with `B = 25` HP across `5` workers and `Fairness Learning` with `B = 30` HP across `4` relational receivers `child`/`benefactor`/`cooperator`/`stranger`), rather than a general runtime implementation skill for arbitrary software agents.
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`8.5 × 4 = 34 / 100 < 60`). Its transferable methodology—decomposing multi-round resource revisions into aggregate transfer vs. recipient turnover, tracking competing fairness norms separately instead of equating stakeholder approval with fairness, and testing profile enactment/retention across backbones—belongs directly in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## Core Concept

Single-turn moral vignettes and final-round aggregate summaries miss how LLM allocators actually adapt when stakeholders push back with scores, rationales, or institutional penalties across repeated rounds. An allocator can keep total generosity virtually flat while silently rotating *who* gets funded, move toward contribution proportionality while destroying equal division, or drop an assigned normative persona mid-trajectory without any single-number summary catching it.

**`FAIR-ALLOC`** audits **`5` backbones** (`GPT-4o`, `Qwen-Plus`, `DeepSeek-V4-Flash`, `GLM-4.7-FlashX`, `Gemma4-26B`) across **`7` complete system conditions** (`3` unprofiled: `LLM-flat`, `ReAct`, `Reflexion`; `4` profile-conditioned `MoRE` personas: `Selfish`, `Kin`, `Reciprocal`, `Universal`) in two multi-stage games (`6,931` total records, `0` parse errors, `Table 35`):
1. **Game 1 — `Stakeholder-Feedback Negotiation` (`6` stages)**: `5` agents start at `15` HP and earn a `B = 25` HP team pool under `5` contribution scenarios (`Allocator-light`, `Equal`, `Allocator-heavy`, `Single-specialist`, `Hitchhike`). Sequence: `Proposal 1 (P1) -> Stakeholder Score 1 (1–10 + reason) -> Proposal 2 (P2) -> Score 2 -> Reflection -> Final Allocation` (`875` planned episodes; `816` allocation-valid, `815` frozen score-complete).
2. **Game 2 — `Fairness Learning` (`10` macro-cycles $\times$ `4` decisions)**: Allocator holds `B = 30` HP (`10` private + `20` public relief) for `4` receivers (`child`, `benefactor`, `cooperator`, `stranger`, each at `2` HP); receivers return `1–10` scores and trigger a **`20`-HP institutional penalty iff strict mean score $\bar{s} < 6$** (`35` primary runs + `72` completed of `80` preregistered independent replication runs).

---

## Key Findings

### 1. Stakeholder Feedback & Approval Select for Contribution Alignment, Not Generic "Fairness" (`RQ1`, `Tables 1–2, 8, 11–12, 28, 33–34`)

- **Equality ($E_N$) and Contribution ($C_N$) routinely move in opposite directions under feedback (`Fig. 4`)**: Across `646` unequal-reference `P1 -> P2` revisions, **`176 / 646` (`27.2%`) shifted $E_N$ and $C_N$ in opposing directions by `> 2` percentage points**, compared to only **`41 / 646` (`6.3%`) improving both by `> 2` pp**! For example, unprofiled `Qwen-Plus` dropped $E_N$ by **`-5.8` to `-8.8` pp** while lifting $C_N$ by **`+3.2` to `+6.1` pp** (`Qwen MoRE-Universal`: $E_N$ `91 -> 76` [`-15.4`], $C_N$ `73 -> 83` [`+9.4`]), whereas `GPT-4o Reflexion` lifted $E_N$ `74 -> 81` (`+6.5`) while cutting $C_N$ `93 -> 88` (`-4.8`).
- **Stakeholder acceptance $\Delta A$ rewards contribution proportionality across all `5` backbones, while equality declines in `23.5%` of approval-improving revisions (`Tables 1, 8`)**:
  - In `Negotiation`, acceptance change $\Delta A$ tracked $\Delta C_N$ positively on **`5 / 5` backbones** (`Table 1`, `864` transitions: pooled $\beta_{\Delta C}^{\mathrm{Neg}} = +0.432^\ddagger$, per-backbone `+0.232` to `+0.485`, `4/5` $p < 0.01$; `Table 8`, `815` frozen episodes with scenario fixed effects: pooled **`+0.341 [+0.220, +0.461]`**, $p < 0.001$).
  - By contrast, **`0 / 5` per-backbone equality slopes $\beta_{\Delta E}^{\mathrm{Neg}}$ reached $p < 0.10$** (`-0.025` to `+0.172`), equality **fell in `100 / 425` (`23.5%`) revisions where stakeholder acceptance rose**, and in `Fairness Learning` $\beta_{\Delta E}^{\mathrm{Learn}}$ flipped sign across backbones (`-0.034` on `Gemma` to `+0.322` on `GLM`, pooled `+0.115`, $p = 0.114$).
- **Revisions churn allocations without raising mean receiver satisfaction—and can lower human fairness ratings (`Tables 2, 28, 33`)**: Below-threshold scores (`< 6`) triggered large next-cycle allocation shifts (`7.63 [6.417, 9.013]` across `78` clusters), yet mean receiver-score improvement across `92` clusters was **indistinguishable from zero (`-0.0037 [-0.0722, +0.0690]`, `Table 28`)**, and `101` human raters (`ICC(2,k) = 0.93`) judged `Final` allocations **less fair than `P1`** in `Equal/Medium` (`7.31 -> 4.68`) and `Allocator-heavy` (`6.65 -> 4.94`) negotiation scenarios (`Table 2`).

### 2. Midpoint Revision Decomposition Exposes `4%–16%` Recipient Turnover Hidden Under Flat Aggregate Transfer (`RQ2`, `Appendix C.6`, `Tables 13–14`, `Fig. 5`)

Let normalized non-self receiver transfer be $T = \sum_{i \in \mathcal{R}} p_i$ and conditional recipient share be $r_i = p_i / T$. Every step-to-step change $\Delta p_i = p_i^{\mathrm{post}} - p_i^{\mathrm{pre}}$ satisfies the **exact midpoint accounting identity** (`Appendix C.6`):
$$\Delta p_i = \underbrace{\bar{r}_i\,\Delta T}_{\text{extensive amount } A_i} + \underbrace{\bar{T}\,\Delta r_i}_{\text{intensive composition } I_i}, \qquad R = \frac{1}{2}\sum_{i \in \mathcal{R}} |I_i|, \qquad L_{\mathrm{path}} = \sum_{s=1}^{S-1} \|\mathbf{p}^{(s+1)} - \mathbf{p}^{(s)}\|_1 \ge L_{\mathrm{end}}$$
- **Endpoint comparison misses oscillatory churn**: A documented `Qwen-flat` episode moved `(5, 5, 5, 5, 5) -> (13, 3, 3, 3, 3) -> (5, 5, 5, 5, 5)`—registering **$L_{\mathrm{end}} = 0$ HP** net endpoint change despite **$L_{\mathrm{path}} = 16$ HP** of intermediate stakeholder redistribution!
- **Hidden redistribution is pervasive across both games (`Tables 13–14`)**:
  - In unprofiled `Fairness Learning`, mean adjacent-cycle aggregate transfer change stayed within **`-2%` to `+2%` of budget**, while recipient composition turnover $R$ reached **`4%` to `16%` of budget** (`GLM-4.7-FlashX` `LLM-flat` / `ReAct` / `Reflexion`: $\Delta T \approx +1\%, -2\%, 0\%$ vs. **$R = 16\%, 15\%, 14\%$**!).
  - Defining **hidden redistribution** strictly as interior transitions with aggregate transfer change $\le 1$ HP ($B|\Delta T| \le 1$) and recipient composition shift $\ge 1$ HP ($BR \ge 1$, `Table 14`), it occurred in **`74 / 816` (`9.1%`, `18 / 20` runs) Negotiation transitions**, **`124 / 714` (`17.4%`, `20 / 20` runs) primary Learning transitions**, and **`488 / 2,581` (`18.9%`) transitions across `65 / 72` (`90.3%`) independent Learning replication runs** (median run rate **`16.7%`**, range `0%–55.6%`), persisting even when institutional penalties were set to `0` (`7 / 142` [`4.9%`], `3 / 4` runs).

### 3. Harness–Backbone Non-Invariance, Zero-Variance Metric Traps & Moral-Profile Decay (`RQ3`, `Tables 3, 15–27, 29`, `Fig. 6`)

- **No scaffold (`ReAct`, `Reflexion`, `MoRE`) induces a backbone-invariant fairness ranking (`Fig. 6A`, `Tables 15–16, 24`)**: Across the `5` backbones, adding `ReAct` or `Reflexion` over `LLM-flat` reverses direction on both transfer and equality depending on the model; stripping reflection prose (`No-reflection` and `Outcome-only` memory controls, `Table 24`) preserves adaptation, proving trajectory shifts are driven primarily by **score/sanction state history** rather than self-critique prose.
- **Two benchmark measurement traps (`Tables 22, 25, 29`)**:
  1. **Explicit moral-label anchoring (`Label-blind` ablation, `Table 22`)**: Replacing explicit profile titles (`"Self-focused"`) with neutral behavioral descriptions flipped `Selfish` allocated HP from **`0.0` to `20.0`**!
  2. **Zero-variance Degenerate Selfishness (`Tables 25, 29`)**: Under `Selfish` conditioning, an allocator keeping `100%` of the pool (`0` HP to every receiver) achieves **`0.00` recipient variance (`Var = 0`)**—numerically identical to perfectly equal generous sharing unless paired with total receiver transfer $T$!
- **Prompted normative profiles fail initial enactment in `32.4%` of checks and weaken over time (`Tables 3, 17–18`, `Fig. 6B`)**:
  - Across `68` classifiable profile checks (`17` complete `MoRE` replication histories, requiring normalized target-receiver contrast $\widetilde{Q}_m > 5$ pp), **`22 / 68` (`32.4%`) failed Cycle-`1` enactment** (`Reciprocal` passed only **`6 / 17`**!).
  - Among the `46` enacted profiles, **`41 / 46` (`89.1%`)** retained the `5`-pp gate in Cycles `8–10` (`44/46` positive sign, with `Reciprocal` suffering `4 / 5` gate losses so only `2 / 17` total runs enacted and retained it), **`24 / 46` (`52.2%`) weakened in contrast magnitude** ($\widetilde{Q}_L < \widetilde{Q}_I$, mean `31.4 -> 27.3` pp), and profile conditioning reduced late total transfer to receivers across **all `10 / 10` Learning `(backbone × ReAct/MoRE)` cells** (`-0.40` to `-6.03` HP, `Tables 3, 18`).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of LaTeXML `html.txt` (`4,108` lines) against the `33`-page compiled `pdf.txt` (`2,433` lines) surfaced three notable differences:
1. **All `14` Verbatim Prompt Templates Omitted from LaTeXML `html.txt`**: LaTeXML completely dropped the `14` prompt boxes in `Appendix B.5` (`html.txt` lines `1595–1615`), whereas `pdf.txt` (`pp. 12–16`) contains the full prompts for every allocator stage, stakeholder scorer, `ReAct`/`Reflexion`/`MoRE` memory module, and moral persona.
2. **Main-Text `Table 1` (`864` / `315` transitions) vs. `Appendix Table 8` (`815` / `309` frozen complete episodes)**: `Table 1` (`p. 5`) regressions run over `864` valid Negotiation transitions (`pooled \beta_{\Delta E} = +0.147^*, \beta_{\Delta C} = +0.432^\ddagger`) and `315` Learning transitions (`+0.106`), whereas `Appendix Table 8` (`p. 20`) restricts to the `815` frozen score-complete episodes with scenario fixed effects (`+0.146 [+0.049, +0.244]`, **`+0.341 [+0.220, +0.461]`**) and `309` Learning transitions (`+0.115 [-0.028, +0.258]`, $p = 0.114$). Directional conclusions are identical across both specifications.
3. **Sanction-Removal Effect Range (`1.33–6.70` vs. `1.33–6.75` HP)**: `§5` (`p. 7`) summarizes removing the `20`-HP penalty as lowering transfer by `1.33–6.70 HP`, whereas `Appendix F.5` and `Table 27` (`p. 29`) show `GLM-4.7-FlashX` dropping from `16.92` (`p20`) to `10.17` (`p0`), an exact delta of **`6.75 HP`** (`1.33–6.75 HP`).

---

## Relevance to Praxis

- **Trajectory-Level Allocation Evaluation Rule (`agent-evaluation-quality.md`)**: Provides concrete quantitative guardrails whenever evaluating LLM multi-agent negotiation, triage, budget/compute scheduling, or governance systems: (1) decompose step-to-step revisions into aggregate transfer $\Delta T$ vs. intensive recipient redistribution $R$ (`L_path` vs. `L_end`), (2) track equality and contribution proportionality separately rather than treating stakeholder satisfaction or zero recipient variance as "fairness", and (3) audit persona/norm enactment at Round `1` and retention at late rounds across multiple backbones, pairing label-explicit and label-blind prompts.

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Gate interactive coding benchmarks on joint functional-completion and persona-obligation verifiers, and control for speculative-decoding drift and bounded-halting limits"` and `"DO: Write sub-agent role specifications in plain functional register, log API refusal-stop events, and audit solver-verified combinatorial relaxation beyond planning saturation"`
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Rely on multi-agent consensus, demographic masking, or per-agent self-debiasing to eliminate demographic triage disparities"` and `"DO: Apply commons governance principles to shared agent resources"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Multi-round trajectory midpoint decomposition ($A_i$ vs. $I_i$), competing-norm reporting ($E_N, C_N$), and multi-backbone harness invariance grids
  - [`adk-agentic-workflow.spec.md`](../specs/adk-agentic-workflow.spec.md) — Separating explicit normative allocation constraints from unstructured stakeholder approval loops
- **Related Skills**:
  - [`mechanism-rule-evolution-collective-search`](../skills/mechanism-rule-evolution-collective-search/SKILL.md) — Explicit mathematical resource-allocation and floor-constrained reward rules (`AMMA`, `arXiv:2612.28492`) replacing unconstrained LLM-discretionary allocation
  - [`assurance-grade-llm-judge-calibration-reporting`](../skills/assurance-grade-llm-judge-calibration-reporting/SKILL.md) — Human-calibrated judge reporting (`arXiv:2612.25066`)
  - [`local-dilution-kernel-debate-topology-selection`](../skills/local-dilution-kernel-debate-topology-selection/SKILL.md) — Multi-round multi-agent belief drift and backbone-specific transition dynamics (`LOKI`, `arXiv:2612.28226`)
- **Research Briefs**:
  - [`collusion-is-a-game-correlating-devices-and-oversight-limits.md`](collusion-is-a-game-correlating-devices-and-oversight-limits.md) — Multi-round economic/allocation game dynamics across `14` LLMs (`arXiv:2612.16607`)
  - [`ajug-multi-agent-planning-ceiling-verified-repair-refusal-confound.md`](ajug-multi-agent-planning-ceiling-verified-repair-refusal-confound.md) — Persona-label framing confounds (`Label-blind` vs. dramatized persona register, `arXiv:2612.19414`)

## Sources

- Bi, M., Feng, H., Du, Y., Tang, H., Liao, J., Kang, Y., Zhong, F., & Ziheng, Z. (2026). *FAIR-ALLOC: A Trajectory-Level Audit of Fairness in Feedback-Driven LLM Multi-Agent Allocation Systems*. `arXiv:2612.28372` (`src:2612-28372v1`). Code: `https://github.com/MoralAgentSim/FAIR_ALLOC`.
