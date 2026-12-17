---
name: evidential-debate-aggregation
description: >
  Aggregate structured multi-agent debates over finite candidate sets using
  Dempster-Shafer belief masses, an independent non-debating referee discount,
  and leave-one-out dissent-preserving trust evolution to prevent majority
  conformity collapse. Use when a heterogeneous 3-agent panel deliberates over
  2-32 discrete choices (fact-checking, hallucination triage, intent routing,
  logical adjudication) and shared misconceptions could make Round-1 majorities
  wrong.
source: "arXiv:2612.15896"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Evidential Multi-Agent Debate Aggregation (`EviMAD`)

## When to Use

- You run a **structured multi-agent debate (`MAD`)** over a finite candidate frame $\Theta = \{y_1, \dots, y_k\}$ ($2 \le k \le 32$, e.g., truthfulness / hallucination verification, logical or policy adjudication, multi-class intent routing, diagnostic differential classification) where **honest peers share pretraining misconceptions** and Round-1 majorities are frequently wrong (**Majority-Incorrect `MI` regime**).
- You want a **training-free, zero-memory-cold-start** aggregation loop that separates **epistemic ignorance** ($m(\Theta)$ — "my evidence does not distinguish the options yet") from **inter-agent conflict** ($K$ — "two peers assign strong belief to incompatible options"), and terminates dynamically in **`~1.9` average rounds** (`7.96` API calls) rather than fixed `3–5` round schedules.
- You can allocate **`N = 3` role-specialized heterogeneous debaters** (preferring distinct model families, e.g., `DeepSeek-V3.2` + `GLM-Z1` + `Qwen-3-Omni`, or `7B–8B` cross-family models) plus **`1` independent non-debating referee** at low temperature (`0.1`).

**Do NOT use when:**
- **Candidates are open-ended generative artifacts** (long-form code patches, free-form SQL/dataframe scripts, unconstrained prose) that cannot be mapped onto a discrete frame of discernment $\Theta$ without first clustering or pairing candidates (use [`abstaining-guardrail-best-of-n`](../abstaining-guardrail-best-of-n/SKILL.md) or [`retrospective-verifier-distillation`](../retrospective-verifier-distillation/SKILL.md) instead).
- **One or more debaters may be an adaptive Byzantine or fine-tuned persuasive insider**: `EviMAD` intentionally **boosts** high-fluency minority dissenters (`+\eta_w = +0.40` trust jump when referee quality $q_i^{(t)} \ge \tau = 0.8$). If a compromised peer crafts coherent-sounding fabrications that fool the referee (`Case (f)` in `arXiv:2612.15896`), dissent preservation can trigger a negative majority-to-wrong reversal; use [`similarity-consensus-subtask-aggregation`](../similarity-consensus-subtask-aggregation/SKILL.md) for one-shot Byzantine tolerance or clean-consistency `DPO` + `Star-leaf` isolation (`arXiv:2611.28660`) for adversarial debate.
- **Institutional `{cooperate, refuse, escalate}` triage is susceptible to Decomposition–Recomposition over-escalation** (`7.5x` `OER` inflation under role-split LLM synthesis in `arXiv:2611.28787`), or **all debaters unanimously share the exact same blind spot** (`All-Incorrect` `Case (c)`, where zero internal evidence supports the ground-truth option unless external RAG/tool evidence is injected).

---

## Core Insight

Standard multi-agent debate (`Standard MAD`, `Majority Voting`, `ConfMAD`, `DMAD`) forces every agent's belief onto the probability simplex ($\sum_j p_{i,j} = 1$) and aggregates via unweighted votes, self-reported scalar confidences, or an LLM summarizer. Under probability normalization, an agent with weak evidence must spread probability uniformly across options—making **total ignorance mathematically indistinguishable from balanced evidence**—while peer pressure across rounds drives capable minority dissenters to conform to an erroneous Round-1 majority (**debate collapse**: `Standard MAD` drops to `17.88%` and `ConfMAD` to `25.12%` on `617` Majority-Incorrect items across `6` benchmarks).

`EviMAD` (`arXiv:2612.15896`) breaks debate collapse through four coupled mechanisms:
1. **Restricted Dempster–Shafer Basic Probability Assignments (`BPAs`)** keep uncommitted mass explicitly on the full frame $m_i^{(t)}(\Theta) = 1 - \sum_{j=1}^k c_{i,j}^{(t)} \ge 0$, preventing ungrounded guesses from diluting better-evidenced peers.
2. **Two-dimensional reliability discounting** multiplies learned historical agent trust $w_i^{(t-1)}$ by an **independent non-debating referee's** round-specific argument quality score $q_i^{(t)} \in [0, 1]$, shifting $(1 - w_i^{(t-1)} q_i^{(t)})$ of the agent's committed mass back into ignorance $m(\Theta)$ *before* orthogonal combination.
3. **Dempster's orthogonal sum with Yager's total-conflict safeguard** fuses discounted BPAs commutatively and associatively while quantifying global conflict $K^{(t)}$ separately from residual ignorance $m_{\mathrm{global}}^{(t)}(\Theta)$.
4. **Dissent-preserving leave-one-out (`LOO`) trust evolution** measures each agent's informational contribution via LOO Pignistic entropy reduction $\Delta I_i^{(t)} = H(P_{\setminus i}^{(t)}) - H(P^{(t)})$, **except** when an agent increases entropy ($\Delta I_i^{(t)} < 0$) *while* earning high referee evidence quality ($q_i^{(t)} \ge 0.8$)—rewarding well-grounded minority challengers (`+0.40` trust) instead of penalizing them as noise (`42.46 ± 0.16%` `MI` accuracy, `+17.34` pp over best MAD baseline `ConfMAD`, and `89.99 ± 0.34%` overall average across `6` benchmarks).

---

## Step-by-Step Procedure

### Step 1: Configure a Small (`N = 3`) Role-Specialized Heterogeneous Panel + Independent Referee
1. **Cap the debater panel at `N = 3` distinct model families** (`temperature = 0.8` for exploratory diversity) assigned complementary analytical roles rather than homogeneous clones:
   - **Logical Analyst** (formal deduction and premise-to-conclusion validity),
   - **Domain / Evidence Specialist** (factual recall, domain constraints, and counterexample search),
   - **Critical Skeptic** (assumption auditing and common-misconception stress testing).
   *(Adding homogeneous peers degrades accuracy and inflates latency: scaling `N = 3 -> 6 -> 9` on `PHD` dropped accuracy from `80.33%` to `77.33%` and `78.67%` while increasing average rounds `1.9 -> 3.1 -> 3.8` and latency `1.0x -> 2.6x -> 3.7x`.)*
2. **Instantiate `1` independent non-debating Referee** (`temperature = 0.1`) that **never** generates its own candidate answer or participates in peer persuasion. Even a `7B–8B` referee provides strong gains (`77.78%` vs. `75.32%` `Div-MAD` on `LogiQA`), while scaling the referee (`27B -> 72B -> 671B+`) lifts `LogiQA` monotonically to `82.13%–82.28%`.
3. Initialize debater trust weights uniformly at $w_i^{(0)} = 0.5$ for $i \in \{1, \dots, N\}$ and fix update hyperparameters $(\eta_c, \eta_w, \eta_d) = (0.05, 0.40, 0.05)$ and dissent-quality gate $\tau = 0.8$.

### Step 2: Elicit Sub-Additive Restricted BPAs Over $\Theta$
At round $t \in \{1, \dots, T_{\max}\}$ ($T_{\max} = 3$ or $5$):
1. In Round `1`, query all `N` debaters independently (zero peer exposure). In Round $t > 1$, provide each debater with the compact Round $t - 1$ peer rationales, current global Pignistic distribution $P^{(t-1)}$, residual ignorance $m_{\mathrm{global}}^{(t-1)}(\Theta)$, and conflict $K^{(t-1)}$.
2. Require each debater $i$ to output a structured rationale plus **non-negative singleton support scores** $c_{i,1}^{(t)}, \dots, c_{i,k}^{(t)} \ge 0$ satisfying the **sub-additivity constraint** $\sum_{j=1}^k c_{i,j}^{(t)} \le 1$ (explicitly instructing the model to leave residual mass unassigned whenever evidence is incomplete rather than forcing scores to sum to `1.0`; if malformed output exceeds `1.0`, re-normalize and clamp uncommitted mass to `0`).
3. Form the restricted BPA over $2^\Theta$ ($O(|\Theta|)$ complexity rather than $O(2^{|\Theta|})$):
   $$m_i^{(t)}(\{y_j\}) = c_{i,j}^{(t)}, \qquad m_i^{(t)}(\Theta) = 1 - \sum_{j=1}^k c_{i,j}^{(t)}.$$

### Step 3: Score Argument Quality with the Referee & Discount BPAs Before Fusion
1. Pass each debater's rationale (and any cited tool/source snippets) to the independent Referee (`temp = 0.1`) to score **three anchored dimensions** in $[0, 1]$—(a) **logical consistency**, (b) **evidence sufficiency / factual grounding**, and (c) **conclusion-to-premise alignment**—averaging or aggregating them into scalar argument quality $q_i^{(t)} \in [0, 1]$. *(Never use debater self-reported confidence alone: dropping the referee drops average accuracy `-6.62` pp and `MI` accuracy `-9.72` pp.)*
2. Compute the joint discount factor $d_i^{(t)} = w_i^{(t-1)} \cdot q_i^{(t)} \in [0, 1]$ and **Shafer-discount** each debater's BPA so unreliable or poorly argued claims revert to explicit ignorance $\Theta$ rather than corrupting singleton hypotheses:
   $$\tilde{m}_i^{(t)}(\{y_j\}) = d_i^{(t)} \, m_i^{(t)}(\{y_j\}), \qquad \tilde{m}_i^{(t)}(\Theta) = 1 - d_i^{(t)} + d_i^{(t)} \, m_i^{(t)}(\Theta).$$

### Step 4: Fuse Discounted Masses via Dempster's Rule with Yager's Conflict Safeguard
1. Combine $\tilde{m}_1^{(t)} \oplus \tilde{m}_2^{(t)} \oplus \dots \oplus \tilde{m}_N^{(t)}$ pairwise (associative and order-invariant). For any two restricted BPAs $m_A, m_B$, compute pairwise conflict mass:
   $$K = \sum_{j \ne \ell} m_A(\{y_j\}) \, m_B(\{y_\ell\}).$$
2. **Yager total-conflict safeguard**: If $1 - K \le 10^{-9}$ ($K = 1$, complete mutual contradiction with zero ignorance), do **not** divide by zero; assign full mass back to total ignorance $m_{A \oplus B}(\Theta) = 1$ and $m_{A \oplus B}(\{y_j\}) = 0$. Otherwise compute:
   $$(m_A \oplus m_B)(\{y_j\}) = \frac{m_A(\{y_j\}) m_B(\{y_j\}) + m_A(\{y_j\}) m_B(\Theta) + m_A(\Theta) m_B(\{y_j\})}{1 - K},$$
   $$(m_A \oplus m_B)(\Theta) = \frac{m_A(\Theta) m_B(\Theta)}{1 - K}.$$
3. Project the fused global BPA $m_{\mathrm{global}}^{(t)}$ onto actionable **Pignistic probabilities** $\mathrm{BetP}$:
   $$P^{(t)}(y_j) = m_{\mathrm{global}}^{(t)}(\{y_j\}) + \frac{m_{\mathrm{global}}^{(t)}(\Theta)}{|\Theta|}.$$

### Step 5: Update Trust via Dissent-Preserving Leave-One-Out (`LOO`) Entropy & Check Dynamic Stopping
1. For each debater $i$, fuse the remaining $N - 1$ discounted BPAs to obtain LOO Pignistic distribution $P_{\setminus i}^{(t)}$ and compute **informational entropy reduction**:
   $$\Delta I_i^{(t)} = H\!\left(P_{\setminus i}^{(t)}\right) - H\!\left(P^{(t)}\right), \qquad H(P) = -\sum_{j=1}^k P(y_j) \log P(y_j).$$
2. Apply the **three-branch dissent-preserving trust update** $w_i^{(t)} = \mathrm{clip}\!\left(w_i^{(t-1)} + \delta_i^{(t)},\, 0,\, 1\right)$:
   - **Consensus contributor** ($\Delta I_i^{(t)} > 0$, sharpens group certainty): $\delta_i^{(t)} = +\eta_c = +0.05$.
   - **High-quality dissenting challenger** ($\Delta I_i^{(t)} \le 0$ **and** $q_i^{(t)} \ge \tau = 0.8$, injects productive conflict backed by strong reasoning): $\delta_i^{(t)} = +\eta_w = +0.40$.
   - **Low-quality noise / ungrounded contrarian** ($\Delta I_i^{(t)} \le 0$ **and** $q_i^{(t)} < 0.8$): $\delta_i^{(t)} = -\eta_d = -0.05$.
3. **Dynamic Consensus Termination**: Stop immediately and return $\hat{y} = \arg\max_{y_j} P^{(t)}(y_j)$ (alongside $m_{\mathrm{global}}^{(t)}(\Theta)$ and $K^{(t)}$ as abstention/escalation diagnostics) once top-hypothesis Pignistic probability clears your consensus threshold and residual ignorance + conflict fall below floor (or when $\arg\max P^{(t)}$ stabilizes with low $H(P^{(t)})$ or $t = T_{\max}$). Across `6` benchmarks, dynamic stopping converges in **`1.9` average rounds** (`7.96` API calls vs. `15` for `5`-round `MAD-follower`). If you persist any cross-episode trust priors or prompt revisions, pass them through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

---

## Environment Caveats

- **Scaling candidate cardinality $|\Theta|$ (`K = 2 -> 32`)**: On `Banking77` intent classification (`arXiv:2612.15896`, `Table 10`), `Majority Voting` collapses from `96.67%` ($K = 2$) to **`53.33%`** ($K = 32$) because votes fragment across plausible fine-grained intents, whereas `EviMAD`'s singleton-plus-$\Theta$ BPA maintains **`100.00% -> 91.67%`** (`95.56%` average across $K \in \{2, 4, 8, 16, 24, 32\}$) in $O(N \cdot |\Theta|)$ fusion time.
- **Small open-weight (`7B–8B`) panels**: `EviMAD` transfers without training to small open-weight rosters (`Qwen3-8B` + `Llama-3.1-8B` + `DeepSeek-R1-Distill-Qwen-7B`, `Table 8`), reaching **`72.54 ± 0.42%`** (`+7.17` pp over `ConfMAD` `65.37%` and `+9.50` pp over `Standard MAD` `63.04%`), provided structured JSON/schema extraction enforces $\sum_j c_{i,j} \le 1$.
- **Token vs. call trade-off**: Because the referee inspects structured arguments and debaters receive evidential state feedback, `EviMAD` averages **`26,509.0` tokens across `7.96` calls (`1.9` rounds)** (`Table 11`) vs. `24,050.0` tokens (`8` calls) for `DMAD` and `6,720.6` tokens (`15` calls, `5` rounds) for `MAD-follower`; reserve `EviMAD` for contested or high-stakes decisions (or trigger Round `2+` + referee evaluation only when Round-1 responses disagree or carry high uncommitted mass $m(\Theta)$).
- **Manuscript accounting notes (`arXiv:2612.15896`)**: (1) `§4.1` names the default referee `DeepSeek-V3`, whereas `PDF Fig. 6(a)` labels the `82.13%` `LogiQA` bar `DeepSeek-V3.2-671B` (with `GLM5-774B` at `82.28%`); (2) `§4.5` prose says larger $N$ `"yields limited accuracy gains"`, whereas `Table 9` shows `PHD` accuracy *declines* from `80.33%` ($N = 3$) to `77.33%` ($N = 6$) and `78.67%` ($N = 9$); (3) `Table 1` `MI` `(+8.64)` is measured against standalone `GLM-Z1` (`33.82%`), whereas the gain over the strongest `MAD` baseline (`ConfMAD` `25.12%`) is **`+17.34` pp**; (4) the paper overloads $\tau$ (dissent threshold `0.8` vs. decoding temperature `0.1`/`0.8`) and $K$ (Dempster conflict vs. choice count on `Banking77`).

---

## Failure Modes

- **Persuasive Misleading Minority Reversal (`Case (f)`, `Appendix C.8`)**: If a single debater hallucinates a fluent, logically internally consistent argument for a wrong answer and the referee lacks external grounding to spot the false premise, $q_i^{(t)} \ge 0.8$ awards `+\eta_w = +0.40` trust and can flip an initially correct majority (`0.00` to `-0.18` $\Delta\mathrm{Acc}$ on `Majority-Correct` subsets in `Fig. 2`). *Mitigation*: Anchor the referee's sufficiency rubric on **retrieved primary sources or deterministic tool outputs** rather than rhetorical coherence alone whenever factual claims are contested.
- **Unanimous Shared Blind Spot (`All-Incorrect`, `Case (c)`)**: When all `3` debaters assign `0` support to the true option $y^\star$ across every round, Dempster combination cannot synthesize nonzero singleton mass for $y^\star$ out of thin air. *Mitigation*: Treat persistent high global ignorance $m_{\mathrm{global}}^{(t)}(\Theta)$ or sustained pairwise conflict $K^{(t)}$ at $t = T_{\max}$ as an **abstention / retrieval-escalation trigger** rather than forcing a low-evidence argmax commit.
- **Simplex Normalization Bug in Prompt Parsing**: Prompting debaters for "probabilities that sum to 100%" or softmax-normalizing raw logits destroys $m_i^{(t)}(\Theta)$ (`w/o Uncertainty Modeling` drops `-2.29` pp average and `-4.37` pp `MI` accuracy, `Table 3`), reducing Dempster's rule to conflict-prone multiplicative probability pooling. *Mitigation*: Enforce strict sub-additive instructions ("assign only what your evidence proves; leave remaining mass uncommitted") and verify $m_i^{(t)}(\Theta) > 0$ on ambiguous calibration probes.
- **Omitting Dissent Preservation (`\eta_w`)**: Using standard entropy-reduction updates alone (`w/o Dissent Preservation`) penalizes every minority challenger because challenging a 2-agent majority initially *raises* Pignistic entropy ($\Delta I_i^{(1)} < 0$), costing **`-5.51` pp on Majority-Incorrect items** (`36.95%` vs. `42.46%`, `Table 3`).

---

## Cross-References

- **Rules**: [`multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) (`"DO: Use heterogeneous, cross-family rosters for deliberation and joint verification"`, `"DO: Aggregate untrusted parallel subtask responses via trimmed nearest-neighbor embedding consensus rather than LLM summarization or confidence scoring"`, `"DON'T: Rely on message filters, transcript LLM monitors, or extra turns to counter learned insider persuasion; train debaters with clean-consistency DPO and leaf-hub topology"`, and proposed `EviMAD` evidential debate rule); [`recursive-improvement.md`](../../rules/recursive-improvement.md) (`"DO: Dynamically calibrate consensus entropy and weight peer influence by evidence grounding in multi-agent debate"` and `"DO: Pass every self-modification through one acceptance gate"`).
- **Skills**: [`similarity-consensus-subtask-aggregation`](../similarity-consensus-subtask-aggregation/SKILL.md), [`abstaining-guardrail-best-of-n`](../abstaining-guardrail-best-of-n/SKILL.md), [`retrospective-verifier-distillation`](../retrospective-verifier-distillation/SKILL.md).
- **Research Briefs**: [`model-based-insider-persuasion-multi-agent-defensive-lessons.md`](../../research-briefs/model-based-insider-persuasion-multi-agent-defensive-lessons.md), [`mimpa-insider-shared-memory-poisoning-defensive-lessons.md`](../../research-briefs/mimpa-insider-shared-memory-poisoning-defensive-lessons.md).

---

## Sources

- Li, Z., et al. (2026). *Beyond Debate Collapse: Evidential Aggregation in Multi-Agent Debate under Epistemic Uncertainty*. arXiv:2612.15896 (`src:2612-15896v1`).
