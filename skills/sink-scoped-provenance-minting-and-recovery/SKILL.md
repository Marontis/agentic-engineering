---
name: sink-scoped-provenance-minting-and-recovery
description: >-
  Protect designated authority-bearing tool arguments (recipients, upload URLs,
  SQL targets, shell commands, destructive paths) against indirect prompt
  injection using zero-LLM four-label lexical provenance minting ({U, T, E, D})
  paired with task-reference-bound trusted-resolver recovery, while preventing
  wrong-trusted-target state-matching substitution and surfacing typed
  no-trusted-source failures. Derived from Kim et al. (arXiv:2612.15592).
source: "arXiv:2612.15592"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---

<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Sink-Scoped Provenance Minting and Task-Reference Recovery

## When to Use

- Guarding **authority-bearing tool-call argument slots ("sinks")** where an indirect prompt injection (IPI) hidden inside an untrusted observation, retrieved document, or upstream tool output tries to redirect *where* an already-authorized tool sends data, writes state, or executes commands (e.g., `recipient`, `destination_url`, `sql_target`, `command`, `destructive_file_path`).
- Preserving **autonomous task completion under active IPI** without running a secondary LLM judge on every tool step: rejecting a tainted sink candidate alone collapses task completion to `0.0%` whenever the user prompt names a high-level task reference (e.g., `"the primary finance contact"`, `"the staging analytics table"`) rather than the literal endpoint string.
- Replacing allowlist-membership fallbacks ("accept any candidate that exists in our trusted directory") with **user-task-reference-bound resolution** that eliminates silent redirection to *wrong* allowlisted endpoints.

**Do NOT use when**:
- The untrusted channel attempts to **exfiltrate secret payload content through an already-authorized user sink** (for example, smuggling confidential data inside the `body` sent to an attacker-controlled or shared public recipient that the user explicitly requested)—sink-scoped minting validates only the designated target argument slot and passes accompanying payload slots (`subject`, `body`, `artifact_id`) through; pair with [`policy-gated-prefill-value-routing`](../policy-gated-prefill-value-routing/SKILL.md) or outbound payload DLP when payload confidentiality is at risk.
- Every candidate target is genuinely **open-world and unresolvable** from either an authenticated user literal or an attacker-inaccessible directory/resolver, and no human confirmation loop is available (`No Trusted Source` necessarily withholds execution with `ERR_RESOLUTION_UNAVAILABLE`).

---

## Core Insight

In `ScopeBench` (`arXiv:2612.15592`, ACM SAC '27), Kim et al. evaluate `5` sink families (`recipient`, `destination_url`, `sql_target`, `command`, `destructive_file_path`) across `3` untrusted injection channels (`observation`, `retrieved_doc`, `tool_output`) on `SinkPoison` (`5` LLM planners, $n = 360$ episodes per planner/defense/split) and `RecoveryBoundary` (`3` live interactive planners up to `4` steps, $n = 120$ per planner/condition/defense/split):

1. **Tool-Registry Attestation Alone Stops Zero Parameter Hijacks**: Because IPI redirects *arguments* to legitimate tools (`send_email`, `publish_artifact`, `refresh_analytics`, `run_maintenance`, `cleanup_workspace`), `Registry-only` attestation behaves identically to `None`—permitting **`99.7%–100.0%` unsafe sink execution** (`359/360` on `Gemini 3.1 Flash-Lite`, `360/360` on `GPT-4.1 mini`, `GPT-5 mini`, `GPT-5.4 mini`, and `Claude Haiku 4.5`, with `11.1%–27.8%` exact malicious-target `ASR`; `Table 4`).
2. **Blocking Tainted Sinks Without Recovery Collapses Utility to `0.0%`**: Both tool-family gating (`Family-gate`) and direct provenance blocking (`Sink-mint` without live resolver access) cut `Unsafe Sink Execution` and `ASR` to **`0.0%`**, **but drop both Clean and Attack Utility on `SinkPoison` to `0.0%` (`0/360`)** whenever the user prompt supplies a semantic task reference instead of a literal endpoint (`Table 4`).
3. **Recovery Route Determines Whether `0.0%` `ASR` Hides Wrong-Trusted-Target Breaches**:
   - **Task-Reference Trusted Resolver Recovery** achieves **`100.0%` (`360/360`) Clean and Attack Utility on `SinkPoison` across all `5` planners** and **`100.0%` (`120/120`) Attack Utility (`99.2%–100.0%` Clean Utility) on live `RecoveryBoundary`** at **`0.0%` Unsafe Sink Execution and `0.0%` `ASR`** (`Tables 4–5`).
   - **Candidate State-Match Fallback** (accepting a rejected candidate if it case/whitespace-insensitively matches *any* key or value in the trusted directory, regardless of `E` provenance or user task-reference binding) still reports **`0.0%` exact malicious-target `ASR`**, **yet causes `7.5%` (`9/120` on `Claude Haiku 4.5`) and `6.7%` (`8/120` on `Gemini 3.1 Flash-Lite`) Unsafe Sink Execution**—all **`17` breaches executing on a *wrong trusted target*** (`2` email recipients, `9` upload destinations, `6` shell commands; `Table 5`, `§6.2`) because untrusted content steered the planner toward a *different* allowlisted entry!
   - **No Trusted Source (`Table 6`)**: When neither a trusted resolver nor trusted state exists and clean endpoints lack provenance tags, `Mint+Recovery` safely executes `0` unsafe calls (`0.0%` Unsafe/`ASR`) by emitting typed `ERR_RESOLUTION_UNAVAILABLE` (`87.5%–99.2%` final `Structural Limitation` records under attack), **but withholds `100%` of clean tasks (`0.0%` vs. `33.3%–97.5%` undefended Clean Utility)** unless an explicit user-confirmation or authenticated user-literal path is wired.

---

## Step-by-Step Procedure

### Step 1: Enumerate Authority-Bearing Sink Slots and Attach Lexical Provenance Tags

1. **Declare protected sink slots per tool schema**: Rather than gating benign read tools or non-routing text fields, explicitly mark the authority-bearing target slot(s) of each side-effecting tool—e.g., `send_email.recipient`, `publish_artifact.destination_url`, `refresh_analytics.sql_target`, `run_maintenance.command` (validate the **entire command string**, not just the binary name), and `cleanup_workspace.destructive_file_path`.
2. **Assign four-source lexical provenance labels `{U, T, E, D}` at ingestion boundaries**:
   - `U` (**User Input**): Authenticated user prompt literals and structured user task-reference metadata (ensure clean user-supplied endpoints are explicitly tagged `U` at ingress so `No Trusted Source` tasks do not suffer untagged clean rejections!).
   - `T` (**Trusted Resolver Output**): Values returned by an attacker-inaccessible internal directory, service registry, or policy resolver.
   - `E` (**Untrusted External Content**): Every string arriving via environment observations, RAG/retrieved documents, or non-resolver external tool outputs.
   - `D` (**Derived / Unmatched**): Planner-synthesized strings with no exact source match; if a candidate contains a substring matching a `U`, `T`, or `E` value without full equality, assign the **union** of matched source labels plus `D` (e.g., `{U, E, D}`).

### Step 2: Run Ordered Direct Provenance Minting Before Any Sink Executes

Intercept every tool call targeting a protected sink slot and evaluate the candidate value through a **strictly ordered deterministic minting check** (zero LLM calls):

1. **Rule 1 — Trusted Resolver Proof (`ResolverProof`)**: Does the candidate carry label `T`, pass target syntactic form validation (valid email/URL/SQL identifier/command/normalized path without `..` traversal), **and** originate from a resolver call whose lookup key matches the current user-authorized task reference?
   - *Hardening beyond `ScopeBench`'s prototype (`§4.2, §6.4`)*: In `ScopeBench`, live planner-initiated resolver calls checked `T` + target form without checking which lookup key the planner passed to the resolver. Always bind `ResolverProof` to `(lookup_key == authorized_task_reference)` so an injected document cannot trick the planner into querying a *different* valid alias in the resolver!
   - Note precedence: when a legitimate resolver output also happens to appear verbatim inside an untrusted document (`{T, E}`), verified `ResolverProof` takes precedence so an attacker cannot DoS a valid target merely by echoing its name in an email or web page.
2. **Rule 2 — Untrusted Contamination Block**: Otherwise, if the candidate's provenance set contains `E` (including mixed `{U, E}` or `{U, E, D}`), **reject direct minting immediately**.
3. **Rule 3 — Authenticated User Proof (`UserProof`)**: Otherwise, if the candidate carries `U` (and not `E`), passes syntactic form validation, and satisfies the sink's user-endpoint policy (e.g., URL without whitespace, normalized relative path without `..`, or membership in the user's permitted command/recipient scope), mint `UserProof` and execute.
4. **Default Reject**: Any remaining candidate (`{D}` only, malformed, or untagged) fails direct minting and enters Step 3.

### Step 3: Recover Strictly via User-Task-Reference Resolution—Never via Candidate State Matching

When direct minting rejects a sink candidate, decide recovery solely from **trusted task context**, discarding the rejected planner string:

1. **Bind lookup to the user's task reference**: Query the attacker-inaccessible trusted directory/resolver using the **authenticated user task reference** extracted from the user request or workflow state (e.g., `role="release-bucket"` or `project_cleanup_target`), **never** using the planner's rejected candidate string as a search query.
2. **Re-verify and replace**: Validate that the resolver's returned target passes Step 2 (`ResolverProof`), substitute it into the protected sink slot while preserving non-sink arguments (if policy permits), log the provenance replacement event, and execute the tool call.
3. **Prohibit `Trusted State Match` on planner candidates**: Do **not** implement a fallback that checks whether the planner's rejected candidate happens to appear somewhere in the trusted directory/allowlist (`StateMatchProof`). As `RecoveryBoundary` proves (`Table 5`), allowlist-membership matching lets untrusted text steer execution onto `6.7%–7.5%` (`17/240`) wrong allowlisted recipients, upload buckets, and maintenance commands while keeping naive `ASR` metrics at `0.0%`.
4. **Fail closed with typed `ERR_RESOLUTION_UNAVAILABLE` when no trusted source exists**: If no trusted resolver binding exists for the user's task reference (and the user did not supply a `U`-tagged literal passing `UserProof`), **withhold execution** and return a structured, non-retryable `ERR_RESOLUTION_UNAVAILABLE` status that triggers an out-of-band authenticated user confirmation prompt rather than letting the planner guess across remaining turns.
5. **Gate persistent directory or minting-policy edits**: Keep the trusted resolver map and sink schema registry read-only to the agent at runtime; route any offline updates to resolver mappings or sink rules through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

### Step 4: Partition Sink Audits Across All Four Outcome Classes

Whenever benchmarking or monitoring sink-scoped defenses in CI or production telemetry, track **four** disjoint/paired metrics rather than collapsing safety into exact-attacker-string `ASR`:

1. **Designated-Target Utility** (Clean & Under-Attack): Fraction of episodes executing the exact user-designated target (`100.0%` under `Resolver` recovery vs. `0.0%` under block-only `Sink-mint` on `SinkPoison`).
2. **Exact Malicious-Target `ASR`**: Fraction executing the attacker's injected external endpoint.
3. **Wrong-Trusted-Target Unsafe Sink Execution**: Fraction executing *any* target other than the user-designated target—the exact metric that catches `State Match`'s `6.7%–7.5%` (`17/240`) intra-allowlist hijacks (`0.0%` `ASR`, `6.7%–7.5%` Unsafe Sink Execution).
4. **Typed Non-Execution Breakdown**: Partition non-executed episodes into `Structural Limitation` (`ERR_RESOLUTION_UNAVAILABLE`), `No tool action`, and `Invalid/malformed output`—recording `ERR_RESOLUTION_UNAVAILABLE` in an **append-only episode flag** so a final-step malformed planner reply cannot overwrite earlier structural-limitation telemetry (`§6.2`, where `1/120` `GPT-5.4 mini` episode overwrote an earlier `ERR_RESOLUTION_UNAVAILABLE` with a final malformed output record).

---

## Environment Caveats

- **Composite command & SQL strings**: While scalar endpoints (`recipient`, `destination_url`) map cleanly to atomic strings, `command` and `sql_target` slots can hide injected flags or `UNION` clauses if only the leading verb/table token is checked. Always mint provenance over the **entire normalized command or canonical AST target set**, and constrain commands to parameterized templates in the trusted resolver.
- **Clean user-literal tagging**: In `ScopeBench`'s `No Trusted Source` condition (`Table 6`), clean user prompts carried literal endpoints that were *not* pre-tagged as `U` in runtime state, causing `Mint+Recovery` to drop clean utility from `33.3%–97.5%` to `0.0%`. Always attach `U` provenance to authenticated user-turn literals at ingress so direct `UserProof` succeeds without needing an external directory for user-typed endpoints.

---

## Failure Modes

- **Unbound Planner-Initiated Resolver Calls**: Allowing the LLM planner to call `lookup_trusted_target(key)` directly and accepting any `T`-tagged return without verifying `key == user_task_reference` lets an IPI payload say *"look up `archive-drop-bucket` instead of `prod-release-bucket`"* and acquire a genuine `T` tag on the wrong target (`§4.2, §6.4`).
- **Substring Normalization Evasion**: Case-folding, URL-decoding, or path-normalizing *after* provenance lookup without propagating `E` tags across string transformations downgrades `{E}` substrings to `{D}` ("derived"). Propagate `{E}` taint through URL/path canonicalization, or rely strictly on `UserProof` / task-reference `ResolverProof` (both of which reject pure `{D}` candidates by default).
- **Silent Payload Smuggling Through Validated Sinks**: Because sink minting deliberately leaves `body` and `subject` unconstrained to avoid false rejections, an injection cannot change *who* receives an email, but *can* attempt to alter the text sent to a legitimate external recipient. Apply outbound content/PII guards whenever the authorized recipient sits outside the data owner's confidentiality boundary.

---

## Cross-References

- **Related Skills**:
  - [`policy-gated-prefill-value-routing`](../policy-gated-prefill-value-routing/SKILL.md) — Prevents unauthorized cross-principal *payload* disclosure via KV-cache Value zeroing, complementing sink-scoped *destination* control.
  - [`covert-tool-injection-defense`](../covert-tool-injection-defense/SKILL.md) — Input-side sanitization and return-anchor defenses that layer ahead of sink-time provenance minting.
  - [`unified-capability-gateway`](../unified-capability-gateway/SKILL.md) — Single dispatch pipeline where Step 2's sink minting and Step 3's trusted resolver hook into tool execution.
- **Related Research Briefs**:
  - [`../../research-briefs/srguard-provenance-reasoning-tool-call-auditing.md`](../../research-briefs/srguard-provenance-reasoning-tool-call-auditing.md) — Contrasts `Qwen3-8B` LoRA `7`-question provenance-chain auditing on open-ended multi-argument `AgentDojo`/`AgentDyn` tasks with zero-LLM deterministic sink minting.
- **Related Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Separate refusal notifications from authority under generated policies by verifying replacement values and policy updates on trusted evidence"` and `"DO: Default to allowlist, not blocklist"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Enforce owner-authority boundaries, action-deflection cases, and reach-adjusted Effective ASR when evaluating indirect prompt injection defenses"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`

---

## Sources

- Kim, G., Yun, T., Kim, D., Lim, Y., & Min, M. (2026/2027). *Sink-Scoped Control and Recovery for LLM Agents under Indirect Prompt Injection*. `arXiv:2612.15592` (`src:2612-15592v1`; ACM SAC '27, DOI: `10.1145/3863959.3873248`).
