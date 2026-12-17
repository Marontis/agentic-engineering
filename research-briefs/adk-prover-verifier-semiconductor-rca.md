# A Multi-Agent Prover–Verifier Framework for Root Cause Analysis in Semiconductor Manufacturing

> **Source**: [arXiv:2612.19555](https://arxiv.org/abs/2612.19555) — Koushik Ghosh, Avishek Arora, Crispin Velez, Neelima Reddy (Google), Hafizul Adli Bin Juraimi, and Jinhua Ding (Micron Technology, 2026)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Core Thesis & Motivation

Root Cause Analysis (`RCA`) in high-volume semiconductor wafer fabrication requires isolating yield-degrading tool and chamber excursions across dozens of inline sensor channels and downstream electrical-test (`E-test`) metrology parameters, where subtle upstream drifts interact nonlinearly across unit operations and false tool shutdowns incur severe fab downtime costs. Unassisted single-pass LLMs inspecting lot summary tables routinely latch onto loud downstream metrology symptoms or correlated nuisance sensors rather than the originating process tool (**`Localization Accuracy` `LA@1`**—identifying the faulty process step/unit operation—often exceeds **`Tool/Sensor Accuracy` `TA@1`** or vice versa when models confuse downstream symptoms with upstream causes).

Ghosh et al. (`arXiv:2612.19555`) implement a bounded (`N_max = 3` round) **Prover–Verifier** multi-agent loop on **Google Agent Development Kit (`ADK`)** where:
1. A **`Prover` agent (`Algorithm 1`)** runs a **3-phase internal consistency check**—forming an initial natural-language hypothesis $O_{\mathrm{init}}$, synthesizing Python diagnostic code $K_{\mathrm{gen}}$ executed in a read-only sandbox against wafer-level telemetry, and **returning a conservative `None` (no anomaly / abstain) if executed numerical results contradict $O_{\mathrm{init}}$**.
2. A **`Verifier` agent (`Algorithm 2`)** challenges the `Prover`'s structured claim using **pre-built deterministic statistical tools** (`ANOVA` $F$-tests, Shewhart/$3\sigma$ control charts, Pearson/Spearman correlation matrices, and $\chi^2$ chamber contingency tests) and issues a **tri-state verdict (`Accept`, `Reject`, `Challenge`)**—looping targeted statistical counter-questions back to the `Prover` on `Challenge` (up to `N_max = 3` rounds) and **defaulting to `None` flagged for manual engineer review on `Reject` or round-cap exhaustion**.

Evaluated across `Gemini 3.1 Pro`, `Gemini 3.5 Flash`, and open-weight `Gemma 4` on a `1,000`-lot (`25,000`-wafer) synthetic fab benchmark (`818` nominal + `182` anomalous lots), the ADK Prover–Verifier loop preserves **`0 / 818` (`0.0%`) false alarms** on both Gemini models (`8 / 818` on `Gemma 4`, unchanged from single-pass) while lifting **anomalous-lot (`n = 182`) `LA@1` by `+6.1` pp on `Gemini 3.1 Pro` (`87.9% -> 94.0%`, `+11` lots), `+14.3` pp on `Gemini 3.5 Flash` (`56.6% -> 70.9%`, `+26` lots), and `+13.1` pp on `Gemma 4` (`38.5% -> 51.6%`, `+24` lots)**, and lifting **`Gemma 4` anomalous-lot `TA@1` by `+19.7` pp (`41.8% -> 61.5%`, `+36` lots)**.

---

## Why Not a Skill?

Per [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), `arXiv:2612.19555` is best captured as a **Research Brief** plus targeted **ADK / evaluation Rule and Spec updates** rather than a standalone `SKILL.md`:

1. **Missing tool-augmented single-agent baseline (`§6 Limitations`)**: As the authors explicitly acknowledge in `§6`, the Prover–Verifier system (equipped with sandboxed Python execution + deterministic `ANOVA`/control-chart/$\chi^2$ tools across up to `3` rounds) is compared **only against an unassisted single-pass LLM prompt with zero code execution or statistical tools**. Under the KB's compute- and tool-parity standard ([`pace-multi-agent-compute-parity-synthesis`](pace-multi-agent-compute-parity-synthesis.md), `arXiv:2611.17610`), the experiment cannot separate the contribution of **two-agent Prover–Verifier role separation** from **granting an agent deterministic statistical tools and `3` iterative execution turns**—and both roles share the **exact same frozen LLM backbone** (`§6`).
2. **Unthresholded `55`-sensor statistical testing (`§6 Limitations`)**: The `Verifier` calls `ANOVA`, correlation, and $\chi^2$ tools across **`55` continuous inline sensors + `2` categorical chamber IDs + `10` metrology responses**, yet **enforces no fixed $\alpha$ significance threshold and no multiple-hypothesis correction (Bonferroni or Benjamini–Hochberg)**, leaving $p$-value interpretation to free-form LLM judgment. Promoting that unthresholded loop verbatim as a reusable statistical-verification skill would induce family-wise false discoveries on real non-Gaussian fab data (`818` nominal lots here are clean i.i.d. synthetic Gaussians).
3. **Existing KB skills already cover ADK orchestration and interactive diagnostic exploration**: Google ADK loop/graph orchestration and deterministic gates are covered in [`google-adk`](../skills/google-adk/SKILL.md) ([`adk2-orchestration-three-pillars`](adk2-orchestration-three-pillars.md)), multi-agent diagnostic subspace exploration is covered in [`subspace-council-global-explorer-fusion`](../skills/subspace-council-global-explorer-fusion/SKILL.md) (`STAGE-Med`), and provenance-preserving verifier auditing is covered in [`verification-transport-provenance-audit`](../skills/verification-transport-provenance-audit/SKILL.md).

---

## Experimental Architecture & Quantitative Findings

### 1. Google ADK Two-Agent Architecture (`Algorithms 1–2`, `N_max = 3`)

- **`Prover` (`Algorithm 1` — 3-Phase Hypothesis-Code Alignment)**:
  1. *Phase 1 (Initial Hypothesis)*: Generates initial candidate root-cause hypothesis $O_{\mathrm{init}}$ (process step + sensor/parameter, or `None`) from lot-level summary context and any prior `Verifier` challenge feedback $F_{r-1}$.
  2. *Phase 2 (Sandboxed Code Synthesis & Execution)*: Writes targeted Python analysis code $K_{\mathrm{gen}}$ and executes it in an isolated sandbox over the `25`-wafer lot telemetry and baseline reference distributions.
  3. *Phase 3 (Self-Consistency Gate)*: Compares executed numerical output against $O_{\mathrm{init}}$. If code execution supports $O_{\mathrm{init}}$, emits structured claim `(root_cause, process_area, quantitative_evidence)`; if execution contradicts $O_{\mathrm{init}}$ (and no consistent alternative is verified within the turn), **defaults conservatively to `None`**.
- **`Verifier` (`Algorithm 2` — Tri-State Deterministic Statistical Audit)**:
  - Invokes pre-audited deterministic statistical functions—one-way `ANOVA` across lots/chambers, control-chart excursion checks, pairwise correlation checks, and $\chi^2$ categorical chamber-routing tests—without trusting `Prover`-authored scripts.
  - Emits one of three verdicts:
    - **`Accept`**: Terminates loop and outputs verified `(process_area, tool_parameter)` (or `None`).
    - **`Challenge`**: If $r < N_{\max}$ (`N_max = 3`), returns a structured statistical critique $F_r$ (for example, pointing out an unexamined upstream chamber interaction or confounding drift) to re-invoke `Prover`.
    - **`Reject`** (or $r = N_{\max}$ without `Accept`): Terminates loop and **defaults to `None` while flagging the lot for manual engineering review**, prioritizing fab false-alarm suppression (`0%` false tool shutdowns on Gemini).

### 2. Synthetic Semiconductor Benchmark (`1,000` Lots = `25,000` Wafers)

- **Feature schema (`Tables 2–8`)**: `25` wafers/lot across **`55` continuous inline equipment sensors** (`41` core sensors across `Tables 2–6` [`Photolithography` `9`, `Dry/Wet Etch` `9`, `CVD` `8`, `CMP` `8`, `Ion Implantation` `7`] + `14` extended multi-zone/chamber sensors in `Table 7`), **`2` categorical chamber routing IDs** (`Dry Etch Chamber ID`, `CVD Chamber ID`), and **`10` downstream inline metrology & E-test parameters** (`Table 8`, including `CD1/CD2 Center & Edge`, `Film Thickness`, `Post-CMP Thickness`, `Sheet Resistance Rs`, `Via Resistance`, `Leakage Current`, `Yield`).
- **Cohort composition (`818` nominal + `182` anomalous lots)**:
  - **`818` nominal lots**: Clean baseline Gaussian operating distributions (`0` injected faults).
  - **`173` single-operation excursion lots**: `21` Photolithography dose drifts, `65` Etching drifts (`29` Dry Etch `HBr` gas flow + `36` Wet Etch `HF` concentration), `29` `CVD` `SiH4` silane flow drifts, `36` `CMP` slurry flow drifts, and `22` Ion Implantation beam-current drifts.
  - **`9` multi-variable / cross-step benchmark lots (`3` scenarios $\times$ `3` lots)**:
    - *Scenario 1 (Confounded upstream vs. mid-line drift)*: Simultaneous Lithography focus drift and Dry Etch temperature ramp impacting `CD1`/`CD2`.
    - *Scenario 2 (Sub-threshold compounding excursion)*: Individually sub-alarm `+1.5` to `+2.0\sigma` `CVD` film-thickness drift combined with `+1.5\sigma` `CMP` under-polish causing downstream `PVD` via-open / `Rs` spikes (`3\sigma` rules on individual upstream steps miss both).
    - *Scenario 3 (Chamber-by-chamber interaction)*: Defect triggered exclusively when wafers route through **`Dry Etch Chamber 3` AND `CVD Chamber B`** (`SiH4` MFC interaction), requiring joint $\chi^2$ + stratified `ANOVA` verification.

### 3. Quantitative Performance Breakdown (`Table 1`)

Metrics: **`TA@1`** (`Tool/Parameter Top-1 Accuracy`, exact offending sensor/parameter or `None` on nominal lots) and **`LA@1`** (`Localization Top-1 Accuracy`, exact offending process unit operation or `None` on nominal lots).

| Model | Method | All `1,000` Lots `TA@1` | All `1,000` Lots `LA@1` | Nominal (`818`) Correct `None` | Anomalous (`182`) `TA@1` | Anomalous (`182`) `LA@1` |
|:---|:---|:---:|:---:|:---:|:---:|:---:|
| **`Gemini 3.1 Pro`** | Single-Pass LLM | `99.0%` (`990`) | `97.8%` (`978`) | **`818 / 818` (`100%`)** | `94.5%` (`172 / 182`) | `87.9%` (`160 / 182`) |
| **`Gemini 3.1 Pro`** | **ADK Prover–Verifier** | **`99.2%` (`992`)** | **`98.9%` (`989`)** | **`818 / 818` (`100%`)** | **`95.6%` (`174 / 182`, `+1.1` pp)** | **`94.0%` (`171 / 182`, `+6.1` pp)** |
| **`Gemini 3.5 Flash`** | Single-Pass LLM | `98.5%` (`985`) | `92.1%` (`921`) | **`818 / 818` (`100%`)** | `91.8%` (`167 / 182`) | `56.6%` (`103 / 182`) |
| **`Gemini 3.5 Flash`** | **ADK Prover–Verifier** | **`98.9%` (`989`)** | **`94.7%` (`947`)** | **`818 / 818` (`100%`)** | **`94.0%` (`171 / 182`, `+2.2` pp)** | **`70.9%` (`129 / 182`, `+14.3` pp)** |
| **`Gemma 4`** | Single-Pass LLM | `88.6%` (`886`) | `88.0%` (`880`) | `810 / 818` (`99.0%`) | `41.8%` (`76 / 182`) | `38.5%` (`70 / 182`) |
| **`Gemma 4`** | **ADK Prover–Verifier** | **`92.2%` (`922`)** | **`90.4%` (`904`)** | `810 / 818` (`99.0%`) | **`61.5%` (`112 / 182`, `+19.7` pp)** | **`51.6%` (`94 / 182`, `+13.1` pp)** |

- **Why `All-Lot` accuracy (`98.5%–99.2%`) masks large anomalous-lot gaps**: Because **`81.8%` (`818 / 1,000`)** of the dataset is nominal and Gemini models score `818 / 818` on nominal lots, overall `LA@1` on `Gemini 3.5 Flash` looks high (`92.1%`) even when **anomalous-lot process localization is only `56.6%` (`103 / 182`)**! Reporting anomalous-cohort recall separately from nominal specificity is essential on imbalanced industrial streams.
- **Why single-pass `TA@1` exceeded `LA@1` (`91.8%` vs. `56.6%` on `Flash`)**: Single-pass models frequently named the anomalous sensor column from summary statistics (`TA@1`) while misattributing that sensor to a downstream metrology/process stage (`LA@1`); the `Verifier`'s `Challenge` rounds forced process-step re-attribution (`+14.3` pp on `Flash`, `+6.1` pp on `Pro`) and solved the multi-variable `Scenario 1–3` lots where single-pass attribution stalled on downstream `PVD` symptoms.

---

## Manuscript Verification & Methodological Caveats

1. **PDF-only manuscript reconstruction (`0` LaTeXML HTML on arXiv)**: `arXiv:2612.19555v1` was submitted without LaTeX source / LaTeXML HTML (`22` PDF pages). Every integer numerator in `Table 1` cross-checks exactly against the `818` nominal + `182` anomalous denominators (e.g., `Gemini 3.1 Pro` `TA@1`: `818 + 172 = 990` [`99.0%`] $\to$ `818 + 174 = 992` [`99.2%`]; `LA@1`: `818 + 160 = 978` [`97.8%`] $\to$ `818 + 171 = 989` [`98.9%`]; `Gemma 4` `TA@1`: `810 + 76 = 886` [`88.6%`] $\to$ `810 + 112 = 922` [`92.2%`]).
2. **Process-step count framing (`5` core unit operations vs. `7` process steps)**: The abstract and `§3`/`§5` alternate between *"seven process steps"* (`Photolithography`, `Dry Etch`, `Wet Etch`, `CVD`, `CMP`, `Ion Implantation`, `PVD`) and *"five primary process areas (core unit operations)"*. `Appendix A` clarifies that the `5` core unit-operation tables (`Tables 2–6`) expand to `7` sub-areas when `Etching` is split into `Dry Etch` and `Wet Etch` and downstream `PVD` metallization (`Scenario 2`) is counted. Likewise, multi-channel rows in `Tables 2, 4, 5, 6, 7, 8` (`Overlay (X, Y)`, `Heater Temp Zone 1 & 2`, `Zone 1 & 2 Pressures`, `Faraday Cup Left & Right`, `CVD Chamber A, B, C SiH4 Flow`, `CD1/CD2 Center & Edge`) expand to **`41 + 14 = 55` continuous inline sensors** and **`10` metrology parameters**.
3. **Key threats to external validity (`§6`)**:
   - Synthetic clean Gaussian noise without autocorrelated tool drift, missing wafer telemetry, or sensor miscalibration.
   - Same LLM backbone in both `Prover` and `Verifier` (risking correlated blind spots; cf. `"DO: Use heterogeneous, cross-family rosters for deliberation and joint verification"` in [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md)).
   - Latency, token cost, round-by-round convergence (`r = 1, 2, 3`), and `Challenge` vs. `Reject` counts are not reported.

---

## Practical Engineering Takeaways

1. **Separate open-ended sandboxed `Prover` code exploration from pre-audited deterministic `Verifier` statistical tools in Google ADK**: When building diagnostic ADK `LoopAgent` workflows ([`adk-workflow-architecture.md`](../rules/adk-workflow-architecture.md), [`adk-agentic-workflow.spec.md`](../specs/adk-agentic-workflow.spec.md)), enforce `Prover` hypothesis-to-execution consistency before emitting claims, restrict the `Verifier` to vetted read-only statistical tools (`ANOVA`, $\chi^2$, control charts) rather than trusting `Prover`-written scripts, cap `Challenge` iterations at `N_max = 3`, and route `Reject` / cap-expiry states to **`None + manual_review_flag`** rather than forcing an unverified root-cause label.
2. **Hard-code multiple-testing corrections (`Bonferroni` / `Benjamini–Hochberg` FDR) inside statistical verifier tools**: Never let an LLM `Verifier` eyeball raw $p$-values across `50+` sensor columns; compute family-wise or FDR-adjusted $q$-values deterministically in the tool return payload and pass explicit binary threshold verdicts ([`explicit-verdict-verifier-feedback-formatting`](../skills/explicit-verdict-verifier-feedback-formatting/SKILL.md)).
3. **Always benchmark multi-agent diagnostic loops against a tool-matched single-agent ReAct/code baseline and report minority-excursion recall separately**: Report anomalous-cohort `TA@1`/`LA@1` separately from `80%+` nominal-lot specificity, and include a single-agent baseline granted the *same* Python sandbox, statistical tools, and `3`-turn budget before attributing gains to multi-agent role separation.
