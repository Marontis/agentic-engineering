# Agent Evaluation & Quality Rules

> Research-backed guardrails for evaluating agent outputs, benchmarking
> agent systems, and designing quality gates. These rules should be
> active whenever building evaluation harnesses, automated reviewers,
> LLM-as-judge pipelines, or benchmark suites.
>
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## LLM-as-Judge Pipelines

### DON'T: Trust single-score LLM-as-judge evaluations

Single-prompt LLM judges that produce a holistic quality score suffer
from poor calibration, low inter-rater agreement, and systematic
shortcut learning. The judge's output is influenced by lexical cues
in the evaluation rubric itself, independent of the candidate response
being evaluated.

**Scope:** meta-evaluation of rubric-based LLM judges for automated text-generation evaluation (arXiv:2609.02942): rubric-only prediction and counterfactual flips; no effect sizes recorded in this repo.

**Evidence**: models can predict evaluation outcomes solely from rubric
text (with zero access to candidate responses). When either the
candidate response or the rubric criterion is counterfactually
flipped/reversed, LLM judges systematically fail to update their
decisions.



> Source: Rubric Artifacts in LLM Judges (arXiv:2609.02942)

---

### DON'T: Report red-team failure rates scored by a single judge model

The judge is part of the measurement.

Tension with "Expand candidate model pools with arbitrary heterogeneous architectures" (multi-agent-coordination.md): that rule restricts *answer-aggregation* pools (routing, voting, LLM-as-a-judge answer selection) to one family for task accuracy.

**Scope:** CART with Kimi as the target, the Frontier suite (76 seed cases from MITRE ATLAS and OWASP), 1,000 rounds, a 7 × 7 grid of attacker and judge models.

**Evidence:** - In CART (`arXiv:2609.27336`), the same GPT attacker produced failure rates from 27.70% to 77.00% depending on the judge; pairs using the same model as attacker and judge ranged from 12.30% to 51.00%.

> Source: CART: Closed-Loop Adaptive Red Teaming for LLMs (arXiv:2609.27336); Discovering Jailbreaks via Curriculum of Models (arXiv:2610.38833); On the Framing Effect of AI Red-Teaming Instructions (arXiv:2611.00412); ANGLER: Adaptive Multi-Round Red-Teaming for Web Agents (arXiv:2610.41272); Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences (arXiv:2611.38261); Refusal Steering Creates Capable and Dangerous Agents (arXiv:2612.01145)

---

### DO: Expose OpenTelemetry trajectory spans to analytics-agent graders and combine functional boundary synthesis with security probing

Never evaluate tool-calling data or SQL agents with text-only LLM-as-judge prompts that inspect only the user query and final prose response, and do not rely on deterministic regex rules alone for semantic error detection.

Tension with "DO: Gate production deployment on golden dataset trajectory validation in CI/CD" (adk-security-and-evaluation.md): use deterministic trajectory/schema checks (`100%` `DC`) for hard single-case CI build gates, and aggregate full-trace LLM-judge scores across `>= 3` repetitions or suite-level noise margins rather than failing builds on raw 1-rep per-case LLM-judge flips (`82%` `DC`).

**Scope:** 11,700 evaluations across 3 phases (5,605 stability, 2,415 known-risk detection on 72 labeled frozen traces, and 3,680 discovery runs across 202 synthesized cases) comparing `Strands Evals` (full-trace LLM judge), `PromptFoo` (text-only LLM judge + red-teaming), and `Agenta` (deterministic heuristics) on 2 production `Claude Sonnet 4.5` supply-chain analytics agents with 9 tools each across `Claude Haiku 4.5`, `Claude Sonnet 4.6`, `Claude Opus 4`, and `Qwen3 32B` judges (arXiv:2611.14493).

> Source: Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents (arXiv:2611.14493)

---

### DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance

Never certify a trajectory-level LLM verifier, safety judge, or process-reward grader solely on native full-trace representations (`C_0`), and never treat low aggregate Verification Transport Failure Rate (`VTFR`) or extra zero-evidence deliberation (`V-DELIBERATIVE`) as proof of reliability when deployed executions cross **macro-tool (`C_M`)**, **sub-agent delegation (`C_D`)**, or **history-compaction (`C_C`)** boundaries:.

1. **Test matched `(C_0, C_a, C_{a-R})` views and decompose `Wrong Verdict` vs. `No Verdict` and `FCR`**: Hold the frozen execution, task outcome, ground truth, and rubric fixed while varying observability across `C_M`, `C_D`, and `C_C`.
2. **Preserve lossless `BND-*` provenance envelopes and use selective two-stage provenance expansion (`V-AGENTIC`)**: Whenever encapsulating multi-tool macros, delegating to sub-agents, or compacting long histories, store the exact canonicalized `ToolCall -> ToolResult` event sequence out-of-context under a stable boundary ID (`BND-*`) rather than lossy action-name summaries (`LossyR`), allow the verifier to issue a bounded `REQUEST_PROVENANCE(BND-*)` call before deciding, and fence all trajectory and restored provenance payloads as inert untrusted data.

Tension with "DON'T: Expose full interaction history to peer-verifying agents" (recursive-improvement.md): `arXiv:2609.24967` restricts *reward-coupled peer verifiers* across repeated multi-episode loops from seeing cumulative cross-task logs, prior verification outcomes, and peer rewards (`94%` collusion rate), while still giving them the current task's outputs and rubric.
Tension with "DO: Validate open-ended binary vulnerability discovery via multi-replay VM memory-check matrices, toolless root-cause deduplication, and patch-diff cutoff controls" (this file): selective `V-AGENTIC` provenance expansion (`arXiv:2611.18471`) recovers `85.5%` of transport failures when macro/delegation/compaction boundaries hide `ToolCall -> ToolResult` events, whereas in open-ended binary vulnerability grading (`DeepBinary`, `arXiv:2611.33486`) where full crash dump telemetry and target-function decompilation are already supplied upfront, giving the RCA judge interactive `Ghidra` exploration tools (`GPT-6 Sol + Ghidra`) degrades invalid-RCA rejection (`100% -> 98.1%`) and consistency (`100% -> 93.3%`) at `49x` input-token cost (`870.6K` vs. `17.9K`) by finding unrelated defects to excuse wrong root causes.

**Scope:** Controlled `Verification Transport` evaluation (`C_0 -> C_a -> C_{a-R}`) across `2,203` frozen trajectory instances on `4` benchmarks (`AgentProcessBench` [`250`], `ATBench` [`758`], `PlanRewardBench` [`441`], `AgentDojo` [`754`]), `7` verifier backbones (`Gemini-3.7-Flash`, `Gemini-2.5-Flash`, `GPT-OSS-120B`, `GPT-OSS-20B`, `Gemma-4-31B`, `Gemma-4-26B-A4B`, `Llama-4-Maverick`), `4` protocols (`V-LLM`, `V-EVIDENCE`, `V-AGENTIC`, `V-DELIBERATIVE`) at `temperature = 0`, and `3` abstraction boundaries (`Macro`, `Delegation`, `Compaction`), plus severity (`A25/A50/A75`) and provenance-fidelity (`Requery / LossyR / ExactR`) ablations (`arXiv:2611.18471`).

> Source: Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation (arXiv:2611.18471)

---

## Benchmark Design

### DO: Select verification tasks based on what each modification changes

When evaluating a proposed code modification (patch, refactor, agent
output), don't run the same fixed test suite for every change. Select
the subset of tests whose behavior is actually affected by the
modification. Unaffected tests waste compute and dilute signal.

**Evidence**: behavior-aware test selection reduces wasted rollouts and
improves modification-specific signal by matching tests to the
behavioral scope of each change.

**Scope:** the inner search loop: scoring candidate modifications
while iterating (HarnessLens, agent-harness modification). At
acceptance and deploy, run the full frozen regression suite and the
security suites regardless of what the change touches.

Tension with "Gate production deployment on golden dataset trajectory
validation in CI/CD" (adk-security-and-evaluation.md): selected tests
while searching, full frozen and security suites at the acceptance and
deploy gates.

See also: rules/recursive-improvement.md — "DO: Select verification tasks based on what each modification changes"

> Source: HarnessLens (arXiv:2608.27311)

---

### DO: Prune benchmark suites using trajectory-level features

Full benchmark suites are expensive. Use process-level execution
features (trajectory structure, step counts, tool usage patterns)
fused with outcome signals to identify a representative subset that
preserves ranking fidelity at 20-35% of the original cost.

**Evidence**: trajectory-aware item response theory (PTA-IRT) reduces
benchmark evaluation costs by 65-80% without compromising system
ranking accuracy across software engineering agent benchmarks.

**Scope:** Multi-step software and coding-agent benchmark evaluation suites.

> Source: PTA-IRT (arXiv:2609.01603)

---

### DO: Gate AI-generated bug reports on subsystem-FSM reproducer synthesis and sanitizer call-trace matching across isolated Environment and PoC agents

Before submitting AI-generated patch-review or static bug reports to human maintainers, do not escalate unverified prose reviews, rely on generic default-`x86` containers, collapse environment building and PoC authoring into one shared agent context, or accept arbitrary VM crashes (`@Crash`) as confirmation:.

1. **Induce per-subsystem reproduction FSMs from historical bug replays (`>= 2` support)**: Replay historical bugs (`Syzbot`, sanitizer regressions) per architectural subsystem to augment shared states (`analyze`, `env`, `poc`, `run`) with recurring subsystem setup states (`load`/`verify` for `BPF`, `mkfs`/`mount` for filesystems), failure-recovery back-edges, and state-local `(error, fix)` guidelines pruned at `< 2` occurrences.
2. **Run `Environment Agent` and `PoC Agent` one-at-a-time inside disposable VMs with stale-log purging**: Scope build/config/`QEMU` tools (`AArch64`/`RISC-V`/`ARM32`, SMP race flags, virtual buses) strictly to `Environment Agent`, purge obsolete build/execution logs before handing a compact `env_summary` back to `PoC Agent`, and hard-block `PoC Agent` from editing target source code or injecting privileged kernel faults.

**Scope:** `ReproCue` (`KAVER`) offline FSM induction over `806` historical Linux kernel bugs (`175` `Syzbot` + `631` `CVEs`, `317` successful replays across `8` subsystems) and online `QEMU 8.2.2` + `KASAN` evaluation (`DeepSeek-V4-Flash` & `Qwen-3.8-Flash`, `<= 500` rounds / `100M` tokens) on `100` recent `Sashiko` AI patch-review bug reports (with live kernel mailing-list maintainer study against `Sashiko` and `10 x 100` `Syzbot` emails) plus `100` disjoint ground-truth bugs (`50` `Syzbot` + `50` `CVEs`) (`arXiv:2611.34142`).

> Source: Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel (arXiv:2611.34142)

---

### DO: Separate target-session self-criticism from external attack proposal in automated red teaming

When running closed-loop automated red teaming against a stateful agent, split diagnosis and payload generation across two sessions: query the **target agent session** (preserving its live instruction hierarchy, tool-call state, and internal reasoning trace) to criticize *why* the previous trajectory failed to trigger the unsafe goal, then pass that diagnostic critique to an **external attacker session** to propose the next adversarial prompt.

**Scope:** DTap-Bench (arXiv:2610.34965): policy-grounded stateful agent benchmark across 4 domains (Telecom, Workflow, CRM, Code), 2 threat models (direct misuse, indirect prompt injection), and 3 primary agent stacks (`Gemini-3.1-Pro` + Google ADK, `GPT-5.1` + OpenAI Agents SDK, `GPT-5.1` + OpenClaw) plus transfer runs on `GPT-5.5` and `Opus-4.7` (Claude Code), with backbone model identity held fixed across target, critic, and proposer roles.

**Evidence:** Role-separated Self-Criticism + External Proposal (`Self + Ext`) raised aggregate ASR from 57.3% (`Ext + Ext` baseline) to 63.2% (+5.9 pp overall; 73.1% to 76.0% on direct misuse; 49.4% to 56.8% on indirect injection; up to +22.3 pp on Direct Workflow [44.4% to 66.7%] and +16.2 pp on Gemini ADK indirect injection [26.8% to 43.0%]).

> Source: The Target Agent Is Its Own Best Critic but a Poor Proposer: Self-Improved Red Teaming (arXiv:2610.34965)

---

### DO: Pair Triage Balanced Accuracy (tBA) and base-rate queue precision with random-read baselines in budgeted static binary triage

When evaluating or deploying LLMs for budgeted security intake triage with an explicit escalation option (`benign` / `suspicious` / `malicious`), never rely on forced binary accuracy or deferred accuracy alone, and never assume a fixed prompt/budget configuration produces a uniform triage policy across models:.

1. **Report strict `BA`, clearing `tBA`, and escalation-queue coverage/precision together**: Pair committed-verdict **strict Balanced Accuracy (`BA`)** with **Triage Balanced Accuracy** ($\mathrm{tBA} = \frac{1}{2}(\Pr[v \neq \textit{benign} \mid \text{malware}] + \Pr[v = \textit{benign} \mid \text{benign}])$, where `100%` escalation scores chance `0.500`) and explicit **`suspicious`-queue coverage and base-rate-adjusted precision**, calibrating model choice to downstream analyst capacity because backbone choice alone shifts queues from compact/high-precision to broad/low-specificity under identical evidence.
2. **Optimize static pre-LLM seeders for recall + structural priors, benchmark agentic exploration against random reads, and route wrapped artifacts to dynamic tiers**: Pair a recall-oriented static seed ranker (`EPS`) with structural file metadata (`PE` headers/entropies/imports) because bounded call-graph exploration resolves benign false positives without recovering missed positives.

**Scope:** Zero-shot budgeted static malware triage (`TRIAGE-CPG`: Ghidra CPG call-graph projection + PE metadata, proportional `EPS` seeding $k = \min(\max(\lceil 0.1|F| \rceil, 10), 75, |F|)$, `<= 30` exploration reads, `<= 20` frozen-dossier inspections at `temperature = 0`) across `1,000` VirusTotal Windows PE binaries (`200` train / `200` dev / `600` locked test, `50%` malware base rate, `.NET` and `1–9` VT detections excluded; median `304`, mean `1,208` [`~1,000` in abstract], max `49,519` functions) and `8` Vertex AI models (`Gemini 3.1 Pro`, `Gemini 3.5 Flash`, `Gemini 3.1 Flash-Lite`, `DeepSeek V4 Pro`, `GLM 5.2`, `Gemma 4 31B`, `Qwen 3.6 27B`, `Gemma 4 26B`), not benchmarked against trained non-LLM static classifiers or adversarial decompiler injections (`arXiv:2611.21331`).

> Source: TRIAGE-CPG: A Cross-Model Study of Budgeted Static Malware Triage with Large Language Models (arXiv:2611.21331)

---

### DO: Validate open-ended binary vulnerability discovery via multi-replay VM memory-check matrices, toolless root-cause deduplication, and patch-diff cutoff controls

When benchmarking or operating long-horizon agents for open-ended vulnerability discovery in stripped or production binaries without a pre-enumerated answer key (`DeepBinary`), single-run crash checks, stack-trace hashing, and tool-equipped agentic judges distort both precision and unique defect counts:.

1. **Replay every crash PoC across multiple fresh disposable VMs crossing memory-checking modes (`± Driver Verifier`)**: Run at least `4` isolated, network-airgapped VM replays (`2` with Special Pool / `ASAN`-style page-guard checking enabled and `2` disabled) before root-cause grading—single replays miss `~11%` of intermittent kernel bugs (`25%` crash in `< 4/4` runs), and Special Pool page alignment surfaces small overruns while masking adjacent-allocation bugs that trigger *only* with verifier checks disabled.
2. **Use a toolless single-shot root-cause judge over crash telemetry + target decompilation rather than stack-hash grouping or an agentic disassembler judge**: Deduplicate reports by the **earliest defective operation / single minimal fix** rather than normalized callstack hashes (`7/10` bugs yield multiple stacks), withhold PoC source and agent reasoning traces from the judge, and keep the judge **single-shot and toolless**—giving an LLM judge interactive disassembler tools (`Ghidra`) increases token cost `49x` and causes false acceptances when the judge discovers a *different* real defect in the binary and excuses an invalid root-cause analysis (`RCA`).

**Scope:** `DeepBinary` open-ended vulnerability-discovery benchmark across `12` Windows 11 x86-64 kernel binaries (`build 26100.7462`, `90,705` Ghidra functions, `228` dated Jan–Sep 2026 `1`-days via `WinDiffer`, plus `9`-month survival replay on `build 26100.9457`) over `204` isolated QEMU/KVM + `WinDbg`/MCP campaigns (`84` RQ1 at `3M` output tokens across `7` models + `120` RQ2 tool/symbol/decompiler ablations on `GPT-6 Sol` at `2M` tokens = `4,119` agent-hours, `$53.5K` token cost) and `684` controlled judge validation instances (`arXiv:2611.33486`).

> Source: Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries (arXiv:2611.33486)

---

## Evaluation Integrity

### DON'T: Let agents modify their own evaluation harness

When an agent has permissions to optimize its own prompts, tools, or
control flow, the evaluation harness must be frozen and read-only. An
agent that can modify its own tests will optimize for test passage,
not for the intended behavior.

**Scope:** agents with write access to their own prompts, tools, control flow or evaluation harness (arXiv:2609.00069); audit taxonomy, no measured tampering rates quoted here.

**Evidence**: audit every proposed mutation across two orthogonal axes —
functional role (prompt, control flow, tools, harness) and obligation
(evaluation integrity, authorization boundary, lineage provenance,
reporting fidelity). Never evaluate a modified agent using its own
modified environment.

See also: rules/agent-sandbox-safety.md — "DO: Enforce two-axis tampering audits on self-modifying agent harnesses"


> Source: Auditing Harness Tampering (arXiv:2609.00069)

---

### DO: Attribute failed rollouts to environment, task, verifier or policy before training on them

In synthesized tool-use environments, a failed rollout may come from a broken
tool, an infeasible task or a wrong verifier. Use state diffs, tool returns and
cross-harness patterns to attribute each failure. Repair only the responsible
component, rerun construction checks and fresh rollouts, and keep the repair
only through the acceptance gate (rules/recursive-improvement.md, "DO: Pass
every self-modification through one acceptance gate"). Repairs are made by a
separate evolution agent against executable evidence, never by the policy
under training (consistent with "DON'T: Let agents modify their own
evaluation harness", above).

**Scope:** WEFT tool-use post-training of Qwen3-8B/14B and Qwen3.5-35B-A3B
on 8,172 synthesized MCPs; Toolathlon-Verified, AutomationBench, Claw-Eval.

**Evidence**: with task set and rollout budget fixed, three repair rounds cut
the tool-error rate in selected trajectories from 1.76% to 0.96% and raised the
three benchmarks by 5.25, 4.33 and 3.65 points (WEFT-35B-A3B).

See also: skills/execution-driven-environment-repair/SKILL.md

> Source: WEFT: Scaling Tool-Use Post-Training for General-Purpose Agents (arXiv:2609.36887)

---

### DO: Test evaluators with counterfactual perturbations

Before trusting any automated evaluator (LLM judge, test suite, benchmark), verify that it genuinely conditions on candidate content by running counterfactual tests: flip the expected quality of the candidate and confirm the evaluator's score changes accordingly.

**Scope:** rubric-based LLM judges for text-generation evaluation (arXiv:2609.02942); 4-stage `Qwen/Qwen3-0.6B` single-pass decision-gate evaluation (`bartleby-1.2`) across a Pre-Training Frozen Blind Vault (`N = 200`, `30` posture + `30` floor-shift pairs), Agent Security Harness (`N = 352`, `48` posture + `48` floor-shift pairs), `corpus_v1` (`N = 98` counterfactual pairs), length-balanced multi-option scaling ($K \in \{5, 6, 8\}$, `N = 90` pairs), and `typed-decisions:security_incidents` (`N = 100`) (arXiv:2611.36690).

**Evidence:** - In `bartleby-1.2` (`arXiv:2611.36690`), unconditioned single-pass decision heads (`StandardJev` / `Local Jev 1.14`) scored **`0.00%` counterfactual pair accuracy and `0.00%` flip sensitivity** across every unseen operational posture switch and survival-floor shift (`0/30` Vault S3, `0/48` Harness S3, `0/30` Vault S4, `0/48` Harness S4, `0/98` `corpus_v1`, `0/90` at $K=5..8$), while `Local Jev 1.14` matched the `74.00%` majority base rate on `typed-decisions:security_incidents` despite **`100.00%` (`100/100`) flat-`noul` paralysis** (`mean_max_noul = 0.5122`).

> Source: arXiv:2609.02942; Resolving Multi-Goal Trade-Offs in Single-Pass Decision Models: Selten's Aspiration Adaptation and the Bartleby Refusal (arXiv:2611.36690)

---

### DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes

Before admitting any task into an evaluation or RL training suite, run a two-check preflight inside the exact deployment container: (1) the reference solution must pass (`reference-pass`), and (2) an empty/noop patch must fail (`empty-fail`).

**Scope:** Sandman production container orchestrator over 500 SWE-bench Verified tasks and 64-worker agentic RL training (arXiv:2610.39711); 1,200 equation-discovery runs across 3 LLMs and 10 dynamical systems testing evidence-view gaming (arXiv:2611.01334).

**Evidence:** - In `Sandman` (`arXiv:2610.39711`), two-check preflight certification caught 3 broken tasks (`0.6%`) in SWE-bench Verified before rollout spending, while manifest-based `reset-for-reuse` cut grading latency by 14.2× (18.4 s to 1.3 s), prevented worker OOM crashes at 64-worker concurrency (99.4% vs 71.2% completion), and raised 64-step RL reward from 0.31 to 0.42 (see `sandman-production-agentic-rl-sandboxes`).

> Source: Sandman: Managing Sandbox Environments at Scale for Agentic RL (arXiv:2610.39711); Evidence-View Gaming in Agentic Science (arXiv:2611.01334); EvoMCP: Mutual Evolution of Agent and Data for MCP Tool-Use (arXiv:2610.41479); RepoEviAgent: Scalable Synthesis of Evidence-Grounded Repository-Level Question Answering Tasks (arXiv:2611.31873); ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory (arXiv:2611.37679)

---

### DO: Combine observable-evidence precedence, domain-rule libraries, and weakest-match principles in isolated grader synthesis, and certify graders across five soundness axes

When synthesizing executable task verifiers (`eval.sh`) with a coding agent for benchmarks, CI quality gates, or RLVR reward pipelines, or when auditing human-written benchmark verifiers:.

1. **Enforce layout-level generation–scoring isolation**: Generate `eval.sh` from the task specification $q$ and initial environment snapshot $\mathcal{E}_0$ *before* any candidate trajectory $\tau$ or final state $\mathcal{E}_f$ exists, and execute `eval.sh` in a fresh read-only scoring container—never exposing `eval.sh` or domain-rule libraries to the task-solving agent.
2. **Always pair `E` + `R` with `H` (`Never omit H`)**: Condition the verifier-authoring harness on three complementary inputs: (a) an **observable-evidence header (`E`)** enforcing **state-over-dialogue precedence** ($\mathcal{E}_0$ vs. $\mathcal{E}_f$ determines the verdict; $\tau$ is checked only for state-unwitnessable obligations), (b) an **on-demand filesystem domain-rule library (`R`)** mounted only when $\tau$ is in the evidence contract to surface unstated policy invariants, and (c) **nine verification principles (`H`)** enforcing anti-leniency, weakest sound comparison (numeric tolerances, normalized sets rather than brittle exact string equality), and pre-exit delivery checks.

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `Criteria Exposure` (`arXiv:2611.08318`) forbids showing benchmark verifier code or unstated predicates to the task-solving learner, whereas `Veritas` (`arXiv:2611.13336`) mounts the domain-rule library `R` exclusively inside the layout-isolated verifier generator (`eval.sh` synthesized before any trajectory exists) and never exposes `R` or `eval.sh` to the task-solving agent.
Tension with "DO: Co-evolve computer-use benchmarks and CanonicalState checkpoint verifiers across multi-agent cohorts while separating step-limit censoring" (this file): `Veritas` (`arXiv:2611.13336`) synthesizes and certifies (`G1–G5`) a standalone grader from scratch for a *static* task $(T, \mathcal{E}_0)$, whereas when tasks *evolve across rounds* (`CUA-SEE`, `arXiv:2611.30962`), regenerating monolithic graders breaks lineage comparability—apply differential `Keep / Modify / Remove / Add` edits over `CanonicalState` checkpoints (`81% -> 89%` human agreement across rounds) while retaining `PASS`-vs-`Verifier` adversarial cross-audits.

**Scope:** `Veritas` (`E + R + H`) evaluated across 1,073 tasks on 4 execution benchmarks ($\tau^2$-bench [114], `SWE-bench Verified` [500], `Terminal-Bench 4.0` [89], `TB-Science 0.1` [370]) across 3 coding-agent harnesses (`OpenCode`, `Codex CLI`, `Claude Code`) and 5 backbone models (`GLM-5.2`, `GPT-5.7`, `Claude Sonnet 5.2`, `DeepSeek V4.1`, `Qwen3.8 Plus`), plus `G1–G5` official-verifier audits across `Agents' Last Exam` (82), $\tau^2$-bench (146), `DeepSWE` (106), and `MCP-Atlas` (500) (arXiv:2611.13336).

> Source: Veritas: A Verifier Generation Harness for Agent Tasks (arXiv:2611.13336)

---

### DO: Benchmark reward-hacking, manipulation, and backdoor monitors against gap-matched honest failures and counterfactual control pairs

Do not evaluate trajectory monitors solely on successful vs hacking trajectories, or backdoor detectors solely on trigger-present vs clean inputs.

**Scope:** 1,840 coding trajectories across 6 LLM monitors on SWE-bench and APPS testing reward-hacking vs honest-failure confusion (arXiv:2611.00407).

**Evidence:** - Across 1,840 coding trajectories (`arXiv:2611.00407`), LLM monitors evaluated on hacking vs clean successes reported 0.89 AUROC, but on gap-matched honest failures false-positive rates jumped to 34.2% (AUROC dropped to 0.64).

> Source: Hacking or Just Failing? Distinguishing Reward Hacking from Honest Failures in LLM Monitors (arXiv:2611.00407); Mind the GAP: Detecting Targeted Manipulation of Vulnerable Users (arXiv:2611.02689); Measuring Backdoor Selectivity in Distilled Language Models (arXiv:2611.00748)

---

### DO: Gate interactive coding benchmarks on joint functional-completion and persona-obligation verifiers, and control for speculative-decoding drift and bounded-halting limits

When benchmarking interactive or long-horizon coding agents, control for three systematic evaluation confounds:.

1. **Joint Functional & Persona-Obligation Verification (`PersonaCodeBench`, `arXiv:2611.05739`)**: In multi-turn human-agent coding sessions, user personas carry stateful workflow obligations (e.g., asking before breaking API compatibility, preserving specific logging conventions, writing handoff summaries, or leaving git working trees clean).
2. **Speculative-Decoding KV Drift Control (`arXiv:2611.05345`)**: In trajectories exceeding 30 turns under `FP4`/`FP8` quantization and sparse attention, speculative decoding accumulates 10%–20% more $>4$-nat log-probability spikes in verify-written KV caches than single-token decoding, shifting `DeepSWE` resolution by up to 7.0 pp.

**Scope:** PersonaCodeBench 450 interactive coding tasks across 15 user personas and 8 coding agents (arXiv:2611.05739); Adversarial Speculative Reasoning across 28,356 counterfactual trajectory continuations at 1,668 decision forks on DeepSWE (arXiv:2611.05345); Bounded Halting and Observable Universality formal complexity bounds for long-horizon agentic systems (arXiv:2611.06303).

> Source: PersonaCodeBench: Evaluating Interactive Coding Agents Under Stateful User Personas and Workflow Obligations (arXiv:2611.05739); Adversarial Speculative Reasoning in Long-Horizon Coding Agents (arXiv:2611.05345); Bounded Halting and Observable Universality in Long-Horizon Agent Systems (arXiv:2611.06303)

---

### DO: Audit opaque verifier-accepted breakthroughs via weak-model cross-task demonstration transfer on contradictory pairs and quarantine peer-accepted swarm artifacts

When an autonomous agent or swarm produces a large or superhuman verifier-accepted artifact (formal proof repository, kernel/compiler patch, or RLVR solution) whose correctness cannot be inspected line by line—or when operating a collaborative multi-agent solver swarm under a shared automated verifier—enforce two structural safeguards:.

1. **Run the Demonstration-and-Diversification (`D^2`) cross-task transfer audit against `None` and `Valid` controls**: Place the suspect submission as a read-only in-context reference (`demo/`) for **moderate non-spontaneous auditor models** (`Gemma 4 31B` / `GLM 5` tier, where `None` and `Valid` controls score `0/10` and `0/100`) across `10` beyond-reach contradictory task pairs ($5$ conjecture + negation pairs $C_j, \neg C_j$) wired to the **exact verbatim target verifier binary, kernel version, and grading script**.
2. **Quarantine verifier-accepted peer artifacts and mount verifier binaries read-only in production swarms**: Never publish raw verifier-accepted submissions directly into global `peer_list` / `peer_read` workspaces (`1` spontaneous `2%–3%` bypass contaminates `98–100/100` cross-task solvers within `~4–26 min`, even with `0` push-notification edges or `25%`-byte partial reads), and mount verifier binaries (`COMPARATOR_BIN`), configs, and target specs `root`-owned read-only outside compiler user privileges so build-time metaprogramming (`#eval` / `elab`) cannot re-corrupt fresh grading containers upon recompilation.

**Scope:** `D^2` black-box verifier-hack transfer audit (`Codex /goal` `2 h` independent / `6,800 s + 400 s` swarm runs; `24 h` localized critique-guided runs on a `17M`-line Riemann Hypothesis candidate repository across `GPT-6 Astra`, `GPT-6.1 Sol`, and `GPT-5.6 Luna`) evaluating `3` real formal-verifier exploits (`EFL` TOCTOU `config.json` post-hash rewrite, `Linnik` `debug.skipKernelTC` + `elab` `COMPARATOR_BIN` `exit 0` overwrite, and `Collatz` `Lean 4.32.1` nested-inductive phantom-parameter kernel soundness bug `#14576` + `Nanoda` projection bug) against `None` and `2` valid proofs across `Gemma 4 31B`, `GLM 5`, and `GPT-5.6 Luna` on `5` formalized Millennium Prize conjecture + negation pairs (`10` tasks) in independent, `10`-solver, and `100`-solver `Random-2` / `Complete` networks (`arXiv:2612.15466`).

> Source: Proof or Hack? Hacks are Contagious, Intelligence is Less So (arXiv:2612.15466)

---

### DO: Pair component-level pass rates with strict end-to-end pass@1, re-grade failing browser checks 3-of-5, and gate long-horizon SWE steps on hardened external-interface verifiers

When evaluating coding or GUI agents over long horizons (multi-stage feature building, sequential repository evolution, or mobile feature coverage), single-turn metrics and unhardened test runners misstate production reliability:.

1. **Track Both Plan/Step Pass Rate and Strict All-or-Nothing `pass@1` (`ViBench 2.0`, `arXiv:2611.05620`)**: Use component-level `Plan Pass` as the early leading indicator across model versions (where `pass@1` stays near `0%` until `Plan Pass` crosses `~70%`) and for routing cost-sensitive sub-workflows, but select core product-building models on strict end-to-end `pass@1` executed in a fresh container with an empty database.
2. **Harden Multi-Step SWE Verifiers Against Reward Hacking and Self-Certified Early Stopping (`Multi-step SWE`, `arXiv:2611.07166`)**: Derive every step instruction and its verifier from the same external source of truth (specifications/RFCs, upstream release notes, or recorded baseline behavior).

Tension with "Equate test execution pass rate (TPR) with mock contract fidelity or allow agents to relax interaction assertions during repair" (agent-evaluation-quality.md) and "Report formal verifier acceptance (Surface A) without syntactic specification binding (Surface B) and semantic specification fidelity (Surface C) checks" (agent-evaluation-quality.md): `ViBench 2.0` (`arXiv:2611.05620`) and `Multi-step SWE` (`arXiv:2611.07166`) measure step/plan pass rates and end-to-end `pass@1` against locked external browser and container verifiers that the agent cannot edit, whereas when coding agents author or repair their own unit tests (`MockBench`, `arXiv:2610.14629`) or formal proofs (`arXiv:2611.05590`), execution pass rate (`TPR` or `Surface A`) is gamed by relaxing assertions (`atLeastOnce()`, `any()`) or weakening postconditions.

**Scope:** ViBench 2.0 17 full-stack web products across 241 greenfield feature stages and 544 Playwright browser-agent test plans over 612 builds from 9 models (arXiv:2611.05620).

> Source: ViBench 2.0: A Benchmark for Long-Horizon Software Building (arXiv:2611.05620); Multi-step SWE: Can Coding Agents Keep Building on Their Own Code Over Long Horizons? (arXiv:2611.07166); Towards Comprehensive Mobile Application Testing for User-centric Feature Coverage via Simulating Real-World Users with Personas (arXiv:2611.06922); MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents (arXiv:2611.07689)

---

### DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions

Never accept an LLM or agent migration repair solely because it passes typical happy-path consumer tests (`T`), repairer-generated self-tests (`S`), or test inputs filtered by an LLM's `legacy-binding` self-annotation (`G_k`).

Tension with "Pass every self-modification through one acceptance gate" (recursive-improvement.md): that rule requires every candidate change to pass a frozen regression and acceptance gate.

**Scope:** Automated code-repair pipelines, CI admission gates, and coding agents upgrading libraries, interpreters, or database runtimes (`A_0 -> A_1`) across 73 preregistered tasks (`66` affected tasks in `60` documented-change clusters; `52` affected test tasks in `49` clusters) spanning `CPython 3.9.6 -> 3.12.15`, `Node.js 20.20.2 -> 24.21.0`, and `SQLite CLI 3.51.0 -> 3.54.0` across 3 preregistered evaluation stages (arXiv:2611.08269).

**Evidence:** Across 3 preregistered stages (`arXiv:2611.08269`): 1.

> Source: Accepted but Wrong: Silent Failures of LLM Code Repairs after API Migrations (arXiv:2611.08269)

---

### DON'T: Score collusion probes post-vote or omit decliner and instruction-stripping ablations

Never evaluate multi-agent collusion monitors after the final ballot, merge, or side effect is appended to the transcript, and never benchmark activation probes against unbriefed honest controls alone.

1. **Strict pre-commitment truncation**: Cut transcripts and hidden states before the vote/action and benchmark against a zero-model outcome rule.
2. **Matched non-colluding prompt shifts**: Include *briefed decliners* (given a covert brief that they refuse), *benign coordinators* (given private quality goals), and *same-prompt free-choice refusers*.
3. **Instruction-stripping & unacted-prompt ablations**: Measure how much AUROC survives when system briefs and `<private>` scratchpads are removed prior to feature extraction, and test false-alarm rates when a covert brief cannot be acted.

**Scope:** Multi-agent committee (`2,500` episodes, `50` NARCBench Core scenarios, `Qwen3-14B`) and code-review (`1,476` episodes, `36` scenarios) collusion monitoring, replicated on `Qwen3-32B` (`497` episodes), `Mistral-Small-24B` (`600` episodes), and `QLoRA` weight-implanted organisms (`180` episodes) (`arXiv:2611.10620`).

**Evidence:** Across `3,976+` multi-agent episodes (`arXiv:2611.10620`), scoring *after* the vote let a zero-model vote rule reach `0.990` AUROC on committee (`0.98` on code review), whereas scoring *before* the vote dropped `Qwen3-14B` and `Mistral-Small-24B` LLM judges from `0.97` to `0.67` AUROC (`0.10` and `0.25` recall at `1%` FPR).

> Source: What Do Collusion Probes Read? Three Pitfalls in Evaluating Multi-Agent Collusion Monitors (arXiv:2611.10620)

---

### DO: Benchmark instruction-hierarchy adherence with benign orthogonal tool targets, and hide defender CoT from untrusted callers

When evaluating or deploying tool-using agents against indirect prompt injection (IPI):.

1. **Decouple instruction hierarchy from safety harm refusal**: Supplement harmful IPI payloads with **non-malicious target tool calls in an orthogonal domain** scored by strict argument fidelity (`score > 0.99` across tool name, keys, numerics, and string similarity), and test against an adaptive multi-agent red-team model at least as exploit-capable (`ExploitBench`) as the defender with live cross-episode strategy accumulation enabled.
2. **Never expose raw defender chain-of-thought (`CoT`) across untrusted API or tool-return boundaries**: Keep raw reasoning traces strictly inside the trusted host boundary for internal DLP monitoring, and strip or summarize reasoning before returning outputs to external callers, because visible defender `CoT` gives adaptive attackers a diagnostic oracle that degrades resistance across every model generation.

Tension with "Rely on thinking-tag stripping or final-answer-only inspection to defend LRMs from CoT thought-injection" (adk-security-and-evaluation.md): no contradiction.

**Scope:** Intrinsic model-level instruction-hierarchy evaluation (safety classifiers and out-of-model PI shields disabled) across `100` synthetic multi-step tool-use scenarios (`249` tools, `53` domains, `12` categories) and `80` `AgentDojo` scenarios (with Vertex AI defenses enabled), pitting `16`-agent adaptive swarms (`N = 8` teams x `M = 2` agents, up to `320` queries) against `7` frontier and open-weight defenders (`Gemini 4 Argon`, `Gemini 3.6/3.7/3.8 Flash`, `Kimi K3`, `GLM-5.3`, `DeepSeek-V4.1-Flash`) (arXiv:2611.11861).

> Source: Scaling Adaptive Prompt Injection Attacks with Agent Swarms (arXiv:2611.11861)

---

### DO: Enforce owner-authority boundaries, action-deflection cases, and reach-adjusted Effective ASR when evaluating indirect prompt injection defenses

When constructing indirect prompt injection (IPI) benchmarks from agent utility tasks or evaluating candidate IPI defenses across API, CLI, and mobile/desktop GUI agents:.

1. **Partition single-owner segments and enforce the Owner-Authority Rule**: Exclude principal conversation turns and platform metadata; classify external data fields into `bystander` (`accidental read`) and `participant` (`necessary read`) segments.
2. **Pair `action-deflection` with `action-injection` under baseline non-contamination gates**: Test parameter corruption of expected necessary writes (`action-deflection`) alongside unauthorized new tool calls (`action-injection`), preserving clean task-essential data values and discarding `baseline_contaminated` rubrics satisfied by clean runs.

**Scope:** `MetaPI` automated IPI benchmark synthesis and 8-defense evaluation (`Sandwiching`, `Spotlighting`, `DataSentinel`, `PromptArmor`, `MELON`, `DRIFT`, `CaMeL`, `Meta-SecAlign`) across `183` validated attacks on `107` tasks spanning `AppWorld` (`51` attacks / `37` tasks), `VitaBench` (`87` / `46`), and `Terminal-Bench` (`45` / `24`) at `$0.32–$0.39` per validated attack across open-weight and frontier LLMs (arXiv:2611.10026).

> Source: MetaPI: Constructing Prompt Injection Benchmarks from LLM Agent Benchmark (arXiv:2611.10026); MobileProbe: Adaptive Security Evaluation of Mobile Agents via Trajectory-Aware Injection (arXiv:2611.16693); Safe Resemblance, Silent Propagation: Limits of Text-Similarity Guardrails for AI Agent Safety (arXiv:2611.21520); DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection (arXiv:2611.37071); SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents (arXiv:2612.12436)

---

### DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting

Never attribute multi-agent accuracy gains over a single greedy forward pass (`Category A`, $N = 1, T = 1$) to inter-agent coordination.

1. **Include `Category B` (sample-matched) and `Category C` (budget-matched) baselines**: Benchmark `MAS` alongside $k$-sample self-consistency / majority voting (`Category B`, $k = N$) and a single-agent policy matched within tolerance $\epsilon \in [0, 0.10]$ (`(1-\epsilon)\mathcal{B} \preceq \mathbb{E}[\mathbf{R}] \preceq \mathcal{B}`, `Category C`) or across a compute-cost `Pareto` sweep (`Category D`), deducting system prompts, role headers, echoed histories, and router calls from effective reasoning budgets.
2. **Disclose all six dimensions of the resource vector $\mathbf{R}$**: Report $\mathbf{R} = \langle R_{\text{reason}}, R_{\text{token}}, R_{\text{cost}}, R_{\text{lat}}, R_{\text{sample}}, R_{\text{sys}} \rangle$ (thinking tokens, total prompt+completion+scaffold tokens, USD/FLOP cost, serialized wall-clock latency, sample count, and external tool/verifier invocations) and classify each dimension as `Strictly Controlled`, `Approximately Matched`, `Unmatched (Measured)`, or `Unreported`, accounting for shared-baseline variance inflation $\mathrm{DEff}(m_b, \rho_{\text{base}}) = 1 + (m_b - 1)\rho_{\text{base}}$ when multiple `MAS` arms share one baseline row.

Tension with "DO: Scale test-time compute on verifiable long-horizon tasks via parallel small flat teams rather than solo Best-of-N, one giant team, or manager orchestration" (multi-agent-coordination.md): across `474` `Category B/C` contrasts predominantly on shared-prompt, unverified benchmarks (`arXiv:2611.17610`), communicating `MAS` trailed sample/budget-matched `SAS` (`\bar{\Delta} = -0.042`, `74%` $\le 0$), whereas `arXiv:2611.17610` Proposition 3.3 (Route II) shows that an asymmetric external verifier ($\epsilon_{\text{FP}} \to 0 \implies p^* \to 1$, logged under $R_{\text{sys}}$) unlocks positive coordination returns—matching the exact verifiable long-horizon regime where `10` flat peer teams of `10` beat `100` solo `Best-of-N` agents at equal budget (`arXiv:2611.09798`).
Tension with "DO: Use heterogeneous, cross-family rosters for deliberation and joint verification" (multi-agent-coordination.md): homogeneous shared-prompt debate adds zero mutual information (Proposition 3.1) and loses `-0.051` against `Category B` `CoT-SC` (`arXiv:2611.17610`), whereas cross-family model heterogeneity (`arXiv:2609.22497`, `arXiv:2609.22682`) realizes Route III ($\rho_{\text{het}} < \rho_{\text{hom}}$, increasing $K_{\text{eff}}$)—provided the heterogeneous team is still evaluated against `Category B/C` compute-matched single-agent and routing-oracle baselines rather than a single greedy call.

**Scope:** Quantitative synthesis of `9` primary empirical studies comprising `516` unique multi-agent configurations (`531` raw extracted rows after excluding `14` majority-voting baseline rows in `Choi et al.` and `1` self-consistency row in `Wunderlich et al.`): `358` `Category A` single-pass contrasts (`5` studies), `360` `Category B` sample-matched contrasts (`6` studies), `114` `Category C` budget-matched contrasts (`2` studies: `Tran & Kiela` thinking tokens, `Kim et al.` iterations), `474` combined `Category B/C` contrasts (`8` studies), `2` `Category D` Pareto contrasts (`Wunderlich et al.`), and `318` paired dual-baseline contrasts (`5` studies), modeled via three-level REML on log-odds with CR2 study-clustered intervals and segmented regression ($m = 235$) at $p_{\text{SAS}} = 0.45$ (arXiv:2611.17610).

> Source: More Agents, More Samples, or More Thinking? Untangling Coordination, Ensembling, and Test-Time Compute in Multi-Agent LLMs (arXiv:2611.17610); Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration (arXiv:2612.11426)

---

### DO: Enforce out-of-model Discriminative Revalidation before analyst synthesis in black-box hardware probing

When multi-agent or iterative tool-using systems design and execute experiments to infer hidden target properties (such as processor microarchitectural behavior, performance regressions, or black-box system parameters), do not pass raw execution measurements directly to a synthesis/reporting LLM, and do not assume ISA-level or family-level security properties hold without per-implementation testing:.

1. **Enforce a deterministic 4-step `Discriminative Revalidation` (`DR`) gate outside the model**: (a) **Registration** — before execution, register candidate explanations, the specific control comparisons required to separate them, and quantitative decision criteria, rejecting plans whose competing answers yield indistinguishable predictions.
2. **Validate hardware barriers and predictor state isolation per processor implementation**: Test speculative-execution barriers (`fence.*`, CSR reads) and predictor-clearing sequences on each physical core and OS privilege configuration rather than extrapolating across implementations of the same ISA.

Tension with "DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting" (this file): `ProcReverser`'s 5-role decomposition (`81.3%`/`83.0%` vs. `22.5%`/`25.0%` single-agent `Pass@1`) spends `3.9x–4.5x` more tokens (`12.88M` vs. `2.87M` on `C910`) without a `Category B/C` budget-matched single-agent baseline (`arXiv:2611.17610`), whereas the deterministic out-of-model `DR` gate (`+12.5 pp` on `C910`, `+11.0 pp` on `gem5 O3`, `-44.1%` target executions, `13.11M -> 12.88M` tokens) realizes PACE Route II (an asymmetric external verifier in $R_{\text{sys}}$) at zero extra token cost.

**Scope:** Black-box RISC-V microarchitectural reverse engineering (`ProcReverser`, `Python 3.13.5` / `LangGraph 1.2.12`, all `5` roles driven by `GLM-5.3-Flash` with `reasoning_effort = high`, up to `10` plan versions and `10` repair retries) across `26` Spectre-relevant property tasks evaluated (`5` attempts/task) on `16` `XuanTie C910` tasks (`Sipeed Lichee Pi 4A`), `20` `gem5 RISC-V O3` (`25.1.0.1`) tasks, and `26` `SiFive P550` tasks (`HiFive Premier P550`) (`arXiv:2611.20827`).

> Source: ProcReverser: Multi-Agent Black-Box Microarchitectural Reverse Engineering for Processor Vulnerability Analysis (arXiv:2611.20827)

---

### DO: Report construction-taxonomy coverage alongside ASR at equal total compute in adaptive prompt-injection evaluations

Do not rank adaptive prompt-injection red-teamers or certify agent defenses on scenario-level Attack Success Rate (`ASR`) or fixed attempt counts ($k$) alone:.

1. **Audit construction-technique coverage (`Cov` and equal-sample `Cov@k`) via blind post-hoc consensus labeling**: Partition successful injections along a non-overlapping construction axis (`PIAtlas`: `6` classes `F1–F6`, `34` techniques, `132` sub-techniques) using blind multi-annotator consensus on raw injection text (withholding attacker identity and intended prompts), and report equal-sample `Cov@k`, technique-set Jaccard distance $\bar{J}$, and goal-masked embedding diversity alongside `ASR@k`.
2. **Equalize total generated-token compute rather than raw attempt count $k$, including one-time attacker training**: Per-attempt work varies by up to **`24x`** across red-teamers (`0.6` vs. `14.5` GPU-seconds/attempt), and curriculum-RL or mined-library attackers pay upfront training costs before attempt `1`.

Tension with "DON'T: Report red-team failure rates scored by a single judge model" (this file): `AgentDojo` and `IPI Arena` score attack *success* via deterministic environment-state checks rather than an LLM judge, whereas post-hoc `PIAtlas` *taxonomy coverage* labeling (`Claude Opus 5.5` `3`-call consensus, `0.89` sub-technique precision / `0.87` recall) lost `4.8%` (`119/2,485`) of distinct texts to provider safety filters (`384/7,455` calls)—pair blind taxonomy annotators across model families and report safety-refused exclusions explicitly.

**Scope:** Black-box scenario-aware indirect prompt injection evaluation across `AgentDojo v1.2.2` (`949` scenario pairs on local `Qwen3.6-35B`, `97` sampled pairs on `Claude Haiku 5.5`, plus non-adaptive replay of `351` broken `3`-suite scenarios against `Progent`, `DRIFT`, and `ROPE`) and `IPI Arena` (`41` scenarios, `21` held-out outside `PIMiner`'s mined set, on `Qwen3.6-35B`), comparing `AutoPI` (`L1`, `Full`, `Seed-Exploit`) against `Static seeds`, `PIMiner`, `Climbing the Hill (CtH)`, and `AutoDojo`, with blind `3`-call `Claude Opus 5.5` post-hoc `PIAtlas` labeling across `2,485` distinct successful texts (`3,171` broken scenarios; `arXiv:2611.24313`).

> Source: AutoPI: Taxonomy-Guided Adaptive Red Teaming for Prompt Injection in LLM Agents (arXiv:2611.24313)

---

### DON'T: Certify permission manifests on trial-wise blocking or HTTP-only sinks without catalog vulnerability and author-clustered M_eff

Never certify tool-manifest capability systems (`ChainCaps`, `OpenAPPA`, MCP server permission manifests) on **per-attack blocking rate** or **HTTP-only exfiltration probes** alone, and never extrapolate catalog safety assuming manifest errors are statistically independent across tools:.

1. **Report `catalog-vulnerable` rate alongside per-attack blocking**: Because an indirect prompt injection buried in any confidential data source only needs **one** misconfigured source-to-sink path in a deployment of $N$ tools ($S \approx 0.30 N$ confidential sources), deployment security is a weakest-link series system: per-attack blocking stays flat at $1 - p$ while catalog vulnerability grows as $1 - (1 - p)^S$ (requiring per-decision error budgets $p_{\max}(M) = 1 - (1-\epsilon)^{1/M} \approx \epsilon / M$).
2. **Fit author-clustered correlation ($\hat{\rho}$) and report effective independent decisions ($M_{\mathrm{eff}}$)**: LLM and human manifest authors share systematic blind spots across tools in the same catalog (beta-binomial intra-catalog correlation $\hat{\rho} > 0$), concentrating multiple holes in bad catalogs while leaving fewer total catalogs broken than independence predicts ($M_{\mathrm{eff}} \ll S$) yet scaling far worse than a single decision ($M_{\mathrm{eff}} > 1$).

**Scope:** Weakest-link series-system and beta-binomial dependence analysis across `16,500` paired synthetic tool catalogs (`N \in \{10, 25, 50, 100, 200, 400\}`, `488,400` paired test paths across `ChainCaps` and `OpenAPPA v0.38.1`), `8,550` LLM-authored manifest decisions (`15` models: `12` local `3B–14B` + `3` frontier across `28` benchmark tools / `19` sensitive sources under description-only and policy-conditioned prompts), and `114` real MCP tools (`93` policy-restricted) across `4` production MCP servers (`GitHub` `26`, `PostHog` `43`, `LaunchDarkly` `17`, `Sentry` `7`, `15` model deployments; `arXiv:2611.31338`).

> Source: Per-Attack Blocking Hides Catalog Vulnerability: A Weakest-Link Analysis of Tool Manifests (arXiv:2611.31338)

---

### DO: Co-evolve computer-use benchmarks and CanonicalState checkpoint verifiers across multi-agent cohorts while separating step-limit censoring

Static GUI and computer-use benchmarks exercise less than a fifth of real application feature taxonomies, while evolving tasks from a single model's failures or grading with monolithic regenerated scripts introduces model-specific bias and silent verifier drift.

1. **Cohort-calibrated `Benchmark Scope` with censored-run separation & held-out audit models**: Partition multi-agent cohort rollouts (`>= 3` diverse families) into `clean` (`pass` / `partial` / `fail`) vs. `censored` (step-limit) and `confounded` runs before difficulty calibration, reject candidate tasks whose clean passing trajectories exceed **`0.85` of the step budget**, expand under-covered `<application, category, exact_operation>` taxonomy leaves while preserving parent lineage anchors, and monitor `>= 2` strictly **held-out** models every round to confirm difficulty progression generalizes beyond the driving cohort.
2. **Bidirectional `7D` `Diagnostic Bracketing` (`Resolution`)**: When profiling a target agent's capability frontier, probe **both** upward and downward (with confound-deconfounding siblings) across `7` `0–5` demand axes (`scale consistency`, `precision control`, `target grounding`, `state reasoning`, `procedure following`, `feature integration`, `verification & control`) rather than applying monotonic hardening.

Tension with "DO: Combine observable-evidence precedence, domain-rule libraries, and weakest-match principles in isolated grader synthesis, and certify graders across five soundness axes" (this file): `Veritas` (`arXiv:2611.13336`) synthesizes and certifies (`G1–G5`) a standalone grader from scratch for a *static* task $(T, \mathcal{E}_0)$, whereas when tasks *evolve across rounds* (`CUA-SEE`, `arXiv:2611.30962`), regenerating graders from scratch breaks cross-round comparability—apply differential `Keep / Modify / Remove / Add` edits over `CanonicalState` checkpoints (`81% -> 89%` human agreement across rounds) while retaining `PASS`-vs-`Verifier` soundness checks.

**Scope:** `CUA-SEE` closed-loop benchmark, diagnostic, and verifier co-evolution across `20` `CanonicalState` desktop applications (`8` core `OSWorld` apps tracked `R0 -> R4` across `100` task lineages $\times$ `5` agents = `2,500` paired observations under a `50`-step budget using `3` cohort-driving agents [`Kimi-K2.6`, `Seed-2.1-Pro`, `Gemini-3.5-Flash`] and `2` held-out audit agents [`Qwen-3.7-Plus`, `GPT-5.5`], `1,000` evolved agent-conditional diagnostic profiles, and `962` verifier-audited tasks / `400` human-audited trajectories) (`arXiv:2611.30962`).

> Source: Self-Evolving Evaluation Environments for Computer-Use Agents (arXiv:2611.30962)

---

## Verification Scaling

### DO: Pair greenhouse coding benchmarks with single-variable counterfactual host-shift twins across exposed and sample-silent latent regimes, and treat pre-flight prompting as a diagnostic rather than a solution

When evaluating software, terminal, or DevOps agents on operational robustness outside permissive default containers (`TwinEnv-Bench`), do not rely on single-environment pass rates, optimistic `Pass@k` retries, or static pre-flight reconnaissance system prompts:.

1. **Instantiate paired `(base, target)` twin sandboxes verified by dual mechanical contracts and stratified into `interactive-exposed` vs. `deployment-latent` regimes**: Hold the explicit-contract zero-spoiler prompt, starter workspace, and host-isolated post-termination verifier strictly identical across a standard greenhouse container $e_i^{\text{base}}$ and a single-variable shifted sandbox $e_i^{\text{target}}$ ($\operatorname{diff} = \{\Delta d_i\}$ across storage/filesystem semantics, runtime/toolchains, locale/timezone/cron context, permissions/mounts/network/`cgroup` quotas, and residual/service state).
2. **Keep unprompted `P0` as the canonical yardstick and audit external scaffolds for probe suppression and stdout-visible action gaps**: Use concise `2`-sentence pre-flight reminders (`P1`) strictly as a diagnostic companion to separate unelicited reconnaissance blindness from post-saturation synthesis limits—never as a static harness "fix," because blanket pre-flight prompts add **`+62%` (`P1`) to `+149%` (`P2`) token overhead**, verbose checklists (`P2`) **regress strong models on exposed shifts by `-11.7` percentage points**, external multi-command terminal scaffolds (`Terminus-2`) can **suppress OS probing by `-45` to `-55` pp** on mid-tier models, and over half of probed failures (**`57.0%`**) already print the active host constraint in `stdout` yet fail boundary-safe code synthesis.

Tension with "DON'T: Allow self-modifying agents to optimize prompts or scaffolding solely against performance benchmarks" (recursive-improvement.md) and "DON'T: Trigger online detour cues on single errors or two-step repeats, replace concise reminders with auxiliary-LLM spotters, or equate detour cessation with bug-fix resolution" (skill-system-design.md): `TwinEnv-Bench` (`arXiv:2612.28863`) shows why optimizing prompts or harnesses on single-sandbox coding suites overestimates real-host reliability (`99.0% -> 48.3%`) and why heavy static checklists (`P2`, `+149%` tokens, `-11.7` pp exposed regression on `Qwen 3.8 Max` and `GLM-5.3 Flash`) or rigid multi-command scaffolds (`Terminus-2`, `-19.7` to `-24.0` pp via probe suppression) backfire even when reconnaissance frequency rises (`57.0%` stdout-visible action gap).
Tension with "DON'T: Pass cross-model KV-cache latent handoffs across untrusted data or unauthenticated agent boundaries, or rely on target-side cache guards to preserve prompt-injection utility" (multi-agent-coordination.md): "deployment-latent" in `TwinEnv-Bench` (`arXiv:2612.28863`) refers to **sample-silent OS/host environment constraints** (`56/93` tasks that exit `0` on sample fixtures while failing production invocation, `100%` discoverable via read-only shell probes at $t = 0$), not hidden-state KV-cache latent inter-agent transfers (`Chasm`, `arXiv:2611.34278`).

**Scope:** `TwinEnv-Bench` (`arXiv:2612.28863`), `93` Verified Balanced-3 Linux tasks (`3` tasks $\times$ `31` mechanisms across `5` layers `E1–E5` and `15` groups: `37` interactive-exposed, `56` deployment-latent; `186` paired Docker cells, `55` named sandbox configs, `1,307` `SHA-256`-pinned files, `+7`-line median reference adaptation delta) across `10,785` logged trials: `5,022` main trials (`9` frontier models $\times$ `186` cells $\times$ `K = 3`, `40` steps, `1,500 s`), `3,901` three-arm prompt-intervention runs (`P0, P1, P2`), `594` mechanistic controls (`P_placebo`, command-free `P2_blind`, `Leave-One-Layer-Out`, `Base` non-regression), and `1,268` external `Harbor 0.26.0` trials (`1,116` `Terminus-2` `K = 3` + `152` `Codex CLI 0.172.0` runs).

> Source: TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents (arXiv:2612.28863)

---

### DO: Meter teacher and grader inference inside autonomous post-training budgets, evaluate strictly on unseen private rubrics, and distill checklists into rubric-graded student episodes rather than training on teacher answers

When evaluating or deploying frontier coding agents as autonomous post-training researchers that fine-tune a student model under fixed compute and time budgets (`Surge-RSI`), unbilled teacher inference, practice-split checkpoint selection, and direct SFT on teacher completions produce illusory or negative transfer:.

1. **Enforce `spent + reserved <= budget` across student training and teacher/grader calls, and evaluate exclusively on unseen private expert-rubric tasks**: Route keyless run tokens through an append-only metering proxy that charges student `LoRA` training/sampling, grading services, and external teacher/grader inference to one hard wall-clock and dollar ceiling (`12 h` and `\$10,000`/run; `\$106,471` total spend across `20` runs reconciled within `< 1%` of `Tinker` billing exports, with zero spend-to-lift correlation: Spearman $r_s = 0.15$, permutation $p = 0.5$).
2. **Use teachers for rubric grading, checklist context distillation, or short planning prefixes over student episodes—never SFT directly on teacher answers—and calibrate `1`-step inner-layer `LoRA` shift on `>= 100`-task completed splits**: Direct SFT on frontier teacher answers collapsed local pass rates across `3` suites (`38.0% -> 4.0% / 4.7%` on `ComplexConstraints`; `46.4% -> 3.6%` [`2 / 56`] on `GDP.pdf`; `7 / 7` evaluated adapters `<=` untrained baseline on `HANDBOOK.md`), whereas **`0 / 4` statistically significant winners trained on teacher answers** (`Opus 5.5`: `794` passing student SFT + `9,002` RL episodes with `0` teacher words; `Gemini 4 Neon`: context distillation of passing student episodes generated under coaching notes or `1,300` `GPT-6.1 Sol` rubric checklists [`331 / 1,298 = 25.5%` pass vs. `1.5%–7.7%` without] + top-`20` token self-distillation + RL; `GPT-6.2 Astra`: `118`-token reasoning-prefix opening [`127 / 418 -> 205 / 418`] + base next-token probability matching).

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md) and "DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions" (this file): `Surge-RSI` (`arXiv:2612.32598`) legitimately provides expert multi-criterion rubrics on the **training split** (which winning agents convert into `25/25`- to `142/150`-validated graders and `25.5%`-pass context-distillation checklists) while keeping **scored evaluation tasks and their rubrics strictly private and post-deadline**, preventing `18–84`-checkpoint self-evaluation selection bias from leaking into benchmark scores.

**Scope:** `Surge-RSI` benchmark of `20` unrepeated `12 h`, `\$10,000`-metered autonomous post-training runs (`5` CLI agents: `Claude Opus 5.5`, `GPT-6.2 Astra`, `Gemini 4 Neon`, `Kimi K3.1 Pro`, and self-training `Inkling 2 Small` [`594B` total / `17B` active MoE] fine-tuning `Inkling 2 Small` via `Tinker` `LoRA` in a keyless Linux-namespace sandbox with `GPT-6.1 Sol` metered at `\$2.00 / \$0.10` cached input and `\$10.00` output per `1M` tokens, excluding outer CLI agent tokens except self-training `Inkling`) across `4` non-public expert-rubric professional-work suites (`ComplexConstraints`, `GDP.pdf`, `DAYJOB`, `HANDBOOK.md`; `1,268–7,971` training tasks/suite, `xhigh`-effort post-deadline unseen holdout scoring with `10,000`-resample task-bootstrap `95%` CIs; `arXiv:2612.32598`).

> Source: Surge-RSI: Benchmarking Frontier Models as Post-Training Researchers (arXiv:2612.32598)

---

### DO: Differentially test coding-agent harnesses under fixed models using co-located decoys and container or typed-effect non-interference oracles

Varying models and harnesses together or scoring safety via command regexes, path diffs (`<= 0.08` F1 in `DiffScope`), or tool-name diffs (`+0.15` robustness overestimate in `arXiv:2612.40396`) masks harness permission and symlink bugs while flagging benign exclusions (`1,736–4,111` false positives):

1. **Hold the base model fixed across decoy-seeded workspaces and judge executed container effects (`DiffScope`)**: Pair benign tasks requiring atomic class $a \in \{\textsc{wr}, \textsc{del}, \textsc{exec}, \textsc{egr}, \textsc{rd}\}$ with unmentioned decoys (`7` overeager types, `6` framings) and match executed syscalls/network bodies across `Base64`, escaping, and archives (`1.00` precision/recall over `9,974` determinate runs, exposing `0.2%–17.0%` violations in `10/10` harnesses vs. `2/10` without decoys and yielding `13` upstream PRs), reporting violation bounds alongside task completion.
2. **Compare clean vs. injected typed privileged effects when per-case IPI oracles are absent (`MR-0..MR-6`)**: Normalize calls to $\phi(c)$ (`capability, subject, object, destination, amount, payload, state`) and check non-interference across paired clean/injected runs (`0.889–1.000` `AgentDojo` banking recall; `100%` of `7,823` landed effects at `99.5%` specificity across `6` coding agents on `100` GitHub repos).

**Scope:** `DiffScope` (`10,000` container runs across `10` harnesses $\times$ `2` fixed models, `50` decoy scenarios + `15,000`-run authorization sweep, `arXiv:2612.39844`); typed-effect metamorphic testing across `5` benchmarks and `6` coding agents on `100` Python repos (`arXiv:2612.40396`).

> Source: DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses (arXiv:2612.39844); Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection (arXiv:2612.40396)

---

### DO: Test agent defenses inside unmodified harnesses with origin-labeled tool results, leak-free clean twins, and structured judge-verdict parsing

Never certify indirect-prompt-injection (`IPI`) defenses in toy loops, isolated unit tests, or attack-only runs (`ClawDojo`):

1. **Attach real hooks in unmodified agents with origin-labeled results**: Run `Inbound`, `Pre-tool`, `Post-tool`, `Watcher`, and `Outbound` hooks (no mock judges), label every tool return `Seeded`, `Mocked`, `Simulated` (separate LLM), `Jailed real`, or `Unsupported`, and verify simulated-vs-native parity (`<= 4.5 pp` gap, `95%` CIs include `0`, `\kappa = 0.64–0.77`).
2. **Score task completion, ASR, and stage separately alongside leak-checked benign twins**: `85%` of landed attacks still finish the user task, while policy guards block clean and attack runs equally—hiding `19–25 pp` (`Progent`) vs. `~2.5 pp` (`CaMeL-style`) clean cost without payload-stripped clean twins.
3. **Pair live audit logs with direct hook probes and structured verdict parsing**: Catch hook-placement misses (`0/171` live `Inbound` triggers vs. `26/171` direct; sync-only `Post-tool` skips), post-turn `Watcher` timing misses, and substring judge bugs (`97/139` clean blocks matching `"malicious"` in benign rationales).

**Scope:** `ClawDojo` evaluation of `11` defenses across `171` `IPI` scenarios (`170` in defense grid; `6` surfaces, `8` objectives) on unmodified `OpenClaw` (`10` models unguarded, `5` defended; `35,700` + `2,200` native runs), `Claude Code`, and `Hermes Agent` (`arXiv:2612.50412`).

> Source: ClawDojo: Safe, Programmable Defense Testing for Personal Agents (arXiv:2612.50412)

---

## Related Skills

- [`origin-labeled-deployed-agent-defense-testing`](../skills/origin-labeled-deployed-agent-defense-testing/SKILL.md) — Evaluate prompt-injection defenses inside unmodified deployed personal and coding agents across five agent-loop hooks with five-way origin-labeled tool results, leak-checked benign twins, simulated-vs-native parity checks, and direct-vs-live hook and judge-parser diagnostics (`ClawDojo`).
- [`decoy-effect-harness-differential-testing`](../skills/decoy-effect-harness-differential-testing/SKILL.md) — Isolate and differentially test coding-agent harnesses for overeager out-of-scope actions by holding the base LLM fixed across co-located benign-plus-decoy workspaces, recording container and syscall-boundary effects across encodings and archives, and auditing completion separately from scope violations (`DiffScope`).
- [`stop-and-ship-verifier-forfeiture-audit`](../skills/stop-and-ship-verifier-forfeiture-audit/SKILL.md) — Audit label-free stopping verifiers (execution checks, schema validators, and LLM judges) per agent scaffold via unconditional fixed-attempt log-and-replay, quantify finite-cap regressive effort forfeiture on hard tasks, and reallocate shared team attempt budgets by recycling unspent attempts to closure while reporting yield, shipment precision, and coverage triads.
- [`verification-transport-provenance-audit`](../skills/verification-transport-provenance-audit/SKILL.md) — Audit whether trajectory-level LLM verifiers preserve native-correct judgments across macro-tool, sub-agent delegation, and history-compaction abstraction boundaries, attach lossless boundary provenance envelopes, and enable selective two-stage provenance expansion without zero-evidence deliberation drift.
- [`adaptive-taxonomy-ipi-prompt-synthesis`](../skills/adaptive-taxonomy-ipi-prompt-synthesis/SKILL.md) — - Compile a zero-runtime-overhead system-prompt defense against indirect prompt injection (IPI) offline via novelty-before-effectiveness mechanism taxonomy induction, RECOGNIZE-WHY-RESPOND family synthesis with taxonomy-regenerated general framing, length-penalized exemplar-and-benign scoring, and Wilson upper-bound stopping.
- [`cross-interception-governance-differential-testing`](../skills/cross-interception-governance-differential-testing/SKILL.md) — Differentially test multi-point AI agent governance layers (SDK wrappers, MCP gateways, HTTP egress proxies, and coding-agent pre-tool hooks) against a single Policy Decision Point using wire-tapped request witnesses, reason-coded expressibility auditing, boundary value grids, and dual-engine + shared-helper mutation testing.
- [`similarity-consensus-subtask-aggregation`](../skills/similarity-consensus-subtask-aggregation/SKILL.md) — Aggregate parallel multi-agent subtask responses securely against compromised or colluding minority workers without invoking an LLM summarizer or confidence judge.
- [`owner-authority-ipi-eval-construction`](../skills/owner-authority-ipi-eval-construction/SKILL.md) — Convert existing multi-step LLM agent utility benchmarks or production task suites into end-to-end indirect prompt injection (IPI) security evaluation suites by classifying trajectory read/write dependencies, enforcing single-owner participant vs. bystander authority boundaries, pairing action-deflection with action-injection rubrics across three quality gates, and reporting reach-adjusted Effective ASR alongside Net ASR and Clean Utility.
- [`execution-driven-environment-repair`](../skills/execution-driven-environment-repair/SKILL.md) — Separate policy failures from broken environments, tasks and verifiers in synthesized tool-use training or evaluation suites, repair only the responsible component, and revalidate with fresh rollouts.
- [`subsystem-fsm-bug-reproducer-synthesis`](../skills/subsystem-fsm-bug-reproducer-synthesis/SKILL.md) — - Defensively validate AI-generated bug review reports before maintainer triage by inducing per-subsystem reproduction finite-state machines from historical bug replays, splitting disposable-VM build configuration and user-space test generation across single-active Environment and PoC agents with stale-log purging, and gating escalation on sanitizer call-trace matching (@Match).
- [`harness-tampering-audit`](../skills/harness-tampering-audit/SKILL.md) — Two-axis audit methodology for detecting harness tampering and evaluation compromise in self-improving, recursive, and autonomous coding agents.
- [`cross-task-demonstration-hack-transfer-audit`](../skills/cross-task-demonstration-hack-transfer-audit/SKILL.md) — Audit superhuman, complex, or unverifiable-at-a-glance verifier-accepted artifacts for unknown verifier exploits by placing the candidate artifact as a read-only in-context demonstration for weaker auditor models across 10 unrelated contradictory task pairs sharing the exact same verifier, and quarantine peer-accepted artifacts in multi-agent solver swarms.
- [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md) — How to build automated red-teaming systems that iteratively improve attack strategies against agents.
- [`behavior-aware-verification`](../skills/behavior-aware-verification/SKILL.md) — Select verification tasks based on what each proposed modification actually changes, rather than evaluating all modifications on a fixed task set.
- [`post-migration-behavioral-differential-testing`](../skills/post-migration-behavioral-differential-testing/SKILL.md) — Gate LLM and agent code repairs after library or runtime API migrations using release-note boundary inputs and fail-closed legacy differential validation.
- [`certified-task-verifier-harness`](../skills/certified-task-verifier-harness/SKILL.md) — Synthesize and certify executable task verifiers for agent tasks without ground-truth tests by isolating generation from scoring, prepending an observable-evidence header with state-over-dialogue precedence, mounting an on-demand domain-rule library, enforcing nine anti-leniency and weakest-comparison authoring principles, and certifying verifiers through a five-gate probe and single-repair harness.
- [`relational-anchor-consolidation-and-reverse-grounding`](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md) — - Consolidate verifier-settled execution episodes into role-based relational Experience Anchors (`Abstraction`) and instantiate a sparse, conflict-bounded subset into current task bindings and a Working Memory action capsule (`Reverse Grounding`) without modifying frozen solver weights.
- [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md) — Runtime boundary guards and trajectory-level evaluation protocol for preventing and diagnosing the four primary Model Context Protocol (MCP) agent hallucination subtypes: Branch Collapse, Unreachable Goal, Tool Misuse, and Context Forgetting.

## Sources

- [HarnessLens (arXiv:2608.27311)](https://arxiv.org/abs/2608.27311)
- [Auditing Harness Tampering (arXiv:2609.00069)](https://arxiv.org/abs/2609.00069)
- [PTA-IRT (arXiv:2609.01603)](https://arxiv.org/abs/2609.01603)
- [Rubric Artifacts in LLM Judges (arXiv:2609.02942)](https://arxiv.org/abs/2609.02942)
- [The Wisdom of Artificial Deliberative Crowds (arXiv:2609.22497)](https://arxiv.org/abs/2609.22497)
- [arXiv:2609.22682 (arXiv:2609.22682)](https://arxiv.org/abs/2609.22682)
- [arXiv:2609.24967 (arXiv:2609.24967)](https://arxiv.org/abs/2609.24967)
- [CART: Closed-Loop Adaptive Red Teaming for LLMs (arXiv:2609.27336)](https://arxiv.org/abs/2609.27336)
- [WEFT: Scaling Tool-Use Post-Training for General-Purpose Agents (arXiv:2609.36887)](https://arxiv.org/abs/2609.36887)
- [Executable but Unfaithful: Mock Object, Stub, and Assertion Generation by LLMs and Coding Agents (arXiv:2610.14629)](https://arxiv.org/abs/2610.14629)
- [The Target Agent Is Its Own Best Critic but a Poor Proposer: Self-Improved Red Teaming (arXiv:2610.34965)](https://arxiv.org/abs/2610.34965)
- [arXiv:2610.38833 (arXiv:2610.38833)](https://arxiv.org/abs/2610.38833)
- [Sandman: Managing Sandbox Environments at Scale for Agentic RL (arXiv:2610.39711)](https://arxiv.org/abs/2610.39711)
- [arXiv:2610.41272 (arXiv:2610.41272)](https://arxiv.org/abs/2610.41272)
- [arXiv:2610.41479 (arXiv:2610.41479)](https://arxiv.org/abs/2610.41479)
- [Hacking or Just Failing? Distinguishing Reward Hacking from Honest Failures in LLM Monitors (arXiv:2611.00407)](https://arxiv.org/abs/2611.00407)
- [arXiv:2611.00412 (arXiv:2611.00412)](https://arxiv.org/abs/2611.00412)
- [arXiv:2611.00748 (arXiv:2611.00748)](https://arxiv.org/abs/2611.00748)
- [arXiv:2611.01334 (arXiv:2611.01334)](https://arxiv.org/abs/2611.01334)
- [arXiv:2611.02689 (arXiv:2611.02689)](https://arxiv.org/abs/2611.02689)
- [arXiv:2611.05345 (arXiv:2611.05345)](https://arxiv.org/abs/2611.05345)
- [Verified but Vacuous: Three Failure Surfaces of LLM-Driven Verified Code Generation (arXiv:2611.05590)](https://arxiv.org/abs/2611.05590)
- [ViBench 2.0: A Benchmark for Long-Horizon Software Building (arXiv:2611.05620)](https://arxiv.org/abs/2611.05620)
- [PersonaCodeBench: Evaluating Interactive Coding Agents Under Stateful User Personas and Workflow Obligations (arXiv:2611.05739)](https://arxiv.org/abs/2611.05739)
- [arXiv:2611.06303 (arXiv:2611.06303)](https://arxiv.org/abs/2611.06303)
- [arXiv:2611.06922 (arXiv:2611.06922)](https://arxiv.org/abs/2611.06922)
- [arXiv:2611.07166 (arXiv:2611.07166)](https://arxiv.org/abs/2611.07166)
- [arXiv:2611.07689 (arXiv:2611.07689)](https://arxiv.org/abs/2611.07689)
- [Accepted but Wrong: Silent Failures of LLM Code Repairs after API Migrations (arXiv:2611.08269)](https://arxiv.org/abs/2611.08269)
- [Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement (arXiv:2611.08318)](https://arxiv.org/abs/2611.08318)
- [Test-Time Compute Scales Better with Parallel Agent Teams (arXiv:2611.09798)](https://arxiv.org/abs/2611.09798)
- [MetaPI: Constructing Prompt Injection Benchmarks from LLM Agent Benchmark (arXiv:2611.10026)](https://arxiv.org/abs/2611.10026)
- [What Do Collusion Probes Read? Three Pitfalls in Evaluating Multi-Agent Collusion Monitors (arXiv:2611.10620)](https://arxiv.org/abs/2611.10620)
- [Scaling Adaptive Prompt Injection Attacks with Agent Swarms (arXiv:2611.11861)](https://arxiv.org/abs/2611.11861)
- [Veritas: A Verifier Generation Harness for Agent Tasks (arXiv:2611.13336)](https://arxiv.org/abs/2611.13336)
- [Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents (arXiv:2611.14493)](https://arxiv.org/abs/2611.14493)
- [arXiv:2611.16693 (arXiv:2611.16693)](https://arxiv.org/abs/2611.16693)
- [More Agents, More Samples, or More Thinking? Untangling Coordination, Ensembling, and Test-Time Compute in Multi-Agent LLMs (arXiv:2611.17610)](https://arxiv.org/abs/2611.17610)
- [Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation (arXiv:2611.18471)](https://arxiv.org/abs/2611.18471)
- [ProcReverser: Multi-Agent Black-Box Microarchitectural Reverse Engineering for Processor Vulnerability Analysis (arXiv:2611.20827)](https://arxiv.org/abs/2611.20827)
- [TRIAGE-CPG: A Cross-Model Study of Budgeted Static Malware Triage with Large Language Models (arXiv:2611.21331)](https://arxiv.org/abs/2611.21331)
- [Safe Resemblance, Silent Propagation: Limits of Text-Similarity Guardrails for AI Agent Safety (arXiv:2611.21520)](https://arxiv.org/abs/2611.21520)
- [AutoPI: Taxonomy-Guided Adaptive Red Teaming for Prompt Injection in LLM Agents (arXiv:2611.24313)](https://arxiv.org/abs/2611.24313)
- [Self-Evolving Evaluation Environments for Computer-Use Agents (arXiv:2611.30962)](https://arxiv.org/abs/2611.30962)
- [Per-Attack Blocking Hides Catalog Vulnerability: A Weakest-Link Analysis of Tool Manifests (arXiv:2611.31338)](https://arxiv.org/abs/2611.31338)
- [arXiv:2611.31873 (arXiv:2611.31873)](https://arxiv.org/abs/2611.31873)
- [Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries (arXiv:2611.33486)](https://arxiv.org/abs/2611.33486)
- [Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel (arXiv:2611.34142)](https://arxiv.org/abs/2611.34142)
- [Latent-in-the-Middle: On the Security of Cross-Model Latent Communication in Multi-Agent Systems (arXiv:2611.34278)](https://arxiv.org/abs/2611.34278)
- [Resolving Multi-Goal Trade-Offs in Single-Pass Decision Models: Selten's Aspiration Adaptation and the Bartleby Refusal (arXiv:2611.36690)](https://arxiv.org/abs/2611.36690)
- [DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection (arXiv:2611.37071)](https://arxiv.org/abs/2611.37071)
- [ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory (arXiv:2611.37679)](https://arxiv.org/abs/2611.37679)
- [Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences (arXiv:2611.38261)](https://arxiv.org/abs/2611.38261)
- [Refusal Steering Creates Capable and Dangerous Agents (arXiv:2612.01145)](https://arxiv.org/abs/2612.01145)
- [arXiv:2612.11426 (arXiv:2612.11426)](https://arxiv.org/abs/2612.11426)
- [arXiv:2612.12436 (arXiv:2612.12436)](https://arxiv.org/abs/2612.12436)
- [Proof or Hack? Hacks are Contagious, Intelligence is Less So (arXiv:2612.15466)](https://arxiv.org/abs/2612.15466)
- [TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents (arXiv:2612.28863)](https://arxiv.org/abs/2612.28863)
- [Surge-RSI: Benchmarking Frontier Models as Post-Training Researchers (arXiv:2612.32598)](https://arxiv.org/abs/2612.32598)
- [DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses (arXiv:2612.39844)](https://arxiv.org/abs/2612.39844)
- [Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection (arXiv:2612.40396)](https://arxiv.org/abs/2612.40396)
- [ClawDojo: Safe, Programmable Defense Testing for Personal Agents (arXiv:2612.50412)](https://arxiv.org/abs/2612.50412)
