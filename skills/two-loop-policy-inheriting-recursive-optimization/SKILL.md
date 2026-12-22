---
name: two-loop-policy-inheriting-recursive-optimization
description: >
  Decouple accepted artifact state, per-input structured mechanism evidence,
  and frozen conditional search policies across a paired-timing inner loop
  and a parent-inheriting outer rule-distillation loop, charging full
  upfront policy-acquisition tokens and deferring acceptance to a single
  paired promotion gate (`RSI-Kernel`).
source: "arXiv:2612.33075"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Two-Loop State-Decoupled Search and Parent-Inheriting Policy Distillation for Recursive Optimization

## When to Use

Use this procedure (`RSI-Kernel`, `arXiv:2612.33075`) when running **multi-iteration systems, kernel, or performance-engineering optimization** around an executable correctness and timing verifier where:
- Long-session coding agents stall in **structural inertia**—tuning local tile sizes or buffer constants around an unchanged bottleneck while replaying growing chat transcripts that dilute per-input profiling diagnostics and halve candidate verification throughput (`13–15` candidates for `Codex CLI` / `Native /goal` vs. `35–36` candidates for `RSI-Kernel` under matched `92M–95M`-token ceilings).
- Optimization spans **sequential bottleneck shifts** (e.g., scalar decoding $\to$ gather elimination $\to$ SIMD contraction $\to$ on-chip residency $\to$ cross-unit strip pipelining across `64` to `500` candidate versions) across heterogeneous input shapes (`N = 20` shapes per operator), requiring rejected trials to persist as structured mechanism diagnostics rather than disappearing on rollback.
- You want **optimization experience to compound across tasks and generations** ($P_0 \to P_1 \to P_2$) by distilling compact `Condition -> Action` proposal, diagnostic, and switching rules and initializing successor updates from learned parent policies ($P_1 \to P_{2,\mathrm{inherit}}$) rather than rewriting rules from scratch on the newest task ($P_0 \to P_{2,\mathrm{root}}$).

**Do NOT use when:**
- No executable correctness check (`FP64` reference oracle) or low-noise paired hardware/benchmark timer (`ABBA` schedule) exists—without order-balanced timing and strict numerical gating, plausible micro-edits degrade true performance or numerical fidelity (`R13` cut `91.8%` of coefficient-prep instructions yet slowed execution `389.3 -> 393.5 us`; an archived sparse-state KDA variant gained `1.16x` at an unacceptable `25.6%` relative L2 error).
- You only test synthetic shapes without real-workload replay when control flow is data-dependent: on Kimi Delta Attention (`KDA`), captured multi-head serving workloads entered the stable forward-substitution solve branch on **`76.9%` (`52,961 / 68,880`)** of head–chunk instances versus **`0%` (`0 / 1,640`)** on same-shape synthetic inputs (`§4.2`, `Appendix I.3`), causing synthetic-tuned `R2` (`1.36x` dev geomean) to drop to `1.00x` on real multi-head shapes (`-3.9%` on cold input).
- You treat a single stochastic outer-updater run as guaranteed monotonic improvement without validation gating: across `RSI-Kernel`'s `2 × 2` multi-replicate successor matrix (`Appendix H.2`, `Table 22`), Replicate 2 gained `+0.60` and `+1.19` pts on held-out operators while Replicate 1 regressed by `-4.26` and `-5.28` pts. When sparse-basin search requires parallel multi-track divergence within a single task rather than sequential policy inheritance across tasks, pair or contrast with [`directive-divergence-selective-convergence-discovery`](../directive-divergence-selective-convergence-discovery/SKILL.md) (`Polyphonic Agents`, `arXiv:2612.30761`).

## Core Insight

Single-session coding agents conflate three distinct state objects inside one growing conversation transcript: the best working code, diagnostic evidence from failed and successful trials, and the search heuristics deciding what structural edit to try next. Retaining only the best incumbent code (`Best-only`) without per-input failure diagnostics anchors subsequent proposals near early local optima—scoring **slightly below even stateless `Restart`** (`Full controller` beats `Best-only` by `+2.45` pts [`+2.51 / +2.39`] vs. `+2.26` pts [`+2.39 / +2.12`] over `Restart` on `Fused Quantized SwiGLU`, `Table 4`, `Appendix F.5`). Conversely, factual profiling observations alone localize *where* latency sits without constraining *how* to intervene (`7.48M` tokens / `24.71 min` to escape a `6`-candidate `QuantMatmul` plateau vs. **`1.23M` tokens / `4.15 min` [`6x` cheaper]** with explicit conditional rules, `Tables 7, 20`).

**`RSI-Kernel`** (`arXiv:2612.33075`) replaces raw transcripts with a decoupled state triple $(K, M, P_g)$—accepted incumbent artifact $K$, per-input structured mechanism evidence $M$ (updated on **both** accepted and rejected attempts), and a byte-bounded frozen conditional rule policy $P_g$ (`<= 24,000` bytes rule text / `26,000` bytes serialized)—and couples an **ABBA-gated evidence-guided inner loop** with a **parent-inheriting outer policy-distillation loop** ($P_{2,\mathrm{inherit}} = U(P_1, M_1, D_1)$) audited under strict upfront acquisition-token accounting:

| Research Question / Evaluation Arm (`GPT-6.1 Sol`, `arXiv:2612.33075`) | Control / Baseline Spend & Cand. | `RSI-Kernel` / Treatment Spend & Cand. | Paired Hardware Gain ($\Delta S$ / Speedup) | Paired `ABBA` Wins & Causal Takeaway |
|:---|:---:|:---:|:---:|:---|
| **`RQ1` vs. `Persistent CLI` (`Codex CLI`, `QuantMatmul`, `Tables 4, 13`)** | `91.76M` (`92M`) / `15` cand. | `90.08M` (`90M`, incl. `15.51M` upfront) / `35` cand. (`v29`) | **`+3.01` pts** (`+3.11 / +2.90`; up to `2.1x` shape) | **`5/5, 5/5`**; `2.33x` candidate throughput; amortized (`7.75M`/run) beats both controls by cand. `3–4` (`12.06M–15.03M` tok) |
| **`RQ1` vs. `Native /goal` (`QuantMatmul`, `Tables 4, 13`)** | `95.01M` (`95M`) / `13` cand. | `93.37M` (`93M`, incl. `15.51M` upfront) / `36` cand. (`v36`) | **`+4.07` pts** (`+4.10 / +4.04`) | **`5/5, 5/5`**; preserves `>= +0.98 / +0.96` pts across all $\binom{20}{2} = 190$ outlier-pair drops (`App. C.1`) |
| **`RQ1` Policy Ablation (`Fused Add–Norm–Quant`, `Tables 4, 12`)** | `Controller + P_0`: `93.38M` (`93M`) / `64` cand. | `Controller + P_1`: `92.49M` (`92M`, incl. `15.51M`) / `57` cand. | **`+4.27` pts** (`+4.298 / +4.235`; `1.3–1.5x` shapes) | **`5/5, 5/5`**; $P_0$ stalls after `v13` (`51` cand.), while $P_1$ beats $P_0$'s `64`-cand. peak on `v1` (`9` promotions through `v33`) |
| **`RQ1` Controller Ablation (`Fused Quantized SwiGLU`, fixed $P_0$, `16` cand.)** | `Restart` (`16` cand.) / `Best-only` (`16` cand.) | `Full controller` ($K + M$ + replan, `16` cand.) | **`+2.26` pts** vs. `Restart`; **`+2.45` pts** vs. `Best-only` | **`5/5, 5/5`**; $M$ drives late `v15` (`1.30x`) & `v16` (`2.27x`, `2.35x` 2nd device) while `Best-only` anchors near early local optimum |
| **`RQ2` `500`-Version Scaling (`4-bit Weight Matmul`, frozen $P_1$, `Tables 2, 6`)** | `v64` incumbent (`5` promotions in `v0..v64`) | `v500` (`v481` peak `50.02`; **`15` late promotions `> v64`**) | **`+10.19` pts** (`+9.55 / +10.83`; **`2.42–2.60x`** geomean) | **`5/5, 5/5`**; `19 / 20` shapes faster (up to `4.6x`); breaks `39`-cand. (`v16 -> v56`, `1.40–1.44x`) & **`94`-cand. (`v183 -> v278`, `+0.42` pts)** plateaus |
| **`RQ2` Shared-Plateau Fork (`QuantMatmul` stalled `v10`, `Tables 7, 19–20`)** | `Facts-only` (`8` facts, `70K` diag.): `7.48M` tok (`24.71 min`, `6` cand.) | `Rule-guided` (same `8` facts + rules): **`1.23M` tok** (`4.15 min`, `v1`) | **`6x` cheaper escape** (`+0.78` pts @ `1.23M`; **`+1.72` @ `2.33M`**; `+1.57` @ `5.63M`) | **`5/5, 5/5`** at all `3` checkpoints; rules bind stalls to per-tile notify & scale/bias residency without disturbing contraction |
| **`RQ3` Parent Policy Inheritance (`DepthwiseConv2D` Rep. 2, `192M` cap, `Tables 8, 21–23`)** | Root rewrite $P_0 \to P_{2,\mathrm{root}}$: `171.61M` (`124M` search + `48M` acq., `64` cand.) | Parent inherit $P_1 \to P_{2,\mathrm{inherit}}$: **`154.53M`** (`107M` search + `48M` acq., `64` cand.) | **`+0.60` pts** (`+0.595 / +0.599`; `1.2–1.55x` heavy shapes) | **`5/5, 5/5`**; **`-14%` search / `-10%` total tokens**, peaks at **`79M` (`12` prom.) vs. `113M` (`10` prom.)** (Rep. 1 negative variance `-4.26` / `-5.28`, `Table 22`) |
| **Real-Workload `KDA` Serving Case Study (`Batch 1–16`, `Tables 9, 24–25`)** | Standalone `1.466 ms`; Full core `51.97 ms` (B1) – `632.12 ms` (B16) | Standalone **`0.961 ms`** (`R16`); Full core **`36.76 ms` (B1) – `419.79 ms` (B16)** | **`1.53x` standalone** (`1.54x` cold); **`1.41–1.51x` full core** (`-212.33 ms` [`-33.6%`] @ B16) | `76.9%` real vs. `0%` synthetic solve-branch hits; `32×32` block solve `-15.5%` (`507.8 -> 429.0 ms`); `2.25e-5` L2 / `1.11e-6` state error |

*(Manuscript verification note: All numeric metrics across `Tables 1–25` match verbatim between LaTeXML HTML [`1,360` lines] and the `30`-page PDF [`2,218` lines], with main-text rounded million-token figures [`16M`, `32M`, `48M`, `90M/92M`, `93M/95M`, `1.2M/7.5M`, `155M/172M`] paired explicitly with exact Appendix counts [`15,506,235`, `32,072,196`, `47,741,767–47,748,332`, `90.08M/91.76M`, `93.37M/95.01M`, `1.23M/7.48M`, `154,532,710/171,606,507`]. LaTeXML omits the `Table 2` five-milestone body [`HTML lines 206–207`, embedded as a custom-encoded vector graphic on `PDF p. 6`], drops the five PDF `Key Finding` / `Appendix Guide` summary boxes [`PDF pp. 2, 9, 11, 13, 14, 18`], leaks literal `\tl_set:Ne\xrefpill` and `\xrefpill` tokens, and omits leading column-header labels in `Tables 5, 8, 9, 22, 24, 25` that appear cleanly in `pdf.txt`.)*

## Step-by-Step Procedure

### Step 1: Decouple Persistent Optimization State Into `(K, M, P_g)`

Replace monolithic multi-turn chat transcripts with three compact, separately governed persistent state artifacts (`§2.2`, `Appendix A.1`):
1. **Accepted Incumbent Artifact `K`**: Store only the single current verified executable implementation (initialized to verified seed $K_0$). Never mutate $K$ in-place on unverified or regressive edits.
2. **Structured Mechanism Evidence `M`**: Maintain a source-bound map linking every candidate version (`v1, v2, ...`)—**both promoted and rejected**—to:
   - Its parent version, targeted bottleneck mechanism (e.g., decoding/layout, SIMD contraction, on-chip residency, producer–consumer notification, pipeline handoff), and outcome class (`Rule D1`: compiler rejection, numerical failure, slower valid execution, or promotion).
   - Its **full per-input latency vector** across all benchmark shapes (`N = 20` shapes covering tail, narrow-output, short-reduction, and compute-heavy regimes) plus captured real-workload branch/stage counters when available.
3. **Frozen Conditional Search Policy `P_g`**: Store generation $g$'s search heuristics as a compact, byte-capped catalog (`<= 24,000` bytes rule text; `<= 26,000` bytes serialized, `Appendix H.1`) of `Condition -> Action` rules partitioned into:
   - **Proposal rules** (when observable shape/buffer conditions warrant vector grouping, panel residency, or bit-width narrowing with a full-width fallback),
   - **Diagnostic rules** (verifying host/device dispatch, aligned transfer sizes, buffer lifetimes, accumulation precision, and launch geometry whenever a schedule changes), and
   - **Switching rules** (pricing extra kernel launches, metadata scans, padding/transpose overhead, or bounded tile repairs before committing to a broad layout rewrite; `Table 10`).
   Hold $P_g$ **strictly frozen** throughout inner-loop search on target tasks.

### Step 2: Run the Inner Loop With Paired `ABBA` Timing and Plateau-Triggered Mechanism Replanning

For each candidate proposal `v1, v2, ...` within token budget ceiling $B$ (`§2.2`, `§3.1`, `Appendix B.1`):
1. **Prompt concisely from `(K, M, P_g)` + task contract**: Supply the current incumbent $K$, relevant structured mechanism history from $M$, and frozen policy $P_g$ rather than replaying prior conversation turns (doubling candidate throughput per million tokens).
2. **Gate incumbent replacement on `FP64` correctness + order-balanced `ABBA` timing**:
   - Compile on target hardware and verify numerical correctness against an independent `FP64` oracle across **all** benchmark shapes (and graph/eager parity + relative L2 / state-error bounds on stateful operators).
   - Benchmark surviving candidates head-to-head against incumbent $K$ using a paired **`ABBA` execution schedule** (`A -> B -> B -> A`, running `5` post-warmup repeats per shape in both Order I and Order II to cancel thermal drift and caching bias).
   - Promote candidate $B$ to replace $K$ **only** if it clears both the minimum composite score margin (`> 0.25` pts) and paired repeatability (`>= 4 / 5` repeat wins in **both** `ABBA` orders), deferring persistent production commits to `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).
   - Log every rejected or accepted candidate's mechanism attribution and per-shape timing ratios back into $M$.
3. **Trigger structural mechanism replanning on plateaus and replay real workloads**:
   - When consecutive candidates (`6–94` versions) plateau under local parameter tweaks, query $M$ for residual high-latency shapes and shift the structural lever (e.g., data residency, task ownership, compute layout, or producer–consumer notification granularity) **while preserving already-verified compute cores**.
   - Before deploying standalone-tuned kernels to production serving, replay captured real-workload inputs across production batch sizes (`1–16`) to expose data-dependent branch skew (`76.9%` real vs. `0%` synthetic forward-substitution hits on `KDA`) and isolate true end-to-end stage savings via precomputed-stage replay (`110 ms` solve savings vs. `0.02 ms` first-DOT savings, `Appendix I.3`).

### Step 3: Distill Reusable Conditional Rules in the Outer Loop From Multi-Task Mechanism Traces

After completing inner-loop trajectories across a small development split (e.g., `4` attempts $\times$ `3` operators = `12` attempts, `15.51M` tokens total including `52,954` synthesis tokens; `Appendix A.2`):
1. **Invoke the outer updater in a fresh tool-free session**: Feed completed development execution histories and mechanism maps $(M_g, D_g)$ to synthesize compact `Condition -> Action (+ Exception/Fallback)` rules across Proposal, Diagnostic, and Switching categories (`Table 10`).
2. **Convert concrete failures into priced switching and safety invariants**: Ensure compiler rejections become pre-conversion bound checks with full-width fallbacks (`P4`), numerical drift becomes accumulation/tie-breaking invariants (`D3`), and multi-pass regressions become explicit launch-and-scan pricing checks (`W2–W6`).
3. **Freeze `P_{g+1}` under hard serialization bounds**: Enforce the `24,000`-byte rule-text / `26,000`-byte serialized ceiling so cross-generation improvements come from sharper search priors rather than unbounded prompt growth.

### Step 4: Initialize Next-Generation Policies via Parent Inheritance and Screen Updater Variance

When new optimization traces $(M_g, D_g)$ arrive on additional tasks and you update $P_g \to P_{g+1}$ (`§2.2`, `§3.4`, `Appendix H`):
1. **Initialize the outer updater from the learned parent policy `P_g`, not unlearned `P_0`**: Compute $P_{g+1,\mathrm{inherit}} = U(P_g, M_g, D_g)$ under the exact same byte cap (`24 KB` text) and updater token cap (`4M` budget; `~163K–170K` actual tokens). Rewriting from $P_0$ on single-family feedback over-specializes all proposal rules to the latest operator's shapes (e.g., INT8 `M = 1` decode and ragged `K/N` padding on `QuantMatmul`), whereas inheriting $P_1$ integrates new lessons while retaining cross-operator priors (on-chip buffer bounds, contiguous vector grouping, conversion guards, and residency checks—yielding `+0.60` pts and `-14%` search / `-10%` total tokens on held-out `DepthwiseConv2D` in Replicate 2, peaking at `79M` vs. `113M` tokens).
2. **Screen multiple outer-updater replicates before promoting `P_{g+1}`**: Because stochastic single-call outer updates exhibit substantial run-to-run variance (Replicate 2 gained `+0.60` and `+1.19` pts on held-out operators, whereas Replicate 1 regressed `-4.26` and `-5.28` pts, `Table 22`), treat $P_{g+1,\mathrm{inherit}}$ as a candidate artifact that must beat frozen parent $P_g$ on a held-out validation operator and pass `"DO: Pass every self-modification through one acceptance gate"` before replacing $P_g$ in production.

### Step 5: Meter Full Upfront Policy-Acquisition Costs Under Complete-Action Budget Guards

To verify genuine equal-budget efficiency (`§3.1`, `Appendices C, H`):
1. **Charge every policy-learning token upfront**: Include all development search tokens, intermediate feedback-collection tokens, and outer-updater synthesis tokens ($L = 15.51\mathrm{M}$ for $P_1$; $L + F + U \approx 47.75\mathrm{M}$ for $P_2$) alongside all planning, generation, reflection, and failed-attempt tokens (including cached input tokens) inside total budget ceiling $B$. Amortize $L / K_{\mathrm{runs}}$ **only** when explicitly deploying the frozen policy across $K_{\mathrm{runs}} \ge 2$ target tasks without retraining (`Table 14`).
2. **Enforce a complete-action budget selector**: Cap each run at a hard token ceiling, candidate limit, and action-count guard (e.g., `192M` tokens, `64` candidates, `320` actions), scoring strictly the **latest accepted artifact $K$** completed at or before the last fully metered action boundary inside $B$ (`Appendix C.2`).

## Environment Caveats

- **Backbone capability floor (`Appendix F.6`, `Figure 13`)**: Decoupled state and replanning still require a reasoning-capable coding backbone to synthesize hardware-valid structural reorganizations. Under identical `Full controller + P_0` (`50` candidates, high reasoning effort) on `GroupedMatmul`, `GPT-6.1 Sol` landed `7` promotions (`+3.61 / +3.49` pts over `GPT-6.1 Terra` and `+3.65 / +3.54` pts over `GPT-6 Luna`), whereas both `Terra` and `Luna` landed `0` promotions and retained seed $K_0$.
- **Composite score vs. unweighted latency geometric mean (`§3.4`, `Appendix B.2`)**: Optimizing a benchmark's reference-normalized composite score can prioritize large speedups on compute-intensive shapes (`1.2–1.55x` across `8` heavy shapes on `DepthwiseConv2D` for `+0.60` pts) while accepting minor trade-offs on lightweight shapes (`0.998x` unweighted `20`-shape latency geometric mean). Weight per-shape objective terms according to real production traffic shares.
- **Cross-device verification (`Appendix F.4`, `Table 18`)**: Single-accelerator thermal states can shift borderline gains; rebuilding and re-timing promoted parent–child kernel pairs across a second physical accelerator (`7 / 7` representative transitions reproduced `5 / 5` `ABBA` wins on the second device) confirms hardware-general structural improvements.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Retaining only best code `K` without mechanism evidence `M` (`Best-only`)** | Search flattens early and underperforms even stateless `Restart` (`-2.45` pts vs. `Full controller`, `Table 4`) because edits stay anchored to the initial skeleton | Log rejected and accepted candidates' targeted mechanisms and `20`-shape timing vectors into $M$, and replan around residual slow shapes on plateaus (Steps 1–2) |
| **Facts-only profiling without conditional action/switching rules** | Profiler localizes slow stages, but unconstrained edits burn `6x` more tokens (`7.48M` vs. `1.23M`) rediscovering valid schedule/residency moves (`Table 7`) | Pair factual observations in $M$ with explicit `Condition -> Action` proposal, diagnostic, and switching rules in $P_g$ (Steps 1, 3) |
| **Root rewriting (`P_0 -> P_2`) on narrow single-operator feedback** | All `6` proposal rules over-specialize to the latest operator's shapes (e.g., INT8 matmul), losing `+0.60` pts and spending `+14%` more search tokens on held-out `DepthwiseConv2D` (`Table 8`) | Initialize outer policy updates from the learned parent policy ($P_1 \to P_{2,\mathrm{inherit}}$) under a fixed `24 KB` serialization cap to preserve cross-operator priors (Step 4) |
| **Unscreened stochastic outer-updater variance** | One outer-updater replicate degrades held-out search (`-4.26` and `-5.28` pts in Replicate 1 vs. `+0.60` and `+1.19` pts in Replicate 2, `Table 22`) | Generate $\ge 2$ outer-updater candidates/replicates and gate successor policy promotion against parent $P_g$ on held-out tasks via the single acceptance gate (Step 4) |
| **Synthetic-only kernel benchmarking or instruction-count proxies** | Synthetic inputs miss `76.9%` of real-workload solve branches (`KDA` `R2` `1.36x -> 1.00x`), or `-91.8%` instruction edits (`R13`) regress memory-bound latency (`389.3 -> 393.5 us`) | Gate promotions strictly on end-to-end `ABBA` hardware latency + `FP64` checks and replay captured real-workload inputs across batch sizes `1–16` (Step 2) |
| **Uncosted policy-learning overhead** | Reporting deployment-only search tokens hides `15.51M–47.75M` policy-learning tokens and inflates wins over zero-training baselines | Charge `100%` of upfront acquisition tokens inside matched ceiling $B$ unless explicitly amortizing a frozen policy across $K_{\mathrm{runs}} \ge 2$ deployments (Step 5) |

## Cross-References

- **Rules**:
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Anchor inherited accelerator upgrades on representable-sum operator oracles, mutant-vetted plugins, and unquantized greedy concordance ahead of timing"`, `"DO: Steer multi-objective harness evolution via Pareto-hypervolume bottleneck directives and dedicated-session mechanism ledgers"`, and `"DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency"`
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Isolate lightweight discovery tracks along upfront hierarchical directives and cross-pollinate via scheduled direction-aware ignore-combine-adopt migrations"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Verify LLM-generated GPU kernels out-of-container across anti-hardcoding, call-trace, and memory-transfer checks rather than return-tensor timing alone"`
- **Spec Templates**:
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Decoupled `(incumbent, mechanism_evidence, frozen_policy)` state schemas, upfront acquisition-token accounting, and parent-inherited policy updates
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Byte-bounded (`24 KB`) `Proposal / Diagnostic / Switching` conditional rule catalogs
- **Related Skills**:
  - [`stage-targeted-experimental-harness-evolution`](../stage-targeted-experimental-harness-evolution/SKILL.md) — Stage-targeted planning vs. modeling harness evolution with zero-run replay screening (`RAS`, `arXiv:2612.33746`)
  - [`pareto-guided-multi-objective-harness-evolution`](../pareto-guided-multi-objective-harness-evolution/SKILL.md) — Dedicated-session mechanism ledgers and Pareto bottleneck/gap guidance (`NavRSI`, `arXiv:2612.25663`)
  - [`directive-divergence-selective-convergence-discovery`](../directive-divergence-selective-convergence-discovery/SKILL.md) — Multi-track upfront directive divergence and scheduled `ignore/combine/adopt` migrations for sparse-basin kernel discovery (`Polyphonic Agents`, `arXiv:2612.30761`)
  - [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Bounded search-space regularization and structural pruning for recursive harness evolution (`RRSI`, `arXiv:2609.24972`)
  - [`serial-slot-accelerator-command-scheduling`](../serial-slot-accelerator-command-scheduling/SKILL.md) — Isolated accelerator execution scheduling for noise-free hardware benchmarking (`Metal Sandbox`, `arXiv:2611.17294`)
- **Research Briefs**:
  - [`../../research-briefs/r3-three-role-weight-space-improver-evolution.md`](../../research-briefs/r3-three-role-weight-space-improver-evolution.md) — Cross-generation improver evolution in weight space (`R^3`, `arXiv:2612.35479`)
  - [`../../research-briefs/waiting-for-godel-editor-advantage-rsi-measurement.md`](../../research-briefs/waiting-for-godel-editor-advantage-rsi-measurement.md) — Controlled parent-vs-root editor advantage protocols for measuring true recursive improvement
  - [`../../research-briefs/mofagent-knowledge-enhanced-self-evolving-discovery.md`](../../research-briefs/mofagent-knowledge-enhanced-self-evolving-discovery.md) — Separating immutable tool-verified case records from distilled strategy rules (`MOFAgent`, `arXiv:2612.30384`)

## Sources

- Zhang, C., Tan, J., Qin, J., Sun, P., Jiang, Z., Sun, Y., Chu, H., Li, J., Lin, Q., Zhang, T., Bai, S., Zhang, C., Zhang, K., Xie, Y., & Cai, X. (2026). *Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization* (`RSI-Kernel`). `arXiv:2612.33075` (`src:2612-33075`).
