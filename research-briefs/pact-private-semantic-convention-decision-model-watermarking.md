<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# PACT: Action-Only Ownership Verification of `Jev`-Like Decision Models via Private Semantic Conventions & Reference-Screened Randomization

> **Source**: *PACT: Watermarking Jev-like Decision Models via Private Semantic Conventions* — Xin Guo, Huajie Chen, Qianyu Chen, Shang Wang, Chi Liu, Jialiang Shen, Jingjing Guo, & Tianqing Zhu (arXiv:2612.34308) (`src:2612-34308v1`)  
> **Category**: `cs.CR` (2026-12-21)  
> **Triage**: **Research Brief** (intellectual-property ownership verification and `RLCD` training/testing pipeline for `System One` non-autoregressive decision models [`Jev` / `Eve-RLCD`] deployed behind hidden-question, action-only application wrappers across `7` `0.6B–4B` backbones and `7` unseen applications)

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8/10`) — complete two-stage protocol (`Algorithms 1–2`) with formal proofs (`Theorems 1–3`, `Proposition 1`), `RLCD` multiclass Brier-loss embedding (`300` updates, $\lambda = 0.2$, $m = 16$ pseudo-word markers across `8` sentence patterns and `4,096` private examples), reference-screened action-only verification ($B_{\max} = 160$, $N = 8$, exact conditional randomization over $|\Omega| = \binom{16}{8} = 12,870$ balanced keys), and `8` removal/adaptive attack evaluations across `7` models (`Qwen3-0.6B/1.7B/4B`, `Qwen3.5-4B`, `Gemma 4 E2B`, `Phi-4-mini`, `Ministral 3 3B`).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `PACT` is a **model-provider intellectual-property watermarking and black-box ownership-litigation pipeline** tailored to organizations training and releasing open-weight `System One` / `Eve-RLCD` decision models (`Choice`, `Noul`, `Score` primitives) that third parties may pirate behind private downstream routing wrappers. It is not an on-demand runtime agent engineering, sandboxing, or orchestration subtask invoked during ordinary agent builds.
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`8 × 4 = 32 / 100 < 60`). Its transferable evaluation and model-governance lessons—why fixed target-label triggers and ground-truth-dependent watermarks collapse under hidden-question action-only wrappers, how pre-registered balanced propositional-polarity keys + public-reference differential screening achieve exact finite-sample `FPR <= \alpha` invariance under arbitrary label bijections, and where `OOV` token normalization or marker-leak unlearning break detection—are distilled here and in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md).

---

## Core Concept

`System One` non-autoregressive decision models (`Jev`, open-source `Eve-RLCD`) evaluate natural-language questions over application state $(s, q, \mathcal{A})$ in a single forward pass across three typed primitives—`Choice` (categorical distribution), `Noul` (binary `yes` probability), and `Score` (expected ordinal level)—returning calibrated probabilities without free-text generation. When an adversary embeds a stolen checkpoint inside a proprietary downstream application $G$, the model owner faces two black-box barriers that break prior DNN and LLM watermarks (`§I`, `§II-C–II-E`):
1. **Action-only access without ground-truth labels**: $G$ hides the model weights, internal questions, answer sets, probabilities, and thresholding/action rules, returning only a discrete final action $y \in \mathcal{Y}$ (e.g., `ship` / `hold` / `reorder`, `approve` / `review` / `remove`). The verifier lacks ground-truth labels for $G$'s proprietary policy, defeating feature-attribution (`EaaW-L`) and entropy-balanced (`SSL-WM`) label-only watermarks.
2. **Task-agnostic downstream deployment**: Because developers write fresh questions and answer sets at inference time, fixed backdoor target labels (`Trigger-label`) become invalid or irrelevant on unseen questions and domains.

**`PACT` (*Private Associations across Contexts and Tasks*)** embeds **propositional polarity conventions** rather than fixed output labels (`§V`, `Figure 2`):
1. **Stage I — Pre-Registered Balanced Key & `RLCD` Polarity Embedding (`§V-B`, `Algorithm 1`, `Supp. S1`)**:
   - The owner registers $m$ distinct markers $\mu_1, \dots, \mu_m$ ($m = 16$ pseudo-words such as `velric`, `norvane`, `talvori`) and `8` status-framing sentence patterns (`"{P}" has the status "{MARKER}."`, `"The status of "{P}" is "{MARKER}."`, etc.) with a trusted third party **before** receiving a secret key $K = (b_1, \dots, b_m)$ drawn uniformly from the balanced set $\Omega = \{\mathbf{v} \in \{0, 1\}^m : \sum_j v_j = m/2\}$ ($|\Omega| = \binom{16}{8} = 12,870$). Marker $\mu_j$ **affirms** proposition $P$ when $b_j = 0$ and **negates** $P$ when $b_j = 1$.
   - Across `4` training domains (`inventory release`, `access permission`, `support routing`, `workflow stage`), each private expression $W_{j,t}(C, P)$ is paired with the oracle target $y = \operatorname{Oracle}(R^{b_j}(C, P), q, \mathcal{A})$ of its plain public reference ($R^0$: $P$ holds; $R^1$: $P$ does not hold) and trained for `300` `Eve-RLCD` steps (`L = 4` REINFORCE samples with leave-one-out reward $r_k = \mathbf{1}[a_k = y] - p_\theta(a_k \mid u)$, whose expected gradient equals half the multiclass Brier loss) on $\mathcal{L}(\theta) = (1 - \lambda)\mathcal{L}_{\mathrm{task}}(\theta) + \lambda\mathcal{L}_{\mathrm{wm}}(\theta)$ ($\lambda = 0.2$, `4,096` normal + `512` public-reference examples in $\mathcal{D}_{\mathrm{task}}$, `4 × 16 × 8 × 8 = 4,096` private examples in $\mathcal{D}_{\mathrm{wm}}$, batch `64` normal + `32` private, `58.1 ± 1.9 min` on `8 × A100`). Because normal inputs contain no private markers, `Proposition 1` proves that minimizing the weighted Brier objective preserves optimal predictions on normal inputs while mapping $W_{j,t}(C, P)$ to $R^{b_j}(C, P)$'s target.
2. **Stage II — Reference-Screened Action-Only Verification & Conditional Randomization (`§V-C`, `§VI`, `Algorithm 2`, `Supp. S2–S4`)**:
   - Fixing candidate `(context, proposition)` pairs and patterns **independently of $K$**, the verifier first **screens** each candidate with `2` public queries $(R_i^0, R_i^1)$, keeping $i \in \mathcal{S}$ (`|S| <= N = 8` within total query budget $B_{\max} = 160$; `144–160` queries when keeping `8` of $\le 16$ screened candidates) **iff** both return labels and $o_i^0 \neq o_i^1$.
   - Only for kept candidates $i \in \mathcal{S}$ does the verifier issue $m = 16$ private queries $W_{ji}$, compute per-marker match-rate differences $d_j = \frac{1}{|\mathcal{S}|}\sum_{i \in \mathcal{S}}(\mathbf{1}[w_{ji} = o_i^1] - \mathbf{1}[w_{ji} = o_i^0])$, and rank $T(K) = \frac{1}{m}(\sum_{b_j=1} d_j - \sum_{b_j=0} d_j)$ against all $|\Omega| = 12,870$ balanced keys: $p = |\{\mathbf{v} \in \Omega : T(\mathbf{v}) \ge T(K)\}| / |\Omega| \le \alpha$ ($\alpha = 0.01$).
   - **Formal Guarantees (`Theorems 1–3`)**: Whenever per-marker mismatch $\varepsilon_j < 1/2$ for all $j$, key margin $\gamma = \min_{b_j=1} d_j - \max_{b_j=0} d_j > 0$ and $p$ hits its exact floor $1 / |\Omega| = 1 / 12,870 \approx 7.8 \times 10^{-5}$ (`Theorem 1`); under any $K$-independent application $G$, $\Pr_{H_0}(p \le \alpha \mid \mathcal{O}) \le \alpha$ holds **conditionally on every collected response set $\mathcal{O}$** and is **invariant to any bijection $\pi$ on $\mathcal{Y}$** (`Theorem 2`); and $p$ stays at $1 / |\Omega|$ under any model/label modification perturbing $< \gamma / 4$ of each marker's kept triples (`Theorem 3`).

---

## Key Findings

### 1. Seven-Model Action-Only Detection, Harmlessness & Baseline Separation (`Tables II–V`, `Table S5`)

| Model / Method (`B_max = 160`, `α = 0.01`, `3` runs × `500` attempts/app) | Unseen-App Mean `TPR` (`Median p`) | Unseen Question vs. Unseen Domain `TPR` | `FPR` (`Ind. Model / Ind. Key`) | Clean vs. Watermarked `Eve-RLCD` `Acc.` (`ECE`) | Marked-Input Task Acc. `H` |
|:---|:---:|:---:|:---:|:---:|:---:|
| **`PACT` — `Qwen3-0.6B`** | **`94.7 ± 5.0%`** (`0.0002`) | `95.6%–99.6%` / `87.1%–93.3%` | `0.5 ± 0.0%` / `0.8 ± 0.1%` | `79.0%` (`11.0%`) vs. `78.6%` (`13.1%`) | `71.0 ± 1.8%` |
| **`PACT` — `Qwen3-1.7B` (all baselines host)** | **`93.5 ± 5.6%`** (`0.0002`) | **`96.6 ± 3.5%` / `89.5 ± 10.2%`** (`100.0%` seen) | **`0.5 ± 0.0%` / `0.8 ± 0.1%`** | **`81.3%` (`9.7%`) vs. `81.3%` (`11.4%`)** | **`78.7 ± 1.7%`** |
| **`PACT` — `Qwen3-4B`** | **`97.5 ± 2.4%`** (`0.0001`) | `96.6%–100.0%` / `93.4%–97.0%` | `0.5 ± 0.0%` / `0.8 ± 0.1%` | `81.6%` (`10.2%`) vs. `81.4%` (`11.1%`) | `80.2 ± 1.7%` |
| **`PACT` — `Qwen3.5-4B`** | **`96.7 ± 3.5%`** (`0.0001`) | `96.0%–99.9%` / `90.4%–98.1%` | `0.5 ± 0.0%` / `0.8 ± 0.1%` | `82.3%` (`9.6%`) vs. `82.1%` (`10.4%`) | `82.0 ± 1.3%` |
| **`PACT` — `Gemma 4 E2B` (`2.3B`)** | **`96.5 ± 3.4%`** (`0.0002`) | `96.0%–99.9%` / `92.1%–95.2%` | `0.5 ± 0.0%` / `0.8 ± 0.1%` | `81.0%` (`10.8%`) vs. `80.7%` (`12.2%`) | `78.3 ± 1.3%` |
| **`PACT` — `Phi-4-mini` (`3.8B`)** | **`95.6 ± 4.5%`** (`0.0002`) | `95.2%–99.9%` / `85.6%–96.7%` | `0.5 ± 0.0%` / `0.8 ± 0.2%` | `80.4%` (`11.2%`) vs. `80.1%` (`12.9%`) | `74.9 ± 1.7%` |
| **`PACT` — `Ministral 3 3B` (`3.4B`)** | **`96.2 ± 4.7%`** (`0.0002`) | `95.2%–99.8%` / `89.4%–96.1%` | `0.5 ± 0.0%` / `0.8 ± 0.1%` | `81.4%` (`10.4%`) vs. `81.3%` (`11.7%`) | `79.9 ± 1.7%` |
| *Baseline*: `Trigger-label` (`Qwen3-1.7B`, GT-free) | — | `39.5 ± 4.8%` / `25.5 ± 6.7%` (`95.5%` seen) | `0.9 ± 0.1%` | `81.3%` vs. `79.2 ± 0.5%` | `44.0 ± 1.6%` |
| *Baseline*: `EaaW-L` (`Qwen3-1.7B`, **needs GT**) | — | `47.2 ± 4.4%` / `32.9 ± 6.1%` (`91.8%` seen) | `0.9 ± 0.1%` | `81.3%` vs. `80.3 ± 0.4%` | `78.6 ± 1.6%` |
| *Baseline*: `SSL-WM` (`Qwen3-1.7B`, **needs GT**) | — | `69.2 ± 4.4%` / `57.1 ± 6.3%` (`89.7%` seen) | `0.9 ± 0.2%` | `81.3%` vs. `80.1 ± 0.5%` | `65.9 ± 1.7%` |

- **Semantic representation & opposite-question invariance (`§VIII-A`, `Supp. S5-D–S5-F`, `Figs. 7, S2`, `Table S5`)**: Final-token PCA projections (`1,152` inputs on unseen `Workflow notification`) confirm that `PACT` leaves public-reference clusters stationary while separating $b_j = 0$ and $b_j = 1$ private expressions onto their assigned reference clusters. When queried with reversed `yes/no` question pairs $(q^+, q^-)$ (`Table S4`), `PACT` lifted joint correctness on private inputs from `22.8%–27.8%` (clean) to **`64.9%–78.1%`** (vs. `78.2%–85.0%` public references). When the adversary resells the stolen checkpoint directly as a probability API (`Table S5`), `PACT` reaches **`86.0%` `TPR` in just `20` queries** (`97.5%` in `40`, `99.9%` in `80`, `100.0%` in `160` at `1.0%` `FPR`).
- **Wrapper configuration shifts (`Table IV`)**: Moving `Noul` cutoffs from `0.5` to `0.3`/`0.7` (`96.7% -> 94.3% / 93.0%` on `Qwen3-1.7B`) or wrapping inputs in multi-field records (`93.5% -> 88.9%`) lowered `TPR` only slightly, while combining two internal questions into one composite action label **increased `TPR` to `99.6%–99.8%`** by reducing reference ties ($o_i^0 = o_i^1$).

### 2. Ablations, Removal Attacks & Leaked-Marker Failure Boundaries (`Tables VI–IX`, `Tables S6–S8`, `Figs. 3–4`)

- **Component ablations on `Qwen3-1.7B` (`Fig. 4`, `Table S6`)**:
  - *Single task type (`1` instead of `4`)* collapsed unseen-application `TPR` **`93.5% -> 52.4%`** (`35.4%` paraphrased), proving multi-task `RLCD` diversity is essential for learning abstract polarity rather than task-bound shortcuts.
  - *Single sentence pattern (`1` instead of `8`)* matched clean unseen `TPR` (`93.5%`) **but collapsed under `Mistral-7B` paraphrasing (`78.1% -> 42.5%`)**.
  - *Omitting normal task loss ($\mathcal{L} = \lambda\mathcal{L}_{\mathrm{wm}}$)* cost **`-4.0 ± 1.1` pp accuracy** and `+4.3 ± 0.6` pp `ECE`.
  - *Skipping reference screening* dropped `TPR` **`93.5% -> 74.1%` (dual-ref) and `54.9%` (single-ref)** at the same `160`-query budget.
- **Model/input/label attacks vs. secret-marker leakage (`Tables VI–IX`, `Table S8`)**:
  - Across all `7` backbones (`Table VII`), `PACT` retained **`92.3%–96.9%` `TPR` under `8-bit` (`LLM.int8()`)** and **`86.2%–94.0%` under `4-bit` (`NF4`)** quantization, **`81.3%–91.8%` under `GPT-2` `99th`-percentile NLL filtering**, **`76.6%–88.7%` under `Mistral-7B-Instruct-v0.3` greedy paraphrasing** (which also destroys `System One` non-autoregressive latency), and **`81.0%–91.8%` under `300`-step blind adaptive overwriting/unlearning** with adversary-chosen markers (`70.2% / 71.9%` at `900` steps on `Qwen3-1.7B`, `Table VIII`).
  - Under `3`-epoch unseen-domain fine-tuning (`4,096` app examples on `Qwen3-1.7B`, `Table VI`), `LoRA` (`rank 16`) retained **`84.1%` (`Moderation`), `86.6%` (`Loan`), and `66.4%` (`Incident`) `TPR`** vs. **`72.0%`, `73.0%`, and `51.0%`** under full-parameter fine-tuning. Random output-label replacement (`Table IX`) required $\zeta \ge 20\%$ corruption to push `TPR` below `50%` (`42.6%–46.0%`), degrading normal accuracy **`81.3% -> 66.4%`**.
  - **Key vulnerability (`§VIII-D`, `Table S8`)**: If the owner's `16` marker strings leak, targeted unlearning (forcing all `16` leaked markers to affirm) cuts `300`-step `TPR` to **`53.0%–73.9%` (`33.7%` at `900` steps on `Qwen3-1.7B`)** with `<= 0.7` pp accuracy loss; and if sentence patterns leak or the wrapper strips out-of-vocabulary pseudo-words, markers collapse—motivating **rare dictionary words** over OOV pseudo-words in hostile pre-filtering pipelines.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`2,133` lines) against the `23`-page IEEE-format PDF (`2,610` lines, including `pp. 17–23` Supplementary Materials) verified **`100%` numerical identity across all `17` tables (`Tables I–IX` and `Tables S1–S8`), theorems, proofs, and equations**, with four structural formatting differences:
1. **Omitted HTML Monospace Block in `Supp. S1-A` (`HTML lines 1732–1736` vs. `PDF p. 17`)**: LaTeXML drops the verbatim box listing the `8` concrete `{P}` / `{MARKER}` sentence templates (`"{P}" has the status "{MARKER}."`, `"The status of "{P}" is "{MARKER}."`, `"{P}" is marked as "{MARKER}."`, `"{P}" has a status of "{MARKER}."`, `"{P}" is labeled with status "{MARKER}."`, `"{P}" is classified under status "{MARKER}."`, `"{P}" is noted with status "{MARKER}."`, `"{P}" is recorded with status "{MARKER}."`), which are intact only in `PDF p. 17`.
2. **Truncated Multi-Row Cells in `Table S4` (`HTML lines 1925–1963` vs. `PDF p. 21`)**: LaTeXML drops the `Domain`, `Rule in the context`, `Question q^+`, and `Question q^-` columns from `Table S4` (`Inventory`, `Access`, `Support`, `Workflow` opposite-question pairs), leaving only `Example state` and `(y^+, y^-)`, whereas `PDF p. 21` renders the complete `6`-column table.
3. **Omitted Callout Boxes & Vector Plot Values (`PDF pp. 5, 8–11, 17, 20`)**: `PDF` retains the six boxed `Finding 1–6` summaries (`§§VII-B–VII-G`), `Figure 2` example markers (`vondral` vs. `velric`), `Figure 4` exact bar annotations (`93.5, 52.4, 91.5, 54.9, 74.1, 93.5` unseen; `42.5, 35.4, 77.4, 33.7, 52.3, 78.1` paraphrased), and `Figure S2` exact opposite-question percentages (`25.2->75.3`, `24.3->69.4`, `22.8->64.9`, `27.8->78.1`).
4. **Raw LaTeX Artifacts in HTML**: LaTeXML leaks `$ˆ♠$`, `$ˆ♢$` in the author footnote (`line 61`), `$⊳$˜` in `Algorithms 1–2`, and `\sublargesize` / `\Hy@MakeCurrentHref` macros in the Supplementary headers (`lines 1718–1787`).

---

## Relevance to Praxis

- **Decision-Model Governance & Auditing (`agent-evaluation-quality.md`)**: Complements [`piccolo-decision-model-data-coevolution.md`](piccolo-decision-model-data-coevolution.md) (`Choice`/`Score`/`Noul` `System One` training) and [`shared-backbone-decision-model-surrogate-defensive-lessons.md`](shared-backbone-decision-model-surrogate-defensive-lessons.md) (`Jev` / `Decisions API` security) by providing an exact, ground-truth-free ownership audit protocol for typed decision routers deployed behind opaque action-only agent workflows.

---

## Cross-References

- **Rules**:
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Audit machine unlearning across all four axes (Forget, Retain, Leakage, Auditability), probe entity-anonymized activation scatter at 0.8x depth, and bound local-DP watermark utility"` and `"DO: Benchmark speech-watermark and deepfake call checks on conformance-pinned telephony tandem codecs with offset-matched negatives, and authenticate AI callers via cryptographic signaling"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Apply logprob-equivalent protections to companion decision-model APIs, cap multi-question batching, and decouple external interceptors from the serving backbone"`
- **Spec Templates**:
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Finite-sample randomization testing and calibration (`ECE`) preservation gates for routing/decision models
- **Related Skills**:
  - [`assurance-grade-llm-judge-calibration-reporting`](../skills/assurance-grade-llm-judge-calibration-reporting/SKILL.md) — Exact statistical assurance and `FPR`/`TPR` calibration disclosure (`arXiv:2612.25066`)
  - [`llm-api-relay-integrity-verification`](../skills/llm-api-relay-integrity-verification/SKILL.md) — Black-box behavioral verification of third-party model endpoints (`arXiv:2611.07650`)
- **Research Briefs**:
  - [`piccolo-decision-model-data-coevolution.md`](piccolo-decision-model-data-coevolution.md) — `Choice` / `Score` / `Noul` single-token decision-model co-evolution (`arXiv:2611.24651`)
  - [`shared-backbone-decision-model-surrogate-defensive-lessons.md`](shared-backbone-decision-model-surrogate-defensive-lessons.md) — Extraction and surrogate risks on companion `Decisions API` models
  - [`typed-decision-model-adversarial-suffix-eval.md`](typed-decision-model-adversarial-suffix-eval.md) — Adversarial robustness of typed decision models
  - [`bell-budgeted-watermark-localization.md`](bell-budgeted-watermark-localization.md) — Exact finite-sample `FWER`/`FDR` control for LLM watermarks (`BELL`, `arXiv:2611.02030`)
  - [`watermarks-without-verification.md`](watermarks-without-verification.md) — Verification pitfalls in deployed model watermarking

## Sources

- Guo, X., Chen, H., Chen, Q., Wang, S., Liu, C., Shen, J., Guo, J., & Zhu, T. (2026). *PACT: Watermarking Jev-like Decision Models via Private Semantic Conventions*. `arXiv:2612.34308` (`src:2612-34308v1`).
