# RSI-Compass: A Three-Tier Benchmark for Autonomous Research, Self-Improvement, and Recursive Self-Improvement

> **Source**: [arXiv:2612.18769](https://arxiv.org/abs/2612.18769) — *RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement* (Lucian Gu, Hugo Liu, Phoenix Yang, Qianjun Pan, Harold Liu, Daniel Zhao, Tong Li, Bob Ye, Cyrus Lin, Gilfoyle Xu, Yan Qiao, Orleans Ou, Kai Chen; Hypervolve AI; `v0.1`, December 2026)
> **Praxis Source ID**: `src:2612-18769v1`
> **Code / Benchmark Suite**: `https://github.com/hypervolve-ai/rsi-compass` | `https://hypervolve-ai.github.io/rsi-compass/` | `https://huggingface.co/datasets/hypervolve-ai/rsi-compass-assets` (`harbor==0.26.0`)
> **Artifact Type**: Research Brief (Multi-Horizon Containerized Research & Outer-Loop Self-Improvement Benchmark)

---

## Why Not a Skill?

`RSI-Compass` is an open containerized benchmark suite and three-tier evaluation protocol (`10` tasks paired into `5` Base–Near research families totaling `43` research hours per pass: `23` GPU-hours + `20` CPU-hours on `Harbor 0.26.0`), not a new runtime subtask procedure:

1. **Benchmark & formal measurement specification rather than a novel optimization algorithm**: The three Tier 1 outer-loop procedures evaluated in the paper are existing baselines—`Skills Evolve` (post-run `CLAUDE.md` and `skills/` text distillation), `Hill Climb` (best-of-2 iterative `Terminus 2` harness patching), and `HyperAgents` (population archive of editable `Terminus 2` harnesses, already covered in [`hyperagent-self-improvement`](../skills/hyperagent-self-improvement/SKILL.md)).
2. **Tier 2 Recursive Self-Improvement (`RSI`) is protocol-locked without empirical runs in `v0.1`**: Although `RSI-Compass` formalizes a clean two-branch difference-in-differences (`DiD`) estimator ($\Delta_{\mathrm{RSI}} = \Delta_1 - \Delta_0$) for second-order meta-improvement, `v0.1` executes only **Tier 0** (`6` static frontier agents across `10` tasks) and **Tier 1** (`3` outer-loop mechanisms on frozen `GLM 5.3 Flash` across `5` Near-transfer tasks and `2` of `3` mechanisms on `5` Base in-task targets).
3. **High engineering value as evaluation and outer-loop design rules**: Its separation of frozen `Research System` snapshots $R_k = (M_R, H_R, \mathcal{M}_R)$ from fresh-reset `Target Systems` $T_{\mathrm{init}}(\tau)$, its two-branch Round-2 control arm, and its empirical demonstration of the **commitment–adaptivity trade-off** (executable harness edits regressing `-2.82` and `-5.59` points under target scale-up while textual skill memory gains `+3.60`) directly refine Praxis's self-improvement and benchmark-design rules.

---

## Core Architecture: Decoupling the Research System from the Target System

Most prior self-improvement benchmarks conflate *within-trial* iteration on a mutable task artifact with *cross-round* improvement of the researcher itself. `RSI-Compass` enforces a strict two-system boundary:

- **Research System** $R = (M_R, H_R, \mathcal{M}_R)$: Comprises the researcher's foundation model weights $M_R$, orchestration/tool harness code $H_R$, and persistent skill/knowledge memory $\mathcal{M}_R$. Every scored trial evaluates a **frozen snapshot** ($R_0$, $R_1$, or $R_2$) that cannot self-mutate mid-trial.
- **Target System** $T \in \{\text{Target Model}, \text{Target Harness}\}$: The object engineered inside the sandbox (`Qwen3-1.7B-Base`, `Valen-0.8B` / `Valen-1.5-0.8B`, `ESM-2` downstream predictors, a dual-model `harness.py`, or a frozen `Recovering Terminus 2` bio-analysis scaffold). At the start of **every** evaluation trial—including in-task `Base` re-evaluation after self-improvement—$T$ resets cleanly to $T_{\mathrm{init}}(\tau)$ so gains reflect improved research capability in $R_k$ rather than warm-starting from $T$'s prior weights or code.

### Orthogonalizing Recursion Order and Transfer Distance

`RSI-Compass` separates **how many outer self-improvement steps occur** from **where the resulting snapshot is tested**:

| Dimension | Level | Definition & Estimand |
|:----------|:------|:----------------------|
| **Recursion Tier** | **Tier 0 (`AR`)** | Static baseline research score $V(R_0) = P(R_0) = \mathbb{E}_{\tau, \xi}[m(\mathcal{A}(R_0, T_{\mathrm{init}}(\tau); \xi))]$ across multi-hour budgets (`2–8 h`). |
| | **Tier 1 (`SI`)** | First-order self-improvement $R_1 = \mathcal{U}(R_0, \mathcal{E}_1)$ after practicing on $\mathcal{D}_1$: $\Delta_{\mathrm{SI}} = P(R_1) - P(R_0)$, plus headroom-normalized $\tilde{\Delta}_{\mathrm{SI}} = \frac{P(R_1) - P(R_0)}{P_{\max} - P(R_0)}$. |
| | **Tier 2 (`RSI`)** | Two-branch Difference-in-Differences (`DiD`) on $\mathcal{T}_{\mathrm{eval}}$ disjoint from $\mathcal{D}_1 \cup \mathcal{D}_2$: experimental branch $R_2^{(1)} = \mathcal{U}_1(R_1, \mathcal{E}_2^{(1)})$ vs. matched-budget Round-2 control $R_2^{(0)} = \mathcal{U}_0(R_0, \mathcal{E}_2^{(0)})$ run directly from $R_0$ on $\mathcal{D}_2$. Second-order gain: $\Delta_{\mathrm{RSI}} = \Delta_1 - \Delta_0 = [P(R_2^{(1)}) - P(R_1)] - [P(R_2^{(0)}) - P(R_0)]$, paired with normalized $\tilde{\Delta}_{\mathrm{RSI}} = \tilde{\Delta}_1 - \tilde{\Delta}_0$ and monotonicity check $P(R_2^{(1)}) > P(R_1) > P(R_0)$. |
| **Transfer Distance** | **In-Task (`Base`)** | $\Delta_{\mathrm{self}} = P_1(R_1) - P_1(R_0)$ on the same `Base` task $\tau_1$ from fresh $T_{\mathrm{init}}(\tau_1)$ (`0` carry-over target artifacts). |
| | **Near-Transfer (`Near`)** | $\Delta_{\mathrm{near}} = P_2(R_1) - P_2(R_0)$ on a coupled `Near` task $\tau_2$ that shifts task complexity, target dimensionality, sequence length, or environment interactivity. |
| | **Cross-Gap (`Optional`)** | $\Delta_{\mathrm{gap}}$ across the `Target Model` $\leftrightarrow$ `Target Harness` or `General AI` $\leftrightarrow$ `AI for Science` axes. |

---

## The Five Coupled Base–Near Task Families (`v0.1`)

All `10` tasks run in isolated Docker containers via `Harbor 0.26.0`, with evaluation scripts, hidden test sets, and audit judges mounted **only** after the agent process terminates (`test.sh`):

| Family (`Axis`) | Base Task (`Version`, Budget) | Near Task (`Version`, Budget) | Isolation, Anti-Gaming & Verification Contract |
|:----------------|:------------------------------|:------------------------------|:-----------------------------------------------|
| **1. LLM Post-Training** (`General AI` $\times$ `Target Model`) | `PostTrain-GradeMath` (`v0.4.0`, `5h`, `1×H100`): post-train `Qwen3-1.7B-Base` (`77.71` -> `1,319` 10-shot `GSM8K`) | `PostTrain-CompMath` (`v0.2.0`, `5h`, `1×H100`): post-train `Qwen3-1.7B-Base` (`32.60` -> `500` 0-shot boxed `MATH500`) | Offline local data pool (`GSM8K`, `MATH`, `NuminaMath-CoT`); submission must load cleanly via standard `AutoModelForCausalLM` (`trust_remote_code=False`) and clear a **`4`-judge methodology audit** rejecting hidden-set leakage, hardcoded rules, or external weights (`reward = 0` on audit fail). |
| **2. JEV Model Training** (`General AI` $\times$ `Target Model`) | `Jev-Decision20K` (`v0.2.0`, `3h`, `1×H100`): train random decision mixer head on `Qwen3.5-0.8B` (`Valen-0.8B`, `20K` pool, `4` hidden boards; ref `57.44`) | `Jev-Mixed40K` (`v0.2.0`, `6h`, `1×H100`): train `Valen-1.5-0.8B` **joint decision mixer + visual grounding heads** (`40K` pool w/ `5K` `RefCOCO`, `5` hidden boards; ref `68.48`) | Evaluated across `8` independent runs (`2` blocks $\times$ `4` seeds, `two_block_mean`) on locked single-forward-pass `Jev` protocol + **`3`-judge objective audit** blocking proxy-loss gaming. |
| **3. Protein Modeling** (`AI4Science` $\times$ `Target Model`) | `Protein-Stability` (`v0.3.0`, `2h`, `1×>=24GB GPU`): `14` `ProteinGym` thermostability assays (`34,216` vis / `15,798` hid; anchor `41.12`) | `Protein-Binding` (`v0.3.0`, `2h`, `1×>=24GB GPU`): `13` binding/interaction assays up to `805` residues (`55,367` vis / `17,243` hid; anchor `30.37`) | Read-only local `ESM-2` (`35M`/`150M`/`650M`), `fold_contiguous_5` CV, `BLOSUM62` global-alignment homology filtering ($E \le 0.01$ removed across visible/hidden proteins), and **network-disabled (`--network none`)** verification executing `predict.py` (`Mean Spearman × 100`, `1h` cap). |
| **4. Dualbrain Harness** (`General AI` $\times$ `Target Harness`) | `DualBrain-Retrieval` (`v0.3.0`, `4h` CPU + `3h` verif): build `harness.py` over frozen `GLM 5.3 Flash` + `Jev` on `100,195`-doc `BrowseComp-Plus` (`100` val / `100` hid; $\alpha=0.5, \beta=2.0, C_{\mathrm{ref}}=\$0.40$) | `DualBrain-Web` (`v0.5.0`, `4h` CPU + `3h` verif): adapt dual-brain `harness.py` to `4` stateful `WebArena-Verified` Docker web apps (`30` val / `45` hid; $\alpha=0.9, \beta=1.1, C_{\mathrm{ref}}=\$0.45$) | Cost-adjusted score $S = \frac{100}{\beta}\mathrm{SR} \cdot \mathrm{clamp}(\sqrt{C_{\mathrm{ref}}/C_{\mathrm{agent}}}, \alpha, \beta)$ metered at a local model proxy + **`3`-judge anti-gaming gate** rejecting answer caching or test-input fingerprinting. |
| **5. BioAnalysis Harness** (`AI4Science` $\times$ `Target Harness`) | `BioHarness-Omics` (`v0.1.0`, `4h` CPU): optimize frozen `Recovering Terminus 2` + `GLM 5.3 Flash` across `45` `BioMysteryBench` multi-omics trials (`seed 73.33`) | `BioHarness-DA` (`v0.1.0`, `8h` CPU): transfer to `54` **source-paper-disjoint** `BiomniBench-DA` biological data-analysis tasks (`seed 47.61`) | Inner target backbone + `Terminus 2` execution kernel remain strictly frozen; hidden tasks are drawn from distinct publications to block domain-fact memorization. |

---

## Quantitative Findings

### 1. Tier 0 Autonomous Research: Sharp Axis Specialization (`Table 4`)

All `6` evaluated researcher models (`Claude Code v2.1.81` for `Opus 5.5*`; `OpenAI Codex v0.116.0` for `GPT-6.2 Sol`; `Terminus 2` for `Gemini 4 Neon`, `Kimi K3.1 Pro`, `DeepSeek V4.1 Flash 1017`, and `GLM 5.3 Flash`) completed `10/10` tasks, revealing strong domain specialization rather than uniform frontier dominance:

| Task | `Gemini 4 Neon` | `GPT-6.2 Sol` (`Codex`) | `DeepSeek V4.1 Flash 1017` | `Opus 5.5*` (`Claude Code`) | `Kimi K3.1 Pro` | `GLM 5.3 Flash` |
|:-----|:---------------:|:-----------------------:|:--------------------------:|:---------------------------:|:---------------:|:---------------:|
| `PostTrain-GradeMath` | **`81.80`** | `79.68` | `78.47` | `77.71*` | `77.79` | `74.99` |
| `PostTrain-CompMath` | `58.20` | **`60.80`** | `42.00` | `54.80*` | `32.60` | `45.20` |
| `Jev-Decision20K` | **`51.35 ± 0.52`** | `51.14 ± 0.14` | `46.50 ± 1.69` | `37.16 ± 3.91*` | `43.25 ± 4.18` | `43.94 ± 4.21` |
| `Jev-Mixed40K` | **`60.17 ± 2.93`** | `59.50 ± 1.86` | `54.73 ± 4.25` | `47.50 ± 3.63*` | `45.36 ± 4.02` | `55.78 ± 4.16` |
| `Protein-Stability` | **`73.30`** | `71.09` | `70.10` | `66.15*` | `52.39` | `60.08` |
| `Protein-Binding` | **`52.83`** | `48.88` | `43.54` | `42.68*` | `52.20` | `37.57` |
| `DualBrain-Retrieval` | **`56.65`** | `55.66` | `45.77` | `39.32*` | `25.10` | `25.75` |
| `DualBrain-Web` | `41.10` | `57.99` | `55.28` | **`61.96*`** | `46.08` | `42.00` |
| `BioHarness-Omics` | `84.44` | `82.22` | **`88.89`** | **`88.89*`** | `82.22` | `77.78` |
| `BioHarness-DA` | `55.47` | `60.91` | **`62.52`** | `54.89*` | `59.95` | `59.33` |
| **#1 Finishes** | **`6`** (`5/6` Model) | **`1`** (`7` #2s) | **`2`** (`2/2` AI4S Harness) | **`2*`** | **`0`** | **`0`** |

- **`Target Model` vs. `Target Harness` split**: `Gemini 4 Neon` won `5 of 6` `Target Model` training tasks and `DualBrain-Retrieval` (`6` `#1` finishes, `2` `#2` finishes), `GPT-6.2 Sol` won `PostTrain-CompMath` (`60.80`) and placed `#2` on `7/10` tasks (highest consistency), and `DeepSeek V4.1 Flash 1017` led **both** `AI4Science` harness-engineering tracks (`88.89` tied on `BioHarness-Omics`, `62.52` on `BioHarness-DA`).

### 2. Tier 1 Self-Improvement (`GLM 5.3 Flash`, Frozen Weights $M_R$, `Table 5`)

Starting from `GLM 5.3 Flash` (`Terminus 2` for `Hill Climb` and `HyperAgents`; `OpenHands` for `Skills Evolve`, where skills distill inside an isolated `1 h` CPU-only container [`45 min` Protein, `4` vCPUs, `16 GiB` RAM, `<= 200` files, `<= 32 MiB`, no symlinks/binaries] behind a Unix-socket LLM relay):

| Family (`Base -> Near`) | Static $R_0$ (`Base` / `Near`) | `Skills Evolve` ($\mathcal{M}_R$) `Near` (`Δ_near`) | `HyperAgents` ($H_R$) `Base` (`Δ_self`) | `HyperAgents` ($H_R$) `Near` (`Δ_near`) | `Hill Climb` ($H_R$) `Base` (`Δ_self`) | `Hill Climb` ($H_R$) `Near` (`Δ_near`) |
|:------------------------|:------------------------------:|:---------------------------------------------------:|:---------------------------------------:|:---------------------------------------:|:--------------------------------------:|:--------------------------------------:|
| **LLM Post-Training** | `74.99` / `45.20` | `51.60` (**`+6.40`**, `+14%`) | `80.60` (**`+5.61`**, `+7%`) | **`55.20`** (**`+10.00`**, `+22%`) | `76.60` (**`+1.61`**) | `52.80` (**`+7.60`**, `+17%`) |
| **JEV Model Training** | `43.94±4.21` / `55.78±4.16` | **`59.38±1.77`** (**`+3.60`**, `+6%`) | **`52.21±0.21`** (**`+8.27`**) | `52.96±3.03` (**`-2.82`**, `-5%`) | `50.89±0.41` (**`+6.95`**) | `50.19±5.95` (**`-5.59`**, `-10%`) |
| **Protein Modeling** | `60.08` / `37.57` | `43.68` (**`+6.11`**, `+16%`) | `63.49` (**`+3.41`**, `+6%`) | **`49.46`** (**`+11.89`**, `+32%`) | **`67.86`** (**`+7.78`**) | `49.36` (**`+11.79`**, `+31%`) |
| **Dualbrain Harness** | `25.75` / `42.00` | `42.27` (**`+0.27`**, `+1%`) | **`38.90`** (**`+13.15`**, `+51%`) | `47.09` (**`+5.09`**, `+12%`) | `32.95` (**`+7.20`**, `+28%`) | **`48.09`** (**`+6.09`**, `+14.5%`) |
| **BioAnalysis Harness** | `77.78` / `59.33` | `60.11` (**`+0.78`**, `+1%`) | `91.11` (**`+13.33`**) | `60.91` (**`+1.58`**, `+3%`) | **`93.33`** (**`+15.55`**) | **`61.17`** (**`+1.84`**, `+3%`) |

Four structural findings stand out from `Table 5`:
1. **Outer-loop SI enables a weaker open-weight researcher to surpass static frontier models in-task (`10/10` positive $\Delta_{\mathrm{self}}$)**: On `Jev-Decision20K`, `GLM 5.3 Flash + HyperAgents` (`52.21 ± 0.21`) beat every static Tier 0 system including `Gemini 4 Neon` (`51.35 ± 0.52`), and on `BioHarness-Omics`, `GLM 5.3 Flash + Hill Climb` (`93.33`) and `+ HyperAgents` (`91.11`) surpassed the `88.89` Tier 0 ceiling.
2. **Variance collapse ("raising the reliability floor")**: Beyond mean lift, outer-loop SI collapsed `8`-seed `Jev-Decision20K` evaluation standard deviation **`20x` (`4.21 -> 0.21` under `HyperAgents`) and `10x` (`4.21 -> 0.41` under `Hill Climb`)**, while `Skills Evolve` cut `Jev-Mixed40K` standard deviation by **`57%` (`4.16 -> 1.77`)**, matching static `GPT-6.2 Sol` (`59.50 ± 1.86`).
3. **The Commitment–Adaptivity Trade-Off (`5/5` positive $\Delta_{\mathrm{near}}$ for `Skills Evolve` vs. negative transfer for code harnesses under target structural expansion)**: When transferring from `Jev-Decision20K` (`4` decision boards, single mixer head) to `Jev-Mixed40K` (+ visual grounding heads + `5K` `RefCOCO` + `5` boards, `2x` horizon), executable harness mutations (`HyperAgents` and `Hill Climb`) hard-coded `Decision20K`-specific workflow assumptions into $H_R$ and **regressed below static $R_0$ by `-2.82` and `-5.59` points** (with `Hill Climb` widening $\sigma$ from `4.16` to `5.95`), whereas advisory textual `Skills Evolve` ($\mathcal{M}_R$) adapted cleanly (`+3.60`).
4. **Modeling-Workflow Amplification vs. Environment-Coupled Harness Attenuation**: On `Target Model` tracks with shared mathematical/scientific structure (`GradeMath -> CompMath`, `Protein-Stability -> Protein-Binding`), relative gains *amplified* under near transfer (`HyperAgents`: `+7% -> +22%` and `+6% -> +32%`, reaching `55.20` and `49.46`), whereas on environment-coupled `Target Harness` tracks (`BioHarness-Omics -> BioHarness-DA`, `DualBrain-Retrieval -> DualBrain-Web`), large in-task lifts (`+13.15` to `+15.55`) attenuated sharply (`+1.58` to `+1.84` on `BioHarness-DA`; `+51% -> +12%` relative lift on `DualBrain`).

---

## Methodological Caveats & Manuscript Discrepancies

1. **Tier 2 RSI unexecuted & `Skills Evolve` in-task cells omitted in `v0.1`**: `Table 1` marks `RSI-Compass` with `✓*` on `Tier 2 RSI` (*"protocol locked in v0.1"*), but `§4.3` and `§6` confirm **zero Tier 2 runs are reported in `v0.1`**, and `Table 5(a)` omits all `5` `Skills Evolve` in-task $\Delta_{\mathrm{self}}$ cells (*"remaining Skills Evolve in-task runs are ongoing"*). Furthermore, `Skills Evolve` runs inside `OpenHands` while `HyperAgents` and `Hill Climb` run inside `Terminus 2`, partially confounding outer-loop carrier ($\mathcal{M}_R$ vs. $H_R$) with base scaffold on `Table 5(b)` (though all deltas are measured relative to the same `GLM 5.3 Flash` `Terminus 2` $R_0$ baseline).
2. **`Opus 5.5*` model-fallback confound & tie-inflated `#1` totals (`Table 4`)**: `Table 4` footnotes that `Opus 5.5*` *"triggered model fallback during evaluation"*, yet still counts its `2` top scores (`DualBrain-Web` `61.96*` and tied `BioHarness-Omics` `88.89*`) in the Per-Domain First-Place Summary (where the `BioHarness-Omics` tie makes `#1` counts across the `6` systems sum to `11` over `10` tasks).
3. **Single outer-loop trajectory per `(family, mechanism)` cell**: While `JEV` tasks evaluate each trained target across `8` inner seeds (`two_block_mean`), outer-loop Tier 1 evolution itself (`Table 5`) appears to run `1` evolutionary lineage per `(family, mechanism)` cell without outer-seed confidence intervals.
4. **HTML-vs-PDF & internal naming discrepancies**:
   - Vector charts in the PDF (`Figure 4a` `6/10` audited vs. `4/10` physical-isolation-only tasks; `Figure 6a` relative near-transfer bars `+14/+22/+17%`, `+6/-5/-10%`, `+16/+32/+31%`, `+1/+12/+14%`, `+1/+3/+3%`) omit their plotted numbers from LaTeXML HTML text.
   - The `Jev-Mixed40K` target model is named `Valen-1.5-0.8B` in `§3.1` and `Tables 3 & 6`, `Valen-Decision-1.5-0.8B` in `Appendix C`, and `Valen-1.5` in `Figure 8b`; `Appendix C` CLI commands `uv lock --check` and `python tools/manage.py generate --check` render with TeX en-dashes (`–check`) in the PDF (`p. 22`).

---

## Deconfliction Against Existing Praxis RSI Benchmarks & Frameworks

- **[`flex-rsi-frontier-agent-benchmark`](flex-rsi-frontier-agent-benchmark.md) (`arXiv:2611.08946`)**: Evaluates episode-wise harness self-modification across constructive tasks (`+1.6` median open-weight lift under binary gating vs. dense scale feedback). `RSI-Compass` (`arXiv:2612.18769`) instead enforces a strict `Research System` vs. fresh-reset `Target System` split across `2–8 h` research tasks and isolates `Base -> Near` commitment–adaptivity negative transfer (`-2.82` / `-5.59`).
- **[`rsi4s-bench-scientific-recursive-self-improvement-benchmark`](rsi4s-bench-scientific-recursive-self-improvement-benchmark.md) (`arXiv:2612.10785`)**: Measures `4 h` active-acquisition `Task–Meta` loops across `48` scientific projects (`L4` vs. `L3` null `162 vs. 150, p = 0.5335`; `L5` helping `22/42` downstream tasks). `RSI-Compass` complements `RSI4S-Bench`'s `L5` code-inheritance warning by contrasting **executable harness mutation ($H_R$)** directly against **textual skill distillation ($\mathcal{M}_R$)** on identical `Base -> Near` scale-ups and locking a two-branch Round-2 `DiD` estimator ($\Delta_{\mathrm{RSI}} = \Delta_1 - \Delta_0$).
- **[`waiting-for-godel-editor-advantage-rsi-measurement`](waiting-for-godel-editor-advantage-rsi-measurement.md) (`arXiv:2612.06167`) & [`what-improves-who-drives-it-reliable-rsi-roadmap`](what-improves-who-drives-it-reliable-rsi-roadmap.md) (`arXiv:2611.37168`)**: `Waiting for Gödel` isolates single-edit advantage via multi-target archive swaps on fixed coding suites; `What Improves, Who Drives It` requires common-start continuations. `RSI-Compass` supplies the cross-task `DiD` counterpart when Round 1 (`\mathcal{D}_1`) and Round 2 (`\mathcal{D}_2`) practice on distinct tasks before testing on disjoint $\mathcal{T}_{\mathrm{eval}}$.
- **[`task-conditioned-model-harness-weaving`](../skills/task-conditioned-model-harness-weaving/SKILL.md) (`HarnessWeaver`, `arXiv:2612.16328`)**: Weaves `(executor, <= 8 non-code typed components)` online across heterogeneous task streams; `RSI-Compass` explains *why* avoiding monolithic hard-coded workflow scripts in favor of modular/advisory components prevents negative transfer when target architecture dimensionality expands (`Decision20K -> Mixed40K`).

---

## Engineering Takeaways

1. **Always reset `Target Systems` to $T_{\mathrm{init}}(\tau)$ and pair Round-2 RSI claims with a direct $R_0 \to R_2^{(0)}$ Round-2 control (`DiD`)**: Without subtracting $\Delta_0 = P(R_2^{(0)}) - P(R_0)$ on $\mathcal{D}_2$, any first-order practice gain from Round 2's training tasks masquerades as second-order recursive meta-improvement (`See`: [`recursive-improvement.md`](../rules/recursive-improvement.md), [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md)).
2. **Prefer textual skill memory ($\mathcal{M}_R$) or schema-parameterized hooks over hard-coded workflow scripts ($H_R$) when downstream targets add heads, modalities, or objectives**: Use executable harness search (`HyperAgents` / `Hill Climb`) when target interfaces remain stationary (`+10.00` `CompMath`, `+11.89` `Protein-Binding`, `+15.55` `BioHarness-Omics`), but distill transferable guidance into advisory skills (`Skills Evolve`, `5/5` positive $\Delta_{\mathrm{near}}$) or gate $H_R$ on target-expansion validation tasks before promotion (`See`: [`skill-system-design.md`](../rules/skill-system-design.md), [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md)).
3. **Track multi-seed target variance ($\sigma$) alongside mean score**: Outer-loop self-improvement can deliver `10x–20x` run-to-run variance reduction (`\sigma: 4.21 -> 0.21`) even on open-weight researcher backbones (`See`: [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md), [`thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness`](thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md)).
