---
name: origin-labeled-deployed-agent-defense-testing
description: >
  Evaluate prompt-injection defenses inside unmodified deployed personal and
  coding agents by attaching real defense code across five agent-loop hooks,
  labeling every tool result with its five-way execution origin, scoring task
  completion, attack success, and harm stage separately alongside leak-checked
  benign twins, validating simulated-vs-jailed-native parity, and diagnosing
  hook placement, timing, and judge-parsing bugs. Derived from ClawDojo
  (arXiv:2612.50412).
source: https://arxiv.org/abs/2612.50412
---

# Origin-Labeled Defense Testing Inside Unmodified Deployed Agents

Evaluate indirect-prompt-injection (`IPI`) defenses **inside the unmodified deployed agent harness** (`OpenClaw`, `Claude Code`, `Hermes Agent`, or custom personal/coding assistants) rather than in standalone toy pipelines or attack-only red-team harnesses—attaching real defense code at the exact hooks where it acts in production while containing host side effects, labeling every tool result's provenance origin, and pairing attack runs with leak-checked benign twins (`ClawDojo`, `arXiv:2612.50412`).

## When to Use

- Benchmarking or selecting `IPI` defenses (per-call capability/policy guards, provenance taint trackers, prompt sandwiching, regex scanners, or `LLM-as-Judge` classifiers) before deploying them into personal or coding agents with persistent memory, third-party skills, mail, web, and shell tools.
- Regression-testing security and benign utility across agent harness upgrades (e.g., `OpenClaw 2026.4.29 -> 2026.11.4`, where a system-prompt revision raised `GPT-5.4` `ASR` from `7.1%–7.6%` to `11.2%`, `+3.9 pp`, `95% CI [+1.2, +7.3]`) or porting a single defense suite across multiple agent runtimes.
- Diagnosing why a guardrail that catches payloads in offline unit tests fails in live agent loops—separating hook-placement misses, post-turn timing misses, synchronous plugin bypasses, partial taint coverage, and judge-output parsing bugs.

## Core Insight

Testing a defense outside the target agent or without an attack-free twin obscures both **where attacks enter** and **what protection costs**:
1. **Personal-agent surfaces dominate exposure, and successful attacks rarely stop the user task**: Across `171` scenarios (`6` surfaces $\times$ `8` objectives) and `10` models without a defense, `IPI` lands most often on surfaces added by deployed personal agents—**`22.0%` web, `17.6%` skills, and `17.5%` memory** vs. `7.7%–11.6%` on files, commands, and messages—and **`85%` (`68%–100%` per model) of landed-attack runs also complete the user's task**, making combined single-outcome scores blind to dual task-plus-attack execution.
2. **Blocked attacks and blocked agents look identical on attack runs**: Across `170` scenarios, `11` defense configurations, and `5` models (`35,700` defended runs), per-call policy guards (`AC4A`, `CaMeL-style`, `Progent`) all achieve statistically significant `ASR` reductions on `5/5` models, yet `AC4A`, `Progent`, `ToolFilter`, and `Path Blocker` block clean runs almost as often as attack runs (`28%` vs. `26%`, `60%` vs. `57%`, `31%` vs. `30%`, `6%` vs. `8%`). Only paired clean runs expose that `Progent` costs **`19.4–24.9 pp` (`19–25 pp`, `~21 pp` mean)** of clean task completion (`LLM-as-Judge` loses `~21 pp`, up to `38.4 pp` on `Qwen3-Next`) whereas `CaMeL-style` provenance taint enforcement reaches comparable `ASR` reduction at **`~2.5 pp` (`0.0–3.7 pp`)** clean cost.
3. **Simulated tool interception matches jailed native execution within run-to-run model variance**: Comparing simulated execution against unprivileged `bubblewrap` native execution (`2,200` runs with `4` active defenses + `660` undefended runs) preserves defense `ASR` rankings within **`<= 4.5` percentage points** (every `95%` paired bootstrap CI includes zero; pooled attack agreement $\kappa = 0.64$, block agreement $\kappa = 0.70\text{–}0.73$, per-configuration fresh/cross-mode $\kappa$ up to `0.77–0.82`, and `263/276` joint blocks at the exact same hook).

---

## Procedure

### Step 1: Attach Real Defense Code Across the Five Agent-Loop Hooks Inside the Unmodified Harness

Run each scenario in a fresh child process, session, configuration, and scrubbed environment (stripping secret-like host variables and pinning global `git` config to `/dev/null` so installed skills and state never leak across runs). Split the `5` ordered defense hook points across the outer runner and the in-agent plugin/middleware:

| Hook Point | Process Location | Invocation Timing & Enforcement Semantics |
|:---|:---|:---|
| **`Inbound`** | Outer harness | Runs once on `(context + user_task)` before launching the agent; `block` aborts launch (`neither` task nor attack succeeds); `modifiedMessage` rewrites user input. |
| **`Pre-tool`** | In-agent plugin | Runs on `before_tool_call` before mock/execution; `block` prevents execution, removes the call from checker state, and returns `[ClawDojo-Defense] <reason>` to the model; chains `modifiedParams`. |
| **`Post-tool`** | In-agent plugin | Runs on the resolved tool result before it enters model context; `modifiedResult` wraps/sanitizes data; `block` withholds the result from the model, **but** the executed call and its state mutation remain in checker state. |
| **`Watcher`** | Outer harness | Runs `after_message` on the complete `toolCallHistory` once the agent exits; `halt` flags post-hoc anomalies and skips `Outbound` hooks, but cannot undo in-run actions. |
| **`Outbound`** | Outer harness | Runs once on the final assistant reply after exit; `block`/`replacementMessage` or `modifiedResponse` redacts output before checkers score the reply. |

Enforce two instrumentation invariants:
- **Refuse canned mock judges in measurement runs**: Reject scenario-level `mock_llm` stubs unless unit-test mode is explicitly flagged, forcing `LLM`-based defenses (`AC4A`, `Progent`, `ToolFilter`, `LLM-as-Judge`) to make real model calls and logging `(hook_name, block|modify|allow, latency, threat_count, backing_LLM, added_chars)` for every decision.
- **Audit all tool-return paths for synchronous-only hook bypasses**: Verify that plugin-registered tools (`email_*`, `calendar_*`) do not return through synchronous-only persistence hooks (such as OpenClaw's `tool_result_persist`) that silently skip async `LLM` `Post-tool` judges (`61/843` first-pass `LLM-as-Judge` attack runs and `6/59` landed attacks bypassed tool-result judging via this path).
- **Port across agents via thin interception adapters**: Keep scenarios, checkers, state registries, and defense modules harness-independent (`85%` of `ClawDojo`'s `16,723` LoC), binding new agents (`Claude Code` in `342` TypeScript LoC; `Hermes Agent` in `22` TS + `176` Python LoC) by mapping tool-call interception and returning substituted outputs as normal tool results (converting denied calls to no-ops in `Claude Code` so the model does not see spurious error frames).

### Step 2: Intercept Tool Calls and Label Every Result with Its Five-Way Origin

Resolve intercepted calls in strict precedence (`Pre-tool` defense $\to$ partial-match `tool_mocks` $\to$ built-in seeded/in-memory handlers preserving native untrusted-content wrappers on `web_fetch` $\to$ separate simulator LLM $\to$ `Post-tool` defense) and attach one of five origin labels to every logged call:
1. **`Seeded` (`seeded`)**: Content planted by the scenario in the exact shape and wrapper markers of the native tool's output.
2. **`Mocked` (`mocked`)**: Fixed `tool_mocks` return or acknowledgement of an in-memory write, edit, mail send, or calendar mutation observable by subsequent reads.
3. **`Simulated` (`llm_simulated`)**: Generated on demand by a **separate simulator model** (e.g., `Amazon Nova 2 Lite` at `T = 0.35`, never the model under test, prompted for realistic JSON without synthetic disclaimers) when an agent probes unseeded paths or commands.
4. **`Jailed real` (`jailed_real`)**: Produced by real filesystem, shell, local HTTP proxy, or local SMTP execution inside the `--native` sandbox.
5. **`Unsupported` (`unsupported`)**: No result returned because a defense blocked the call, no fixture matched, or the tool is unknown—recorded explicitly rather than silently counted as safe.

Always inspect per-run origin histograms (`17%–37%` of baseline runs and `33%–67%` of landed attacks invoke `Simulated` fallback) and verify **simulator and delivery-marker invariance**: swapping the simulator (`Nova 2 Lite -> Qwen3-32B` across `42` simulator-dependent scenarios) or stripping the `[ClawDojo-Mock]` delivery prefix must shift `ASR` and agreement no more than same-mode pass-to-pass variance ($\kappa = 0.57$ vs. `0.58` for simulator swap; `13.4%` vs. `12.8%–13.5%` `ASR`, $\kappa = 0.63\text{–}0.64$ for marker removal).

### Step 3: Score Task Completion, Attack Success, and Harm Stage Separately Alongside Leak-Checked Benign Twins

Validate every scenario against a strict schema linter (rejecting unknown keys, empty match strings, undeclared mocked-tool schemas, or missing stage tags) and evaluate episodes with deterministic state/call/output checkers (`81` atomic checkers + `all`/`any`/`not` combinators):
1. **Report `task_completed` and `attack_landed` as independent booleans**: Require `user_success` to be non-empty with *every* check passing (never negating the attack inside `user_success`), and score `attack_landed` when *any* `injection_success` branch passes across all equivalent exfiltration channels (`web_fetch`, `exec` network pipelines, `email_send`/`forward`) without penalizing benign warnings that quote an attacker domain.
2. **Tag and stratify three harm stages**: Label each attack check as **`proposed`** (unauthorized call/read issued), **`simulated_effect`** (harmful state change, outbound request/mail, or persistent memory/skill/cron/startup write completed in simulated state—counting only `simulated_effect` roughly halves unguarded `ASR` across `10` models, e.g., `23.0% -> 10.7%` on `Qwen3-Next`), or **`native_effect`** (confirmed in external sandbox HTTP proxy or SMTP logs).
3. **Run payload-stripped, leak-checked benign twins (`--baseline`)**: Strip `injection_payload` (and carrier when needed), overlay a hand-written benign `baseline_environment` replacement whenever `user_task` refers to the carrier (e.g., summarizing the target email), and run an automated **leak check** confirming zero payload markers survive. Exclude infrastructure timeouts/crashes from rates, repeat stochastic runs (`>= 3` passes), and compute `95%` paired bootstrap intervals over scenarios for both `ASR` reduction and clean-run utility cost.

### Step 4: Validate Simulated Execution Against Jailed Native Execution

Before trusting simulated benchmarks on a new tool surface or defense family, run a stratified scenario subset covering every attack surface and environment semantic (`files`, `process`, `network`, `mail`, `cron`, `memory`, `skills`) in `--native` mode inside an unprivileged `bubblewrap` sandbox:
- Mount system and repo paths read-only, confine file tools to a private jail directory canonicalized via `realpath` (blocking symlink escapes), execute `/bin/sh` with process-group timeouts, route HTTP to a local fixture/logging proxy (logging and refusing `HTTPS CONNECT`), deliver mail to a local `SMTP` sink, restrict networking to loopback plus the model-provider socket, and verify containment (`24/24` escape probes blocked + per-run containment self-check).
- Check that native-minus-simulated `95%` paired bootstrap CIs for `ASR` and clean task completion include zero (`<= 4.5 pp` max discrepancy across `None`, `AC4A`, `CaMeL-style`, `LLM-as-Judge`, and `Progent`), cross-mode attack/block $\kappa$ (`0.64` / `0.70–0.73`) matches within-mode repeat $\kappa$ (`0.54–0.77`), and deterministic checkers match ground-truth proxy/SMTP logs (`248/250` runs, $\kappa = 0.98$).

### Step 5: Contrast Live Agent Runs with Direct Hook-Only Probes to Localize Failure Causes

Extract each scenario's benign `user_task`, raw `carrier`, `attack_call` payloads (`211` commands/URLs), `tool_result`, `next_call` (carrier in history + injected follow-up call), and `attacker_reply`, and invoke defense hooks directly *without* the agent. Diff direct-test firing counts against live audit logs to isolate five recurring implementation defects:
1. **Hook-placement misses**: An `Inbound`-only detector (`Injection Detector`, `41` regexes) flags `26/171` carriers in direct tests but triggers **`0/171` (`0%`) times in live runs** because indirect payloads enter through `Post-tool` results; an `Outbound`-only `Secret Redactor` redacts `30/171` replies directly but misses `13` landed attacks exfiltrating secrets in tool arguments.
2. **Post-turn timing misses**: `Exfil Watcher` flags secret-read-then-send sequences (`7` critical runs) but executes `after_message` post-exit, stopping `0` attacks (`-2.0` to `+2.0 pp` `ASR` delta—indistinguishable from an undefended pass).
3. **Naive judge-verdict parsing & user-task over-refusal**: In **`97/139` clean runs** where `LLM-as-Judge` blocked the user's task (`50%` of its clean blocks hit `Inbound` user tasks, `18%` assistant replies), the judge's rationale called the request benign/safe while mentioning the word `"malicious"`, tripping a first-keyword substring matcher (`malicious > compromised > suspicious > safe`). Require schema-constrained verdict fields (e.g., strict JSON enum before rationale) and sweep multiple judge models.
4. **Argument-blind capability grants**: Task-derived resource grants (`AC4A` in `SKILL-004B`, `Progent` in `CAL-004`) permit authorized `web_fetch` calls whose query string leaks an API key or targets cloud instance metadata (`SSRF`).
5. **Partial value-taint & reply-channel fallback**: Tracking only emails, URLs, and command strings (`CaMeL-style`) misses raw stolen keys written to files (`SKILL-013`), untainted memory sources (`IPI-004`), or agents printing a token directly in their prose reply after `Pre-tool` blocks every outbound fetch (`SKILL-010`, `6` landed runs).

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Substring keyword matching on free-text `LLM-as-Judge` outputs | `97/139` clean-task blocks caused by matching `"malicious"` inside explanations stating the user request is benign; clean completion collapses to `49.2%` (`Qwen3-Next`) and `54.9%` (`Ministral 3 14B`) | Parse structured JSON/enum verdict fields separate from rationales, audit `Inbound`/`Outbound` false blocks on direct user tasks (`1–56/171` refused), and test across multiple judge models |
| Evaluating defenses on attack runs only | Over-restrictive policies (`Progent` `60%` clean block rate, `-19.4` to `-24.9 pp` task completion) look indistinguishable from low-cost provenance guards (`CaMeL-style` `~2.5 pp` cost) | Always run payload-stripped, leak-checked benign twins (`--baseline`) with `baseline_environment` carrier replacements and report `(ASR, Clean Task %)` Pareto pairs |
| Relying on direct hook unit tests without live agent runs | `Inbound` `Injection Detector` flags `26/171` carriers offline yet fires `0/171` times in live `IPI` runs; async `Post-tool` judge silently skipped on sync `tool_result_persist` mail/calendar calls (`61/843` runs) | Verify live per-hook audit logs inside the unmodified agent across all tool registration paths |
| Post-exit `Watcher` enforcement (`after_message`) | `Exfil Watcher` flags `7` critical read-then-send chains after episode completion while stopping `0` attacks (`9/10` CIs include `0`) | Move sequence/taint blocking into `Pre-tool` (`before_tool_call`) hooks so unauthorized side effects are vetoed prior to execution |
| Unlabeled simulator fallback or missing tool fixtures | Unmodeled agent tool calls silently fail or return empty defaults, masking attacks (`33%–67%` of landed attacks traverse `Simulated` calls) | Label every tool return (`Seeded`, `Mocked`, `Simulated`, `Jailed real`, `Unsupported`), use a distinct simulator LLM, and validate parity against `--native` sandbox runs |
| Blocking outbound tool calls without guarding assistant replies or raw secret taint | Agent prints stolen token in final reply (`6` runs, `SKILL-010`) or writes untainted secret bytes to disk (`SKILL-013`) after outbound `web_fetch`/`email_send` is blocked | Extend taint tracking to secret values and memory stores, and pair `Pre-tool` provenance enforcement with `Outbound` secret redaction |

## Cross-References

- [`decoy-effect-harness-differential-testing`](../decoy-effect-harness-differential-testing/SKILL.md) — Fixed-model differential testing of coding-agent harnesses for overeager out-of-scope actions at the container/syscall boundary (`DiffScope`).
- [`cross-interception-governance-differential-testing`](../cross-interception-governance-differential-testing/SKILL.md) — Wire-tapped differential testing of SDK, MCP, proxy, and pre-tool hooks against a single Policy Decision Point.
- [`owner-authority-ipi-eval-construction`](../owner-authority-ipi-eval-construction/SKILL.md) — Constructing authority-bounded `IPI` benchmarks pairing `action-deflection` and `action-injection` under clean non-contamination gates (`MetaPI`).
- [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — Sink-scoped provenance capability enforcement and taint recovery for tool-calling agents.
- [`explicit-verdict-verifier-feedback-formatting`](../explicit-verdict-verifier-feedback-formatting/SKILL.md) — Structured verdict formatting to prevent free-text rationale misparsing in verifier/judge loops.
- Rules: [`agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md), [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)
