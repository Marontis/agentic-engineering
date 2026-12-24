---
name: cross-agent-kv-migration-route-scheduling
description: >
  Accelerate heterogeneous and cross-instance multi-agent handoffs by co-
  scheduling sender GPU projection, network transfer, and receiver GPU
  recomputation across four per-layer KV migration routes with end-to-end
  plan quality validation and bounded sender state retention. Derived from
  Handoff / CROSS (arXiv:2612.34363).
source: https://arxiv.org/abs/2612.34363
---

# Cross-Agent KV-Cache Migration Route Scheduling

Eliminate redundant full-context prefill and receiver-side GPU bottlenecks when handing off long contexts across heterogeneous or disaggregated LLM agents (`Sender Model S -> Receiver Model R`) by co-optimizing sender compute, network bandwidth, and receiver compute across four per-layer KV migration routes (`DR`, `SP`, `RP`, `CR`).

## When to Use

- Multi-agent pipelines (`Planner -> Coder -> Verifier`, `Reader -> Specialist`) running distinct fine-tuned or backbone checkpoints on separate GPU workers (`vLLM` / `SGLang` instances over `10–400 Gbps` interconnects) that share long repository, document, or trajectory prefixes.
- Upgrading receiver-only cross-model KV reuse systems (`DroidSpeak`-style receiver repair/recompute) where idle sender GPUs and sequential network-then-compute staging cause migration latency to approach—or on MHA models like `OLMo2-7B`, exceed—full receiver recomputation.
- Heterogeneous cluster deployments balancing `TTFT` and serving throughput under strict task-quality degradation budgets ($\epsilon \le 2\%$).

## Core Insight

Receiver-only cross-model KV migration leaves sender GPU compute idle during transfer and serializes network transfer with receiver repair. Conversely, greedily picking per-layer approximations from single-layer sensitivity curves fails because **multi-layer KV perturbations compose non-linearly**, and 3-resource (`Sender GPU`, `Network`, `Receiver GPU`) pipelined scheduling is strongly NP-hard.

`Handoff` with `CROSS` (`arXiv:2612.34363`) expands per-layer choices to four routes—**Direct Reuse (`DR`)**, **Sender-Side Projection (`SP`)**, **Receiver-Side Projection (`RP`)**, and **Continuous Full-Layer Recomputation (`CR`, capped at $K_{\mathrm{seg}} \le 2$ contiguous segments)**—and solves offline branch-and-bound route scheduling paired with **mandatory end-to-end complete-plan quality validation**. Across `16x A100-80GB` GPUs in `vLLM`, `9` model pairs (`0.5B–70B`), and `10–400 Gbps` links, `Handoff` cuts `TTFT` at `100 Gbps` by **`51.2%–86.7%`** vs. full recompute (**up to `80.7%`** vs. `DroidSpeak`), delivers **`2.1–7.6x`** throughput (`21x` at `400 Gbps` on `Llama-3.1-70B`), keeps held-out task loss **`<= 2.1%`** across `21` model-pair/dataset cases, and consumes **`<= 0.04%`** GPU memory for resident sender projection matrices (dropping `SP` cuts throughput gain from `2.5–5.5x` down to `1.2–3.1x`).

---

## Procedure

### Step 1: Fit Lightweight Per-Layer KV Projections and Profile 3-Resource Layer Timings Offline

For each recurring `(Sender S, Receiver R)` model pair sharing a tokenizer/alignment (`~20 min` offline profiling for `70B` pairs):
1. Train lightweight linear/affine KV projection maps $P_k: H_{k-1}^S \mapsto (\hat{K}_k^R, \hat{V}_k^R)$ per receiver layer $k \in \{1, \dots, L\}$ from calibration hidden states (`<= 0.04%` of GPU VRAM when kept resident on sender/receiver workers).
2. Benchmark per-token / per-block execution times on target hardware and link rates (`10–400 Gbps`) across all four layer routes $a_k \in \{\mathsf{DR}, \mathsf{SP}, \mathsf{RP}, \mathsf{CR}\}$:
   - **`DR` (Direct Reuse)**: Transfer sender $(K_k^S, V_k^S)$ directly over network `N` (`0` projection compute; valid only for architecturally compatible/fine-tuned layers passing sensitivity screening).
   - **`SP` (Sender Projection)**: Compute $(\hat{K}_k^R, \hat{V}_k^R) = P_k(H_{k-1}^S)$ on **Sender GPU `S`**, then transmit projected receiver KV over `N` (`0` receiver compute; overlaps sender compute with earlier network/receiver work and transmits smaller GQA KV tensors when receiver KV heads $\le$ hidden width).
   - **`RP` (Receiver Projection)**: Transmit compact or quantized sender hidden states $H_{k-1}^S$ over `N` and run $P_k$ on **Receiver GPU `R`** (preferred when link bandwidth `N` is saturated and receiver compute has slack).
   - **`CR` (Continuous Recomputation)**: Run native receiver transformer layers on `R`, restricted to **at most $K_{\mathrm{seg}} \le 2$ contiguous layer segments** so the receiver does not stall repeatedly switching between projected KV injection and hidden-state forward passes.

### Step 2: Screen Single-Layer Safety, Search 3-Stage Schedules via Branch-and-Bound, and Validate Complete Plans End-to-End

Never deploy a route vector $\rho = (a_1, \dots, a_L)$ from additive single-layer loss estimates alone:
1. **Single-Layer Pruning**: Prune `DR` or `SP`/`RP` assignments on individual layers whose standalone validation drop already violates tolerance $\epsilon$ (default $\epsilon = 2.0\%$).
2. **Anytime Branch-and-Bound with `LP(G_q)` Lower Bounds**: Over surviving route assignments satisfying the $K_{\mathrm{seg}} \le 2$ contiguous-`CR` constraint and sender retention memory budget $B_S$, run anytime branch-and-bound minimizing critical-path makespan across the 3-resource pipeline DAG `G_q` (`Sender S -> Network N -> Receiver R`) using linear-program relaxation lower bounds `LP(G_q)`.
3. **Mandatory Complete-Plan Quality Gate + No-Good Cuts**: Evaluate each makespan-improving complete candidate plan $\rho^t$ **end-to-end** on a held-out calibration task mix:
   - Accept $\rho^t$ as incumbent only if $Q_{\mathrm{full}} - Q_{\rho^t} \le \epsilon$.
   - If $\rho^t$ violates $\epsilon$ due to non-linear cross-layer error compounding (or numerical differences between `SP` and `RP`), add no-good cut $\sum_{k=1}^L z_{k, a_k^t} \le L - 1$ and continue search.
4. **Protocol-Keyed Plan Registry**: Cache validated plans keyed strictly by **`(sender_id, receiver_id, bandwidth_bucket, route_vector, numerical_protocol)`** where `numerical_protocol` pins `(dtype, quantization, projection_placement_SP_vs_RP, attention_kernel)`. Re-run complete-plan validation whenever switching `SP <-> RP`, precision (`BF16 <-> FP8/INT8`), or kernel implementations.

### Step 3: Pre-Reserve Selective Sender Hidden States Within Budget $B_S$

During sender execution, avoid retaining full all-layer hidden activations $H_{0..L-1}^S$ in GPU memory (which exhausts KV block pools):
- Inspect the registered outgoing handoff routes $\{\rho\}$ for active downstream receiver roles and materialize **only** the minimal union of sender hidden-state layers $\mathcal{H}^{\mathrm{keep}} = \{k - 1 : a_k \in \{\mathsf{SP}, \mathsf{RP}\}\}$ and resident sender projection weights $\mathcal{M}^{\mathrm{keep}} = \{P_k : a_k = \mathsf{SP}\}$ bounded by sender memory cap $B_S$.
- Release unreferenced intermediate hidden states immediately after each sender prefill/decode chunk.

### Step 4: Overlap `S`, `N`, and `R` Execution at Handoff Time

On agent handoff:
1. Stream `DR` layers and `RP` hidden-state packets onto network link `N` immediately while Sender GPU `S` asynchronously executes `SP` projections on $\mathcal{H}^{\mathrm{keep}}$ and enqueues projected KV blocks behind initial packets.
2. Pipeline Receiver GPU `R` execution of `RP` projections and contiguous `CR` segments as upstream layer tensors arrive, hiding sender projection and network serialization under receiver compute.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Receiver-only repair/projection (`w/o SP`) | Sender GPU sits idle; throughput drops from `2.5–5.5x` to `1.2–3.1x` and MHA migration (`OLMo2-7B`) can exceed full recompute latency | Include `SP` in the per-layer route space and keep `<= 0.04%`-VRAM projection matrices resident on sender workers |
| Additive single-layer quality selection without end-to-end plan check | Benign per-layer errors compound across $L$ layers into severe multi-step reasoning collapse | Gate every candidate $\rho$ on end-to-end $Q_{\mathrm{full}} - Q_\rho \le \epsilon$ (`2%`) with branch-and-bound no-good cuts |
| Swapping `SP <-> RP` or `BF16 <-> INT8` at runtime without re-validating | Numerical/quantization divergence along transport alters downstream attention distributions | Key plan registry on exact `numerical_protocol` and re-verify complete-plan quality on any placement or precision change |
| Fragmented `CR` layers scattered across depth | Repeated KV-to-hidden synchronization stalls on Receiver GPU `R` | Enforce $K_{\mathrm{seg}} \le 2$ contiguous `CR` segments in the branch-and-bound constraint set |
| Retaining all-layer sender hidden states $H_{0..L-1}^S$ | Sender KV block eviction and concurrency collapse under multi-request load | Pre-reserve only $\mathcal{H}^{\mathrm{keep}}$ required by registered `SP`/`RP` layers within hard sender memory budget $B_S$ |

## Cross-References

- [`program-level-kv-reuse-agentic-reflection`](../program-level-kv-reuse-agentic-reflection/SKILL.md) — Same-model inter-stage KV and recurrent-state pinning across reflection loops (`TurboReflect`).
- [`paired-serving-substrate-mas-benchmarking`](../paired-serving-substrate-mas-benchmarking/SKILL.md) — Benchmark multi-agent serving throughput and `Q_eff` under realistic Poisson arrival contention.
- [`relocated-suffix-kv-cache-taint-validation`](../relocated-suffix-kv-cache-taint-validation/SKILL.md) — Validate suffix KV caches against injection ghosts when editing or migrating untrusted spans.
- Rules: [`agent-runtime-and-context-systems.md`](../../rules/agent-runtime-and-context-systems.md), [`multi-agent-coordination.md`](../../rules/multi-agent-coordination.md)
