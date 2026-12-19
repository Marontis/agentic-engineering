---
name: program-level-kv-reuse-agentic-reflection
description: >
  Accelerate multi-stage agentic reflection (`generation -> feedback ->
  refinement`) over long contexts without retraining by pinning inter-stage KV
  and hybrid recurrent states per program with successor-first admission,
  keeping later-stage prefills on home decode instances within a relative
  decode-latency budget δ, and setting retrieval-based speculative draft
  lengths from deployment-probed verification step-time tables per KV precision
  (`TurboReflect`).
source: "arXiv:2612.27680"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Program-Level KV-Cache Reuse, Locality-Aware P/D Disaggregation, and Precision-Probed Draft Truncation for Agentic Reflection

## When to Use

Use this serving and runtime optimization procedure (`TurboReflect`, `arXiv:2612.27680`) when running multi-stage self-refinement, critique-and-revise, or iterative verification loops (`2`-stage merged critique+rewrite, `3`-stage `generation -> feedback -> refinement`, or multi-round reflection) over long text or multimodal contexts (`32k–240k` tokens) on self-hosted LLM engines (`vLLM V1`, `SGLang`, `TensorRT-LLM`):
- **Request-level prefix caching (`LRU` APC) evicts inter-stage KV blocks under queueing load**: Because a successor stage arrives only *after* its predecessor finishes decoding, concurrent arrivals evict `61%–94%` of the shared prefix (`6%–39%` matched-prefix reuse under `vLLM++` on text tasks, `0%–28%` on `240k`-token video tasks vs. **`88%–100%` reuse** under program-level retention, cutting cost **`1.76x–1.91x`** from context reuse alone).
- **Standard prefill–decode (`P/D`) disaggregation ships or recomputes `32k–128k` prefixes on every reflection turn** and varies **`1.9x–2.9x`** in cost across `P/D` splits (vs. **`1.08x–1.18x`** under home-decode locality bounded by relative decode-latency budget $\delta$, which cuts `10 s`-window `p99` decode latency from **`3,079 -> 146 ms/token`** on `Qwen3-14B` and **`2,629 -> 454 ms/token`** on `GLM-4.7-Flash`).
- **Refinement stages copy `46%–98%` median spans of the initial draft**, inviting training-free retrieval drafting (`SuffixDecoding`), **while `FP8` KV-cache quantization doubles concurrency**—a combination where uncalibrated speculative draft lengths **increase reflection cost by `+25%`** on latent-attention models (`GLM-4.7-Flash` `1,074.8 -> 1,341.6 s`) unless draft length is truncated using deployment-probed, precision-specific verification step times.

**Do NOT use when:**
- Stages in the reflection loop execute on **distinct model checkpoints with incompatible KV spaces** (e.g., a `70B` generator judged by a separate `8B` critic model) or wait on **unbounded multi-minute external human/environment callbacks** where holding GPU KV blocks in HBM starves active traffic (offload KV to host DRAM/NVMe or apply [`idle-aware-sandbox-memory-tiering`](../idle-aware-sandbox-memory-tiering/SKILL.md) instead).
- You serve strictly over **opaque third-party commercial APIs** without scheduler block-allocator hooks or `P/D` engine control (use prompt-level prefix ordering via [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) and step reduction via [`observation-dependency-step-fusion`](../observation-dependency-step-fusion/SKILL.md) instead).

## Core Insight

Standard inference engines treat each reflection stage as an independent request, creating two coupled KV-cache pathologies: (1) **redundant prefill** (`147–454 s` inter-stage queue waits + full `128k` re-prefills or cross-instance KV transfers), and (2) **precision-coupled verification slowdown**, where enabling write-time `FP8` KV quantization halves per-program memory (`~2x` concurrency) but shifts multi-row verification onto slower attention kernels (`2.1x–2.3x` slower grouped `Triton MLA` verify on `GLM-4.7-Flash`, reaching `2.94x` one-row decode at $q=1$ and `15.68x` at $q=16$, plus a `1.62x` mixed-batch switching tax).

**`TurboReflect`** elevates the **reflection program** to the unit of KV management, stage placement, and draft verification—preserving exact outputs under `BF16` and statistically indistinguishable task scores under write-time `FP8` (`Table 4`, `Table 7`).

| Workload & Topology (`LongBench-Internal`, `Tables 1–3, 8–9, 17–18`) | `vLLM` (`BF16` APC) | `vLLM++` (`FP8` + Native `SuffixDecoding` + Best `P/D`) | `TurboReflect` (`FP8` + Reuse + Adaptive Draft + `2P2D` $\delta=1$) | Key Mechanism & Latency Delta |
|:---|:---:|:---:|:---:|:---|
| **`GLM-4.7-Flash` (`MLA` MoE, `128k`, Colocated / `P/D`)** | `$0.373` (`1,756 s` E2E, `225 ms/tok`) | `$0.390` coloc. / `$0.516` `P/D` (`2,233 s`, `42.5 ms/tok`) | **`$0.208` (`1.79x`) coloc. / `$0.244` (`1.53x` vs `vLLM`, `2.11x` vs `vLLM++`) `P/D`** | Native `FP8` drafting costs **`+25%`** (`1,341.6` vs `1,074.8 s`); adaptive keeps **`2.0%`** drafts (`1,089.2 s`), `859 s` E2E, `96.7%` home-decode stages |
| **`Qwen3-14B` (`GQA` Dense, `128k` / `32k`, Colocated & `P/D`)** | `$0.418` (`929 s`, `99 ms/tok`) / `$0.273` (`580 s`) | `$0.310` coloc., `$0.420` `P/D` (`128k`) / `$0.163`, `$0.213` (`32k`) | **`$0.140` (`2.99x`) coloc., `$0.154` (`2.72x` / `2.73x`) `P/D` (`245 s`, `23.7 ms/tok`)**; **`$0.0878` (`3.11x`)** at `32k` coloc. | Keeps **`93.4%`** drafts (`1.38x` over no-draft); at `32k` `P/D` (`$0.101`, `25.5 ms/tok`, `159 s`) beats `vLLM++` on **both** cost & decode latency (`29.9 ms/tok`) |
| **`Qwen3.8-27B` (`FA3 + Gated DeltaNet`, `128k`, Colocated / `P/D`)** | `$0.357` (`1,014 s`, `137 ms/tok`) | `$0.363` coloc. / `$0.448` `P/D` (`1,129 s`, `14.9 ms/tok`) | **`$0.165` (`2.17x`) coloc. / `$0.203` (`1.76x` / `2.21x`) `P/D` (`375 s`, `26.5 ms/tok`)** | Pins block-aligned `GDN` recurrent states (`784`/`1,648`-tok blocks); **`100%`** prefix reuse (`vs. 5.9%`), keeps **`99.5%`** drafts (`1.27x` over no-draft) |
| **`Kimi-K2.6` (`1T` MoE `NVFP4`, `TP4` on `4×B200`, `128k` Coloc.)** | `$2.026` (`418 s` E2E) | `$1.371` (`288 s` E2E) | **`$0.785` (`2.58x` cost, `3.4x` E2E `122 s`)** | Native `FlashInfer MLA` drafting costs `1.13x` adaptive (`306.4` vs `270.2 s`, worse than `274.9 s` no-draft); adaptive keeps `19%` drafts (`Table 5`) |
| **Multimodal Video (`4.7k–240k` vision tok, `Table 3`, `Table 16`)** | `$0.480` (`Qwen`, `1,096 s`) / `$3.910` (`Kimi`, `390 s`) | `$0.438` coloc., `$0.775` `P/D` (`Qwen`) / `$3.461` (`Kimi`) | **`$0.201` (`2.39x`, `407 s`) coloc., `$0.348` (`2.23x` vs `vLLM++`, `223 s`) `P/D`**; **`$2.605` (`1.50x`, `237 s`)** `Kimi` | Lifts matched-prefix reuse from **`0.00` (`0.28` `P/D`) to `0.99` (`0.98` `P/D`, `0.88` `Kimi`)** across `1–25` video clips |
| **Multi-Round Scaling (`3`-stage, `3` rounds, `128k`, `Tables 8–9`)** | `$0.375` / `$0.418` / `$0.358` (`2,339–4,277 s`) | `$0.369` / `$0.279` / `$0.296` coloc.; `$0.518–$0.655` `P/D` | **`$0.156` (`2.39x`) / `$0.0690` (`6.06x`, `340 s`) / `$0.0887` (`4.04x`)** coloc.; **`0.13x–0.34x`** `vLLM++` under `P/D` | Each extra reflection round adds only **`8%–39%`** of single-round cost (`vs. 68%–69%` on `vLLM`, where `vLLM++` recomputes `43.7–89.0M` tokens) |

*(Manuscript verification note: All `18` tables, `Proposition 1` proof [`Appendix F`], and `10` figures match across LaTeXML HTML and the `33`-page PDF; LaTeXML omits the `vLLM` column header label above the first numeric column in `Tables 1, 8, 9, 15`, which is intact in `PDF pp. 7, 20, 32`.)*

## Step-by-Step Procedure

### Step 1: Hold Inter-Stage KV & Hybrid Recurrent States Per Program with Successor-First Admission

Replace request-scoped `LRU` eviction with program-scoped retention across the finish-to-admission gap (`§3.2`, `Appendix B`):
1. **Event-driven inter-stage `Hold` + `Arrival Reservation`**:
   - Tag every reflection program with a unique cache salt so its first-block hash identifies only its own stages (`1` boolean bit marks whether a request has a predecessor).
   - When a stage finishes, **hold all KV blocks of its prompt and output** (`0.45%–0.88%` of pool-time overhead, `Table 17`). End the hold immediately upon successor arrival (converting matched prefix blocks $H$ into a pinned **arrival reservation** until admission and returning any unmatched tail to the evictable APC pool), or expire final-stage holds whose successor never comes when online survival estimate $\hat{p}_{\mathrm{succ}} \cdot \hat{S}(\text{age}) < 0.05$ (`5 s` prior gap).
   - **Hybrid linear-attention models (`Gated DeltaNet`)**: Pin materialized block-aligned chunk-boundary recurrent states alongside KV blocks (`784`-token blocks in `BF16`, `1,648` in `FP8` on `Qwen3.8-27B`, charging `1 + k + 3` state blocks per group to the pool) so successors resume from the deepest boundary in $H$ and recompute only a short sub-block tail.
2. **Strict three-tier KV pool accounting & successor-first scheduling**:
   - Order KV demands strictly: **(1) running requests' token growth > (2) held and reserved contexts > (3) new admissions**. Never count held or reserved blocks as free during admission; admit a candidate only when free blocks cover all running sequences, one next decode step (including draft tokens), and the candidate's remaining uncached prompt (`< 1 ms` admission wait, `0–1` preemptions).
   - Always schedule **ready successors ahead of new first stages** so started programs finish and release held HBM early. Under memory pressure, yield holds by ascending arrival probability before arrival reservations, and preempt running requests last.

### Step 2: Enable Write-Time Native-Read `FP8` KV Quantization (Avoid Slow-Read Codebooks)

Relax the concurrency ceiling created by holding active program contexts in HBM (`§3.5`, `Appendices C, I`):
1. **Quantize KV blocks at write time to a hardware-native read format (`FP8 E4M3`)**: Fixing precision at prefill write time halves resident context memory (`1.33M -> 2.56M` tokens on `GLM-4.7-Flash`, `0.63M -> 1.26M` on `Qwen3-14B`, `1.19M -> 2.37M` on `Qwen3.8-27B` per `141 GB` `H200`; `~2x` concurrent programs, cutting `32k` non-drafted cost by `1.06x–1.29x` while preserving `RULER`, `LongBench-v2`, and `LongBench-Internal` accuracy, `Table 7`). On hybrid models, quantize attention layers only.
2. **Reject KV formats with slow per-step dequantization**: Because every decode and verification step re-reads $H$, `3–4`-bit codebook formats (`TurboQuant`) that save `3.8x–5.0x` bytes but run at `3%–7%` peak bandwidth take **`3.2x–3.7x` longer than `BF16`** (whereas `FP8` takes `0.52x–0.53x`), canceling concurrency gains (`Appendix I`).

### Step 3: Probe Verification Step-Time Tables Per Deployment & Truncate Speculative Drafts

Keep retrieval-based speculative decoding (`SuffixDecoding` over the program's local context, global suffix tree disabled) profitable across attention kernels and KV precisions (`§3.3`, `Algorithm 1`, `Appendices E, G`):
1. **Run a one-time (`4.9–21.1` GPU-min) two-context verification probe per `SHA-256`-pinned engine config**:
   - Force batch sizes $B \in \{1, 4, 8, 16, \text{limit}\}$ and query rows $n = 1 + k \in \{1, \dots, 9, 11, 13, 17, 21, 25, 33\}$ (plus ragged `drafting + 1-row` mixes) at $c_{\mathrm{hi}}$ (`90%` pool capacity) and $c_{\mathrm{lo}} = c_{\mathrm{hi}} / 4$ on a **variable-length decode kernel** (never routing `> 1`-query verification to a prefill kernel as `FlashInfer` does on `sm_90`).
   - Extract per-context-token attention time $A_B(n) = [T_B(n, c_{\mathrm{hi}}) - T_B(n, c_{\mathrm{lo}})] / [B(c_{\mathrm{hi}} - c_{\mathrm{lo}})]$, context-independent overhead $L_B(B(n-1)) = T_B(n, c_{\mathrm{lo}}) - B c_{\mathrm{lo}} A_B(n)$, discrete query-tile edges $\mathcal{E}_B$, and mixed-batch switching cost $s_B$ (`0.2%–1.6%` real-step median error after online ratio $\rho$ calibration, `Table 10`). Refit whenever model, KV dtype, draft cap (`k=16` attention, `k=8` hybrid), or concurrency changes.
2. **Truncate each request's draft to maximize net time saved and enforce a batch step guard**:
   - Score one accepted draft token at its avoided decode step share $\tau_i = L_B(0)/B + c_i A_B(1)$, and calibrate cumulative acceptance $a_i(j)$ online per `(match-score bin, position)` (`1.0%–4.5%` ECE).
   - For each request $i$ with proposal $d_i$, select $k_i = \arg\max_{k \in \mathcal{K}_i} g_i(k)$ over free draft tokens $f_i$ ($\le 3\%$ step-time increment), pre-tile-edge positions $\{e - 1 : e \in \mathcal{E}_B\}$, and $d_i$:
     $$g_i(k) = \tau_i \sum_{j \le k} a_i(j) - \rho c_i \bigl[A_B(1 + k) - A_B(1)\bigr]$$
   - Drop **all** drafts in step $S$ ($\mathbf{k} \leftarrow \mathbf{0}$) unless total gain covers shared step and switching overhead:
     $$\sum_i g_i(k_i) > \gamma \rho \Bigl[\Delta L_B + s_B \sum_{j : k_j = 0} c_j\Bigr]$$
     escalating guard $\gamma \leftarrow \min(64, 1.1\gamma)$ whenever the last `32` pure verify steps lose `> 5%` decode time (probing exploration at $\gamma = 1$ every `16`th drafted step).

### Step 4: Bind Programs to Home Decode Instances Under Relative Decode-Latency Budget $\delta$

When disaggregating prefill and decode across multi-GPU nodes (`2P2D`, `§3.4`, `Algorithms 2–3`, `Appendix F`):
1. **Reserve whole-program peak KV on a home decode instance $h$**: Before Stage 1 runs, reserve the declared stage plan's peak KV footprint on $h$ and hold each stage's blocks until its successor emits its first token. Keep `85.3%–96.7%` of later stages in-place on $h$ (`0.3–1.3 s` append prefill $\ell \approx 842–1,240$ tokens over $H \approx 126\text{k}–131\text{k}$); offload a later stage to a prefill instance $e \in \mathcal{P}$ (pulling only uncached blocks of $H$ via bidirectional `NIXL` transfer and reading back only new blocks) **only if offloading starts decoding no later than running on $h$** and minimizes water-filling projected makespan $\Phi(\Delta) = \max(\max_e(T_e + \Delta_e), \Psi)$.
2. **Regulate in-place prefills on decode instances via sliding-window balance $\Omega$ (`Proposition 1`)**:
   - Maintain a `W = 10 s` sliding-window balance $\Omega = \delta \sum_s b_s p_s - \sum_s b_s x_s$ (booking verification inside pure decode work $p_s$ rather than prefill extra $x_s$, with per-step cap $c_{\mathrm{step}} = \eta \delta W$, $\eta = 0.5$, default $\delta = 1$).
   - Grant critical-path later-stage appends $\ell$ whenever $\Omega \ge 0$ (blocking subsequent grants until any append debt repays), and allow idle-preventing first-stage prefill chunks on decode instances only without overdraft ($b \hat{x}(g) \le \Omega_t$, $g \ge \ell_{\min}(H)$). By `Proposition 1`, token-weighted mean decode slowdown in every grant-ending window is bounded by $1 + \delta + b^\circ c_{\mathrm{step}} / \sum_s b_s p_s$ (`0.79x–0.88x` pure-decode step time empirically at $\delta \le 1$). Sweep $\delta \in [0.1, 1.0]$ to trade decode tail latency against cost ($\delta = 0.1$ matches `vLLM++` decode latency within `0.5 ms/token` at `2.0x–2.2x` lower cost).

## Environment Caveats

- **Attention-architecture verification cliffs (`Appendix E`, `Figure 8`)**: On `H200` with `FP8` KV, `GQA` (`Qwen3-14B` `FA3`) stays `1.00x` out to $q = 8$ before jumping to `1.29x–1.35x` at $q = 12$ (governed by the **longest** query in a ragged batch); hybrid `FA3 + GDN` (`Qwen3.8-27B`) stays flat at `1.06x–1.14x` across $q = 1..16$; whereas `MLA` (`GLM-4.7-Flash` `Triton MLA g32`) climbs linearly from $q = 1$ (`2.9–3.0x`) to $q = 16$ (`15.7–16.1x`, requiring $\ge 0.92$ acceptance just to break even) and also pays latent re-expansion $\kappa_4 H$ on every in-place prefill chunk (`578 ms` vs. `436 ms` on `126k` append).
- **Single-model chain scope (`§5`)**: `TurboReflect`'s current scheduler hooks assume one model checkpoint executes all chained reflection stages in offline/batch queues without per-request online latency SLO preemption.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Relying on request-level `LRU` prefix caching (`vLLM` APC)** | Queued new arrivals evict finished Stage-1/2 KV blocks before Stage 2/3 is admitted (`6%–39%` text reuse, `0%` colocated video reuse, `147–454 s` queue waits) | Pin finished-stage KV blocks under a salted program hold + arrival reservation and schedule ready successors first (Step 1) |
| **Using acceptance-only or static draft caps under `FP8` KV** | Native `SuffixDecoding` makes `GLM-4.7-Flash` reflection **`25%` more expensive** than no drafting (`1,341.6` vs. `1,074.8 s`), and best static cap shifts `2 -> 5` across `H200` vs. `RTX PRO 6000` (`Table 5`) | Probe $L_B, A_B, s_B, \mathcal{E}_B$ per `(GPU, kernel, KV dtype)` and enforce `Eqs. (2)–(3)` with online guard $\gamma$ (Step 3) |
| **Routing `>1`-token verification to prefill kernels (`FlashInfer` `sm_90`)** | Every speculative verification step triggers full prefill kernel launch overhead, wiping out draft savings | Force variable-length decode kernels (`FA3` variable-length or grouped `Triton MLA` multi-token decode) for verification (`Appendix I`) |
| **Standard `P/D` routing or static `P/D` splits** | Later stages ship/recompute `128k` prefixes (`43.7–89.0M` tokens on `3`-round runs), leaving `1P3D`/`3P1D` roles idle for `5.6k–11.3k` GPU-s and varying cost `1.9x–2.9x` | Default later stages to home decode instance $h$ under budget $\delta$ and let engines cross-absorb work via `Eq. (4)` (Step 4) |
| **Dropping `3–4`-bit codebook KV caches (`TurboQuant`) into reflection** | Per-coordinate codebook lookups run `3.2x–3.7x` slower than `BF16` at `128k` (`3%–7%` bandwidth), negating concurrency gains | Use write-time `FP8` KV caches with native kernel read paths until sub-byte kernels achieve `< 1x` `BF16` read time (Step 2) |

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Maintain byte-identical prefix ordering for static skills and tools"` and `"DO: Keep document-reconstruction anchoring active during amortized KV-cache compaction for procedural skills and pair with verbatim schemas"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Format scalar verifier feedback as explicit binary threshold verdicts without unnormalized margins, and decouple fixed-state noise channels from sequential revision trajectories"`
- **Spec Templates**:
  - [`../../specs/adk-enterprise-deployment-gke.spec.md`](../../specs/adk-enterprise-deployment-gke.spec.md) — Serving engine KV-cache capacity planning, `P/D` disaggregation routing, and `FP8` quantization calibration
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Cost-efficient multi-round test-time critique-and-refinement loops (`8%–39%` marginal round cost)
- **Related Skills**:
  - [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) — Prompt-tier ordering so Stage $t+1$ preserves an exact matched prefix $H$ (`ContextPipe`, `arXiv:2609.00749`)
  - [`markovian-refinement-test-time-scaling`](../markovian-refinement-test-time-scaling/SKILL.md) — Bounding context growth across deep test-time self-refinement rounds (`TT-RSI`, `arXiv:2611.30965`)
  - [`explicit-verdict-verifier-feedback-formatting`](../explicit-verdict-verifier-feedback-formatting/SKILL.md) — Formatting feedback-stage verdicts (`accomplished | in_progress | failed`) cleanly (`arXiv:2612.19424`)
  - [`paired-serving-substrate-mas-benchmarking`](../paired-serving-substrate-mas-benchmarking/SKILL.md) — Accounting for serving-substrate queueing and tail latency in multi-call evaluations (`MASSys`, `arXiv:2611.28671`)
  - [`serving-stack-eval-checklist`](../serving-stack-eval-checklist/SKILL.md) — Controlling `BF16` vs. `FP8` KV batch-invariance confounds (`arXiv:2609.26693`)
  - [`speculative-macro-commit`](../speculative-macro-commit/SKILL.md) — Tool-level speculative chain execution complementing token-level adaptive retrieval drafting (`arXiv:2609.03236`)
- **Research Briefs**:
  - [`../../research-briefs/growpage-dynamic-kv-budgeting.md`](../../research-briefs/growpage-dynamic-kv-budgeting.md) — Dynamic KV page budgeting for long-output reasoning serving
  - [`../../research-briefs/reflect-sql-multi-stage-reflection.md`](../../research-briefs/reflect-sql-multi-stage-reflection.md) — Decoupled multi-stage reflection workflows in enterprise agents

## Sources

- An, R., Zhang, Z., Tang, X., & Gong, D. (2026). *TurboReflect: Infrastructure Optimization for Efficient Agentic Reflection*. `arXiv:2612.27680` (`src:2612-27680v1`). Code: `https://github.com/Artificer-AI-Lab/TurboReflect`.
