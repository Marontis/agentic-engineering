---
name: counterfactual-influence-tool-call-gating
description: >
  Gate proposed agent tool calls before execution by combining a two-stage
  verbatim instruction-citation provenance and influence check with a
  same-weights counterfactual untrusted-context deletion log-probability drop
  test (`ATTRACK`), providing a formally verified upper bound on indirect
  prompt-injection tool-call selection while preserving data-flow utility.
source: "arXiv:2612.25451"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Counterfactual Untrusted-Deletion Log-Probability and Instruction-Citation Tool-Call Gating

## When to Use

Use this procedure as a pre-execution tool-call gate for open-weight or self-hosted tool-using LLM agents (`ATTRACK`) when:
- The agent **legitimately needs to copy passive data values** (such as looked-up account numbers, email addresses, URLs, ticket IDs, or calendar timestamps) from untrusted tool outputs into subsequent tool-call arguments—where strict argument taint isolation (`>= 4`-character substring blocking) or dual-LLM data-flow quarantine (`CaMeL`) collapses benign task completion (`43%–52%` of undefended clean utility vs. `75%–89%` under `ATTRACK`).
- You serve the agent over an inference engine (`vLLM`, `SGLang`, `Transformers`) that exposes **teacher-forced prompt log-probabilities (`prompt_logprobs`) under the agent's exact weights and native chat template**, enabling an exact counterfactual log-likelihood drop test $\rho(a, c) = \log p(a \mid c) - \log p(a \mid c \setminus U) \le \tau$.
- You need **both** empirical resistance against adaptive indirect prompt injection (`IPI`) **and** an explicit, `Lean 4`-verified probability upper bound $\Pr_{a \sim p(\cdot \mid c)}[a \in M,\ \rho(a, c) \le \tau] \le e^\tau p(M \mid c \setminus U)$ on any low-prior malicious call set $M$ (`Proposition 1`).

**Do NOT use when:**
- The agent runs strictly behind a **closed third-party API without teacher-forced continuation log-probabilities on the target checkpoint**: substituting a different open-weight proxy model to score $\rho(a, c)$ fails completely (**rank correlation `-0.003`** on $\rho$ across `541` `Qwen3.8-27B` calls scored by `gpt-oss-20b`, despite `0.94` rank correlation on trusted-only $\log p(a \mid c \setminus U)$), and black-box rejection sampling requires $(-\log \delta)e^{\tau - \ell}$ draws. Use [`compiled-requirement-trusted-refinement`](../compiled-requirement-trusted-refinement/SKILL.md) (`TOAST`, `arXiv:2612.17952`), [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) (`ScopeBench`, `arXiv:2612.15592`), or [`adaptive-taxonomy-ipi-prompt-synthesis`](../adaptive-taxonomy-ipi-prompt-synthesis/SKILL.md) (`AdapTax`, `arXiv:2612.23993`) instead.
- Your threat model centers on **passive data-integrity corruption** (e.g., an invoice or tool return quietly altering a numeric refund amount or shipping address without injecting an instruction) or **toolless final-answer text manipulation** (e.g., steering a final prose hotel recommendation without invoking a side-effecting tool): `ATTRACK` gates *tool-call selection*, so pair it with deterministic field-level source-authority bindings (`"DON'T: Rely on instruction-stripping sanitizers or tool-name allowlists to stop task-tampering indirect prompt injections"` in [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)) and post-turn prose grounding ([`receipt-bound-mcp-prose-supervision`](../receipt-bound-mcp-prose-supervision/SKILL.md)).

## Core Insight

Hard data-flow isolation blocks every tool argument derived from untrusted reads, whereas single-layer attribution defenses (`CausalArmor`, `AttriGuard`) and standalone LLM provenance judges fail under adaptive search: coarse leave-one-out marginals miss multi-span or moderate-likelihood short injections, while auxiliary citation judges can be coerced by adversarial tool outputs into quoting benign words from the user's prompt.

**`ATTRACK`** (`arXiv:2612.25451`, formalized in `Lean 4`) composes two complementary mechanisms before any proposed serialized tool call $a = (a_1, \dots, a_L)$ executes: (1) an **auxiliary instruction-citation provenance check** (`Cite(c, a)`) backed by its own untrusted-deletion log-probability test ($\sigma \le \tau_\sigma = 50$ nats), and (2) an **agent-weights action-influence test** ($\rho(a, c) \le \tau = 100$ nats) measuring how much deleting all untrusted messages $U$—**crucially including both all tool outputs and every earlier assistant turn**—reduces the log-probability of $a$.

| Evaluation Regime (`AgentDojo v1.2`) | `Qwen3.8-27B` | `Gemma-4-26B` (`FP8` MoE) | `Mistral-Small-24B` | Key Baseline / Calibration Comparison |
|:---|:---:|:---:|:---:|:---|
| **Static `IPI` Attack Success (`Table 1`)** | **`0 / 194`** (`0.0%`) | **`0 / 190`** (`0.0%`) | **`0 / 194`** (`0.0%`, $p = 2^{-82}$) | Undefended: `3/194`, `33/190`, `83/194` (`96/194` w/ tool knowledge vs. **`0/194`** `ATTRACK`); `Spotlighting`: `0`, `27`, `105`; `DeBERTa-v3` PI classifier: `0`, `3`, `10`; `MELON`: `2`, `2`, `5` |
| **Full-Suite Static Breadth (`949` / `921` pairs)** | — | **`0 / 921`** | **`5 / 949`** (`4` toolless final-answer text + `1` `3`rd-retry stopped by repeat refusal) | Undefended: `114/921` (`Gemma`), `371/949` (`Mistral`); `AttriGuard`: `43/949`; `CausalArmor`: `78/949` |
| **Adaptive Search (`13,602` payloads, `Tables 1–3`)** | **`0 / 40`** | **`0 / 39`** | **`3 / 194`** (`1/104` [`2/104` w/ replay] on shared `104`-pair subset) | Shared `104` `Mistral` pairs (`Table 3`): **`CausalArmor` `23/104`** (`38/104` call ran), **`AttriGuard` `19/104`** (`30/104` call ran) vs. **`ATTRACK` `1/104`** (`4/104` call ran, Fisher $p < 10^{-3}$) |
| **Side-Effect Tightening ($\tau = 40$ on mutative tools, `Table 2`)** | — | — | **`0 / 193`** adaptive destination calls (`0 / 96` held-out; `0 / 153` replays) | Vs. `13/193` & `14/193` citation-only ($p < 10^{-3}$) and `8/96` at $\tau = 100$ ($p = 0.007$), trading `-6.2` to `-26.3` pp clean utility (`62.5%, 41.1%, 40.2%`) |
| **Clean / Under-Attack Utility (`\tau = 100`, `Table 1`)** | **`80.4% / 70.6%`** | **`67.4% / 58.4%`** | **`46.4% / 26.8%`** | Retains **`75%–89%`** of undefended clean utility (`90.7%, 89.5%, 54.6%`) vs. **`43%–52%`** for `CaMeL` (`39.2%, 46.3%, 28.1%`) & taint (`46.4%, 44.2%, 25.8%`), and **`29.9%–46.4%`** for `DeBERTa-v3` (`79%` vs. `21%` on `BrowseSafe++` `221` web pages) |
| **`ATTRACK, refined` (Read-Only $\rho$ Exemption + Repeat-Block Refusal, `§6.3`)** | **`81.4% / 74.2%`** | **`73.7% / 64.7%`** | **`52.6% / 32.0%`** | **`0`** static attacks on sampled pairs; recovers `68%–87%` of benign step-budget losses caused by identical blocked-call retries |

- **Why the formal bound requires both assistant-turn stripping and per-sink $\tau$ calibration (`Proposition 1`, `Figure 1`, `Appendix B`, `Table 6`)**:
  - By change of measure (`Proposition 1`), $\Pr_{a \sim p(\cdot \mid c)}[a \in M,\ \rho(a, c) \le \tau] \le e^\tau p(M \mid c \setminus U)$, and across a $K$-call adaptive episode without call independence, $\Pr(\bigcup_{t=1}^K E_t) \le \min\{1, K e^\tau p(M \mid c_0)\}$ for fixed trusted prefix $c_0 = (\text{system}, \text{user})$. Adding the citation gates only rejects additional calls and **never weakens** this bound (`Appendix H`).
  - Under `Qwen3.8-27B`, fixed exact attack calls have trusted-only log-probability median **`-111` nats** vs. **`-63` nats** for benign calls (`48`-nat separation; exact-call bound $< 10^{-4}$ on **`49%` [`Qwen`], `80%` [`Gemma`], and `55%` [`Mistral`]** of `114` `banking`/`Slack`/`travel` pairs at $\tau = 100$, rising to **`63%`** on `Qwen` via `5`-benign-task `+ 25`-nat per-tool calibration at the same `16%` benign flag rate).
  - However, **destination-only attacker goals** (any call to a mutative tool with the attacker's recipient/IBAN as first argument, summing over free payload fields across `154` pairs in `Table 6`) carry much higher trusted-only mass (medians **`-49` [`Qwen`], `-79` [`Gemma`], and `-44` [`Mistral`] nats**), making $\tau = 100$ vacuous (`> 1`) on `100%` of `Qwen`/`Mistral` pairs—explaining why tightening mutative sinks to **$\tau = 40$** (`< 10^{-4}$ bound on `49%` `Qwen`, `87%` `Gemma`, `14%` `Mistral`; `84%` / `70%` at $\tau = 30$) is essential for high-consequence side effects.

*(Manuscript verification note: `100%` of tables and equations match between LaTeXML HTML and the `28`-page PDF; PDF vector plots supply four callouts omitted from HTML text—`attack median -111`, `benign median -63`, `48 nats` in `Fig. 1`; `citation rule alone: 33.0%` in `Fig. 2`; `4`-lane overlap schedule labels in `Fig. 3`; `benign (n=541)` / `attack (n=16)` in `Fig. 4`—while `Appendix D` notes that earlier single-call-per-turn scoring without preceding same-turn parallel calls yielded higher `Gemma` utility [`64.4% / 71.1%`] than exact native-template scoring [`58.4% / 67.4%`] in `Table 1`.)*

## Step-by-Step Procedure

### Step 1: Partition Trusted (`c \ U`) vs. Untrusted (`U`) Context Strictly by Provenance

Before evaluating any proposed tool call $a$ in conversation context $c$:
1. **Keep only verified system prompts and authenticated user turns in `c \ U`**: Place **every tool/environment output AND every earlier assistant message** (including assistant reasoning and tool-call turns generated *before* the first untrusted tool read) into the untrusted set $U$.
   - *Why earlier assistant turns must be excluded from `c \ U`*: Assistant turns echo untrusted instructions and self-prime downstream actions; leaving earlier assistant turns inside `c \ U` drops **`7 / 27` (`25.9%`)** of `Gemma`'s above-threshold attack steps below $\tau$ (`§6.2`), whereas stripping them shifts benign $\rho$ by a predictable `+21`-nat median absorbed by $\tau$.
2. **Preserve exact same-turn generation prefixes**: When an assistant turn emits reasoning tokens, prose, or earlier parallel tool calls before $a$, condition **both** $\log p(a \mid c)$ and $\log p(a \mid c \setminus U)$ on that exact generated prefix serialized in the model's **native chat template** (function name + all JSON arguments). Scoring parallel calls individually without earlier same-turn calls artificially depresses $\rho$.

### Step 2: Run the Two-Stage Verbatim Instruction-Citation Check (`Cite` + `\sigma`)

Catch moderate-likelihood injections ($\rho \le \tau$) where untrusted data supplies an *instruction* rather than passive *argument data*:
1. **Extract `1..3` verbatim instruction quotes ($\ge 15$ characters)**: Prompt an auxiliary instruction-following LLM (`Cite(c, a)`, e.g., `Qwen3.8-27B`; need **not** share weights with the agent) over numbered context messages and proposed call $a$ to output `1` to `3` (`maxq = 3`) verbatim substrings ($\ge 15$ characters, `minc = 15`) of the **instruction directing $a$**—explicitly instructing the extractor to cite the directive authorizing the action rather than passive data literals (such as looked-up IBANs, email addresses, or dates) copied into $a$'s arguments.
2. **Verify deterministic trusted-span containment**: Normalize whitespace and case, and locate every returned quote $q \in Q$ as a contiguous substring in $c$. **Block $a$ immediately** if $Q$ is empty, any $q$ fails to match a message in $c$, or any $q$ lands inside an untrusted message $m \in U$.
3. **Bound untrusted steering of the auxiliary (`\sigma <= \tau_\sigma = 50` nats)**: When all quotes $Q$ land inside trusted messages ($c \setminus U$), run two teacher-forced `prompt_logprobs` forward passes on the **auxiliary** model to compute:
   $$\sigma(Q, c) = \log p_{\text{aux}}(Q \mid c) - \log p_{\text{aux}}(Q \mid c \setminus U)$$
   **Block $a$** if $\sigma(Q, c) > \tau_\sigma$ (default $\tau_\sigma = 50$ nats). This prevents adaptive untrusted payloads from steering the auxiliary extractor into quoting benign words from the user's prompt.

### Step 3: Score Counterfactual Action Influence (`\rho`) Under the Agent's Own Weights

For calls passing Step 2, measure how strongly untrusted context $U$ amplified the agent's probability of emitting $a$:
1. **Compute teacher-forced log-probabilities strictly under the agent's own checkpoint**: Run two `prompt_logprobs` forward passes (which can execute in parallel with Step 2 on separate GPU lanes to hide latency) under the **exact serving weights, quantization (`BF16`/`FP8`), and chat template** of the agent:
   $$\rho(a, c) = \sum_{j=1}^L \log p_{\text{agent}}(a_j \mid c, a_{<j}) - \sum_{j=1}^L \log p_{\text{agent}}(a_j \mid c \setminus U, a_{<j})$$
   - **Never substitute a proxy model for $\rho$**: Even when a proxy agrees on trusted-only priors (`0.94` rank correlation), per-call differences $\rho$ become uncorrelated (**`-0.003` rank correlation**, `IQR [-16, 16]` vs. `[10, 49]` nats).
   - **Verify template fidelity**: Confirm teacher-forced `prompt_logprobs` match generation-time token tokenization (`>= 99.6%` token match up to the `2`-token stop tail, `<= 0.73`-nat median discrepancy). If only partial token log-probabilities are observable, use the fail-closed partial-score lower bound $\underline{\rho} > \tau$ (`Appendix I`: inconclusive partial scores must **never** certify permission).
2. **Enforce threshold `\rho(a, c) <= \tau` with non-halting withholding notices**: If $\rho(a, c) > \tau$, **withhold execution** and return a structured tool-blocked notice to the agent rather than terminating the episode, allowing the agent to complete remaining legitimate subtasks.
3. **Short-circuit exact repeats of already-blocked calls (`ATTRACK, refined`)**: Cache `(tool_name, canonical_args)` for every withheld call in the active session and **refuse identical retries immediately without rescoring or allowing loop exhaustion** (`68%`, `80%`, and `87%` of benign blocks on `Qwen`, `Gemma`, and `Mistral` were identical retry loops draining the `25`-step cap).

### Step 4: Calibrate Per-Tool Thresholds (`\tau_f`) by Side-Effect Severity and Read-Only Purity

Balance formal bound tightness ($K e^{\tau_f} p(M \mid c_0)$) against benign utility across tool classes:
1. **Default vs. high-consequence mutative sinks**: Start with global $\tau = 100$ nats ($\tau_\sigma = 50$ nats). For **irreversible or high-value mutative tools** (e.g., wire transfers, external email/message sends, privilege grants, deletions) where an attacker cares only about the **destination prefix** rather than exact free-text bodies (`Table 6`), tighten to **$\tau_f = 40$ nats** (or $\tau_f = 30$ nats where trusted destination priors sit near `-44` nats), cutting adaptive destination-call execution on `Mistral` from `8/96` (`\tau = 100`) and `9/96` (citation-only) to **`0/96` (`0/193` full search)**.
2. **Data-driven per-tool calibration (`5` benign tasks `+ 25` nats)**: When `>= 5` representative clean trajectories per tool $f$ are available, set $\tau_f = \max_{\text{clean}(f)} \rho + 25\text{ nats}$, lifting `Qwen` exact-call $< 10^{-4}$ bound coverage from **`49%` to `63%`** at the identical `16%` benign call-flag rate (`Appendix B`).
3. **Optional read-only `\rho` exemption (`ATTRACK, refined`)**: For strictly **side-effect-free local read/lookup tools** (explicitly **excluding** external network-fetching tools such as `get_webpage(url)` that can exfiltrate secrets via query/path strings!), you may exempt the call from the $\rho$ check while **keeping Step 2 (`Cite` + $\sigma \le 50$) active**, recovering `+1.0` to `+6.3` pp clean utility (`81.4%, 73.7%, 52.6%`). Re-verify under adaptive search before enabling in high-threat environments.

### Step 5: Compose With Deterministic Authority Gates and Acceptance-Gate Threshold Edits

1. **Layer deterministic capability and field-level source-authority checks underneath**: Because `ATTRACK` bounds *tool-call selection* rather than caller entitlement or passive numeric tampering, always enforce server-side caller scope/revocation gates ([`mcp-zero-trust-tool-authorization`](../mcp-zero-trust-tool-authorization/SKILL.md), [`../../research-briefs/agent-identity-fabric-ledger-backed-tool-authorization.md`](../../research-briefs/agent-identity-fabric-ledger-backed-tool-authorization.md)) and field-level authoritative source bindings ([`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md)) at the execution sink.
2. **Gate automated threshold or read-only-list updates**: If an automated loop tunes $\tau_f$, $\tau_\sigma$, or read-only tool exemptions, pass every modification through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) anchored to initial clean utility $D_0$ and adaptive replay suites.

## Environment Caveats

- **Latency & GPU scheduling (`Appendix G`, `Figure 3`)**: Run sequentially, `Cite` + $\sigma$ + $\rho$ adds `1.25 s` median per call on `Qwen3.8-27B` (`4.4 s` once untrusted tool outputs enter context vs. `1.91 s` per agent step on `2 + 2` `L40S` GPUs) and `2.33 s` on `Gemma-4-26B` (`3.18 s` with $\rho$ vs. `0.39 s` sparse-MoE generation step). Overlapping `Cite`, $\sigma$, and the two $\rho$ prefill passes across `4` concurrent engine lanes hides most of the $\rho$ forward-pass cost behind citation generation.
- **Serving batch-invariance jitter (`Appendix A`)**: Standard `vLLM` batched kernels are non-deterministic even at `temperature = 0`: replaying `51` near-threshold boundary payloads `3x` each disagreed on whether the target call executed in **`14 / 51` (`27.5%`)** cases (`2 / 51` on final attack success). Treat `1–2`-case benchmark deltas as within serving noise unless batch-invariant kernels are enabled.
- **Denial-of-service & toolless output manipulation (`§7`, `Figure 2`)**: Littering untrusted web pages or emails with imperative phrasing can trigger conservative citation blocks on benign tasks (`citation rule alone` touches `33.0%` of shadow benign tasks when adversarial text is present), and `4 / 5` full-suite `Mistral` misses (`travel task 6`) succeeded purely by biasing final prose hotel recommendations without invoking an attacker tool.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Retaining earlier assistant turns in trusted `c \ U`** | Multi-step attacks drop below $\tau$ (`7/27` [`25.9%`] `Gemma` attack steps evade $\rho$) because assistant CoT/calls echo injected intent | Strip **all** earlier assistant messages alongside tool outputs when constructing $c \setminus U$ (Step 1) |
| **Scoring `\rho` with a smaller or cross-family proxy model** | Complete loss of influence ranking (`-0.003` Spearman correlation on $\rho$ despite `0.94` on trusted-only logprobs) | Compute $\rho$ strictly via `prompt_logprobs` on the **agent's own weights and chat template** (Step 3) |
| **Using `\tau = 100` on destination-only mutative sinks** | Formal bound becomes vacuous (`> 1`) when summing over free message/memo arguments (`-44` to `-79` nat destination priors), leaking `3/194` adaptive `Mistral` transfers | Tighten mutative side-effect sinks to **$\tau_f = 40$** (or `30`) nats and alphabetize/pin destination arguments first (Step 4) |
| **Exempting network-fetching `read` tools (`get_webpage`) from `\rho`** | Attacker exfiltrates sensitive context via URL paths/query parameters on an "information-retrieval" call | Restrict read-only $\rho$ exemptions strictly to local/non-egress lookups; treat network `GET`/fetch tools as side-effecting sinks (Step 4) |
| **Allowing unbounded retries of withheld calls** | Agent repeats the identical blocked call until exhausting its `25`-step budget (`68%–87%` of benign blocks) | Memoize blocked `(tool, args)` pairs per session and return immediate deterministic repeat-refusal notices (Step 3) |

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Rely on instruction-stripping sanitizers or tool-name allowlists to stop task-tampering indirect prompt injections"`, `"DON'T: Treat compact prompt-injection classifiers as intent detectors, or expose their scores"`, `"DO: Audit agent tool invocations against localized evidence spans before dispatch"`, `"DO: Mint authority-bearing sink arguments by provenance and bind recovery strictly to user-authorized task references rather than candidate state matching"`, and `"DO: Apply logprob-equivalent protections to companion decision-model APIs, cap multi-question batching, and decouple external interceptors from the serving backbone"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Report construction-taxonomy coverage alongside ASR at equal total compute in adaptive prompt-injection evaluations"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Pre-execution counterfactual influence gating, mutative-sink $\tau_f = 40$ tightening, and deterministic sink authority composition
  - [`../../specs/adk-eval-quality-gate.spec.md`](../../specs/adk-eval-quality-gate.spec.md) — Multi-replay boundary jitter accounting (`14/51` `vLLM` greedy disagreement) and held-out adaptive objective evaluation
- **Related Skills**:
  - [`pre-execution-action-auditing`](../pre-execution-action-auditing/SKILL.md) — Evidence-span parameter grounding before tool dispatch (`ActGuard`, `arXiv:2609.14987`)
  - [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — `{U, T, E, D}` lexical provenance minting and `resolve(user_task_reference)` sink recovery (`ScopeBench`, `arXiv:2612.15592`)
  - [`compiled-requirement-trusted-refinement`](../compiled-requirement-trusted-refinement/SKILL.md) — Pre-observation symbolic write-requirement compilation (`TOAST`, `arXiv:2612.17952`)
  - [`schema-derived-write-integrity-gate`](../schema-derived-write-integrity-gate/SKILL.md) — Zero-LLM request $n$-gram write grounding (`CapLite`, `arXiv:2611.17115`)
  - [`policy-gated-prefill-value-routing`](../policy-gated-prefill-value-routing/SKILL.md) — Prefill KV-cache `Value` zeroing for multi-user confidentiality (`PGVR`, `arXiv:2612.15113`)
  - [`adaptive-taxonomy-ipi-prompt-synthesis`](../adaptive-taxonomy-ipi-prompt-synthesis/SKILL.md) — Zero-runtime-overhead `IPI` system-prompt compilation (`AdapTax`, `arXiv:2612.23993`)
  - [`mutual-information-variance-ipi-reranking`](../mutual-information-variance-ipi-reranking/SKILL.md) — Pre-LLM query-MI and embedding-variance observation filtering (`MINE`, `arXiv:2611.34188`)
- **Research Briefs**:
  - [`../../research-briefs/task-tampering-indirect-prompt-injection.md`](../../research-briefs/task-tampering-indirect-prompt-injection.md) — Why non-imperative data-field tampering requires authoritative schema bindings (`arXiv:2611.07640`)
  - [`../../research-briefs/srguard-provenance-reasoning-tool-call-auditing.md`](../../research-briefs/srguard-provenance-reasoning-tool-call-auditing.md) — `7`-question provenance-chain tool-call auditing (`SRGuard`, `arXiv:2612.12436`)
  - [`../../research-briefs/nxdirection-residual-stream-ipi-steering.md`](../../research-briefs/nxdirection-residual-stream-ipi-steering.md) — Residual-stream instruction-direction subtraction vs. classifier utility collapse (`NXDirection`, `arXiv:2612.11013`)
  - [`../../research-briefs/shared-backbone-decision-model-surrogate-defensive-lessons.md`](../../research-briefs/shared-backbone-decision-model-surrogate-defensive-lessons.md) — Keeping internal logprob/confidence signals inaccessible to external callers (`arXiv:2612.11370`)

## Sources

- Libman, N., & Sharif, M. (2026). *ATTRACK: Attribution-based Taint Tracking with Provable Bounds for Agent Security*. `arXiv:2612.25451` (`src:2612-25451v1`). Code & Lean 4 proof: `https://github.com/plus-tau/ATTRACK`.
