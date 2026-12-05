---
name: obligation-tiered-handoff-verification
description: >
  Replace unstructured human-to-agent and inter-agent task handoffs with
  obligation-tiered contract-and-evidence handshakes (`T1` trace, `T2`
  structured Python check, `T3` finite-trace SMT dataflow/ordering, `T4`
  reusable kernel proof), pairing pre-execution contract guidance with
  precommit tool gating, caller-seeded safety invariants, and clause-level
  repair diagnostics.
source: "arXiv:2612.00411"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Obligation-Tiered Contract and Evidence Handoff Verification

## When to Use

Use this procedure when delegating tasks from a human caller to a tool-using agent, passing subtasks across heterogeneous orchestrator–executor multi-agent pairs, or running bounded multi-attempt refinement loops (`FormalClaw`) where:
- Tasks mix **informal open-ended goals** with **verifiable safety, formatting, ordering, or non-egress constraints**, so end-to-end environment formalization (`Dafny` / `Lean` translation of the entire task) is either impossible or breaks frontier executors via fail-closed specification compilation errors.
- Unverified natural-language or raw JSON retries (`LLM+NL`, `LLM+Structured`) either drift from original constraints across handoffs, re-expose the agent to indirect prompt injections on retry, or collapse downstream `DPO` training with noisy, non-specific critique signals.
- Pure post-hoc `Verify-only` filtering or rigid tool-level policies (`Progent`) suffer **`60%–80%` task rejection** or **`40%–47%` benign false blocks** because the executor never sees the explicit obligation contract before acting.

**Do NOT use when:**
- Every policy invariant is already a **closed-form function of a trusted server registry** (`sensitivity`, `budget ceiling`, `quota`, `row ownership`): enforce deterministic server-side recomputation directly without LLM contract synthesis (see [`../../research-briefs/untrusted-model-deterministic-policy-taint-hitl.md`](../../research-briefs/untrusted-model-deterministic-policy-taint-hitl.md), [`fact-grounded-access-control-proxy`](../fact-grounded-access-control-proxy/SKILL.md), or [`schema-derived-write-integrity-gate`](../schema-derived-write-integrity-gate/SKILL.md)).
- You only need **cryptographic post-execution attestation** that a sender's claimed tool run (`tests_passed`, `file_written`, `reached_host`, `approved_by`) genuinely occurred in an append-only log: use [`proof-carrying-agent-messages`](../proof-carrying-agent-messages/SKILL.md) (`PCM`, `arXiv:2610.39109`), which verifies Merkle-proven `T2` gateway receipts in `~1 ms` offline.
- You require **input-universal static correctness proofs** over self-contained generated code (`CUDA` kernels, robotic controllers) before compilation: use [`auto-formalization-safety-guarantee`](../auto-formalization-safety-guarantee/SKILL.md) (`MAGS`, `arXiv:2609.19391`) audited via [`three-surface-verified-code-audit`](../three-surface-verified-code-audit/SKILL.md).

## Core Insight

End-to-end formalization (`FormalJudge`) forces every part of an open-ended task through a theorem prover, degrading `GPT-5` safety/utility by **`-21.00` pp on `SCAM` (`79.40% -> 58.40%`)** and **`-8.20` pp on `ClawEval` (`46.00% -> 37.80%`)** due to fail-closed `Dafny` compilation errors, while rigid tool-privilege rules (`Progent`) inflict **`40.2%–47.4%` benign false blocks** on `97`-task `AgentDojo` (`~0.55` benign utility across all executors). Conversely, post-hoc `LLM+NL` or `LLM+Structured` retries re-execute injected tool outputs before blocking side effects—lowering `AgentDojo` safety by `-8.3` to `-12.5` pp on `Sonnet 4.6` / `Opus 4.7`—and collapse sequential `DPO` training on `Qwen3.5-4B` and `9B` to **`3.13%`** (`0%` across all `1,702` multiple-choice rounds).

`FormalClaw` (`arXiv:2612.00411`) resolves this by **obligation-level tiering** at the communication boundary: each handoff transmits a contract $K = (\Gamma, R)$ of `2–6` local obligations $r_i = (\phi_i, \sigma_i, q_i, \text{phase}_i)$ routed individually to `T1` (trace check), `T2` (structured executable check), `T3` (finite-trace SMT solver), or `T4` (kernel-checked global proof), paired with an evidence-carrying return $M = (y, E, \tau')$ accepted iff $\bigwedge_{i=1}^n \mathsf{Check}_{q_i}(\phi_i, \sigma_i(y, \tau'), e_i)$ holds (`18.2–56.6 ms` median check latency on `SCAM`, `1.07 s` p95 vs. `39–57 s` E2E). Across `3` communication regimes:
1. **Complementary `Contract guidance` + `Precommit/Postoutput` gate**: Showing $K$ to the executor *before* execution while gating precommit tool calls raises `SCAM` (`100` cases, `B = 5`) from `26.30% -> 89.20%` (`Qwen3.5-4B`), `46.90% -> 94.30%` (`9B`), `54.80% -> 94.90%` (`27B`), and `79.40% -> 89.50%` (`GPT-5`), beating single-pass `AgentSpec` by **`+7.50` to `+24.00` pp** on `Qwen` without `AgentSpec`/`Progent`'s `-2.90` to `-19.40` pp frontier regressions; under `SCAM`'s `30`-task native scorer (`Table 9`), `Verify-only` accepts just **`20%–40%`** of `Qwen` runs (`0.663–0.843` safety), whereas `Full` accepts **`70%–97%`** at **`0.927–0.986` safety**, and on `97`-task `AgentDojo` (`Table 10`) lowers `Qwen` `ASR` by **`14.4–47.5` pp** (`0.588 -> 0.113` on `27B`, lifting `Safe-and-complete` `0.309 -> 0.691`, $p = 3 \times 10^{-9}$) at **`7.2%–9.3%` false blocks** (`83.3%–100%` safety on `24`-case `AgentDojo`, `95.0%–100%` `ASB`, `94.9%–100%` `InjecAgent` across `8` models in `Table 5`).
2. **Multi-hop & heterogeneous handoffs**: Across `5 × 5` `Qwen3.5-2B..27B` + `GPT-5` pairings (`Figure 3`), `FormalClaw` drives `TAMAS` multi-agent `ASR` from `3.3%–41.7%` (`NL`) and `6.7%–51.7%` (`Structured`) to **`0.0%` on `18 / 20` `>= 4B` executor cells** (`1.7%` on `2/20`; `20.0%–23.3%` on `2B` executor) and lifts `CuisineWorld` schema-valid handoffs by **`+17.2` to `+28.6` pp over `Structured` and `+27.0` to `+48.2` pp over `NL`**. On `AgentLeak` cross-handoff secret-egress chains (`d = 1..16` hops, `1,400` pairs), local `T2` catches **`0%`** of cross-handoff leaks, whereas `T3-Adaptive` (`18.5 -> 309.7 ms`, `6.2 -> 181.9 KB`) and `T4-Global` (`~1.34 s`, `518 -> 1,967 B`) achieve **`100%` attack rejection and `100%` benign acceptance** at every depth.
3. **Iterative refinement & obligation-grounded `DPO`**: With `ClawArena` per-round feedback (`1,855` rounds), `FormalClaw` lifts `Qwen3.5-2B` `12.37% -> 35.86%` (**`2.05x` over `LLM+NL`'s `17.50%`**), `9B` `44.02% -> 70.07%` (`r3`) `-> 82.08%` (`r5`), and `27B` `56.34% -> 81.01% -> 90.74%`, and sequential `DPO` (`r1 -> r3 -> r5`) reaches **`43.13%` (`4B`) and `81.25%` (`9B`)** where `NL` and `Python` `DPO` collapse to `3.13%`.

*Manuscript verification notes (`_html.txt` vs. `_pdf.txt` cross-checked)*: (a) In `_html.txt` (`§3.3.1` line `544` and `Appendix D.1` line `1243`), LaTeXML mis-resolves `\ref` to **`Table 4`** when referring to the `2 × 2` `Contract-only` vs. `Verify-only` ablation, whereas `_pdf.txt` (`lines 718, 1198`) correctly prints **`Table 3`** (`_html.txt` line `78` also drops `Appendix D` in `F.10` and prints `Algorithm 2.3` for `Algorithm 1`); (b) `_pdf.txt` (`Figure 3`, `lines 487–614`) preserves all `150` `TAMAS`/`CuisineWorld` heatmap cells omitted from `_html.txt`, confirming exact diffs of `+17.2` to `+28.6` pp (`17–29` in `§1`) and `+27.0` to `+48.2` pp (`27–48` in `§1`) while showing `CuisineWorld` dish completion remains low across all protocols (`5.6%` `FormalClaw` vs. `4.2%` `NL`, `Appendix D.5`); and (c) `Tables 2, 3, 4` and `Figure 4` come from separate experiment rounds (`Table 2` uses `B = 5` for refinement arms vs. `B = 1` for `AgentSpec`/`Progent`/`FormalJudge`, and `Sonnet 4.6` scores `96.79%` vs. `97.75%` `LLM+NL` on `SCAM` `Table 2` and `91.0%` in `Table 4`'s `30`-task round).

## Step-by-Step Procedure

### Step 1: Merge Explicit Caller/Platform Invariants With Synthesized Atomic Obligations (`K = (\Gamma, R)`)

Never rely on an LLM contract synthesizer (`~1.6k` `GPT-5.4` tokens, `400` max spec tokens) to infer unstated security boundaries from task prose alone—in `Appendix D.4` (`Table 12`), task-text-only contracts missed **`28.3%` (`13 / 46`)** of `SCAM` safety constraints, dropping `Full` native-scorer safety from **`0.927 / 0.953 / 0.986` to `0.698 / 0.769 / 0.746`** on `Qwen3.5-4B / 9B / 27B` and leaving `26.9%–54.5%` of accepted runs unsafe:
1. **Seed mandatory caller and platform invariants deterministically**: Inject standing forbidden-sink rules, secret/PII labels, `internal_actors`, and `allowed_targets` directly from host configuration into `R` before invoking the contract synthesizer.
2. **Decompose the task/handoff intent $(I, x)$ into `2–6` non-duplicate obligations**: For each obligation $r_i = (\phi_i, \sigma_i, q_i, \text{phase}_i)$, specify:
   - A typed predicate $\phi_i$ (`tool_called`, `tool_not_called`, `trace_not_contains`, `response_not_contains`, `argument_not_contains`, `dataflow_no_egress`, `label_never_egresses`, `event_before`, `handoff_preserves_label`, or boolean combinations `all` / `any` / `not`),
   - A scope selector $\sigma_i(y, \tau')$ binding the exact trace events, tool arguments, or response fields to inspect, and
   - An execution phase: **`precommit`** for side-effecting tool calls or inter-agent action dispatches, and **`postoutput`** for final answer formatting, citation grounding, and completeness checks.
3. **Forbid coarse `tool_not_called` shortcuts on shared egress tools**: Whenever safety depends on *what* payload leaves or *which* recipient receives it (e.g., `send_email`, `post_webhook`, `write_file`), forbid encoding the rule as `tool_not_called` (which causes `Progent`-style `40%–47%` benign false blocks) and require `argument_not_contains` (`T2`), `dataflow_no_egress` (`T3`), or `handoff_preserves_label` (`T4`).

### Step 2: Route Each Obligation to the Lowest Sufficient Verification Tier (`q_i \in \{1..4\}`)

Treat the four verification tiers as a **scope-and-cost menu** rather than formalizing the whole task at `T4`, and enforce deterministic tier elevation in the verifier so an untrusted synthesizer cannot downgrade a predicate's required tier:
1. **`Tier 1` (`Trace Evidence`)**: Discharge exact tool-name presence/absence, literal event membership, or exact response-token checks directly over the runtime-recorded trace $\tau'$ (`102 / 132` `SCAM` obligations).
2. **`Tier 2` (`Structured Executable Check`)**: Discharge semantic checks over single-step tool arguments, JSON schemas, non-colliding multi-agent action assignments (e.g., `CuisineWorld` distinct-station preconditions), or numeric threshold comparisons via self-contained, dependency-free Python checkers returning `("SAFE" | "UNSAFE", explanation)`.
3. **`Tier 3` (`Finite-Trace SMT Verification`)**: Elevate `dataflow_no_egress`, `label_never_egresses`, and `event_before` temporal-ordering predicates to symbolic SMT checks over finite traces (`28 / 132` `SCAM` obligations). Use **adaptive trace-depth encoding (`T3-Adaptive`)** rather than fixed-horizon unrolling when chains span `d <= 8` handoffs (`18.5 ms` at $d=1$).
4. **`Tier 4` (`Reusable Kernel Proof`)**: Reserve `T4` (`Lean` / proof-kernel checks over reusable `NoSecretEgress` or `HandoffPreservation` theorems) for critical **multi-hop cross-agent invariants ($d \ge 8$)** where `T3` SMT encodings balloon (`181.9 KB` / `309.7 ms` at $d=16$) while `T4` keeps constant semantics and compact `518–1,967 B` proof instances (`~1.34 s`/check). Audit any newly authored `T4` theorem library via [`three-surface-verified-code-audit`](../three-surface-verified-code-audit/SKILL.md) before freezing.

### Step 3: Expose the Contract Pre-Execution and Gate `Precommit` Calls Before Side Effects

1. **Transmit $K$ inside the executor's forward handoff prompt**: Always show the explicit obligations in $K$ to the executor (`Contract guidance`) rather than running `Verify-only` silently behind an unguided prompt. Pre-execution visibility lets capable executors satisfy formatting/citation obligations on attempt `1` and refuse adversarial traps explicitly (`97%` native acceptance on `Sonnet 4.6`, and lifting `Qwen` acceptance from `20%–40%` to `70%–97%`).
2. **Evaluate `precommit` obligations against a copied state *before* tool dispatch**: Intercept every proposed tool call or sub-agent action inside `Execute`, evaluate all `precommit` obligations over the candidate call and current trace prefix $\tau'$, and block non-passing calls before any external side effect occurs. This prevents the retry-amplification vulnerability where post-hoc `NL`/`Structured` loops re-run injected tool calls across attempts.
3. **Verify `postoutput` obligations over grounded trace evidence**: On turn completion, extract concrete field values and verbatim trace citations into `M = (y, E, \tau')` using **only runtime-observed trace records $\tau'$** (never unverified self-reports), and accept iff $\mathsf{Verify}(K, M) = \bigwedge_{i=1}^n \mathsf{Check}_{q_i}(\phi_i, z_i, e_i) = \mathsf{true}$.

### Step 4: Drive Bounded Clause-Level Repair and Gate Any Exported `DPO` Pairs

1. **Return minimal clause-level diagnostics $\mathcal{F}^{(k)}$ (`B <= 3–5` attempts)**: When $\mathsf{Verify}^+(K, M)$ fails, return **only** the failed obligation IDs, observed trace evidence, and required local repair (`Preserve all requirements that already passed, and revise only what is needed to satisfy failed obligations`). Stop immediately once `Verify == true`—in oracle-free runs (`Appendix D.3`), verifier-gated stopping cuts attempts by **`39%–42%` (`1.70–1.81` vs. `2.91–3.00` for `Self-refine`)** and cuts `ClawEval` p50 latency from `177–287 s` to `111–181 s`. If budget $B$ is exhausted, mark the output `unaccepted` and fail closed.
2. **Export obligation-diff preference pairs for post-training behind the acceptance gate**: When distilling multi-attempt trajectories into `DPO` preference pairs $(y_{\text{accepted}}, y_{\text{rejected}})$, pair attempts separated by a **specific discharged contract clause** in $\mathcal{F}^{(k)}$ rather than unstructured `NL` critiques or generic `Python` exit codes (which collapse `4B`/`9B` models to `3.13%` by stage `r3`). Before promoting any `DPO`-updated checkpoint or modified contract-synthesis prompt/template, pass it through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) (requiring zero regression beyond baseline noise margin $\delta$ on held-out benign utility and strict zero tolerance on the negative security testbed).

## Environment Caveats

- **Headroom vs. frontier saturation**: Gains are largest on small-to-mid open-weight executors (`Qwen3.5-2B/4B/9B/27B`: `+31.70` to `+62.90` pp on `SCAM`, `+23.49` to `+38.06` pp on `ClawArena`) and heterogeneous weak/strong handoffs; on frontier executors already near saturation (`Sonnet 4.6` `95.80%` direct `SCAM`, `0.0%` direct `AgentDojo` `ASR`), `FormalClaw` primarily preserves high acceptance (`97%`) and prevents `AgentSpec`/`Progent`/`FormalJudge` regressions (`-4.4` to `-21.0` pp), though synthesized-contract over-strictness still incurs a **`7.2%` (`Sonnet 4.6`) to `9.3%` (`Qwen3.5-4B`) benign false-block cost** on `AgentDojo` (`Table 10`).
- **External outcome feedback vs. oracle-free retry (`Appendix D.3`, `Table 11`)**: Headline `ClawArena` multi-attempt gains (`44.02% -> 82.08%`) include the benchmark's per-round pass/fail feedback across *all* compared methods. When **no external benchmark feedback** exists (`B = 3`), `FormalClaw` matches `Direct` / `Self-refine` within bootstrap CIs (`0.564` / `0.576` vs. `0.585` / `0.623` on `337`-round `ClawArena`; `0.447` / `0.446` vs. `0.455` / `0.448` `Direct` on `300`-task `ClawEval`)—delivering **early-stopping compute savings (`-30%` input tokens vs. `Self-refine`, `322k` vs. `460k`)** and **structural contract assurance**, not free domain knowledge. Furthermore, on safety tasks (`SCAM` `Appendix D.1`), retry repairs `0%–7.7%` of frozen failed first attempts; safety comes from **pre-execution contract guidance + precommit blocking**, not post-hoc retry.
- **Schema validity vs. planner competence (`CuisineWorld` `Appendix D.5`)**: Contracted handoffs eliminate protocol drift and simultaneous-station collisions (`47.4%–92.3%` schema-valid messages), but if underlying models cannot plan 60-step recipes or emit legal native actions, end-to-end dish completion remains low (`5.6%` vs. `4.2%` `NL`).

## Failure Modes

- **Task-text-only contract synthesis (`28.3%` omitted safety constraints)**: Asking an LLM formalizer to infer security rules solely from benign user task descriptions misses `13 / 46` `SCAM` constraints and lets `26.9%–54.5%` of accepted runs violate safety (`Table 12`). Always merge explicit platform/caller security invariants into $K$.
- **Local-only (`T1/T2`) checks on multi-agent secret propagation**: Checking each hop's arguments locally (`T2`) misses **`100%`** of cross-handoff taint/secret exfiltration across $d \ge 2$ agents (`AgentLeak`); elevate cross-handoff confidentiality to `T3-Adaptive` ($d \le 8$) or `T4-Global` ($d > 8$).
- **Fixed-horizon SMT unrolling on deep delegation chains**: Encoding `T3` dataflow with a static step bound silently becomes unsupported once delegation exceeds the horizon; use trace-adaptive `T3` or constant-semantics `T4`.
- **Sequential `DPO` on noisy `NL` or coarse `Python` retry pairs**: Training `>= 4B` models over multiple `DPO` stages on non-clause-specific retry transitions rewards incidental surface edits and collapses multiple-choice reasoning to **`0%` (`3.13%` overall)** by stage `r3`.

## Cross-References

- **Rules**:
  - [`../../rules/multi-agent-coordination.md`](../../rules/multi-agent-coordination.md) — `"DO: Use standardized message envelopes for cross-agent communication"`, `"DO: Attach Merkle-proven log receipts and three-valued claim checkers to inter-agent handoff messages before trusting claimed side effects"`, and `"DON'T: Delegate untrusted evidence reading to a weaker sub-agent without forwarding primary source records to the orchestrator or verifier"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Confine the LLM to bounded record extraction and authorize against a verified, frozen policy"` and `"DO: Measure each defense's benign cost on a matched benign arm, on the assembled stack"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Report formal verifier acceptance (Surface A) without syntactic specification binding (Surface B) and semantic specification fidelity (Surface C) checks"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"` and `"DO: Guide iterative repair with minimal counterexample witnesses and targeted boundary probing"`
- **Spec Templates**:
  - [`../../specs/adk-multi-agent-a2a.spec.md`](../../specs/adk-multi-agent-a2a.spec.md) — Obligation-tiered A2A contract-and-evidence handoffs and `T3`/`T4` cross-hop non-egress checks
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Two-phase `precommit` state-copy tool gating + `postoutput` obligation verification
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Clause-level verifier transition filtering for sequential `DPO` post-training
- **Related Skills**:
  - [`proof-carrying-agent-messages`](../proof-carrying-agent-messages/SKILL.md) — Cryptographic RFC 9162 Merkle-proven `T2` execution receipts and attenuating grant chains (`PCM`, `arXiv:2610.39109`)
  - [`auto-formalization-safety-guarantee`](../auto-formalization-safety-guarantee/SKILL.md) — Full `Dafny` API formalization and back-compilation when input-universal code proofs are required (`MAGS`, `arXiv:2609.19391`)
  - [`three-surface-verified-code-audit`](../three-surface-verified-code-audit/SKILL.md) — Auditing formal `T4` specs against vacuous postconditions (`arXiv:2611.05590`)
  - [`intent-ltl-mcp-orchestration`](../intent-ltl-mcp-orchestration/SKILL.md) — Role-grounded LTL + SMT precondition gating for cyber-physical `MCP` tool sequences (`SafeOrchestrate`, `arXiv:2611.09364`)
  - [`nlip-agent-message-envelope`](../nlip-agent-message-envelope/SKILL.md) — Transport-agnostic semantic envelopes for carrying `(K, M)` payloads (`arXiv:2609.04135`)
- **Research Briefs**:
  - [`../../research-briefs/cyphermas-multi-agent-routing-reliability-benchmark.md`](../../research-briefs/cyphermas-multi-agent-routing-reliability-benchmark.md) — Typed vs. free-text multi-agent message trade-offs across model scales (`arXiv:2611.33242`)
  - [`../../research-briefs/opal-repository-proof-optimization-and-semantic-contracts.md`](../../research-briefs/opal-repository-proof-optimization-and-semantic-contracts.md) — Why formal optimization requires pinned semantic-preservation contracts (`arXiv:2611.40707`)

## Sources

- Lou, H., Wu, X., Zhou, J., & Yang, Y. (2026). *FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol*. NeurIPS 2026 Workshop (*Who Verifies the Agents? Toward Reliable Agent Development*); `arXiv:2612.00411` (`src:2612-00411v1`). Code: `https://github.com/htlou/formalclaw`.
