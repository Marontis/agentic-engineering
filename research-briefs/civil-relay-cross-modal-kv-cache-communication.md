<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Civil-Relay: Visually Conditioned Planning & De-RoPE Projection for Cross-Modal VLM-to-LLM KV-Cache Communication

**Paper**: *Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning* (`arXiv:2611.40679`)  
**Authors**: Tiancheng Li, Qingyong Li, Minze Chen, Zhicheng Yan, Yang Liu, & Wenju Sun (Beijing Jiaotong University; Beijing Institute of Technology)  
**Category**: `cs.AI` (2026-11-30)  
**Triage**: **Research Brief** (white-box `vLLM` serving-layer cross-modal KV-cache communication architecture, cross-modal CKA/attention-decay diagnostics, and same-scale vs. cross-scale empirical characterization across `Qwen3-VL` and `Qwen3` `4B`/`8B`)  
**Code / Benchmark**: Not released (implemented on `vLLM` / `vLLM-Ascend` across `MathVerse`, `MathVision`, `MUIR-Bench`, `MMMU-Pro`, `MMStar`, and `CLEVR`)

---

## Why Not a Standalone Skill?

`Civil-Relay` (`arXiv:2611.40679`) investigates **cross-modal KV-cache communication** in a two-agent `VLM -> LLM` system (`Qwen3-VL` Planner $\to$ text-only `Qwen3` Solver). Consistent with how the Praxis knowledge base catalogs serving-layer cross-model latent transfer studies—including [`heterofold-cross-family-kv-transfer.md`](heterofold-cross-family-kv-transfer.md) (`arXiv:2609.32259`), [`convrsi-parallel-convolutional-latent-mas.md`](convrsi-parallel-convolutional-latent-mas.md) (`arXiv:2611.20891`), [`skillmem-compact-external-skill-memory-latent-mas.md`](skillmem-compact-external-skill-memory-latent-mas.md) (`arXiv:2610.37935`), and [`chasm-cross-model-latent-handoff-security-defensive-lessons.md`](chasm-cross-model-latent-handoff-security-defensive-lessons.md) (`arXiv:2611.34278`)—`Civil-Relay` is a **white-box inference-engine mechanism** rather than a portable natural-language workflow skill ([`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md)). Deploying it requires custom `vLLM` KV-cache export/injection hooks, head-wise `M-RoPE` de-rotation and 1D `RoPE` re-rotation, and per-model-pair two-stage (`MSE` + `KL`) training of per-layer MLP projectors over `500K` sequences. Moreover, its cross-scale evaluation (`Table 7`) shows that when relaying from a smaller VLM sender to a larger LLM receiver (`4B -> 8B`), standard **`Text-to-Text` communication outperforms `Civil-Relay` (`58.46%` vs. `57.42%`)**, and [`chasm-cross-model-latent-handoff-security-defensive-lessons.md`](chasm-cross-model-latent-handoff-security-defensive-lessons.md) proves that cross-model KV handoffs must never cross untrusted-input or unauthenticated boundaries. We therefore distill `Civil-Relay` as a **Research Brief** paired with scoped KV-handoff design rules in [`../rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

In a two-agent `VLM -> LLM` division of labor, a frozen `Qwen3-VL` sender ($S$, `16,384` max context) observes an image–question pair $(I, q)$ and transmits an intermediate cache to a frozen text-only `Qwen3` receiver ($R$, `32,768` max context; stronger mathematical reasoning than `Qwen3-VL` but lacking a vision encoder or 3D positional embeddings):
1. **Visually Conditioned Sender Planning**: Under a concise role prompt (`Appendix A.1`, `Figure 6`), $S$ prefills $(\mathrm{Prompt}_{\mathrm{plan}}, I, q)$ and autoregressively generates a short, visually grounded solution plan $z$ (`~365.2` tokens on average at `100%` retention, `Table 5`), extending its cache to $\mathcal{C}^S(I, q, z)$ so visual cues and numerical values are written into **language-indexed KV states**.
2. **`deRoPE -> Projector -> RoPE` Per-Layer Mapping**: Because `Qwen3-VL` encodes visual tokens with multi-axis `M-RoPE` `(time, height, width)` whereas `Qwen3` uses 1D `RoPE`, keys are de-rotated prior to projection ($\widetilde{K}_t^S = \mathcal{R}_S(t)^\top K_t^S$), flattened across heads, mapped via separate two-layer `1,024`-hidden-dim `SiLU` MLPs ($\mathcal{P}^K, \mathcal{P}^V$, no residual connections), and re-rotated into receiver positions ($\widehat{K}_t^R = \mathcal{R}_R(t)\mathcal{P}^K(\widetilde{K}_t^S),\ \widehat{V}_t^R = \mathcal{P}^V(V_t^S)$) to form prefix cache $\widehat{\mathcal{C}}^R = [K_v, V_v; K_q, V_q; K_p, V_p]$.
3. **Two-Stage Frozen-Backbone Projector Training**: Trained on `8 ×` Huawei Ascend 910B (`64 GB`) NPUs (`vLLM-Ascend`, `AdamW`, $\text{lr} = 2 \times 10^{-5}$, batch size `32`) for `1` epoch per stage on `500K` text-only `OpenHermes-2.5` samples (max length `2,048`): **Stage I** minimizes $\frac{1}{2}[\operatorname{MSE}(\mathcal{P}^K(\widetilde{K}^S), \widetilde{K}^R) + \operatorname{MSE}(\mathcal{P}^V(V^S), V^R)]$ on token-aligned contexts, and **Stage II** (`0.1` warmup ratio) minimizes $\tau^2 D_{\mathrm{KL}}(p^T \parallel p^\phi)$ against detached cache-free receiver teacher logits. During evaluation, `Text-to-Text` and `Civil-Relay` reuse the exact same generated planning sequences (`repetition_penalty = 1.1`, `presence_penalty = 1.5`).

**Verified Manuscript & HTML-vs-PDF Notes**:
- **Author–email shift in `LaTeXML` HTML (`lines 61–86` vs. PDF `lines 4–8`)**: The PDF correctly binds `{tianchengli,liqy,yanzhicheng,yliucit,sunwenju}@bjtu.edu.cn` to the five BJTU authors (`1`) and `chenmz22@bit.edu.cn` to Minze Chen (`2`, BIT), whereas `LaTeXML` shifted the email list by one slot across Minze Chen, Zhicheng Yan, Yang Liu, and Wenju Sun.
- **Figure numeric values preserved only in PDF (`Figures 1, 3, 5, 6, 9, 10, 12`)**: `LaTeXML` stripped plotted bar/line/matrix values and prompt boxes that remain intact in `2611.40679_pdf.txt`—including `Figure 1` deltas (`GSM8K +7.27`, `Math-500 +5.80` vs. `MMStar -3.26`, `MUIR-Bench -9.58` pp), `Figures 3 & 10` layer-wise `CLEVR` probe accuracies, `Figures 5 & 12` per-benchmark attention percentages, `Figure 6` exact Planner/Solver prompts, and `Figure 9` cross-scale CKA matrices.
- **Unrounded vs. rounded `8B` average deltas (`§6.2` vs. `Table 3`)**: From `Table 3`'s 2-decimal `8B` averages (`Ours 60.02`, `VLM-only 58.69`, `Text-to-Text 52.41`, `Naive Projection 55.20`), rounded subtraction gives `+1.33` pp over `VLM-only` and `+7.61` pp over `Text-to-Text`, whereas `§6.2` reports **`1.32` and `7.60` points**, matching exact unrounded 5-benchmark means (`300.08/5 - 293.47/5 = +1.322` and `300.08/5 - 262.07/5 = +7.602`; `+4.82` over `Naive Projection` matches both).
- **Unstated model scale/subset in `§6.3` ablations (`Tables 4–6`) & unmeasured wall-clock latency**: `Tables 4–6` omit which model scale (`4B` vs. `8B`) or evaluation run produced their slightly shifted `V+Q+P` values (`63.30 / 67.40 / 62.95` in `Table 4` and `65.00` `MMStar` in `Table 6` vs. `63.40 / 65.20 / 62.89` [`4B`] and `58.76 / 68.33 / 63.64` [`8B`] in `Table 3`), and `Table 5` omits the benchmark name (its `.07/.27/.33/.13` decimals match `1,500`-item `MMStar` exact counts). Finally, although motivated by avoiding receiver re-prefill, the paper reports **no wall-clock latency, TTFT, or memory overhead metrics**.

---

## 2. Core Empirical Findings

### Finding 1: Visual–Language KV Subspace Separation Induces Cross-Modal Attention Decay (`Tables 1–2`, `Figs. 3, 5, 9, 10, 12`)
- **Scale-invariant CKA gap**: On `MathVision` (`4B`, `Table 2`), `VLM Text` vs. `LLM Text` achieves **`0.95` (Key) and `0.97` (Value)** Linear CKA, whereas `VLM Vision` vs. `LLM Text` drops to **`0.34` (Key) and `0.59` (Value)**—and learned projection (`Proj. Vision`) leaves this gap intact at **`0.31` (Key) and `0.56` (Value)**. Across `4B -> 4B`, `4B -> 8B`, and `8B -> 4B` (`Appendix C.2`, `Figure 9`), `VLM Decode` vs. `Receiver Decode` stays at **`0.94–0.97`**, native-vs-projected `Vision` stays at **`0.93–0.96`**, and projected `Vision` vs. `Receiver Decode` remains stuck at **`0.29–0.34` (Keys) / `0.52–0.60` (Values)**.
- **Cross-Modal Attention Decay**: Because projected visual keys fail to match text-only receiver queries, `Naive Projection` receives only **`9.20%–11.27%`** of receiver attention mass across the five benchmarks (`MathVision 9.20%`, `MathVerse 9.83%`, `MMMU-Pro 9.96%`, `MMStar 10.22%`, `MUIR-Bench 11.27%`). Adding visually conditioned planning (`Civil-Relay`) lifts total receiver attention to sender KV states to **`14.23%–15.19%`** (`MMStar 14.23%`, `MathVision 14.43%`, `MMMU-Pro 14.82%`, `MathVerse 14.86%`, `MUIR-Bench 15.19%`) **without reducing direct `Vision` KV attention** (`Sender Prompt` remains the largest attended hub, `Appendix D.1`).
- **Layer-wise `CLEVR` color linear probing (`8,000` train / `1,000` val / `2,000` test, `8` classes; `Figs. 3 & 10`)**: `Naive Projection` drops mean layer accuracy from `64.36%` (`VLM-only`, `98.2%–98.9%` at layers `25–35`) to **`49.16%`** (`60.4%–80.6%` at layers `25–35`; `13.7%–35.5%` at layers `0–15`). `Civil-Relay` outperforms `Naive Projection` at **every sampled layer `{0, 5, 10, 15, 20, 25, 30, 35}`** (`[67.9, 74.4, 80.7, 81.2, 74.6, 75.5, 72.5, 82.8]%`), surging `+45.7` to `+54.2` pp in shallow/intermediate layers (`0–15`: `13.7%–35.5% -> 67.9%–81.2%`).

### Finding 2: Same-Scale & Cross-Scale Benchmark Performance Reveals Directional Capacity Asymmetry (`Tables 3 & 7`)

| Sender $\to$ Receiver | Method | `MathVerse` (`2,612`) | `MathVision` (`3,040`) | `MUIR-Bench` (`2,600`) | `MMMU-Pro` | `MMStar` (`1,500`) | 5-Bench Average |
|:----------------------|:-------|:---------------------:|:----------------------:|:----------------------:|:----------:|:------------------:|:---------------:|
| **`4B -> 4B`** (`Table 3`) | `VLM-only (4B)` | `57.28` | `51.81` | **`58.73`** | `55.14` | `64.67` | `57.53` |
| | `Text-to-Text` | `59.37` | `52.27` | `57.12` | `53.82` | `54.53` | `55.42` |
| | `C2C` (`Cache-to-Cache`) | `1.93` | `4.14` | `16.92` | `13.70` | `16.13` | `10.57` |
| | `Naive Projection` | `59.09` | `48.62` | `47.54` | `60.23` | `51.27` | `53.35` |
| | **`Civil-Relay` (`Ours`)** | **`63.40`** | **`53.16`** | `58.15` | **`62.89`** | **`65.20`** | **`60.56`** |
| **`8B -> 8B`** (`Table 3`) | `VLM-only (8B)` | `58.65` | `52.43` | `57.00` | `58.79` | `66.60` | `58.69` |
| | `Text-to-Text` | `55.36` | **`53.88`** | `51.69` | `48.27` | `52.87` | `52.41` |
| | `C2C` (`Cache-to-Cache`) | `3.20` | `2.24` | `15.88` | `12.31` | `6.93` | `8.11` |
| | `Naive Projection` | `55.94` | `47.80` | `50.81` | `60.17` | `61.27` | `55.20` |
| | **`Civil-Relay` (`Ours`)** | **`58.76`** | `49.70` | **`59.65`** | **`63.64`** | **`68.33`** | **`60.02`** |
| **`4B -> 8B`** (`Table 7`) | `Text-to-Text` | `56.90` | **`49.41`** | **`61.92`** | `56.88` | **`67.20`** | **`58.46`** |
| | `Naive Projection` | `55.66` | `46.12` | `44.58` | `56.42` | `56.47` | `51.85` |
| | `Civil-Relay` (`Ours`) | **`57.31`** | `45.49` | `58.35` | **`58.73`** | **`67.20`** | `57.42` |
| **`8B -> 4B`** (`Table 7`) | `Text-to-Text` | `58.07` | **`51.61`** | **`58.88`** | `61.73` | `66.87` | `59.43` |
| | `Naive Projection` | `57.87` | `44.51` | `50.38` | `60.35` | `57.40` | `54.10` |
| | **`Civil-Relay` (`Ours`)** | **`58.68`** | `49.97` | `58.85` | **`63.29`** | **`69.73`** | **`60.10`** |

- **Same-scale dominance (`10/10` over `Naive Projection`)**: `Civil-Relay` beats `Naive Projection` by **`+7.21` pp (`4B`)** and **`+4.82` pp (`8B`)**, beats `Text-to-Text` by **`+5.14` pp (`4B`)** and **`+7.60` pp (`8B`**, despite sharing identical generated plan tokens), and beats `VLM-only` by **`+3.03` pp (`4B`)** and **`+1.32` pp (`8B`)**, while `C2C` collapses (`10.57%` / `8.11%`).
- **`4B -> 8B` vs. `8B -> 4B` reversal (`Appendix B`)**: When a larger `8B` VLM relays to a smaller `4B` LLM (`8B -> 4B`), `Civil-Relay` achieves the best average (**`60.10%`**, `+6.00` pp over `Naive Projection`, `+0.67` pp over `Text-to-Text`). Conversely, in **`4B -> 8B`**, **`Text-to-Text` (`58.46%`) beats `Civil-Relay` (`57.42%`)** (`VLM-only 4B` is `57.53%`), and `Civil-Relay` drops below `Naive Projection` on `MathVision` (`45.49%` vs. `46.12%`) due to occasional repetitive token loops when the `8B` receiver decodes projected `4B` planning states instead of re-prefilling text with its own `8B` network.

### Finding 3: Cache-Region Visibility, Non-Linear Plan Truncation Penalty & Visual Sensitivity (`Tables 4–6`)
- **`Q + P` captures almost all visual utility (`Table 4`)**: Relaying `Question` alone (`Q`) scores `32.99% / 41.40% / 45.49%` on `MathVerse / MMStar / MMMU-Pro`; `V + Q` reaches `58.86% / 54.27% / 59.42%`; **`Q + P` (omitting all raw visual tokens `V`) reaches `62.03% / 63.93% / 61.27%`**—within `1.27 / 3.47 / 1.68` pp of full `V + Q + P` (`63.30% / 67.40% / 62.95%`, where `P` adds `+4.44 / +13.13 / +3.53` pp onto `V + Q`).
- **Partial truncation hurts (`Table 5`)**: Retaining `0%` (`0.0` tokens) scores **`60.27%`**, whereas truncating the planning cache to `25%` (`90.9` tok), `50%` (`182.4` tok), or `75%` (`273.6` tok) **drops accuracy to `58.07%`, `58.07%`, and `58.33%`** (`-1.94` to `-2.20` pp below `0%`), recovering to **`62.13%` (`+1.86` pp)** only at **`100%` (`365.2` tokens)** retention.
- **Beyond surface text (`Table 6`)**: Replacing the `Correct Image KV` (`65.00%` `MMStar`) with either a `Donor Image KV` or `Grey Image KV` immediately drops accuracy by **`-5.13` pp to `59.87%`**, confirming that the projected cache carries genuine visual conditioning beyond surface plan tokens (`+5.14` to `+7.60` pp over `Text-to-Text` on identical plan strings).

---

## 3. Practical Implications for Agent Engineering

1. **Never relay raw VLM prefill KV caches to a text-only LLM without visually conditioned language bridging and `deRoPE -> RoPE` alignment**: Cross-modal `Key` CKA (`0.29–0.34`) starves receiver attention (`~10%` mass) regardless of MLP/KL training; elicit a concise visual-evidence plan on the VLM first so visual facts land in aligned language KV space (`0.94–0.97` CKA).
2. **Enforce all-or-nothing retention on relayed planning caches**: Never apply fixed-token prefix slicing (`25%–75%`) to sender reasoning/planning KV segments (`-2.20` pp degradation below `0%` plan transfer); if bandwidth or memory is tight, drop raw `Vision` KV (`Q + P` loses only `1.27–3.47` pp while avoiding thousands of visual patch tokens) rather than truncating `P`.
3. **Prefer `Text-to-Text` for small-sender-to-large-receiver (`4B -> 8B`) routing, untrusted inputs, and latency-sensitive paths until benchmarked**: Because `Civil-Relay` still pays autoregressive decode latency for `~365` sender planning tokens, trails `Text-to-Text` in `4B -> 8B` (`57.42%` vs. `58.46%`), and inherits cross-model KV security bounds (`Chasm`, `arXiv:2611.34278`), reserve `Civil-Relay` for trusted, benign, single-operator `same-scale` or `strong-VLM -> light-LLM` (`8B -> 4B`) pipelines after measuring real TTFT/throughput on target hardware.

---

## Cross-References

- **Rules**:
  - [`../rules/multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Pass cross-model KV-cache latent handoffs across untrusted data or unauthenticated agent boundaries, or rely on target-side cache guards to preserve prompt-injection utility"` and `"DO: Use natural language as the inter-agent interface"`
  - [`../rules/skill-system-design.md`](../rules/skill-system-design.md) — `"DO: Extract skills as explicit text from paired trajectories before distilling them into role-conditioned latent representations"` and `"DO: Maintain byte-identical prefix ordering for static skills and tools"`
- **Spec Templates**:
  - [`../specs/adk-multi-agent-a2a.spec.md`](../specs/adk-multi-agent-a2a.spec.md) — Cross-agent transport selection, KV-handoff trust boundaries, and sender/receiver capacity asymmetry
- **Related Skills**:
  - [`prefix-preserving-context-assembly`](../skills/prefix-preserving-context-assembly/SKILL.md) — Preserving KV-cache prefix structure within single-model agent loops (`ContextPipe`)
  - [`nlip-agent-message-envelope`](../skills/nlip-agent-message-envelope/SKILL.md) — Typed natural-language envelopes when crossing model scales (`4B -> 8B`) or trust boundaries
  - [`mcp-decode-provenance-binding`](../skills/mcp-decode-provenance-binding/SKILL.md) — Enforcing native target prefill and provenance on untrusted multimodal/tool inputs
- **Research Briefs**:
  - [`chasm-cross-model-latent-handoff-security-defensive-lessons.md`](chasm-cross-model-latent-handoff-security-defensive-lessons.md) — Security audit proving cross-model KV handoffs bypass `SecAlign` (`0.4% -> 44.2%` ASR) and leak `94.6%` of layer-0 tokens (`arXiv:2611.34278`)
  - [`heterofold-cross-family-kv-transfer.md`](heterofold-cross-family-kv-transfer.md) — Text-only cross-family KV transfer latency vs. long-context QA accuracy trade-offs (`arXiv:2609.32259`)
  - [`convrsi-parallel-convolutional-latent-mas.md`](convrsi-parallel-convolutional-latent-mas.md) — Parallel `1D` + `GCN` latent prefix communication across trusted small-LLM ensembles (`arXiv:2611.20891`)
  - [`skillmem-compact-external-skill-memory-latent-mas.md`](skillmem-compact-external-skill-memory-latent-mas.md) — Text-first extraction before role-conditioned latent projection (`arXiv:2610.37935`)
  - [`planner-controller-decoupling.md`](planner-controller-decoupling.md) — Natural-language interface between VLM planners and downstream controllers (`arXiv:2608.26788`)

## Sources

- Li, T., Li, Q., Chen, M., Yan, Z., Liu, Y., & Sun, W. (2026). *Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning*. `arXiv:2611.40679` (`src:2611-40679v1`).
