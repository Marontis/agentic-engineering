# AuraWorld: An Agent Harness for Self-Evolving Code to World

> **Source**: [arXiv:2612.26709](https://arxiv.org/abs/2612.26709) — Yaqi Zhao (`HKUST`), Zeyue Tian (`HKUST` & `Noiz AI`), Lin Wang (`Noiz AI`), Mingzhe Zheng (`HKUST`), Mengtian Li (`Shanghai Film Academy, Shanghai University`), Weijia Chen (`Noiz AI`), Ziyu Wan, Qifeng Chen (`HKUST`), and Hongyu Liu (`HKUST` & `Noiz AI`, December 2026) (`src:2612-26709v1`)
> **Project**: [auraworld-project.github.io](https://auraworld-project.github.io/)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## Why Not a Skill?

Evaluated under the `skill-design-methodology` rubric (`arXiv:2608.20274`), `AuraWorld` scores **`24 / 100` (`Specificity: 8/10` $\times$ `Abstractness: 3/10`; `3/3` $\times$ `1/3 = 3/9`)**, below the `60 / 100` (`6 / 9`) threshold for a reusable cross-project skill:

- **Domain-coupled 3D `Three.js` + per-scene video-diffusion LoRA pipeline (`Abstractness = 3/10`)**: `AuraWorld` is a full-stack visual world-model training system tightly coupled to programmatic `Three.js` scene rigs (`buildWorld(layout)`), `192`-frame (`24 fps`) offscreen proxy video rendering, reference-guided `MiniMax-H3 (Base Ref2VA)` `30`-step video diffusion (`~56` GPU-hours per `200` videos), `GPT-Image-2` frame-anchored crop synthesis, and per-world `rank-128` LoRA fine-tuning (`~9` hours on `4 × NVIDIA H800` GPUs per round per scene). It is an end-to-end multimodal generative training architecture rather than a lightweight subtask procedure an agent can invoke across general software, data, or security repositories.
- **High procedural detail (`Specificity = 8/10`)**: Appendices `A–C` document exact multi-agent roles, `Algorithms 1–3`, `7`-dimension internal diagnostic weights (`Table 10`), and ablations across curriculum planning (`Table 5`), proxy compilation (`Table 6`), and defect-guided condition repair (`Tables 7–8`).

We catalog `AuraWorld` as a Research Brief and extract its three transferable self-improvement and harness-engineering principles—**pairing progressive task hardening with diagnostic failure targeting (`+ Harder tasks` alone degrades performance unless anchored by `Q(c) < 85` failure targeting)**, **stripping test-time repair scaffolds (corrective prompts and visual repair crops) from accepted training tuples so adapter weights internalize clean conditioning**, and **compiling routine control trajectories deterministically with cross-task capability reuse**—into [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md).

---

## Core Concept: Three-Stage Code-to-World Closed Loop (`§3`, `Algorithms 1–3`, `Appendices A–C`)

Interactive video world models (`HelixWorld`, `LingBot-World 2.0`) render photorealistic frames but forget offscreen object states across camera revisits, while executable `Three.js` code preserves exact persistent 3D state (`S_c`) with coarse geometric appearance (`P_c`). `AuraWorld` bridges symbolic state and neural rendering through a `2`-round recursive harness:

1. **Stage 1 — Collaborative Proxy Construction (`§3.1`, `Appendix B.1`)**:
   - **`Scene Builder` (`GPT6-Astra`, `xhigh` reasoning, `0.5–2 h`/world)**: Constructs a modular `Three.js` world $w$ exposing `buildWorld(layout)` with semantic `scope` regions, enclosed volumetric `collision` bounds, articulated `motion` joints (doors, drawers, faucets), and walkable camera corridors, verified via multi-view static/motion inspection and repaired mid-loop when downstream proxy checks expose scene geometry bugs (e.g., `Figure 6`, replacing `6` zero-thickness tabletop planes with a volumetric collision slab for a `15.3 cm` notebook push and persisting the helper via `capability reuse`).
   - **`Planner` (`GPT-6.1 Sol`, `medium`) & `Proxy Builder` (`GPT6-Astra`, `xhigh`, `~2 h` for `200` proxies across `16` workers)**: Generates tasks across `5` categories (`exploration`, `motion`, `occlusion`, `interaction`, `physical events`). Combines **`procedural planning`** (collision-free waypoint/interaction sampling), **`direct compilation`** (deterministically compiling routine camera/articulation plans into `Three.js` scripts without an LLM coding loop), and **`capability reuse`** (persisting verified physical behaviors across tasks) to render persistent temporal state traces $S_c$ and `192`-frame (`24 fps`) coarse RGB proxy videos $P_c$.
2. **Stage 2 — Review-Guided Video Production & Auxiliary-Scaffold Stripping (`§3.2`, `Algorithm 2`)**:
   - Conditioned on $(P_c, J_c, \mathcal{I}_{c,k}, q_{c,k})$, `MiniMax-H3 (Base Ref2VA)` (`30` steps) synthesizes candidate video $\widehat{V}_{c,k}$ for up to $k \le 3$ attempts while **keeping proxy $P_c$ and renderer weights fixed**.
   - A **prompt- and repair-history-blind `Reviewer`** (`GPT-6.1 Sol`, `medium`) audits $\widehat{V}_{c,k}$ against `4` check families (`Camera motion & event order`, `Layout/structure/state` vs. $P_c, S_c$, `World appearance & subject identity` vs. $I_w, J_c$, `Subject motion & physics`, tightening temporal pacing tolerances in Round 2) and outputs `PASS` or `REWORK` with `<= 3` localized defects.
   - On `REWORK`, **`defect-guided repair`** + `Proposer` appends `Correction:` clauses $\delta q_{c,k}$, generates/verifies (`GPT-Image-2` + dedicated image reviewer) or retrieves cached (`repair image reuse`) frame-anchored visual guidance crops into $\mathcal{I}_{c,k+1}$, and stretches rapid-motion clips (`192 -> 226` frames before resampling back to `192`). Unresolved Round-2 tasks fall back to pretrained `H3` ($\Delta = 0$) for up to `3` extra attempts.
   - **Auxiliary cue stripping**: Accepted training tuples store **only clean $(P_c, J_c, V_c)$**, stripping $q_{c,k}$ and $\mathcal{I}_{c,k}$ so the downstream adapter learns to render faithful dynamics directly from $(P_c, J_c)$ without test-time repair crutches.
3. **Stage 3 — Recursive Renderer Learning & Failure-Targeted Curriculum (`§3.3`, `Algorithms 1 & 3`)**:
   - Trains a per-world `rank-128` LoRA adapter $\Delta_w^{(r)}$ (`10` epochs, `AdamW lr = 1e-4`, `~9 h` on `4 × H800`, warm-started from $\Delta_w^{(r-1)}$ at $r = 2$) on $\mathcal{D}_w^{(r)} = \mathcal{N}_w^{(r)} \cup \mathcal{H}_w^{(r)}$ with **`2:1` category-stratified historical replay** ($|\mathcal{N}_w^{(r)}| / |\mathcal{H}_w^{(r)}| = 2$; `Table 9`: `Cloud Café` `139 R1 + 13 H3-fallback = 152 new + 76 replay = 228 pairs`; `Open Plan Living Area` `153 + 5 = 158 new + 79 replay = 237 pairs`).
   - Selects checkpoint $\Delta_w^{(r)}$ on `20` disjoint validation proxies under a `7`-dimension internal rubric $Q(c) \in [0, 100]$ (`Table 10`: Camera `20%`, Spatial `20%`, Actions/physics `15%`, Subject `15%`, Temporal `10%`, World appearance `15%`, Visual quality `5%`, attributing multi-symptom failures to a single root dimension).
   - **Diagnostic-only training replay (`zero leakage`)**: Re-renders Round-$r$ training proxies with $\Delta_w^{(r)}$ *strictly to diagnose residual errors* (regenerated videos never enter training or checkpoint selection). Tasks scoring **`Q(c) < 85` (capped at the `30` lowest-scoring tasks/world)** drive **`failure targeting`** (`1 -> 4` diverse camera/trajectory variants preserving the failed causal mechanism, such as a `90°` sink-door cycle in `Figure 5`) paired with **`harder tasks`** (`>= 3` connected multi-stage interactions and offscreen revisits).

---

## Key Findings (`§4`, `Tables 1–14`)

### 1. Held-Out Multi-Judge Benchmark Across `150` Unseen Test Cases (`Tables 1–2, 11–14`)

Evaluated across `3` unseen `50`-task suites (`Sunlit Kitchen`, `Cloud Café`, `Open Plan Living Area` = `150` total cases, including `42` scheduled offscreen revisit cases and a `30`-case camera-controllable subset) by `3` frontier VLM judges (`GPT-5.6 Sol`, `GPT-6.1 Sol`, `Claude Opus 5.5`; `Overall = 40% Control/Motion + 20% Appearance + 20% Visual Quality + 20% conditional Revisit`):

| Setting & Metric | `Code Video Model` (Pretrained `H3`) | `Code World Model` (`Three.js` Only) | `EdenLive` (Strongest Video Baseline) | **`AuraWorld` (Round 2)** | Lead Over Strongest Baseline |
|:-----------------|:-------------------------------------|:-------------------------------------|:--------------------------------------|:--------------------------|:-----------------------------|
| **Full `150` — `GPT-5.6 Sol` Overall (`Control`)** | `82.13` (`77.78`) | `82.22` (`88.62`) | `86.48` (`86.43`) | **`91.18` (`93.20`)** | **`+4.70` (`+4.58` Control)** |
| **Full `150` — `GPT-6.1 Sol` Overall (`Control`)** | `81.89` (`78.63`) | `79.68` (`86.57`) | `87.21` (`88.33`) | **`92.35` (`92.32`)** | **`+5.14` (`+3.99` Control)** |
| **Full `150` — `Claude Opus 5.5` Overall (`Control`)** | `76.73` (`72.66`) | `82.90` (`82.27`) | `78.79` (`79.94`) | **`85.39` (`86.71`)** | **`+2.49` (`+4.44` Control)** |
| **Scheduled Revisit Completions (`GPT-5.6 / 6.1 / Opus`)** | `29/42, 33/42, 37/42` | `40/42, 41/42, 42/42` | `35/42, 35/42, 42/42` | **`40/42, 40/42, 42/42`** | Persistent offscreen state |
| **`30`-Case Camera Subset Overall (`GPT-5.6 / 6.1 / Opus`)** | `85.57 / 87.31 / 80.58` | `84.72 / 81.91 / 84.33` | `91.85 / 92.58 / 83.27` | **`94.21 / 95.35 / 88.34`** | **`+2.36 / +2.77 / +4.01`** |

- **Per-world dominance (`Tables 12–14`)**: `AuraWorld` wins `Control Fidelity` in **`9/9` world-judge cells** and `Overall` in **`8/9` cells** (the lone exception is `Cloud Café` under `Claude Opus 5.5`, where symbolic `Code World Model` scores `83.00` vs. `81.90` `AuraWorld`).
- **Why implicit video world models fail (`Table 2`)**: On the `30`-case camera subset (`GPT-5.6 Sol`), `HelixWorld` and `LingBot-World 2.0` achieve strong `Motion Fidelity` (`93.32` and `97.19` vs. `95.07` `AuraWorld`) but collapse on `Appearance Fidelity` (**`57.14` and `66.67` vs. `96.67` `AuraWorld`**) and `Revisit Consistency` (**`56.25` and `82.14` vs. `100.00` `AuraWorld`**).

### 2. Recursive Rounds, Curriculum Anti-Synergy Without Failure Targeting, and Harness Efficiency (`Tables 3–8`)

- **Recursive rounds & distilled-backbone Visual Quality ceiling (`Tables 3–4`, `Sunlit Kitchen`, `GPT-6.1 Sol`)**:
  - Across `Pretrained H3 -> Round 1 -> Round 2` (`Table 3`), `Control Fidelity` climbs **`81.30 -> 92.28 -> 95.95` (`+14.65` pts)**, `Appearance` climbs `91.00 -> 95.50 -> 95.50`, `Revisit` jumps **`70.59 -> 100.00 -> 100.00`**, and `Overall` climbs **`82.93 -> 93.50 -> 94.71` (`+11.78` pts)**—while **`Visual Quality` drifts downward `90.45 -> 87.45 -> 86.15` (`-4.30` pts)** due to repeated fine-tuning on synthetic outputs from distilled `MiniMax-H3`, motivating stopping at $r = 2$.
  - On harder Round-2-distribution unseen tasks (`Table 4`), `Overall` jumps **`68.70 (Pretrained) -> 89.15 (Round 1) -> 92.10 (Round 2)` (`+23.40` pts**; `Control` **`60.50 -> 83.13 -> 91.75`**, `Revisit` **`37.50 -> 100.00`**).
- **Harder curriculum alone degrades the model without diagnostic failure targeting (`Table 5`, `100` Round-2 pairs from Round-1 renderer)**:
  - `Base planning`: `93.61` Overall (`Control 94.15`, `Appear 95.00`, `Quality 87.25`, `Revisit 100.00`).
  - `+ Failure targeting` alone: `93.88` Overall (`Control 94.35`, `Quality 87.85`).
  - **`+ Harder tasks` alone**: **Degrades Overall to `92.77` (`-0.84` pts**, `Control` drops `94.15 -> 92.90`, `Visual Quality` drops `87.25 -> 83.55`) because unmastered single-action physical errors compound inside `3+`-stage chains.
  - **`+ Both (Failure targeting + Harder tasks)`**: Reaches **`94.62` Overall (`Control 95.08`, `Appear 96.50`, `Quality 87.35`, `Revisit 100.00`)**, turning curriculum hardening from negative (`-0.84`) to strongly positive (`+1.01`).
- **Proxy construction harness (`Table 6`, `144` tasks across `2` worlds $\times$ `2` seeds)**:
  - `Full harness`: **`98.6%` pass rate**, **`135.2 min`**, **`1.386M` tokens**, and **`$0.702` per valid proxy**.
  - `- Direct compilation`: drops to `91.0%` pass while inflating runtime **`+75.6%` (`237.4 min`)**, tokens **`2.17x` (`3.006M`)**, and cost **`1.80x` (`$1.262`/proxy)**.
  - `- Capability reuse`: drops to `93.1%` pass while inflating runtime **`+51.6%` (`205.0 min`)**, tokens **`1.61x` (`2.229M`)**, and cost **`2.63x` (`$1.846`/proxy)**.
  - `- Procedural planning`: drops to **`90.3%` pass** (`157.8 min`, `1.777M` tokens, `` `$1.156` ``/proxy).
- **Video production iterative repair (`Tables 7–8`)**: Allowing $k = 1 \to 3$ review-guided attempts lifts acceptance from **`39.5%` (`58/147`) to `81.0%` (`119/147`)** (`Cloud Café` R1), `41.3% -> 75.5%` (`Cloud Café` R2 pre-fallback), `38.2% -> 81.6%` (`Living Area` R1), and **`66.5%` (`109/164`) to `93.3%` (`153/164`)** (`Living Area` R2). On `20` shared proxies (`Table 7`), `Full harness` reaches `80.0%` pass at **`1,179.60 s` GPU time, `2.00` attempts, and `93.88k` tokens/passing video**; dropping `Repair image reuse` degrades pass rate to `75.0%` (`1,365.55 s`, `2.33` attempts, `125.18k` tokens), while replacing `Defect-guided repair` with fixed random probabilities passes `1` extra clip (`17/20 = 85.0%` vs. `16/20 = 80.0%`) at higher cost per passing video (`1,245.24 s`, `2.18` attempts, `99.73k` tokens).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`lines 10–5550`) against the `28`-page `pypdf` PDF (`lines 5551–6982`) uncovered **three corrupted table/section cross-references in the LaTeXML HTML (`§4.3`) that are completely accurate in the compiled PDF**, plus two minor manuscript notes:
1. **Three LaTeXML `\ref` mis-resolutions in `§4.3` (`HTML` vs. `PDF pp. 8–9`)**:
   - `§4.3 Recursive renderer learning` (`HTML line 1265`) prints **`(Table 5)`** for the `Pretrained H3 -> Round 1 -> Round 2` progression (`81.30 -> 92.28 -> 95.95`), whereas **`PDF p. 8` (`line 5989`) correctly prints `(Tab. 3)`**.
   - `§4.3 Task complexity across rounds` (`HTML line 1275`) prints **`in Section 4.3`** for the Round-2-distribution evaluation (`68.70 -> 89.15 -> 92.10`), whereas **`PDF p. 9` (`line 6025`) correctly prints `in Tab. 4`**.
   - `§4.3 Harness design` (`HTML line 1494`) prints **`(Table 7)`** for the `144`-task proxy construction ablation (`98.6%` pass, `` `$0.702` ``/proxy), whereas **`PDF p. 9` (`line 6036`) correctly prints `(Tab. 6)`**.
   *(Cause: LaTeXML mis-bound `\label`/`\ref` inside unnumbered `\paragraph` blocks adjacent to table floats in `§4.3`.)*
2. **Round-1 vs. Round-2 training pair count (`§4.1` vs. `Appendix B.4 Table 9`)**: `§4.1` (`line 1127`) summarizes *"Each round trains on 200 proxy and video pairs"*, whereas `Appendix B.4` (`lines 4668–4673`, `Table 9`) specifies that Round 1 trains on `200` pairs/world while Round 2 (`new + 2:1 historical replay`) trains on `200–250` pairs/world (`228` in `Cloud Café`, `237` in `Open Plan Living Area`).
3. **Author affiliation superscript**: Seventh author `Ziyu Wan` carries an empty affiliation superscript in both HTML (`line 103`) and PDF (`Page 1`, `line 5556`).

---

## Relevance to Praxis

- **Failure-targeted curriculum prerequisite**: Never escalate task horizon/stage complexity (`+ Harder tasks`) in self-training loops without concurrently targeting `1 -> 4` variations around low-scoring (`Q(c) < 85`) single-mechanism failures diagnosed on the prior round (`Table 5`: `-0.84` pts alone vs. `+1.01` pts combined).
- **Repair-scaffold stripping for self-distillation**: When an inner critic/repair harness uses auxiliary hints, corrective prompts, or reference crops to turn `39.5%` single-shot outputs into `81%–93%` passing trajectories, **strip the repair hints from the saved training pairs** (and keep `2:1` stratified historical replay + a blind reviewer) so weight updates internalize the behavior directly from production inputs and stop before distilled-backbone quality erosion (`Visual Quality 90.45 -> 86.15` by Round 2). Gate any promoted checkpoint or harness module through `"DO: Pass every self-modification through one acceptance gate"` in [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md).
- **Related Artifacts**:
  - **Rules**: [`../rules/recursive-improvement.md`](../rules/recursive-improvement.md), [`../rules/skill-system-design.md`](../rules/skill-system-design.md)
  - **Skills**: [`reciprocal-p2h-h2p-coevolution`](../skills/reciprocal-p2h-h2p-coevolution/SKILL.md) (`arXiv:2611.34675`), [`counterpart-aware-coevolution-trajectory-allocation`](../skills/counterpart-aware-coevolution-trajectory-allocation/SKILL.md) (`arXiv:2612.06756`)
  - **Research Briefs**: [`c-vis-autonomous-vlm-curriculum-synthesis`](./c-vis-autonomous-vlm-curriculum-synthesis.md) (`arXiv:2612.15338`), [`gamerecon-interactive-world-reconstruction-benchmark-and-rsi`](./gamerecon-interactive-world-reconstruction-benchmark-and-rsi.md) (`arXiv:2612.08539`), [`thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness`](./thinker-rsi-humanoid-predictive-action-review-and-dual-loop-harness.md) (`arXiv:2612.18668`)
