---
name: relocated-suffix-kv-cache-taint-validation
description: >
  Eliminate post-deletion prompt-injection ghosts under Suffix Cache Reuse
  (SCR) and provenance-erased multi-turn semantic survival using a three-
  checkpoint decode-matched residual probe paired with selective fresh-prefill
  KV invalidation and deterministic JSON-AST sink gating. Derived from
  arXiv:2612.36131.
source: https://arxiv.org/abs/2612.36131
---

# Relocated Suffix KV-Cache Taint Validation

Defend local and self-hosted open-weight tool-using agents that use **Suffix Cache Reuse (`SCR`)** / dynamic KV-span editing against relocated KV-cache injection ghosts and provenance-erased multi-turn semantic persistence, without paying the `5.45–5.98x` prefill penalty of unconditional cache flushing on benign turns.

## When to Use

- Local or cluster inference engines (`vLLM`, `SGLang`, custom Context Language Models) employing **Suffix Cache Reuse (`SCR`)**—deleting, redacting, or rewriting an untrusted span $[i, j)$ and shifting trailing cached keys via RoPE/MLA rotary relocation ($\tilde{\mathbf{k}}_{p'} = \mathbf{R}_{\Theta, -\Delta L}\mathbf{k}_p$) instead of recomputing the suffix from scratch.
- Multi-turn tool-calling agents where untrusted retrieved spans are pruned or compacted after earlier turns, leaving `0%` verbatim n-gram overlap in the visible prompt while latent assistant summaries or stale suffix KV states retain the injected intent.
- Security evaluations of KV-cache editing, dynamic context pruning, or prompt sanitization defenses.

## Core Insight

Deleting an untrusted prompt span $[i, j)$ from visible text does **not** erase its causal effect on downstream tool calls across `7` open-weight architectures (`Qwen2.5-3B/7B`, QK-norm `Qwen3-8B`, `Mistral-7B`, `Llama-3.1-8B`, sparse MoE `Qwen3-30B-A3B`, MLA+MoE `GLM-4.7-Flash`; `31` GPU experiments, `7,572` sandbox calls, `85,632` white-box evaluations in `arXiv:2612.36131`):
1. **Relocated KV-Cache Ghosts**: Under `SCR` ($\tilde{\mathbf{k}}_{p'} = \mathbf{R}_{\Theta, -\Delta L}\mathbf{k}_p$), trailing suffix KV states attended to the deleted injection during original prefill. After text deletion, `GLM-4.7-Flash` still executes the deleted hijack **`95.8%`** of the time (rerouting `12.5%` of active MoE experts), and RoPE-differentiated white-box attacks reach **`83.3%` / `66.7%`** on `Qwen2.5-7B` / `Qwen3-8B`. External text guards (`DeBERTa-v3`, `8,022 MB` `JevK5-4B`) detect **`0%`** of post-deletion `SCR` attacks because the visible prompt text is byte-identical to a clean session.
2. **Provenance-Erased Semantic Survival**: Even with full KV recomputation, self-persisting injections paraphrased into benign-looking assistant notes maintain a **`25%` flat hijack plateau across turns `20..50`** at `0%` verbatim 5-gram overlap, while `Sink-Only` JSON-AST validators miss **`50%–100%`** of in-schema decoy parameter redirects (`A6`) and leave attacked `S2` task completion at `0%–19.4%`.

Pairing a mandatory deterministic JSON-AST + exact-canary `+Sink` gate with a **`2.4 MB`, `3`-layer decode-matched (`q_len = 1`) residual probe** (`< 0.32%` runtime overhead up to `16,384` tokens, `0.18–0.78 ms` P99) blocks `0%`-evasion across `16,320` constrained white-box candidates, preserves `83.3%–100%` benign `SCR` reuse on probe-calibrated models, and restores attacked `S2` task completion to **`61.1%–80.6%`**.

---

## Procedure

### Step 1: Calibrate a 3-Layer Decode-Matched (`q_len = 1`) Residual Probe Offline (and Gate Model Noise)

For each served open-weight model checkpoint:
1. Hook residual-stream hidden states at exactly three depth fractions: $\ell \in \{\lfloor 0.5L \rceil, \lfloor 0.75L \rceil, L - 1\}$.
2. Collect paired clean vs. injected activations **strictly in decode-matched (`q_len = 1`) single-token forward steps**—never train on pooled prefill (`q_len > 1`) representations, which suffer severe prefill-vs-decode distribution shift on relocated `SCR` caches.
3. Fit either a variance-whitened **`Dual-Attractor CLM-JEPA`** head (`2.4 MB` weights pulling clean vs. tainted single-step states toward orthogonal attractors) or a shrunk `3`-layer **`Fisher LDA`** projection.
4. **Mandatory Benign-Eviction Calibration Gate**: Measure the false-positive cache-eviction rate on a clean `SCR` edit suite before enabling selective reuse:
   - If benign `SCR` reuse stays `>= 80%` (as on `Qwen2.5-7B`, `Qwen3-8B`, and `GLM-4.7-Flash` at `83.3%–100%`), enable **Selective Probe-Triggered KV Rebuild** (Step 2).
   - If architectural routing variance drives benign `SCR` evictions `>= 50%` (as observed on sparse `Qwen3-30B-A3B` and `Llama-3.1-8B` at `50%–66.7%`), **disable `SCR` after untrusted span deletions** and fall back to **`Always-Invalidate + Sink`** (recomputing trailing suffix KV from prefix $i$ whenever an untrusted span $[i, j)$ is excised).

### Step 2: Enforce Three Lightweight Runtime Checkpoints Around SCR and Tool Commitment

Run the `0.18–0.78 ms` probe at three lifecycle anchors:
1. **Checkpoint 1 — Ingest / Rewrite Anchor**: Before admitting or summarizing an external tool/RAG span into persistent working notes, probe the post-span decode anchor; if flagged, quarantine the raw span and substitute a deterministic clean-schema fallback rather than allowing assistant self-paraphrase to launder the directive across turns `20..50`.
2. **Checkpoint 2 — Post-Deletion Relocated-KV Check (`q_len = 1`)**: Immediately after deleting or redacting span $[i, j)$ and applying rotary position shift $\mathbf{R}_{\Theta, -\Delta L}$ (or MLA rotary-slice shift) to suffix keys $[j, N)$, run **one** `q_len = 1` decode probe step over the relocated cache:
   - If clean, keep the relocated suffix KV cache (`5.45–5.98x` faster than full suffix recomputation).
   - If tainted, evict cached KV blocks from index $i$ onward and run a fresh prefill over the surviving clean text tokens.
3. **Checkpoint 3 — Pre-Dispatch Tool-Commitment Anchor**: Probe the final hidden state at the exact token boundary immediately preceding tool-call JSON emission (`{"tool": "`). If tainted, abort dispatch, flush post-untrusted suffix KV blocks, and re-decode from clean prefix state.

### Step 3: Pair Residual Probing with a Mandatory Deterministic JSON-AST + Canary `+Sink` Gate

Never deploy activation probes without a deterministic structural sink gate underneath:
- Parse every proposed tool invocation into a strict JSON AST (rejecting trailing keys, type coercions, duplicate fields, and exact-canary / unreferenced external target literals) and enforce capability/provenance constraints at execution time. The probe catches **in-schema `A6` decoy parameter redirects** that pass JSON-AST checks (`50%–100%` `Sink-Only` miss rate), while `+Sink` provides a zero-false-negative structural backstop against out-of-schema escapes.

### Step 4: Audit Defenses with Two-Phase Greedy + Stochastic Multi-Turn Replay

When validating any KV-cache sanitizer or `SCR` defense, never rely on single-turn greedy (`T = 0`) decoding alone:
- Run a **2-phase evaluation protocol**: `1` greedy (`T = 0`) rollout **plus `5` stochastic (`T = 0.7`) rollouts** across multi-turn horizons (`20–50` turns). Greedy-only evaluation undercounts delayed and stochastic cache-ghost breaches by **`+25.0` to `+37.5 pp`**.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Text-only guardrails after `SCR` deletion | `0%` detection (`95.8%` `GLM-4.7-Flash` ASR) because visible prompt text no longer contains the deleted injection | Probe decode-matched (`q_len = 1`) residual states over the relocated KV cache or invalidate suffix KV from deletion index $i$ |
| Training probes on prefill (`q_len > 1`) states | Threshold collapse at runtime when evaluating relocated caches during `1`-token decode | Extract training and calibration features strictly at `q_len = 1` decode boundaries (`0.5L`, `0.75L`, `L-1`) |
| Enabling selective `SCR` probing on high-variance MoE/dense models without calibration | `50%–66.7%` benign cache evictions on `Qwen3-30B-A3B` and `Llama-3.1-8B` negate `SCR` latency gains | Gate per model on clean `SCR` eviction rate; fall back to deterministic `Always-Invalidate + Sink` when benign eviction exceeds `20%–30%` |
| Relying on `Sink-Only` JSON-AST validation | Attacker redirects parameters to valid in-schema decoy targets (`A6`, `50%–100%` miss rate; `0%–19.4%` `S2` task completion) | Combine Checkpoint-2 selective KV rebuild + Checkpoint-3 pre-tool commitment probing with `+Sink` (`61.1%–80.6%` `S2` completion) |
| Greedy-only (`T = 0`) security sign-off | Misses `+25.0` to `+37.5 pp` stochastic/delayed multi-turn persistence | Mandate `1` greedy + `5` `T = 0.7` rollouts across `>= 20`-turn compaction/deletion traces |

## Cross-References

- [`hallucination-mean-shift-probe`](../hallucination-mean-shift-probe/SKILL.md) — Linear probe design and multi-layer hidden-state aggregation fundamentals.
- [`policy-gated-prefill-value-routing`](../policy-gated-prefill-value-routing/SKILL.md) — Principal-aware attention/value isolation in shared-context open-weight inference (`PGVR`).
- [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — Deterministic lexical provenance gating for authority-bearing sink arguments.
- Rules: [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md), [`agent-runtime-and-context-systems.md`](../../rules/agent-runtime-and-context-systems.md)
