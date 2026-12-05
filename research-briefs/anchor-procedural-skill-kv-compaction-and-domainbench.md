<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Anchor & DomainBench: Reconstruction-Anchored KV-Cache Compaction and Granular Headroom Benchmarking for Procedural Skills

**Paper**: *Anchor: Amortized KV-Cache Compaction for Procedural Skills* (`arXiv:2612.02283`)  
**Authors**: Weixing Wang, Kexin Wang, Benjamin Bergner, Shayan Jawed, Yinghan Zhao, Bei Chen, Jens Lehmann, & Cheng Wang (Amazon, Hasso Plattner Institute, University of Potsdam)  
**Category**: `cs.AI` (2026-12-01)  
**Triage**: **Research Brief** (white-box neural KV-cache emitter training pipeline over `640,833` samples on `8 × H200` GPUs + the `716`-task `DomainBench` procedural tool-use benchmark)  
**Code / Benchmark**: `https://huggingface.co/datasets/phoeniwwx/DomainBench`

---

## Why Not a Standalone Skill?

`Anchor` (`arXiv:2612.02283`) addresses a real serving bottleneck—compressing long procedural `SKILL.md` prompts (`756–10,000` tokens; median `~3,543` tokens on `DomainBench`) into reusable per-layer KV-cache prefixes in a single `138 ms` forward pass (`102.6 MiB` vs. `422.1 MiB` full-context KV per skill at $r = 4$). However, like [`skillmem-compact-external-skill-memory-latent-mas.md`](skillmem-compact-external-skill-memory-latent-mas.md) (`arXiv:2610.37935`) and [`heterofold-cross-family-kv-transfer.md`](heterofold-cross-family-kv-transfer.md) (`arXiv:2609.26071`), the method is a **per-backbone white-box neural pretraining pipeline** (`~236M`-parameter affine emission head + layer-`0` token-saliency pooler trained for `7,200` steps across `8 × H200` GPUs on `640,833` `(skill, query, gold_call)` rows, tightly coupled to internal Transformer hidden states $H \in \mathbb{R}^{L_c \times n \times d}$ and full-attention K/V projection layers of `4B`-class open-weight checkpoints) paired with a **new evaluation benchmark (`DomainBench`)**. Rather than a portable natural-language runtime skill like [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) or [`protocol-preserving-context-trimming`](../skills/protocol-preserving-context-trimming/SKILL.md), its reusable engineering value lies in **two crisp empirical laws** captured in our skill-system and evaluation rules: (1) sequential behavioral distillation catastrophically erases Stage-1 API schema identifiers unless a low-weight whole-document reconstruction anchor ($\mu = 0.2$) remains active, and (2) existing agentic skill benchmarks (`SWE-Skills-Bench`, `SOP-Bench`, `LongBench v2`) lack `no-skill` vs. `full-skill` headroom on modern base models (`+0.007` to `+0.056` on `Qwen3-4B`), requiring verified near-zero parametric floors, `Schema-Only` controls, and nested `Tool -> Schema -> Call` set-$F_1$ scoring.

---

## 1. Architecture / Setup & Manuscript Verification Notes

### Emitter Architecture & Two-Stage Anchored Training
Given a frozen $n$-layer LLM $\theta$ ($d = 2560, n = 36$ on `Qwen3-4B-Instruct-2507`; $42$ layers on `Gemma-4-E4B-it` with `35` sliding-window [`512`] and `7` full-attention layers, where `Anchor`, `Attention Matching`, and `Still` populate **only the `4` full-attention layers that own a KV cache**) and a procedural skill $c$ of length $L_c$ tokens compacted at ratio $r$ into $m_i = \lceil L_c / r \rceil$ active slots:
1. **Frozen encoding & layer-`0` saliency windowed pooling**: A single pass of $\theta$ extracts $H \in \mathbb{R}^{L_c \times n \times d}$. Disjoint adaptive-pooling windows $\mathcal{W}_j$ ($o = 0$) pool per-layer states using softmax weights from a shared linear scorer $s_\psi(h_t^0) = W_\psi h_t^0 + b_\psi \in \mathbb{R}^n$ reading layer-`0` states ($W_\psi, b_\psi$ zero-initialized so step-`0` equals exact windowed mean pooling to $\sim 10^{-7}$ float tolerance).
2. **Residual affine emission & manifold-preserving `NoPE` K/V projection**: A zero-initialized per-layer head $\widetilde{p}_j^\ell = p_j^\ell + W_\ell p_j^\ell + b_\ell$ ($W \in \mathbb{R}^{n \times d \times d}$, `~235.93M` parameters) feeds slots **without positional encodings (`NoPE`)** through $\theta$'s frozen layer norms and K/V projections.
3. **Identifier-weighted two-stage objective (`7,200` global steps, `AdamW`, $\mathrm{lr} = 3 \times 10^{-4}$, batch `32`, schema-identifier token weight $\alpha = 3.0$)**:
   - **Stage 1 (Knowledge Preservation)**: Teacher-forced full-document reconstruction $\mathcal{L}_{\mathrm{KP}}(\phi) = \mathbb{E}_c[\operatorname{CE}_\alpha(c \mid \mathcal{Z}_\phi(c))]$.
   - **Stage 2 (Anchored On-Policy Distillation)**: Warm-started from Stage 1, optimizes $\mathcal{L}_{\mathrm{stage2}} = \mathcal{L}_{\mathrm{KD}} + \lambda \mathcal{L}_{\mathrm{gold}} + \mu \mathcal{L}_{\mathrm{anchor}}$ with **$\lambda = 1.0, \mu = 0.2$**, combining trajectory-averaged **forward KL** $D_{\mathrm{KL}}(p_{\mathrm{T},t} \| p_{\mathrm{S},t}^\phi)$ along non-differentiated student rollouts $\widetilde{y} \sim p_\theta(\cdot \mid \mathcal{Z}_\phi(c), q)$, teacher-forced gold tool-call cross-entropy $\mathcal{L}_{\mathrm{gold}}$, and replayed whole-document reconstruction $\mathcal{L}_{\mathrm{anchor}}$.
4. **Training corpus (`640,833` rows across `>61k` unique skills, held out by `xLAM` tool family)**: Blends `xlam_compact` (`5,849` rows, `~800` families, `756–4,130` tokens, median `18` tools), `superni_compact` (`27,184` rows, `700` families, `400–2,000` tokens), `unnatural_compact` (`52,800` rows, `300–1,500` tokens), and `synth_million` (`555,000` long-skill-first synthetic rows grown via `Gemma-4-31B-it`, cross-validated by `Qwen3.6-35B-A3B` + deterministic JSON-schema/grounding checks, `2,000–10,000` tokens, median `19` tools; overall median `~3.5k` tokens).

### `DomainBench` Construction (`1,200 -> 811 -> 716` Tasks)
Built over **`100` held-out procedural skills** from `48` validation `xLAM` tool families (`756–4,130` tokens, median `~3,543`, median `18` tools/skill, `6` personas, `15` wrappers): `1,200` authored tasks (`600` single-call + `600` multi-call) were filtered by a `3`-judge majority vote (`2× Gemma-4-31B-it` at $T \in \{0.0, 0.4\}$ + `1× Qwen3-32B` $\to$ `811` retained: `496` single / `315` multi) and **`3`-annotator human adjudication** across `6` binary checks (all `6` required, zero gold edits permitted, Fleiss' $\kappa = 0.73$ $\to$ **`716` released tasks: `436` single-call + `280` multi-call**). Predictions are scored via deterministic maximum one-to-one set matching (`Eq. 12`) at three nested levels: **`Tool-F1`** (tool name) $\ge$ **`Schema-F1`** (`+` exact argument-key set) $\ge$ **`Call-F1`** (`+` normalized exact argument values).

### Verified Manuscript Discrepancies (`_html.txt` vs. `_pdf.txt` & Internal)
1. **Emission width $m_{\max} = 5200$ vs. $4096$**: `Table 10` (`Appendix C.1`) lists `Emission width (m_max) = 5200` for both stages, whereas `Appendix D` (`Training`, p. 22) states `m_max = 4096` and `Appendix G.5` (p. 29) confirms the profiling build allocates *"`4,096` emission slots before the retained cache keeps only the active ones"* (creating `3.27 GiB` transient build memory).
2. **`Table 2` vs. `Table 11` second-best underline on `Gemma-4-E4B` `SWE-Skills-Bench`**: `Table 2` (`§5.1`) underlines only `Still` (`0.233`, $\Delta\text{base} = -0.189$) as second-best behind `Anchor` (`0.344`, `-0.078`), whereas `Table 11` (`Appendix G`) erroneously underlines **both** `Still` (`0.233 ± 0.011`) and `Cartridges` (`0.194 ± 0.006`, `-0.228`).
3. **HTML rendering & author-email order quirks**: In `Algorithm 1` (`Appendix C.1`), LaTeXML HTML (`line 1256`) drops the leading `3` in `lr = × 10 − 4` while PDF (`line 1092`) prints `lr = 3 × 10^-4`; conversely, PDF figures (`Fig. 1` & `Fig. 5b`) contain exact bar labels (`1.41 / 1.45 / 1.98 / 2.21 / 3.23 / 3.34 / 3.8` judge scores and `0.61 / 0.53 / 0.49` `Anchor` vs. `0.58 / 0.45 / 0.30` `L2 Norm` vs. `0.52 / 0.44 / 0.23` `IF Only` `DomainBench` `F1`s) omitted from HTML text. On page 1, HTML binds `cwngam@amazon.de` to `Weixing Wang` (`HPI/Potsdam`) and `weixing.wang@hpi.de` to `Kexin Wang` (`Amazon`) due to swapped email order in the LaTeX header. Note also that the `0.88 GiB` resident emitter footprint (`Appendix G.5`, `8.48` vs. `7.55 GiB`) reflects `FP32` master/emitter weights (`36 × 2560^2 × 4 B = 0.879 GiB`) under `bf16` `autocast`.

---

## 2. Core Empirical Findings

### Finding 1: Existing Skill Benchmarks Lack No-Skill Headroom, Masking Severe Compaction Losses (`Table 2`, `Table 11`, `Fig. 3`)
Across `3` seeds at $4\times$ compaction (`768` fixed latents/tokens for `Still`, `SKIM`, and `Cartridges`):

| Backbone & Method | `DomainBench` `Call-F1` (`Rec.`) | `SOP-Bench` `Macro TSR` (`Rec.`) | `LongBench v2` `Acc.` (`Rec.`) | `SWE-Skills-Bench` `Pass` (`Δbase`) |
|:---|:---|:---|:---|:---|
| **`Qwen3-4B` — Base (no skill)** | `0.001 ± 0.001` (`0.0%`) | `0.244 ± 0.018` (`0.0%`) | `0.302 ± 0.010` (`0.0%`) | `0.405 ± 0.021` (`0.000`) |
| **`Qwen3-4B` — Full-context ref.** | `0.763 ± 0.011` (`100%`) | `0.270 ± 0.005` (`100%`) | `0.358 ± 0.008` (`100%`) | `0.412 ± 0.015` (`+0.007`) |
| `Attention Matching` ($4\times$) | `0.072 ± 0.009` (`9.3%`) | `0.078 ± 0.005` (`0%`) | `0.341 ± 0.009` (`69.6%`) | `0.118 ± 0.007` (`-0.287`) |
| `Still` (`768` latents) | `0.125 ± 0.09` (`16.3%`) | `0.253 ± 0.011` (`34.6%`) | `0.328 ± 0.012` (`46.4%`) | `0.239 ± 0.02` (`-0.166`) |
| `SKIM` (`768` soft tokens) | `0.242 ± 0.012` (`31.6%`) | `0.241 ± 0.008` (`0%`) | `0.311 ± 0.013` (`16.1%`) | `0.157 ± 0.007` (`-0.248`) |
| `Cartridges` (`768` KV, per-skill GD) | `0.344 ± 0.008` (`45.0%`) | `0.211 ± 0.013` (`0%`) | **`0.351 ± 0.014` (`87.5%`)** | `0.211 ± 0.012` (`-0.194`) |
| **`Anchor` ($r = 4$)** | **`0.497 ± 0.006` (`65.1%`)** | **`0.307 ± 0.009` (`242.3%`)** | `0.337 ± 0.011` (`62.5%`) | **`0.356 ± 0.019` (`-0.049`)** |
| **`Gemma-4-E4B` — Base / Full ref.** | `0.002` / `0.825` | `0.196` / `0.368` | `0.211` / `0.345` | `0.422` / `0.438` (`+0.016`) |
| `AM` / `Still` / `SKIM` / `Cartridges` | `0.047` / `0.231` / `0.311` / `0.153` | `0.031` / `0.201` / `0.185` / `0.221` | `0.232` / `0.247` / `0.224` / **`0.301`** | `0.101` / `0.233` / `0.135` / `0.194` |
| **`Anchor` ($r = 4$)** | **`0.487 ± 0.005` (`58.9%`)** | **`0.271 ± 0.017` (`43.6%`)** | `0.278 ± 0.024` (`50.0%`) | **`0.344 ± 0.031` (`-0.078`)** |

- **Declarative recall $\neq$ procedural tool execution**: Training-free `Attention Matching` recovers **`69.6%`** of `LongBench v2` factual recall on `Qwen3-4B` yet collapses to **`9.3%` (`0.072`)** and **`5.5%` (`0.047`)** on `DomainBench`—failing already at coarse tool naming (`Tool-F1` `0.164` / `0.138` vs. `Anchor` `0.613` / `0.557`, `Table 3`) and degrading `SOP-Bench` far below the no-skill base (`0.078` vs. `0.244`). Even at $r = 8$, `Anchor` retains `0.325` (`42.5%`) and `0.334` (`40.3%`) `Call-F1` (`Activation Beacon` at $3.58\times / 5.76\times$ reaches `0.287 / 0.219`, `Table 13`; fixed `m = 768` `Anchor` reaches `0.383` vs. `0.125` `Still`, `Appendix G.4`).
- **Negative transfer on code-dense `SWE-Skills-Bench`**: Where full text skills add only `+0.007` (`Qwen3-4B`) and `+0.016` (`Gemma-4-E4B`), **every KV/soft-token compactor degrades pass rate below no-skill base** (`-0.166` to `-0.321` for baselines; `-0.049` and `-0.078` smallest drop for `Anchor`) due to dense inline code blocks. Conversely, on human-written `MedCalc-Bench` (`1,100` tasks) and `APIBench TF Hub` (`685` requests, single-card & domain-cards, `Table 4`), `Anchor` wins `4/6` settings (second only to `487 s`/skill `Cartridges` in `2/6`) and is the **only method that never drops below the no-document baseline**.

### Finding 2: The `Anchoring Effect`—Sequential Instruction-Following Distillation Erases Stored API Schemas (`Fig. 5`, `Tables 5–6 & 15`)
- **Early Stage-2 erasure & `>2x` `Call-F1` recovery**: Warm-starting Stage 2 without $\mathcal{L}_{\mathrm{anchor}}$ (`IF Only`) erases Stage-1 reconstructed identifier match within the first few hundred steps (`Fig. 5a`), dropping `DomainBench` `Tool / Schema / Call-F1` from **`0.61 / 0.53 / 0.49` (`Reconstruction Anchor`) to `0.52 / 0.44 / 0.23` (`IF Only`)** (`0.58 / 0.45 / 0.30` with generic parameter `L2 Norm` regularization).
- **Held-out loss & weight ablations (`Tables 5–6`)**: Combining all three terms ($\mathcal{L}_{\mathrm{KD}} + \mathcal{L}_{\mathrm{gold}} + 0.2\mathcal{L}_{\mathrm{anchor}}$) reaches **`0.580` `Tool` / `0.471` `Schema` / `0.398` `Call-F1` (`3.34` Judge)** vs. `0.254` `Call-F1` without $\mathcal{L}_{\mathrm{anchor}}$ (`\mathcal{L}_{\mathrm{KD}} + \mathcal{L}_{\mathrm{gold}}`), `0.311` Stage-2 cold start, `0.017` Stage-1 init alone, and `0.034` $\mathcal{L}_{\mathrm{KD}}$ alone (`0.147` with $\mathcal{L}_{\mathrm{KD}} + \mathcal{L}_{\mathrm{anchor}}$). **Keep $\mu$ small (`0.2`)**: raising $\mu \to 0.4 / 0.6 / 0.8$ monotonically lowers `Call-F1` (`0.398 -> 0.325 -> 0.298 -> 0.262`). **Forward KL** beats SDFT **reverse KL** (`0.034` vs. `0.000` `Call-F1`), pooling **hidden states $H$** beats raw $K\|V$ (`0.398` vs. `0.315`), **`NoPE`** beats `RoPE` (`0.398` vs. `0.374`), and learned saliency $s_\psi$ lifts `Call-F1` `0.334 -> 0.398` despite minimal judge shift (`3.28 -> 3.34`).

### Finding 3: Order Dependency, Hybrid `Anchor + Verbatim Schema` Gains, and Single-`H200` Serving Profile (`Tables 12, 14, 16–17`)
- **Sequential dependency & `Schema-Only` decomposition**: On `76` `Claude Opus 5`-verified order-dependent multi-call tasks (`1` call/round, `Table 12`), `Anchor` solves **`0.301`** (`0.419` `Call-F1`) vs. `0.103` `Cartridges`, `<= 0.040` others, and `0.437` full context. Providing **verbatim tool schemas alone (`12.6%` of skill tokens, no procedural rules, `Table 16`)** already reaches **`0.329` `Call-F1`** (above every prior compactor except `Qwen` `Cartridges` at `0.344`!), `Anchor` alone reaches **`0.497`**, and **hybrid `Anchor + verbatim schema`** jumps to **`0.565` `Call-F1` (`0.547 / 0.570` completion)**. Across `3` LLM judges accepting valid alternatives (`Gemma-4-31B-it`, `Qwen3-32B`, and out-of-pipeline `gpt-oss-120b`, $\kappa = 0.685\text{--}0.876$, `Table 17`), `Anchor` completes **`0.412–0.489`** vs. `<= 0.239` for `SKIM`/`Still`/`AM`.
- **Serving profile (`Table 14`, `50` skills on `1 × H200`)**: `Anchor` compacts a skill in **`138 ms`** (`3,500x` faster than `Cartridges`' `487 s`/skill; `34x` faster than `AM`'s `4,678 ms`), cuts retained KV **`4.1x` (`422.1 -> 102.6 MiB`)**, and matches full-context post-build `TTFT` (`30.8` vs. `30.3 ms`) and decode throughput (`41.0` vs. `41.9 tok/s`; vs. `SKIM` `57.5 ms` / `21.3 tok/s`).

---

## 3. Practical Implications for Agent Engineering

1. **Use hybrid `compacted procedural prose + verbatim API schemas` rather than compacting schemas or code blocks blindly**: Tool schemas occupy only **`12.6%`** of procedural skill tokens yet carry exact identifier constraints (`0.329` `Call-F1` alone; `+0.068` `Call-F1` and `+0.081` to `+0.135` judge completion when kept verbatim alongside `Anchor`), whereas compacting code-heavy `SWE-Skills-Bench` documents degrades pass rates across every method (`-4.9` to `-32.1` pp). Keep compact JSON/TypeScript schemas and dense code templates verbatim in a prefix-cached tier ([`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md)), and apply KV compaction only when multi-skill VRAM capacity (`422.1 -> 102.6 MiB`/skill) binds across `10+` reused requests per skill (`44.8 ms` at $N=10$, `32.2 ms` at $N=100$ vs. `170.5 ms > 121.5 ms` at $N=1$).
2. **Never train sequential Stage-2 behavioral skill compactors without an active low-weight reconstruction anchor**: Pair forward-KL on-policy distillation + teacher-forced gold calls with $\mu \approx 0.2$ whole-document reconstruction and $\alpha = 3$ identifier upweighting over `NoPE` hidden-state slots (and restrict cache injection to KV-owning full-attention layers on hybrid sliding-window architectures like `Gemma-4`).
3. **Gate skill-compaction and context-compression benchmarks on `no-skill` vs. `full-skill` headroom and `Schema-Only` baselines**: Always verify `Full - Base` headroom (`> 0.50` on `DomainBench` vs. `0.007–0.056` on `SWE-Skills-Bench`/`SOP-Bench`/`LongBench v2`), include a `Schema-Only` arm so API-signature access is not misattributed to procedural instruction retention, and report nested `Tool-F1 >= Schema-F1 >= Call-F1` alongside multi-round dependency-valid execution.

---

## Cross-References

- **Rules**:
  - [`skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Maintain byte-identical prefix ordering for static skills and tools"`, `"DO: Charge a token penalty for every injected skill document"`, `"DO: Enforce protocol-aware context trimming with adaptive budget guardrails"`, `"DO: Schedule working-context compaction around materialized disk edits and preserve open-vs-settled epistemic tags"`, and `"DO: Extract skills as explicit text from paired trajectories before distilling them into role-conditioned latent representations"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DO: Decompose evaluations into atomic checklist items"` and `"DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance"`
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Pass cross-model KV-cache latent handoffs across untrusted data or unauthenticated agent boundaries, or rely on target-side cache guards to preserve prompt-injection utility"`
- **Spec Templates**:
  - [`skill-library.spec.md`](../specs/skill-library.spec.md) — Skill token budgeting, format selection, and runtime injection
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Tool selection, parameter schema, and multi-judge evaluation gates
- **Related Skills**:
  - [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) — Deterministic prompt tiering to maximize native KV-cache reuse (`ContextPipe`, `arXiv:2609.00749`)
  - [`protocol-preserving-context-trimming`](../skills/protocol-preserving-context-trimming/SKILL.md) — Retaining tool schemas and active protocol state under context budgets (`arXiv:2609.16461`)
  - [`capability-aware-skill-selection`](../skills/capability-aware-skill-selection/SKILL.md) — Token-penalized set-level skill selection (`BPS`, `arXiv:2608.19993`)
  - [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md) — Subtask-level text-over-code skill authoring (`arXiv:2608.20274`)
- **Research Briefs**:
  - [`skillmem-compact-external-skill-memory-latent-mas.md`](skillmem-compact-external-skill-memory-latent-mas.md) — Role-conditioned latent skill memory for `4B–14B` `LatentMAS` (`arXiv:2610.37935`)
  - [`compact-bench-working-context-compaction.md`](compact-bench-working-context-compaction.md) — Working-context compaction loss (`43.3 pp`) and epistemic distortion (`arXiv:2611.25673`)
  - [`compressionbench-agent-llm-compression.md`](compressionbench-agent-llm-compression.md) — Why compressed models retain QA recall while collapsing on multi-turn tool schemas (`arXiv:2611.06858`)
  - [`chasm-cross-model-latent-handoff-security-defensive-lessons.md`](chasm-cross-model-latent-handoff-security-defensive-lessons.md) — Security boundaries of latent KV-cache injection (`arXiv:2611.34278`)
  - [`mcp-code-mode-return-shape-stubs-vs-routers.md`](mcp-code-mode-return-shape-stubs-vs-routers.md) — Cutting upfront tool-schema token bloat via `Code Mode` stubs (`arXiv:2611.19123`)

## Sources

- Wang, W., Wang, K., Bergner, B., Jawed, S., Zhao, Y., Chen, B., Lehmann, J., & Wang, C. (2026). *Anchor: Amortized KV-Cache Compaction for Procedural Skills*. `arXiv:2612.02283` (`src:2612-02283v1`). Dataset: `https://huggingface.co/datasets/phoeniwwx/DomainBench`.
