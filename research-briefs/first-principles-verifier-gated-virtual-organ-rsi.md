<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Virtual Life from First Principles and Verifier-Gated Recursive Self-Improvement: Eight Virtual Organs as Case Studies

> **Source**: *Virtual life from first principles and recursive self-improvement: eight virtual organs as case studies* — Wei Wu (arXiv:2612.29735) (`src:2612-29735`)  
> **Category**: `q-bio.QM` / `cs.AI` (2026-12-16)  
> **Triage**: **Research Brief** (closed-form ridge sparse-symbolic surrogate search over `8` mechanistic physiological ODE / agent-based simulators and `811` hand-derived candidate interaction terms, with a transparent `5`-round RSI engine debugging record)  
> **Code & Dashboard**: `https://github.com/ww20hust/virtual-organ-atlas` | `https://ww20hust.github.io/virtual-organ-atlas/`

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `3/3` (`8.5/10`) — completely specified `120`-generation evolutionary sparse linear/ridge regression engine (`Algorithm 1`, `Eqs. 7–8`, `6–53 s`/organ on cached simulator tables) combining sign-projected main-effect priors, an every-generation `5`-fold CV forward/backward sweep over finite binary interaction masks $g \in \{0, 1\}^q$, orthogonal-matching-pursuit (`OMP`) residual correlation scans, and a `2,000`-resample paired-bootstrap test gate with `120`-shuffle label-permutation and shuffled-train refit leakage probes.
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — despite the "recursive self-improvement" framing, the engine contains **no LLM/agent loop and no self-modifying improver code**: it is classical `L_0`-penalized (`\gamma |g|`) stepwise forward/OMP feature selection + simulated-annealing bitmask mutation over a **hand-authored, domain-specific finite basis** $\{u_j(x)\}_{j=1}^q$ (`56–219` pre-engineered biophysical features per organ) fitted in closed form via ridge regression (`Eq. 7`). For general LLM agent engineering, our skill library already covers statistical sequential acceptance gates ([`decision-only-sequential-acceptance`](../skills/decision-only-sequential-acceptance/SKILL.md), [`online-fer-statistical-acceptance`](../skills/online-fer-statistical-acceptance/SKILL.md)), prequential locked-batch causal evaluation ([`pre-reveal-locked-batch-adjustment`](../skills/pre-reveal-locked-batch-adjustment/SKILL.md)), and proxy-screened Pareto procedure refinement ([`proxy-screened-pareto-procedure-refinement`](../skills/proxy-screened-pareto-procedure-refinement/SKILL.md)).
- **Utility Score**: `3 × 1.5 = 4.5 / 9 < 6` (`8.5 × 4 = 34 / 100 < 60`). However, the paper's `5`-round engine-development audit (`R1 -> R2a -> R2b -> R2c -> R2d`, `Table 5`) yields sharp, quantitative verification rules—catching broken sign-constrained priors that fabricate `3x–4x` illusory RSI gains, replacing single-split dev scorers with in-loop `K = 5`-fold CV (`r = 0.996` CV-to-test tracking), pairing exhaustive inactive-candidate sweeps with residual scans, calibrating complexity penalties against near-ceiling headroom, and coupling paired-bootstrap gates with label-permutation and shuffled-train refit leakage probes—distilled here and in [`recursive-improvement.md`](../rules/recursive-improvement.md).

---

## Core Concept

Mechanistic scientific simulators often have well-understood conservation laws and main-effect perturbation directions, while lacking compact, physically readable closure equations mapping high-dimensional perturbation vectors to downstream phenotypes. **`Virtual Organ Atlas`** (`arXiv:2612.29735`) couples **first-principles nondimensionalization** with a **verifier-gated sparse architecture search** across **`8` virtual organs**, **`20,000` simulated scenarios**, **`126` perturbation axes**, and **`811` candidate interaction genes** (`218` [`26.9%`, rounded to `27%`] derived directly from first-principles conservation/flux laws; `Table 1`):

1. **Eight Mechanistic Organ Simulators & First-Principles Hypothesis Libraries (`§2`, `§6.2–6.10`, `Table 1`)**:
   - **Cardiomyocyte** (`41`-state O'Hara–Rudy ODE, `1,800` scenarios, `18` axes, `219` genes [`45` first-principles], target $\log(1 + \text{hazard})$): Charge balance & inverse repolarization reserve $1/\sum g_K$ + transmural M-cell `hERG`-loss hinges ($g_{\mathrm{Kr}} < -1.5$ and $< -2.5\ \log_2$, i.e., `< 35%` nominal).
   - **Hepatocyte** (`6`-pool `22`-param RK4 ODE over `24 h` warmup + `3 d` diet, `1,200` scenarios, `17` axes, `68` genes [`23` FP], target $\log(\text{TG balance} + 1)$): Diurnal esterification vs. $\beta$-oxidation (`CPT1` Randle malonyl-CoA brake) and saturating `VLDL` export.
   - **Tumour–immune co-culture** (`5`-state tumour + `CD8+` T-cell agent-based `72 h` co-culture, `3` seeds/scenario, `3,000` scenarios + `27`-niche fresh re-test, `16` axes, `85` genes [`23` FP], target immune-escape index): Saturating effector:target kill flux divided by `(1 + PD-L1 * (1 - 0.92 * block))(1 + TGF-beta)`.
   - **Gut epithelium** (`7`-pool `23`-param tight-junction RK4 ODE, `2,400` virtual chemicals, `12` axes, `56` genes [`24` FP], target $-\log(\text{TEER nadir \%})$): Paracellular conductance vs. `ROS`, `MLCK`, `claudin-2` pore, and Hill-2 cytotoxic insult loads.
   - **Alveolar niche** (`4`-pool `24`-param bistable fibrosis ODE over `28 d`, `3,600` virtual patients, `15` axes, `99` genes [`25` FP], target $\log \mathrm{clip}(C_{\mathrm{end}}, 0.05, 20)$): Mechanotransduction/autocrine `TGF-beta` loop gain vs. apoptosis/clearance damping.
   - **Pancreatic $\beta$-cell** (`9`-state `30`-param modified Magnus–Keizer ODE + biphasic exocytosis, `2,400` scenarios, `14` axes, `91` genes [`25` FP], target secretion fitness): `ATP` Hill-3 closure of $K_{\mathrm{ATP}}$ channels ($k_{\mathrm{open}}$) driving $Ca^{2+}$ influx.
   - **Oocyte spindle** (mechanochemical spindle + `5`-state kinetochore Markov chain, `200` oocytes/condition $\times$ `2,400` conditions, `19` axes, `99` genes [`25` FP], target $\mathrm{logit}(\text{aneuploidy prob.})$): `ROS`-accelerated merotelic/syntelic error flux vs. `Aurora B` correction before `SAC` release.
   - **Neural stem cell** (`4`-module Hill-2 cross-inhibiting GRN across `80` heterogeneous cells/scenario $\times$ `3,200` scenarios, `15` axes, `94` genes [`28` FP], target $\mathrm{logit}(\text{neuronal prob.})$): Neurogenic (`Wnt`/`FGF` minus saturating `Notch`/`Hes1`) vs. astrocytic/oligodendroglial priming drives.

2. **Sign-Projected Structured Twin, In-Loop `5`-Fold CV Verifier & Four Interleaved Operators (`§3.1–3.3`, `Algorithm 1`)**:
   - Models $\hat{\eta}(x) = b + \sum_{k=1}^p w_k z_k(x) + \sum_{j=1}^q g_j v_j u_j(x)$ (`Eq. 7`), projecting physiologically constrained main-effect weights $w_k$ onto their known sign orthant after every mutation (prior genome $g_0 = 0$, ridge $\lambda = 10^{-2}$).
   - Splits data `70%` calibration ($\mathcal{D}_{\mathrm{cal}} = \mathcal{D}_{\mathrm{train}} \cup \mathcal{D}_{\mathrm{dev}}$, partitioned into $K = 5$ fixed folds) and `30%` untouched test ($\mathcal{D}_{\mathrm{test}}$, opened **once** after $T = 120$ generations). Proposal fitness is $\mathcal{F}(g) = \widehat{R}_{\mathrm{CV}}^2(g) - \gamma |g|$ (`Eq. 8`, inner ridge sweep $\lambda \in \{10^{-3}, 10^{-2}, 10^{-1}, 1\}$, $\gamma = 0.003$ default, $\gamma = 0.001$ near ceiling on oocyte, improvement tolerance $> 10^{-4}$).
   - Interleaves: (a) **every-generation `verifier_sweep` + `prune`** (evaluates $\mathrm{fit}(g \cup \{j\})$ by `5`-fold CV across *every* inactive gene $g_j = 0$, accepts best gain $> 10^{-4}$, then drops any active gene whose removal raises $\mathrm{fit}$ by $> 10^{-4}$); (b) **`residual scan` (`OMP`)** (`p = 0.35` on candidate `c = 1` of $C = 28$: ranks inactive terms across top-`3` elites by $|\mathrm{corr}(u_j, r_{\mathrm{train}})|$ and tests the top `2`); (c) **`crossover`** (`p = 0.06` on `c = 2` over top-`6` elites); and (d) **structure/weight `mutation`** over top-`4` elites (`A = 8` elite archive, temperature $\sigma_0 = 0.22$, decay `0.985`, reheat every `40` generations).

3. **One-Shot Held-Out Paired-Bootstrap Gate + Dual Integrity Probes (`§3.4`, `§6.11`)**:
   - Fits a `40`-member training bootstrap ensemble on the final architecture, runs a `2,000`-resample paired bootstrap over per-scenario test squared-error differences, and checks two probes: (a) **label-permutation probe** (`120` test-label shuffles $\times$ `300` resamples, measuring gate false-pass rate) and (b) **leakage probe** (refits the evolved gene set $g^*$ on *shuffled training labels* and flags if real-test $R^2$ still beats the prior by $> 0.05$, or $> 0.03$ for classifiers). `Tier A` requires `95%` CI $> 0$, $\Delta R^2 > 0.01$, both probes clear, and evolved $R^2 \ge 0.60$ (or $\mathrm{AUROC} \ge 0.80$).

---

## Key Findings

### 1. Held-Out Performance, First-Principles Retention & Operator Division of Labor (`Tables 2–4`, `Figures 2–4`)

| Virtual Organ (`30%` Held-Out Test) | Prior $R^2$ | Evolved $R^2$ (`5`-Fold CV $R^2$) | Paired $\Delta R^2$ (`95%` Bootstrap CI) | RMSE (`Prior -> Evolved`) | Final Genes (`FP / Total`) | Milestones (`>= +0.01` CV) | Auxiliary Task Readout (`Tier A` on `8 / 8`) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **Cardiomyocyte** (`n = 1,800`) | `0.793` | **`0.872`** (`0.789 -> 0.864`) | **`+0.079`** (`[0.046, 0.118]`) | `0.26 -> 0.20` | `4` (`2 / 4`†) | `2` | Arrhythmia `AUROC = 0.991` (`0.993` prior) |
| **Hepatocyte** (`n = 1,200`) | `0.812` | **`0.849`** (`0.806 -> 0.848`) | **`+0.037`** (`[0.020, 0.055]`) | `0.65 -> 0.58` | `7` (`2 / 7`) | `3` | Composite `Gen 39` `3 -> 1` gene swap + rebuild |
| **Tumour–immune** (`n = 3,000`) | `0.637` | **`0.754`** (`0.625 -> 0.753`) | **`+0.116`** (`[0.093, 0.142]`) | `0.71 -> 0.58` | `8` (`2 / 8`) | `4` | Fresh `27`-niche ABM rank `Spearman rho = 0.951` |
| **Gut epithelium** (`n = 2,400`) | `0.677` | **`0.934`** (`0.692 -> 0.937`) | **`+0.257`** (`[0.186, 0.349]`) | `0.33 -> 0.15` | `5` (`2 / 5`) | `3` | `2,400`-chemical rank `rho = 0.953` (`0.955` test) |
| **Alveolar niche** (`n = 3,600`) | `0.697` | **`0.731`** (`0.712 -> 0.746`) | **`+0.034`** (`[0.022, 0.046]`) | `0.84 -> 0.79` | `3` (`3 / 3`‡) | `1` | Self-sustaining fibrosis `AUROC = 0.958` |
| **Pancreatic $\beta$-cell** (`n = 2,400`) | `0.658` | **`0.741`** (`0.631 -> 0.725`) | **`+0.083`** (`[0.042, 0.118]`) | `0.66 -> 0.58` | `5` (`1 / 5`) | `2` | Glucose-responder `AUROC = 0.900` |
| **Oocyte spindle** (`n = 2,400`) | `0.938` | **`0.953`** (`0.935 -> 0.951`) | **`+0.015`** (`[0.009, 0.022]`) | `0.47 -> 0.41` | `6` (`2 / 6`‡) | `1` | `Brier = 0.0031`, `ECE = 0.0237` |
| **Neural stem cell** (`n = 3,200`) | `0.594` | **`0.618`** (`0.564 -> 0.591`) | **`+0.024`** (`[0.012, 0.037]`) | `2.52 -> 2.44` | `5` (`1 / 5`) | `2` | `Brier = 0.054`, `ECE = 0.067` |
| **Aggregate (`20,000` scenarios)** | **`0.726` mean** | **`0.806` mean** (`r = 0.996` CV–test) | **`+0.081` mean (`+0.058` med)** | `57%–80%` test wins | **`43` kept (`19` FP [`44%`])** | **`18` total** | **`0 / 960` perm. false passes; leakage `-0.89` to `-0.43`** |

*(†`§2.1` adds `8` M-cell threshold terms to the `45`-gene FP block in `R2d`; across all `8` organs, `19 / 218` [`8.7%`] first-principles candidates survive the gate vs. `24 / 593` [`4.0%`] original product/hinge candidates—a **`2.18x` higher survival rate**—and supply the **single largest-magnitude standardized weight in `6 / 8` organs** [`§5.1`, `Table 2`]. ‡Per-organ FP splits follow `Figure 2c` and `§2.1–2.9`.)*

- **Complementary `verifier_sweep` vs. `residual scan` dynamics (`§4.2–4.4`, `Table 4`)**: Across `50` accepted gene additions (`43` surviving after `2` swaps and `1` prune), **`verifier_sweep` drives `32 / 50` (`64%`)** and **`residual scan` drives `14 / 50` (`28%`)** (`swap = 2`, `add = 1`, `prune = 1`). In strongly nonlinear organs (`Cardiomyocyte` Gen 1 `+0.049`, `Tumour–immune` Gens 1–2 `+0.058 / +0.039`, `Alveolus` Gen 1 `+0.028`), `residual scan` breaks out of the linear basin by surfacing **two paired terms in one generation** (a linear product plus its threshold/saturating partner), whereas `verifier_sweep` dominates additive refinement (`100%` of $\beta$-cell and neural-stem-cell additions, `6 / 7` oocyte additions, plus `Gen 1 +0.170` on gut epithelium).
- **Fast structural capture + rare late precision consolidations (`§4.2`, `§4.4`)**: Generation `1` captures `33%–84%` of total CV gain, Generation `5` reaches `>= 90%` across every organ, and `44 / 50` additions (`37 / 43` structural events) happen in Generations `1–7`. However, the remaining budget funds three critical late structural simplifications: `Hepatocyte Gen 39–41` (swapping `3` pairwise surrogates for `1` first-principles composite `insulin * sensitivity * SREBP`, dipping raw CV `-0.0053` while raising $\gamma$-penalized fitness by `+0.0007` before sweep rebuilds `0.847 -> 0.848`), `Oocyte Gen 97` (replacing `ROS * k_corr` with nonlinear `aurora * k_corr * (1 - 0.18 * ros)`), and `Cardiomyocyte Gen 100–101` (`0.858 -> 0.864`).

### 2. Five-Round RSI Engine Debugging Lessons (`§4.5`, `§5.3`, `Table 5`)

The most transferable engineering contribution for Praxis is `Table 5`'s complete `5`-round development record (`R1 -> R2a -> R2b -> R2c -> R2d`):
1. **Broken baseline bugs manufacture illusory RSI breakthroughs (`R1 -> R2a`)**: In `R1`, a sign-projection bug multiplied constrained main-effect weights by the raw prior weight magnitude squared, collapsing baseline priors (`Hepatocyte 0.161`, `beta-cell 0.169`, `Alveolus 0.248`, `Neural stem cell 0.304`) and making RSI look transformative (`Hepatocyte 0.161 -> 0.627`, `beta-cell 0.169 -> 0.688`). Fixing projection to `sign(base_sign)` (`R2a`) jumped the linear prior to `0.812` on `Hepatocyte`—where the single-dev-split RSI engine **actually regressed held-out $R^2$ (`0.812 -> 0.800`, Tier D)**!
2. **Moving `5`-fold CV + inner ridge selection inside the proposal loop (`R2a -> R2b`)**: Replacing the noisy single development split with `5`-fold CV over `train + dev` (`70%` pool) eliminated `Hepatocyte` overfitting (`0.800 [D] -> 0.843 [A]`) and lifted held-out $R^2$ on `Tumour–immune` (`0.698 -> 0.723`), `beta-cell` (`0.725 -> 0.740`), and `Oocyte` (`0.926 -> 0.947`), locking CV-to-held-out correlation at **`r = 0.996`** (max gap `<= 0.026` conservative, `<= 0.015` optimistic).
3. **Adding exhaustive every-generation `verifier_sweep` + `prune` (`R2b -> R2c`)**: Deterministically sweeping every inactive candidate under `5`-fold CV rather than relying on random mutation lifted `Tumour–immune` `0.723 -> 0.754` and `Hepatocyte` `0.843 -> 0.849`.
4. **Matching target scale and complexity penalty $\gamma$ to calibration headroom (`R2c -> R2d`)**: Heavy-tailed raw `Cardiomyocyte` hazard (`mean 1.32, max 20`) trapped `R2a–R2c` in `Tier C` (`0.508 -> 0.548–0.581`) until log-reparameterization $\log(1 + \text{hazard})$ aligned with multiplicative conductance physics (`0.793 -> 0.872`, `Tier A`). Conversely, near-ceiling `Oocyte` (`prior 0.938`, max attainable gain `+0.0166`) stayed in `Tier C` (`0.947`) because default $\gamma = 0.003 \times 6 = 0.018$ exceeded total true signal until calibration-pool $\gamma$ was scaled to `0.001` (`0.953`, `Tier A`).
5. **Narrow bootstrap ensemble UQ caveat (`§4.1`, `§5.5`)**: Conditional on a fixed selected gene mask $g^*$, a `40`-member parameter-refit bootstrap ensemble covers only **`13%–36%` (`0.13–0.36`)** of test points at nominal `90%` intervals because it omits model-misspecification and architecture-selection variance.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the `LaTeXML` HTML (`1,028` lines) against the `27`-page compiled PDF (`1,589` lines) verified verbatim match across all `5` tables, `Algorithm 1`, and equations (`Eqs. 1–10`), while surfacing three items to note:
1. **`Table 5` Tier Counts vs. `§4.5` Narrative Summary Mismatch**: In `Table 5`, `R1` records `6` `Tier A` and `2` `Tier B` organs (`Cardiomyocyte 0.454 -> 0.586 (B)`, `Neural stem cell 0.304 -> 0.510 (B)`), and `R2a` records **`5` `Tier A`, `2` `Tier C`, and `1` `Tier D`** (`Cardiomyocyte (C)`, `Hepatocyte 0.812 -> 0.800 (D)`, `Oocyte (C)`). However, `§4.5` prose (`HTML lines 375–385` / `PDF p. 16`) inconsistently writes that `R1` *"split four A and two B"*, that `R2a` *"produced one Tier A organ out of eight where R1 had produced five"*, and two sentences later (`R2b`) refers to *"the six Tier A organs of R2a"*. Always cite the exact per-organ `Table 5` trajectories and `(Tier)` labels rather than the conflicting `§4.5` prose summary counts.
2. **PDF Vector Trajectory Callouts (`PDF Figure 3`, `p. 14`) & Raw PDF Null/Glyph Bytes**: `PDF Figure 3` supplies exact `5`-fold CV `prior -> evolved` $R^2$ endpoints for all `8` organs (`0.789 -> 0.864`, `0.806 -> 0.848`, `0.625 -> 0.753`, `0.692 -> 0.937`, `0.712 -> 0.746`, `0.631 -> 0.725`, `0.935 -> 0.951`, `0.564 -> 0.591`) omitted from HTML text. Raw PDF text extraction also embeds font control bytes and renders milestone star `★` as `\ufffd`, whereas HTML preserves `★` cleanly.
3. **`LaTeXML` Preamble Leakage & Reference `[7]`/`[8]` Swap**: `LaTeXML` leaks two raw `fontspec` option strings (`[BoldFont=texgyrepagella-bold.otf...]`) at the top of the HTML title block (`lines 35–36`) and swaps bibliography numbers `[7]` (`Félix-Martínez` in HTML vs. `Fuadah` in PDF) and `[8]` (`Fuadah` in HTML vs. `Félix-Martínez` in PDF).

---

## Relevance to Praxis

- **Verifier-Gated RSI & Baseline Integrity (`recursive-improvement.md`)**: Provides concrete quantitative evidence for auditing baseline priors before crediting RSI gains (`R1 -> R2a`), moving `K`-fold cross-validated verifiers inside iterative proposal loops (`r = 0.996` CV-to-held-out tracking vs. single-dev-split overfitting), pairing exhaustive single-addition sweeps (`64%` of accepted edits) with residual correlation scans (`28%` multi-term basin escapes), scaling per-component complexity penalties $\gamma$ below remaining ceiling headroom, and attaching zero-LLM label-permutation + shuffled-train refit leakage probes to held-out paired-bootstrap acceptance gates.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Separate exploration from evaluation"`, `"DON'T: Accept modifications based on aggregate metrics alone"`, and `"DO: Pair active-acquisition research harnesses with staged label queries, post-acquisition baseline refits, fixed-improver L3 controls, and orthogonal domain-validity audits"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes"`
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — In-loop `K`-fold CV verifiers, baseline-bug sanity checks, and held-out paired-bootstrap + permutation/leakage acceptance gates
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Shuffled-label permutation false-pass probes and shuffled-train refit leakage probes
- **Related Skills**:
  - [`decision-only-sequential-acceptance`](../skills/decision-only-sequential-acceptance/SKILL.md) — Protecting reused acceptance splits from adaptive overfitting (`arXiv:2609.33180`)
  - [`pre-reveal-locked-batch-adjustment`](../skills/pre-reveal-locked-batch-adjustment/SKILL.md) — Prequential locked-pool causal evaluation (`arXiv:2611.39123`)
  - [`proxy-screened-pareto-procedure-refinement`](../skills/proxy-screened-pareto-procedure-refinement/SKILL.md) — Calibrating in-loop proxy screening against true evaluation (`SpikeRSI`, `arXiv:2612.05516`)
  - [`single-backbone-mdl-and-semantic-harness-verification`](../skills/single-backbone-mdl-and-semantic-harness-verification/SKILL.md) — Complexity-penalized (`MDL-Gate`) and leave-one-hunk-out pruning for small-suite RSI (`arXiv:2612.19209`)
- **Research Briefs**:
  - [`rsi4s-bench-scientific-recursive-self-improvement-benchmark.md`](rsi4s-bench-scientific-recursive-self-improvement-benchmark.md) — Post-acquisition baseline refits and orthogonal domain-validity audits in scientific RSI (`arXiv:2612.10785`)
  - [`enzymersi-dual-loop-enzyme-design.md`](enzymersi-dual-loop-enzyme-design.md) — Anchoring surrogate optimization to high-fidelity mechanistic/assay oracles (`arXiv:2611.06321`)
  - [`mofagent-knowledge-enhanced-self-evolving-discovery.md`](mofagent-knowledge-enhanced-self-evolving-discovery.md) — Domain-prior-guided LLM search + outcome-conditioned strategy distillation (`MOFAgent`, `arXiv:2612.30384`)

## Sources

- Wu, W. (2026). *Virtual life from first principles and recursive self-improvement: eight virtual organs as case studies*. `arXiv:2612.29735` (`src:2612-29735`). Code: `https://github.com/ww20hust/virtual-organ-atlas`.
