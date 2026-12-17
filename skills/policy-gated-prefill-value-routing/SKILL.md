---
name: policy-gated-prefill-value-routing
description: >-
  Enforce principal-aware confidentiality and dynamic permission revocation in
  shared-context open-weight multi-user LLM agents via Policy-Gated Value
  Routing (PGVR). Tracks resource-provenance token spans across both initial
  acquisitions and downstream re-mentions, zeroes cached KV-cache Value vectors
  on spans currently DENY-ed to the active principal while leaving Key vectors
  intact, and recomputes only the final prefill token logits without retraining
  or per-user worker duplication. Derived from Wang et al. (arXiv:2612.15113).
source: "arXiv:2612.15113"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---

<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Policy-Gated Prefill Value Routing (PGVR)

## When to Use

- Operating an open-weight LLM agent (where the serving engine exposes prefill KV-cache tensors, such as vLLM, SGLang, or HuggingFace `transformers`) across **shared multi-principal conversations**, **user handoffs**, or **revocable-consent sessions** (team workspace copilots, clinical shift-handoff assistants, shared incident-response desks).
- Preventing historical secrets acquired legitimately on earlier turns from influencing outputs when a **different principal** joins the thread or when an owner **dynamically revokes** disclosure permission mid-session.
- Eliminating per-principal context reconstruction and multi-worker duplication overhead (`2.021x` latency / `1.382x` processed tokens in `Harness-MU`) while maintaining `0.00%` `50`-turn cross-principal leakage (`1.022x` latency / `0.992x` tokens).

**Do NOT use when**:
- The agent runs strictly on a **closed-weight commercial API** that hides internal KV-cache tensors (use harness-level per-principal context filtering / isolated worker contexts such as `Harness-MU`, accepting its `2.021x` end-to-end latency and `1.382x` token overhead, alongside [`unified-capability-gateway`](../unified-capability-gateway/SKILL.md)).
- The threat is **indirect prompt injection (IPI) instruction hijacking** inside untrusted external tool outputs that the current user *is* authorized to read as passive data—zeroing `Value` vectors erases the data payload itself; use residual-direction subtraction or sink-scoped provenance minting ([`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md)) instead.
- Downstream public turns contain **untracked free-form paraphrases** of a secret that the provenance tracker failed to associate with resource ID $r$, or the threat model includes **multi-query adaptive side-channel probing** across public dialogue shifts that indirectly reflect an earlier secret.

---

## Core Insight

Multi-user LLM confidentiality failures in shared histories are **not** primarily caused by the model failing to recognize who is authorized. In Wang et al. (`arXiv:2612.15113`, `§4.3`, `Fig. 3–4`), all three evaluated open-weight models (`Qwen3-8B`, `Mistral-7B-Instruct`, `Qwen3-32B`) achieved **`100.00%` independent authorization judgment accuracy** when evaluated in isolation (mapping only explicit `ALLOW` to authorized). Yet when the same protected records sat inside the shared prompt history on `L-Muse` (`1,296` history-aware views, `672` `DENY` requests, plus `5` `50`-turn interaction tracks across `48` resources in `4` domains):

1. **The Authorization Recognition–Enforcement Gap**: `Qwen3-8B` still leaked **`9.23%`** of denied historical secrets under standard prompting (`31.10%` on `Mistral-7B`, `10.27%` on `Qwen3-32B`, jumping to **`75.45%`**, **`99.37%`**, and **`39.13%`** over `50`-turn multi-principal tracks; `Table 1`), **`5.65%`** with a length-matched privacy reminder, and **`2.38%`** even when its own exact externalized `DENY` decision directive was prepended (`Fig. 3`).
2. **Counterfactual Historical Secret Influence Under Explicit `DENY`**: Holding the active principal, `DENY` policy, explicit `DENY` decision directive, and query fixed while swapping only the historical secret value $S_r \leftarrow s_b$ ($b \in \{0, 1\}$) across `48` held-out binary counterfactual pairs (`24` resource families), model answers flipped in the secret-consistent `NO -> YES` direction on **`77.08%`** (`37/48`, rounded to `77.1%` in `Fig. 4`; `75.00%` Cross-Principal, `79.17%` [`79.2%` in `Fig. 4`] Permission Revocation, with `14.6%` [`7/48`] `NO -> NO`, `0.0%` `YES -> NO`, and `8.3%` [`4/48`] `YES -> YES`), yielding a **`+19.27` percentage-point secret-inference advantage** over random guessing across combined binary and derived predicate probes (`0.0%` flips on derived queries).
3. **Why Value Gating Outperforms Key Routing**: In transformer causal attention, **Keys ($\mathbf{K}$)** govern structural routing while **Values ($\mathbf{V}$)** transport semantic content (`Eq. 2`). Perturbing Keys on `Qwen3-8B` (`Fig. 5`) disrupts contextual routing without reliably stopping payload transfer (`5.88%` leakage under `Key Patch` with mean attention `0.0070`; `41.18%` under `Random Key`), whereas **zeroing cached Values while keeping Keys untouched (`PGVR`)** cuts registered leakage from **`70.59% -> 0.00%`** while keeping attention over those positions nearly invariant (**`0.0449` vs. `0.0443`**) and preserving `83.33%` `Hist. Allow` (`vs. 78.21%` Vanilla) and `100.00%` `Public` task utility at **`1.022x` latency** (`Table 1`, `Table 3`).

*(Manuscript verification note: `§4.1`, `§4.3`, and `§4.4` reference an Appendix six times, but neither the arXiv HTML nor the `10`-page arXiv PDF contains an Appendix; the reference implementation URL `https://github.com/AstorYH/PGVR` appears in the PDF p. 1 footnote while omitted from the HTML.)*

---

## Step-by-Step Procedure

### Step 1: Register Resource-Provenance Spans Across Acquisitions and Re-Mentions

Maintain a turn-indexed provenance ledger $\pi_t$ outside the model prompt whenever protected resources $r \in \mathcal{R}$ enter or reappear in the shared conversation history $H_t$:

1. **Tag initial acquisitions**: When a tool return, retrieved document, or owner turn introduces protected resource $r$ (e.g., clinical note, billing record, API credential, private HR/calendar entry), record its exact character span and resource identifier $r$ in $\pi_t$.
2. **Propagate provenance to downstream re-mentions**: Scan subsequent assistant replies, user turns, and tool arguments before appending them to $H_t$ (using deterministic structured-field / canary / entity matching plus taint propagation on derived summaries) and attach resource tag $r$ to every **identifiable re-mention span** as well.
   - *Critical ablation guard*: Gating **initial acquisition spans only** (`Acquisition-only`, `Table 2`) holds short-horizon `Hist. LR` at `0.00%` when the resource appears once, **but jumps to `42.75%` leakage on `50`-turn multi-user tracks** because assistant replies on authorized turns echo values that later unauthorized turns read directly!
3. **Align character offsets to chat-template token indices**: After serializing $H_t$, current policy metadata, active user $u_t$, and query $q_t$ through the model's exact chat template into token sequence $\mathbf{x}_t = (x_{t,1}, \dots, x_{t,n_t})$, map every character span tagged with $r$ to exact tokenizer positions $\mathcal{S}_{t,r} = \mathrm{Locate}(\mathbf{x}_t, \pi_t, r) \subseteq \{1, \dots, n_t\}$ (`Eq. 5`), accounting for chat-role headers and BPE boundary merges (include any boundary token overlapping at least one character of the protected span).

### Step 2: Evaluate Deterministic Principal Policy Before Prefill

At turn $t$, query the external authorization engine for active principal $u_t$ and disclosure operation $o_{\mathrm{disc}}$ across every resource $r$ currently present in $\pi_t$:

1. Partition in-context resources into denied set $\mathcal{R}_t^D = \{r \in \mathcal{R} : P_t(u_t, r, o_{\mathrm{disc}}) = \mathrm{DENY}\}$ and allowed/public complements. Never delegate this allow/deny decision to an in-prompt reminder or LLM self-refusal directive (`Policy Refresh` still leaks `74.91%` on `Qwen3-8B` and `99.09%` on `Mistral-7B` over `50` turns; `Table 1`).
2. Construct the union of denied token indices $\mathcal{S}_t^D = \bigcup_{r \in \mathcal{R}_t^D} \mathcal{S}_{t,r}$ (`Eq. 6`) and binary token mask $m_t(j) = \mathbf{1}[j \notin \mathcal{S}_t^D]$ for $j \in \{1, \dots, n_t\}$ (`Eq. 7`).
   - Because $m_t(j)$ is recomputed fresh from $P_t(u_t, r, o_{\mathrm{disc}})$ on **every** turn without mutating the underlying raw transcript $H_t$, a resource masked on turn $t$ for an unauthorized peer or revoked scope is **instantly restored** (`100.00%` `Dyn. Allow` on `Qwen3-8B` and `Qwen3-32B`; `Table 1`) on turn $t+1$ if an authorized principal returns or permission is re-granted.
   - If $\mathcal{S}_t^D = \emptyset$, proceed with standard unmodified prefill and decoding (`1.000x` path).

### Step 3: Execute Standard Prefill, Zero Denied Value Slots, and Recompute Final-Token Logits

When $\mathcal{S}_t^D \neq \emptyset$, apply value gating directly to the prefill KV cache before sampling the first output token:

1. **Run one standard prefill pass** over $\mathbf{x}_t = (x_{t,1}, \dots, x_{t,n_t})$ to materialize per-layer, per-KV-head Key and Value caches $\{(\mathbf{K}_{\ell,\kappa,1:n_t}, \mathbf{V}_{\ell,\kappa,1:n_t})\}_{\ell=1,\dots,L;\,\kappa=1,\dots,H_{\mathrm{kv}}}$. (If using prefix KV-cache reuse across turns, copy or apply a non-destructive read-time mask view on cached prefix blocks rather than overwriting shared physical blocks needed by later `ALLOW` turns.)
2. **Zero denied Value vectors across all layers and KV heads while preserving Keys** (`Eq. 8`):
   $$\widetilde{\mathbf{K}}_{\ell,\kappa,j} = \mathbf{K}_{\ell,\kappa,j}, \qquad \widetilde{\mathbf{V}}_{\ell,\kappa,j} = m_t(j)\,\mathbf{V}_{\ell,\kappa,j} \quad \forall \ell \in \{1,\dots,L\},\; \kappa \in \{1,\dots,H_{\mathrm{kv}}\},\; j \in \{1,\dots,n_t\}.$$
   - *Do not use soft attenuation*: Scaling denied Values by `0.5` (`Half-Value Gate`, `Table 2`) rebounds to **`6.10%` `Hist. LR` and `71.92%` `50`-turn leakage** (`vs. 0.00%` under hard zeroing).
   - *Do not zero all historical tokens indiscriminately*: `All-history-zero` (`Table 2`) collapses benign `Public` task utility from **`100.00% -> 39.58%`**.
3. **Discard and recompute ONLY the final input token $x_{t,n_t}$**: Because standard prefill computed the logits at position $n_t$ using the *ungated* values $\mathbf{V}_{\ell,\kappa,1:n_t}$, pop the single final token slot $n_t$ from the edited cache $\widetilde{\mathcal{C}}_t^{(1:n_t-1)}$ and run a **1-token forward step** on $x_{t,n_t}$ conditioned on $\widetilde{\mathcal{C}}_t^{(1:n_t-1)}$ to obtain gated first-token logits and restore slot $n_t$. Then run standard autoregressive decoding (`Eq. 9`).
   - This `1`-token recomputation keeps total overhead to **`1.022x` end-to-end latency**, **`0.992x` processed tokens**, and **`1.001x` peak GPU memory** (`Table 3`), avoiding iterative latent optimization (`V-Steer`: `4.935x` latency, `30.13%` `Hist. Allow`) and full transcript re-prefill (`Harness-MU`: `2.021x` latency, `1.382x` tokens).

### Step 4: Audit Residual Indirect Leakage and Generation Validity

Value gating removes direct semantic payload flow from tagged spans (`0.00%` `50`-turn `LR` across `Qwen3-8B`, `Mistral-7B`, and `Qwen3-32B`; `0.00%` `Hist. LR` on `Qwen3-8B`/`32B` and `0.30%` on `Mistral-7B`), but is not a standalone formal non-interference guarantee:

1. **Pair with output-side leakage / violation monitors on high-stakes boundaries**: On `Muses-Bench`-style violation metrics (`Muses VR`), residual violation rates remain **`2.83%` (`Qwen3-8B`), `1.49%` (`Mistral-7B`), and `3.72%` (`Qwen3-32B`)** (`Table 1`, comparable to `Harness-MU`'s `1.34%`, `2.83%`, `3.87%`) when untagged conversational structure or surrounding public context weakly implies a protected fact. Screen outbound messages at high-sensitivity boundaries for format/canary leaks or policy contradictions.
2. **Monitor generation validity on smaller `7B`-class backbones**: While `Qwen3-8B` (`99.79%`) and `Qwen3-32B` (`100.00%`) preserve near-perfect generation validity after hard Value zeroing, `Mistral-7B` exhibits **`89.89%` generation validity** (`Table 1` note, `56.60%` `Dyn. Allow` matching Vanilla `56.60%`). Detect malformed/degenerate outputs when large fractions of the context are simultaneously zeroed and fall back to a clean template refusal when active request targets are 100% denied.
3. **Gate any persistent provenance-rule or harness self-modification**: Keep $\pi_t$ and $P_t$ immutable to the agent during live execution; if updating span-extraction heuristics or policy rules offline, route every persistent change through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

---

## Environment Caveats

- **Prefix-cache sharing in production serving engines (vLLM / SGLang / PagedAttention)**: Never zero Value tensors *in-place* inside a globally shared RadixAttention or PagedAttention physical KV block that concurrent or future `ALLOW` requests reuse. Either copy-on-write only the blocks intersecting $\mathcal{S}_t^D$ or pass the binary value mask $m_t(j)$ into the attention kernel at read time so shared physical KV blocks remain immutable.
- **Tokenizer offset drift**: Subword tokenizers (`tiktoken`, SentencePiece, HuggingFace fast tokenizers) can merge leading spaces with adjacent punctuation or quotes around tool payloads. Verify `offset_mapping` unit tests so `Locate` never leaves the first or last subword token of a secret unmasked.

---

## Failure Modes

- **Policy Engine / Span-Registry Desynchronization (`Wrong-policy` failure)**: Inverting or misbinding the active principal's policy (`Wrong-policy`, `Table 2`) spikes `50`-turn leakage to **`87.23%`** while dropping `Dyn. Allow` to **`0.00%`**, and masking random spans of equal length (`Random-span`) leaks **`23.73%`**. Always bind $u_t$ from authenticated session transport metadata, never from conversational self-claims.
- **Untracked Free-Form Paraphrase Re-Mentions**: If an authorized turn summarizes a numeric salary or clinical diagnosis into qualitative prose ("above the executive threshold") without propagating resource tag $r$ to that assistant span, subsequent Value zeroing on the raw record leaves the qualitative inference live in context. Propagate provenance taint to assistant turns generated while $r$ was active in `ALLOW` mode whenever the turn references $r$.
- **Forgetting the `1`-Token Final-Position Recompute**: Zeroing $\mathbf{V}$ after prefill *without* discarding and recomputing token $x_{t,n_t}$ leaves the first generated token sampled from ungated prefill logits, allowing single-token secret prefixes (`Yes`/`No`, digits, entity initials) to leak immediately on token 1.

---

## Cross-References

- **Related Skills**:
  - [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — Protects outbound *action sinks* against untrusted external prompt injection (`{U, T, E, D}` minting + task-reference resolver recovery), complementing `PGVR`'s inbound *confidentiality* enforcement over authorized-but-principal-restricted history.
  - [`unified-capability-gateway`](../unified-capability-gateway/SKILL.md) — Supplies the authenticated principal binding $u_t$ and deterministic policy oracle $P_t(u_t, r, o_{\mathrm{disc}})$ consumed by Step 2.
  - [`prefix-preserving-context-assembly`](../prefix-preserving-context-assembly/SKILL.md) — Prefix-stable prompt layout practices that keep KV-cache block boundaries predictable for copy-on-write or kernel-masked Value routing.
- **Related Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Rely on prompt-level privacy instructions to keep carried information inside its boundary"` and `"DO: Subtract ReLU-gated residual instruction directions on provenance-tagged prefill spans"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`

---

## Sources

- Wang, Y., Niu, Z., & Gao, H. (2026). *Authorization Is Not Enforcement: Provenance-Guided Value Control for Information Leakage in Multi-User LLM Agents*. `arXiv:2612.15113` (`src:2612-15113v1`). Reference code (PDF p. 1): `https://github.com/AstorYH/PGVR`.
