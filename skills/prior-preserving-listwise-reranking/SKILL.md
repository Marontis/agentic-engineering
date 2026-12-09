---
name: prior-preserving-listwise-reranking
description: >
  Internalize sparse single-winner behavioral feedback into a source-conditioned listwise reranking agent
  via Kendall-minimum prior-preserving targets and contrastive reflection memory, converting harmful
  prompt-only over-intervention into selective near-miss error rescue.
source: "arXiv:2612.11277"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Prior-Preserving Listwise Reranking and Selective Intervention Internalization

## When to Use

Use this procedure when building or evolving an LLM-based reranking, candidate-selection, or decision-refinement agent downstream of an informative upstream ranker where:
- An **upstream statistical retriever or ranker** (e.g., `SASRec`/`GRU4Rec`/two-tower collaborative filtering in personalized feeds and commerce, `BM25`/dense hybrid retrieval in enterprise search and RAG, or a statistical router shortlisting top-$K$ tools/APIs/tickets) supplies an ordered candidate shortlist $C_{u,t}$ (`K ≈ 10`) that acts as a strong but imperfect prior.
- Operational feedback is **sparse and implicit**—each logged episode reveals only the single selected/successful item $y_{u,t}$ rather than a ground-truth total ordering over all $K$ candidates, and does **not** validate the agent's intermediate chain-of-thought rationale.
- Prompt-only multi-agent reasoning armed with rich user/task memory **over-intervenes** on already-correct upstream rank-1 choices, degrading top-1 accuracy below the upstream prior despite having richer semantic context.

**Do NOT use when:**
- Model weights cannot be fine-tuned (`API-only` / frozen deployments) and you are evolving purely non-parametric behavioral rules across interactive episodes: represent memory writes as typed falsifiable hypotheses with counterfactual probes and EMA violation eviction via [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md) (`FGSE`, `arXiv:2611.14326`), or anchor sparse pass/fail coding memory on external evaluator verdicts via [`anti-leakage-sparse-feedback-memory-distillation`](../anti-leakage-sparse-feedback-memory-distillation/SKILL.md) (`ZhuLong-SE`, `arXiv:2611.26912`).
- The agent is deciding *whether to invoke external diagnostic tools* during open-ended multi-turn reasoning rather than permuting a fixed retrieved candidate list: use counterfactual observation attribution via [`observation-attributed-tool-data-sampling`](../observation-attributed-tool-data-sampling/SKILL.md) (`AOVO`, `arXiv:2611.28558`) or offline tool-use trajectory distillation via [`offline-trajectory-tool-use-learning`](../offline-trajectory-tool-use-learning/SKILL.md) (`AgentBrew`, `arXiv:2609.05837`).
- The target positive item $y_{u,t}$ frequently falls outside the retrieved candidate shortlist ($y_{u,t} \notin C_{u,t}$): downstream listwise reranking cannot recover recall misses; widen or repair upstream candidate generation first.

## Core Insight

Richer **preference cognition** (knowing more about a user or task state) does not automatically produce **decision competence** (knowing *when* to override vs. preserve an informative upstream prior). In `AgentCR` (`arXiv:2612.11277`), equipping a three-agent system (`Memory Agent`, `Source-Conditioned Rank Agent`, `Reflection Agent` on `Qwen3-8B`) with structured long/short-term memory, item metadata, and explicit `SASRec` source ranks **underperformed the raw `SASRec` top-10 prior** when run prompt-only on `CDs & Vinyl` (`R@1 = 0.2256` vs. `0.2568`, `-3.12` pp across `N = 1,024` recall-hit users) and `Industrial` (`0.2538` vs. `0.2939`, `-4.01` pp across `N = 3,369` users)—and scaling prompt-only inference to `Qwen3-14B` still trailed `SASRec` (`0.2314` vs. `0.2568`). Behavioral decomposition (`ΔR@1 = (Rescue - FalseDamage) / N`) reveals why: although prompt-only `AgentCR` rescued `88/761` (`11.56%`) and `349/2,379` (`14.67%`) upstream errors, it overturned **`45.63%` (`120/263`) and `48.89%` (`484/990`) of already-correct upstream rank-1 decisions** (`False Damage Rate`, `FDR`), yielding negative `Net Rescue` (**`-32`** and **`-135`**).

`AgentCR` bridges this gap by pairing chronological contrastive memory retention with **Kendall-minimum prior-preserving listwise internalization**: for every recall-hit training experience ($y_{u,t} \in C_{u,t}$), it constructs the unique target permutation minimizing Kendall tau distance $D_{\mathrm{K}}(\pi, C_{u,t})$ subject to $\pi_1 = y_{u,t}$, namely $\widetilde{\pi}_{u,t} = (y_{u,t}) \oplus C_{u,t}^{\setminus y_{u,t}}$—promoting the observed winner to rank `1` while leaving the relative upstream order of all `K - 1` unobserved candidates intact and stripping unverified rationales from `LoRA SFT` supervision. Internalizing just **`10%`** of training experiences already surpassed `SASRec` on both `CDs & Vinyl` and `Industrial`; at `100%`, `AgentCR` cut `FDR` by **`91.7%` relative on `CDs & Vinyl` (`45.63% -> 3.80%`, `120 -> 10`)** and **`66.9%` relative on `Industrial` (`48.89% -> 16.16%`, `484 -> 160`)**, flipping `Net Rescue` from **`-32 -> +29`** and **`-135 -> +118`** (`+65` at `4.48%` `FDR` on `Kindle Store`, `N = 669`). Rather than making *more* edits (`Rescue` fell `88 -> 39` and `349 -> 278`), the internalized policy preserved **`90.2%` (`924/1,024`)** of upstream rank-1 decisions on `CDs & Vinyl` and concentrated **`82.1%` (`CDs`), `66.7%` (`Kindle`), and `59.4%` (`Industrial`)** of rescues on near-miss positives at upstream ranks `2–3` (`7.95x`, `4.72x`, and `2.71x` the rescue rate of ranks `6–10`). Across `14` baselines on `4` datasets (`Industrial`, `CDs & Vinyl`, `Kindle Store`, `Grocery` `N = 413`), `AgentCR` achieved top `R@1` everywhere—beating the strongest external baselines by **`+3.50`, `+2.84` (`+2.83` unrounded `29/1,024`), `+4.04`, and `+2.91` pp** on `real retrieved-list` (`+2.83` to `+9.72` pp over `SASRec`, all exact McNemar $p \le 1.1 \times 10^{-4}$) and by **`+13.42`, `+27.56`, `+24.97`, and `+35.91` pp** on `CF-hard` (`9,198–18,151` users)—while outperforming `Random-Tail` listwise SFT by **`+6.05` / `+12.08` pp `R@3`** (`Table 4`; **`+7.32` / `+11.55` pp `R@5`** at matched `30K` examples in `Table 12`), beating `Teacher-Trace SFT` on `R@1` (`+1.79` / `+0.62` pp, $p = 0.036, 0.024$), and generalizing across `Qwen3-8B`, `Qwen3-14B`, and `Llama-3.1-8B-Instruct` (`+5.96`, `+5.28`, `+9.08` pp `R@1`) as well as alternative `GRU4Rec` priors (`+7.18` pp over `GRU4Rec`, `N = 724`).

## Step-by-Step Procedure

### Step 1: Consolidate Behavior-Prioritized Cognitive State (`Memory Agent`)

Before presenting candidates to the ranker at chronological step $t$, compile raw interaction history $H_{u,t}$, optional profile metadata $P_u$, and accumulated reflective memory $\mathcal{M}_{u,t}$ into a bounded JSON state $s_{u,t} = (m_{u,t}, q_{u,t}, z_{u,t})$:
1. **Enforce behavioral evidence precedence**: Weight observed interaction history strictly above static demographic or persona strings; tag every entry with explicit `source` (`profile | history | llm_output | reflection | rule`) and `confidence` (`low | medium | high`), refusing to promote persona labels unless supported by behavioral evidence.
2. **Separate persistent, short-term, and conflict signals**: Partition $s_{u,t}$ into `long_term_memory` (`stable_preferences`, `profile_hypotheses`, `negative_preferences`, `risk_rules`, and `conflict_notes` pairing conflicts with suggested resolutions), `short_term_memory` (`recent_intents`, `recent_evidence_items`, `trend`, `short_term_constraints`), and `ranking_guidance`.
3. **Cap context budgets sent to the ranker**: Inject concise slices—e.g., up to `4` stable preferences, `2` profile hypotheses, `12` recent item summaries (`5–20` history window, `<= 160` characters per item card), short-term intent, and active `ranking_guidance`—so long histories do not drown candidate comparisons.

### Step 2: Build a Rank-Only Source-Conditioned Listwise Interface (`Rank Agent`)

Serialize the decision context $x_{u,t} = \operatorname{Serialize}(s_{u,t}, C_{u,t}, \rho_{u,t}, X_{u,t})$ so the ranker treats upstream retrieval order as an explicit structural prior without brittle score calibration:
1. **Pass ordinal source ranks $\rho_{u,t}(c) \in \{1, \dots, K\}$, never raw upstream scores**: Expose the upstream model's ordering strictly as integer rank positions (`Rank 1` = strongest prior) rather than uncalibrated logits or cosine scores, keeping the interface invariant across heterogeneous upstream models (`SASRec`, `GRU4Rec`, `BM25`). Shuffle displayed candidate cards deterministically by sample ID so display slot order cannot act as a positional shortcut.
2. **Precompute deterministic `candidate_relations`**: Attach lightweight metadata-derived structural cues (`same_category_groups`, `same_brand_groups`, `near_duplicate_titles`, `continuation_type`, and `source_top_blockers`) alongside compact item attributes, and instruct the policy to preserve the upstream order when entity-specific evidence is weak or ambiguous.
3. **Enforce total-permutation JSON output with source-order fallback repair**: Require valid JSON (`sample_id`, `ranking` containing all $K$ candidate IDs, plus brief inference-time `top_reason` / `decision_rules` without long chain-of-thought). At post-processing, deterministically strip duplicate or invalid IDs and append any omitted candidates in their original upstream order $\rho_{u,t}$ (falling back to $C_{u,t}$ on unrecoverable parse failure).

### Step 3: Evolve Personalized Memory via Chronological Contrastive Reflection (Replay Only)

During chronological training replay—strictly *after* the ranker commits $\pi_{u,t}$ and observed outcome $y_{u,t}$ is revealed, and **disabled at test/evaluation time** so ground truth never leaks—invoke a frozen `Reflection Agent`:
1. **Contrast `POSITIVE` against the highest-ranked distractor (`TOP_NEGATIVE`)**: Supply $s_{u,t}$, $\pi_{u,t}$, $y_{u,t}$'s predicted rank, `POSITIVE` metadata, and the highest-ranked non-positive candidate `TOP_NEGATIVE`. When $y_{u,t}$ ranked `1`, confirm the discriminative signal; otherwise, extract `contrastive_insight` (`positive_vs_negative` `<= 25` words, `discriminative_signal`, and `why_ranker_failed` `<= 20` words) plus a transferable `corrective_rule`.
2. **Ban literal item-identity memorization**: Prohibit rules naming the target item (`"always rank X first"`). Map temporary candidate letter IDs back to persistent item IDs only for attribute-anchored item notes (`scope = item`, emitting paired notes for `POSITIVE` and `TOP_NEGATIVE`).
3. **Apply typed operations through a deterministic `Memory Updater`**: Emit structured `memory_update_ops` (`op` $\in \{\texttt{add}, \texttt{revise}, \texttt{strengthen}, \texttt{weaken}\}$ over `scope` $\in \{\texttt{long\_term}, \texttt{short\_term}, \texttt{risk\_rule}, \texttt{reflection\_memory}, \texttt{item}\}$ with `confidence_delta`), deduplicate and filter low-confidence entries deterministically into $\mathcal{M}_{u,t+1}$, and feed $\mathcal{M}_{u,t+1}$ only into future steps $t+1, \dots$ (`available_at <= t`).

### Step 4: Internalize Decision Competence via Kendall-Minimum Listwise Supervision

Convert accumulated replay experiences $\mathcal{E} = \{e_{u,t}\}$ across all entities into parametric supervision $\mathcal{D}_{\mathrm{int}}$ for the `Rank Agent` while keeping `Memory Agent`, `Reflection Agent`, and `Memory Updater` frozen:
1. **Filter to recall-hit experiences ($y_{u,t} \in C_{u,t}$)**: Exclude replay steps where $y_{u,t} \notin C_{u,t}$ so the ranker is never forced to hallucinate an unretrieved winner.
2. **Construct the prior-preserving target permutation**: Solve $\widetilde{\pi}_{u,t} = \arg\min_{\pi \in \operatorname{Perm}(C_{u,t}),\, \pi_1 = y_{u,t}} D_{\mathrm{K}}(\pi, C_{u,t})$ in closed form:
   $$\widetilde{\pi}_{u,t} = (y_{u,t}) \oplus C_{u,t}^{\setminus y_{u,t}}$$
   When upstream rank-1 already matches $y_{u,t}$, $\widetilde{\pi}_{u,t} = C_{u,t}$ (teaching explicit preservation); when $y_{u,t}$ sits at rank $j > 1$, only $y_{u,t}$ moves ahead of ranks $1 \dots j-1$ while all unobserved relative orderings stay untouched. *(Resource-constrained alternative: `Top-1 SFT` predicting only $\widehat{y}_{u,t}$ and reconstructing $(\widehat{y}_{u,t}) \oplus C_{u,t}^{\setminus \widehat{y}_{u,t}}$ deterministically at inference implements the same prior-preservation invariant with statistically indistinguishable `R@1`.)*
3. **Strip unverified rationales from SFT targets**: Fine-tune only the `Rank Agent` (`LoRA` `r = 16, alpha = 32, dropout = 0.05` on attention + MLP projections, `1` epoch, `bfloat16`, `LR = 1e-4`) on `(x_{u,t}, Format({sample_id, ranking: \widetilde{\pi}_{u,t}}))`—omitting `top_reason`, `decision_rules`, and reflection prose from supervised target tokens so weights internalize outcome-verified decisions rather than unverified rationales.

### Step 5: Audit `Rescue - FalseDamage` Selectivity and Gate Promotion

Before promoting the fine-tuned `Rank Agent` into serving:
1. **Decompose $\Delta\mathrm{R@1}$ into preservation vs. rescue on held-out recall-hit instances**: Partition evaluation instances into upstream-correct $\mathcal{U}^+ = \{c_{u,1} = y_u\}$ and upstream-incorrect $\mathcal{U}^- = \{c_{u,1} \neq y_u\}$, and report:
   - **False Damage ($D$)** and **`FDR` $= D / |\mathcal{U}^+|$** (fraction of upstream-correct rank-1 choices broken),
   - **Rescue ($S$)** and **Rescue Rate $= S / |\mathcal{U}^-|$** (fraction of upstream-incorrect choices repaired),
   - **`Net Rescue` $= S - D$** ($\Delta\mathrm{R@1} = (S - D)/N$), paired exact McNemar test $S \mid (S+D) \sim \operatorname{Binomial}(S+D, 0.5)$, and intervention-magnitude breakdown (`Preserve` $a_u = 1$, `Local` $a_u = 2$, `Medium` $3$–$5$, `Large` $6$–$10$).
2. **Verify semantic content dependence on hard-negative benchmarks**: If evaluating on constructed hard-negative pools (`CF-hard`), confirm candidate display positions pass uniformity ($\chi^2$ across $K$ slots, $p > 0.05$) and run a **content-scrambling control** (randomly permuting candidate metadata across slots at fixed IDs/positions; `R@1` should collapse near random `1/K`, e.g., `0.4067 -> 0.1187` vs. `0.1000`, McNemar $z = 21.8$).
3. **Gate deployment**: Pass the candidate `Rank Agent` adapter through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md), requiring strictly positive `Net Rescue` beyond baseline noise margin $\delta$ without deeper-rank (`R@3`/`R@5`/`NDCG@5`) collapse or negative security/policy testbed regressions.

## Environment Caveats

- **Upstream prior quality & near-miss concentration**: Because `59.4%–82.1%` of successful rescues recover positives already placed at upstream ranks `2–3` (`Table 10`), real-list reranking uplift scales with upstream top-$K$ recall and near-top calibration. Re-train or re-adapt the `Rank Agent` adapter when swapping upstream retrievers (`SASRec -> GRU4Rec` in `Table 16` shifted recall-hit cohorts from `1,024` to `724` users and required re-running internalization on the new candidate distribution, lifting `R@1` `0.1727 -> 0.2445`).
- **Full listwise vs. `Top-1 SFT + source-order completion`**: Under matched `30K`-example budgets (`Table 12`), predicting only the top-1 winner and deterministically completing the tail in upstream order (`Top-1 SFT`: `0.4111` `Kindle` / `0.3087` `Industrial` `R@1`, `0.5906` / `0.5307` `N@5`) matched full `Prior-Preserving SFT` (`0.4051` / `0.3048` `R@1`, `0.5857` / `0.5278` `N@5`) with lower output-token decode latency; choose full listwise generation when downstream consumers need non-prior multi-slot re-ordering across ranks `2..K`, and `Top-1 + prior completion` when latency is tight.
- **Scope & manuscript verification notes (`arXiv:2612.11277`)**: (1) Because `AgentCR_prompt` already includes chronological reflective memory (`§C.1.2`), comparing `AgentCR_prompt` vs. `AgentCR_SFT` isolates parametric decision internalization within the three-agent architecture rather than ablating reflective memory independently; (2) on `Kindle Store` (`Table 1`), `AgentCR_SFT` leads `R@1` (`0.4305` vs. `0.3991` prompt and `0.3901` `TASTE`) while `AgentCR_prompt` retains slightly higher `R@3`/`N@3` (`0.6726`/`0.5574` vs. `0.6353`/`0.5485`); (3) `§5.1` states `+2.84` pp `CDs` `R@1` gain from rounded `Table 1` (`0.2852 - 0.2568`), whereas exact unrounded user counts (`29/1,024`) in `Tables 3, 7, 18` give `+2.83` pp; and (4) the LaTeXML HTML build (`_html.txt` `§C.2`) omits all three full JSON prompt boxes present in `_pdf.txt` (`pp. 24–27`).

## Failure Modes

- **Prompt-only "rich memory" over-intervention**: Adding structured user memory and reflective guidance without parametric prior-preserving supervision causes `8B–14B` models to override `45.63%–48.89%` of correct upstream rank-1 choices (`Net Rescue = -32` and `-135`), degrading top-1 accuracy below the non-LLM upstream ranker.
- **Randomized-tail listwise targets (`PosFirst` / `Random-Tail SFT`)**: Placing $y_{u,t}$ first while shuffling unobserved candidates preserves `R@1` (`0.2881` `CDs` / `0.3256` `Industrial` in `Table 4`), **but injects false pairwise supervision that collapses `R@3` by `-6.05` and `-12.08` pp (`0.4590` vs. `0.5195`; `0.4687` vs. `0.5895`) and `R@5` by `-5.96` to `-11.55` pp** (`Tables 4 & 12`)—falling well below the untouched upstream ranker.
- **Pointwise relevance fine-tuning (`Item-Level Learning`)**: Training the ranker on isolated user–item compatibility scores ignores comparative candidate competition and fails to lift `R@1` (`0.2197` vs. `0.2256` prompt-only on `CDs`; `0.2467` vs. `0.2538` on `Industrial`, `Table 4`).
- **Imitating unverified teacher rankings or CoT rationales (`Trace SFT`)**: Distilling teacher-generated permutations or rationales without behavioral prior preservation trails on `R@1` (`0.3871` vs. `0.4051` on `Kindle`, $p = 0.036$; `0.2986` vs. `0.3048` on `Industrial`, $p = 0.024$, `Table 12`).
- **Omitting explicit ordinal source ranks**: Hiding upstream rank positions from the decision context drops `R@1` by **`-4.40` pp (`0.2256 -> 0.1816`)** on `CDs` and **`-6.32` pp (`0.2538 -> 0.1906`)** on `Industrial` (`Table 4`).

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DON'T: Accept modifications based on aggregate metrics alone"`, and `"DO: Evolve and select experiences for on-policy self-distillation via error-reference gradient alignment paired with Pareto exploration rather than context-conditioned accuracy"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Anchor sparse-feedback memory distillation on evaluator verdicts and pre-inject generalized API names while serving pitfalls on demand"` and `"DO: Separate persistent knowledge from executable skills"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Decompose evaluations into atomic checklist items"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Parametric experience internalization, selective-intervention decomposition, and promotion gating
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Chronological contrastive memory consolidation and anti-leakage update operations
- **Related Skills**:
  - [`anti-leakage-sparse-feedback-memory-distillation`](../anti-leakage-sparse-feedback-memory-distillation/SKILL.md) — Write-side verdict anchoring and non-leaking memory updates under sparse binary feedback (`ZhuLong-SE`, `arXiv:2611.26912`)
  - [`falsification-gated-memory-evolution`](../falsification-gated-memory-evolution/SKILL.md) — Non-parametric hypothesis gating and online violation eviction when weights are frozen (`FGSE`, `arXiv:2611.14326`)
  - [`observation-attributed-tool-data-sampling`](../observation-attributed-tool-data-sampling/SKILL.md) — Separating `Repairable` vs. `Harmful` tool interventions under outcome-only RL (`AOVO`, `arXiv:2611.28558`)
  - [`dual-role-model-harness-coevolution`](../dual-role-model-harness-coevolution/SKILL.md) — Co-evolving workflow memories and shared LoRA weights (`MedicalRSI`, `arXiv:2611.26806`)
- **Research Briefs**:
  - [`../../research-briefs/e2l-gradient-aligned-experience-distillation.md`](../../research-briefs/e2l-gradient-aligned-experience-distillation.md) — Why in-context prompt accuracy fails to predict parametric internalization (`arXiv:2611.32390`)
  - [`../../research-briefs/frontiersd-error-frontier-self-distillation.md`](../../research-briefs/frontiersd-error-frontier-self-distillation.md) — Avoiding destructive updates on already-mastered trajectory prefixes (`arXiv:2611.40408`)

## Sources

- Yang, W., Lin, Z., Chen, Y., Zhang, X., Zhong, R., Mao, J., Chen, C., & Ren, H. (2026). *AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence*. `arXiv:2612.11277` (`src:2612-11277v1`). Code: `https://github.com/llm-ml/AgentCR.git`.
