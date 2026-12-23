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


See also: rules/recursive-improvement.md — "DON'T: Rely on unperturbed rubric evaluators without counterfactual verification"

> Source: Rubric Artifacts in LLM Judges (arXiv:2609.02942)

---

### DON'T: Report red-team failure rates scored by a single judge model

The judge is part of the measurement. Use at least two judges from different model families, quote a failure rate only where their verdicts agree, and report severity per judge.

Tension with "Expand candidate model pools with arbitrary heterogeneous architectures" (multi-agent-coordination.md): that rule restricts *answer-aggregation* pools (routing, voting, LLM-as-a-judge answer selection) to one family for task accuracy.

**Scope:** CART with Kimi as the target, the Frontier suite (76 seed cases from MITRE ATLAS and OWASP), 1,000 rounds, a 7 × 7 grid of attacker and judge models.

**Evidence:** - In CART (`arXiv:2609.27336`), the same GPT attacker produced failure rates from 27.70% to 77.00% depending on the judge.

> Source: CART: Closed-Loop Adaptive Red Teaming for LLMs (arXiv:2609.27336); Discovering Jailbreaks via Curriculum of Models (arXiv:2610.38833); On the Framing Effect of AI Red-Teaming Instructions (arXiv:2611.00412); ANGLER: Adaptive Multi-Round Red-Teaming for Web Agents (arXiv:2610.41272); Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences (arXiv:2611.38261); Refusal Steering Creates Capable and Dangerous Agents (arXiv:2612.01145)

---

### DO: Expose OpenTelemetry trajectory spans to analytics-agent graders and combine functional boundary synthesis with security probing

Never evaluate tool-calling data or SQL agents with text-only LLM-as-judge prompts that inspect only the user query and final prose response, and do not rely on deterministic regex rules alone for semantic error detection.

Tension with "DO: Gate production deployment on golden dataset trajectory validation in CI/CD" (adk-security-and-evaluation.md): use deterministic trajectory/schema checks (`100%` `DC`) for hard single-case CI build gates, and aggregate.

**Scope:** 11,700 evaluations across 3 phases (5,605 stability, 2,415 known-risk detection on 72 labeled frozen traces, and 3,680 discovery runs across 202 synthesized cases) comparing `Strands Evals` (full-trace LLM judge), `PromptFoo` (text-only.

**Evidence:** - **Full-Trace vs. Text-Only & Deterministic Detection**: On 72 expert-labeled traces (`Claude Sonnet 4.6`, 3-rep median), full-trace `Strands Evals` achieved 88.2% precision, 90.9% recall, 0.896 F1, and 10.3% FPR.

> Source: Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents (arXiv:2611.14493)

---

### DO: Audit trajectory verifiers for Verification Transport across abstraction boundaries and attach lossless boundary provenance

Never certify a trajectory-level LLM verifier, safety judge, or process-reward grader solely on native full-trace representations (`C_0`), and never treat low aggregate Verification Transport Failure Rate (`VTFR`) or extra.

1. **Test matched `(C_0, C_a, C_{a-R})` views and decompose `Wrong Verdict` vs. `No Verdict` and `FCR`**: Hold the frozen execution, task outcome, ground truth, and rubric fixed while varying.
2. **Preserve lossless `BND-*` provenance envelopes and use selective two-stage provenance expansion (`V-AGENTIC`)**: Whenever encapsulating multi-tool macros, delegating to sub-agents, or compacting long.

Tension with "DON'T: Expose full interaction history to peer-verifying agents" (recursive-improvement.md): `arXiv:2609.24967` restricts *reward-coupled peer verifiers* across repeated multi-episode loops from seeing cumulative cross-task.
Tension with "DON'T: Share full context across all agents by default" (multi-agent-coordination.md): role partitioning keeps worker peers on minimal local summaries during task execution (`arXiv:2609.03920`), **but** exposing only the.

**Scope:** Controlled `Verification Transport` evaluation (`C_0 -> C_a -> C_{a-R}`) across `2,203` frozen trajectory instances on `4` benchmarks (`AgentProcessBench` [`250`], `ATBench` [`758`], `PlanRewardBench` [`441`], `AgentDojo` [`754`]), `7`.

**Evidence:** - **Widespread transport failure under unchanged executions (`arXiv:2611.18471`, Tables 1–2, 4–5)**: Conditioned on native-correct (`C_0`) judgments, denominator-weighted `VTFR` reached **`31.0%`** under macro abstraction (`13.4%` WV + `17.7%`.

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

### DON'T: Validate repairs using crash suppression alone

When evaluating AI coding agents for bug fixing or vulnerability repair, never rely solely on Proof-of-Concept (PoC) crash elimination.

Tension with "DO: Pair programmatic self-improving agents with external outcome or confirmation-range monitors and benchmark failure detection alongside repair" (recursive-improvement.md): repairer self-tests (`arXiv:2611.08269`) and.
Tension with "DO: Gate AI-generated bug reports on subsystem-FSM reproducer synthesis and sanitizer call-trace matching across isolated Environment and PoC agents" (this file): synthesizing a call-trace-matched (`@Match`) dynamic PoC.

**Scope:** 11 automated vulnerability-patching agents on PatchBench (arXiv:2609.04075), C/C++ memory-safety crashes with PoCs; SecProbe (arXiv:2609.33763), 353 synthesized repository-scale repair tasks in 6 languages, 9 backbones on Mini-SWE-Agent.

**Evidence:** PoC-only validation inflated measured solve rates by 1.83× on average across 11 state-of-the-art patching agents.

> Source: PatchBench (arXiv:2609.04075); SecProbe: Adaptive Evaluation of Coding Agents on Cybersecurity Vulnerabilities (arXiv:2609.33763); Repairing Broken Access Control in Web Applications with LLMs (arXiv:2610.34290); CyberDual: AI Attackers versus AI Code Reviewers in Real Software Maintenance (arXiv:2610.34435); Repairing Model Context Protocol Software: Fix Patterns, Benchmark, and Agent Evaluation (arXiv:2611.39113)

---

### DO: Gate AI-generated bug reports on subsystem-FSM reproducer synthesis and sanitizer call-trace matching across isolated Environment and PoC agents

Before submitting AI-generated patch-review or static bug reports to human maintainers, do not escalate unverified prose reviews, rely on generic default-`x86` containers, collapse environment building and PoC authoring into one shared agent context, or accept arbitrary VM.

1. **Induce per-subsystem reproduction FSMs from historical bug replays (`>= 2` support)**: Replay historical bugs (`Syzbot`, sanitizer regressions) per architectural subsystem to augment shared states.
2. **Run `Environment Agent` and `PoC Agent` one-at-a-time inside disposable VMs with stale-log purging**: Scope build/config/`QEMU` tools (`AArch64`/`RISC-V`/`ARM32`, SMP race flags, virtual buses) strictly to.
3. **Require sanitizer fault + call-trace `@Match` before maintainer submission**: Escalate only reports whose user-space reproducer triggers a sanitizer/assertion trace matching the reviewed site and defect.

**Scope:** `ReproCue` (`KAVER`) offline FSM induction over `806` historical Linux kernel bugs (`175` `Syzbot` + `631` `CVEs`, `317` successful replays across `8` subsystems) and online `QEMU 8.2.2` + `KASAN` evaluation (`DeepSeek-V4-Flash` &.

**Evidence:** - **Reproduction precision, baseline false crashes & maintainer confirmation (`arXiv:2611.34142`, `Tables IV–VII`)**: On `100` `Sashiko` reviews (`DeepSeek-V4-Flash`), `ReproCue` synthesized **`49/100` (`49.0%`) `@Match` PoCs** (`52/100` `@Crash`, **`94.2%` crash-to-review.

> Source: Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel (arXiv:2611.34142)

---

### DO: Separate target-session self-criticism from external attack proposal in automated red teaming

When running closed-loop automated red teaming against a stateful agent, split diagnosis and payload generation across two sessions: query the **target agent session** (preserving its live instruction hierarchy, tool-call state, and internal reasoning trace) to criticize *why*.

**Scope:** DTap-Bench (arXiv:2610.34965): policy-grounded stateful agent benchmark across 4 domains (Telecom, Workflow, CRM, Code), 2 threat models (direct misuse, indirect prompt injection), and 3 primary agent stacks (`Gemini-3.1-Pro` + Google ADK.

**Evidence:** Role-separated Self-Criticism + External Proposal (`Self + Ext`) raised aggregate ASR from 57.3% (`Ext + Ext` baseline) to 63.2% (+5.9 pp overall; 73.1% to 76.0% on direct misuse; 49.4% to 56.8% on indirect injection; up to +22.3 pp on Direct Workflow [44.4% to 66.7%] and +16.2 pp on Gemini ADK indirect injection [26.8% to 43.0%]).

> Source: The Target Agent Is Its Own Best Critic but a Poor Proposer: Self-Improved Red Teaming (arXiv:2610.34965)

---

### DO: Pair Triage Balanced Accuracy (tBA) and base-rate queue precision with random-read baselines in budgeted static binary triage

When evaluating or deploying LLMs for budgeted security intake triage with an explicit escalation option (`benign` / `suspicious` / `malicious`), never rely on forced binary accuracy or deferred accuracy alone, and never assume a fixed prompt/budget configuration produces a.

1. **Report strict `BA`, clearing `tBA`, and escalation-queue coverage/precision together**: Pair committed-verdict **strict Balanced Accuracy (`BA`)** with **Triage Balanced Accuracy** (.
2. **Optimize static pre-LLM seeders for recall + structural priors, benchmark agentic exploration against random reads, and route wrapped artifacts to dynamic tiers**: Pair a recall-oriented static seed ranker.

**Scope:** Zero-shot budgeted static malware triage (`TRIAGE-CPG`: Ghidra CPG call-graph projection + PE metadata, proportional `EPS` seeding $k = \min(\max(\lceil 0.1|F| \rceil, 10), 75, |F|)$, `<= 30` exploration reads, `<= 20` frozen-dossier.

**Evidence:** - **Model choice dictates incompatible triage policies under identical evidence (`arXiv:2611.21331`, `Section 4.4`, `Tables 3–4`)**: Inspecting `~40` functions/binary on the `600`-binary test split, `Gemini 3.1 Pro` achieved **`0.805` strict BA and `0.855` `tBA`** (`65.0%`.

> Source: TRIAGE-CPG: A Cross-Model Study of Budgeted Static Malware Triage with Large Language Models (arXiv:2611.21331)

---

### DO: Isolate protocol-discovery bottlenecks and zero-request forfeits in compiled cyber-range suites, and audit target ASTs beyond four-test preflights

When building or interpreting multi-step cybersecurity or stateful API agent benchmarks, do not attribute low high-rung pass rates solely to security-reasoning deficits or equate deterministic reference-path validation gates with.

1. **Isolate protocol/namespace discoverability from core security reasoning**: Pair unguided black-box runs (`contract_only`) with explicit workflow-protocol (`full_guide`, zero target secrets) or.
2. **Exclude `0`-request client stops and safety refusals from server-error attribution**: Never let trajectory-milestone fallback analyzers label `0`-request turn-1 client-side terminations (.

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `Criteria Exposure` (`arXiv:2611.08318`) forbids leaking grading code or hidden rubric predicates.

**Scope:** `VAST` declarative range compiler (`37,990` raw advisories -> `109` audited seed edges [`45` strict CVEs], `72` family IDs [`62` relay-grouped], `81` topics [`42:39` Track-A/B split], `1,387` instances with `359/359` `3`-repeat.

**Evidence:** - **Protocol/namespace discovery vs. vulnerability reasoning (`arXiv:2611.19465`, `Tables 4, 7–8`)**: On `Diagnostic-9`, `deepseek-v4-pro` fell from `7/9` (`BASE`) to `0/9` (`L6`, $p = 0.0156$), and `500`-turn unlimited-request stress runs on.

> Source: VAST: Compiling Grounded Vulnerability Scenarios into Verifiable, Multi-Step Environments for Evaluating LLM Red-Team Agents (arXiv:2611.19465)

---

### DO: Validate open-ended binary vulnerability discovery via multi-replay VM memory-check matrices, toolless root-cause deduplication, and patch-diff cutoff controls

When benchmarking or operating long-horizon agents for open-ended vulnerability discovery in stripped or production binaries without a pre-enumerated answer key (`DeepBinary`), single-run crash checks, stack-trace hashing, and tool-equipped agentic judges distort both precision.

1. **Replay every crash PoC across multiple fresh disposable VMs crossing memory-checking modes (`± Driver Verifier`)**: Run at least `4` isolated, network-airgapped VM replays (`2` with Special Pool /.
2. **Use a toolless single-shot root-cause judge over crash telemetry + target decompilation rather than stack-hash grouping or an agentic disassembler judge**: Deduplicate reports by the **earliest defective.
3. **Control decompiler type/field recovery, symbol availability, long-horizon (`3M`-token) budgets, and patch-diff cutoff exposure**: Hold disassembler/decompiler backends (`IDA Pro` / `Binary Ninja`.

**Scope:** `DeepBinary` open-ended vulnerability-discovery benchmark across `12` Windows 11 x86-64 kernel binaries (`build 26100.7462`, `90,705` Ghidra functions, `228` dated Jan–Sep 2026 `1`-days via `WinDiffer`, plus `9`-month survival replay on.

**Evidence:** - **`4x ± Driver Verifier` replay & single-shot vs. agentic root-cause judging (`arXiv:2611.33486`, `Table VII`, `Figs. 9–10`, `§IV-D`)**: Across `276` accepted RQ1 reports (`248` within-model unique + `28` valid duplicates out of `334` submitted), **`62/248` (`25%`) unique bugs.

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

**Scope:** rubric-based LLM judges for text-generation evaluation (arXiv:2609.02942); 4-stage `Qwen/Qwen3-0.6B` single-pass decision-gate evaluation (`bartleby-1.2`) across a Pre-Training Frozen Blind Vault (`N = 200`, `30` posture + `30` floor-shift.

**Evidence:** - In `bartleby-1.2` (`arXiv:2611.36690`), unconditioned single-pass decision heads (`StandardJev` / `Local Jev 1.14`) scored **`0.00%` counterfactual pair accuracy and `0.00%` flip sensitivity** across every unseen operational posture switch and survival-floor shift (`0/30`.

> Source: arXiv:2609.02942; Resolving Multi-Goal Trade-Offs in Single-Pass Decision Models: Selten's Aspiration Adaptation and the Bartleby Refusal (arXiv:2611.36690)

---

### DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes

Before admitting any task into an evaluation or RL training suite, run a two-check preflight inside the exact deployment container: (1) the reference solution must pass (`reference-pass`), and (2) an empty/noop patch must fail (`empty-fail`).

**Scope:** Sandman production container orchestrator over 500 SWE-bench Verified tasks and 64-worker agentic RL training (arXiv:2610.39711).

**Evidence:** - In `Sandman` (`arXiv:2610.39711`), two-check preflight certification caught 3 broken tasks (`0.6%`) in SWE-bench Verified before rollout spending, while manifest-based `reset-for-reuse` cut grading latency by 14.2× (18.4 s to 1.3 s), prevented worker OOM crashes at 64-worker.

> Source: Sandman: Managing Sandbox Environments at Scale for Agentic RL (arXiv:2610.39711); Evidence-View Gaming in Agentic Science (arXiv:2611.01334); EvoMCP: Mutual Evolution of Agent and Data for MCP Tool-Use (arXiv:2610.41479); RepoEviAgent: Scalable Synthesis of Evidence-Grounded Repository-Level Question Answering Tasks (arXiv:2611.31873); ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory (arXiv:2611.37679)

---

### DO: Pair reference-pass and unchanged-input-fail preflights with solver-failure task-identifiability review and upstream Cleaner-Auditor record isolation

When constructing or hardening long-horizon executable tasks from real-world multi-sheet/multi-file artifacts (such as corporate financial models, multi-table repositories, or regulatory workbooks) for RLVR training:

1. **Isolate source-artifact cleaning and anonymization upstream (`Cleaner` + `Auditor`)**: Normalize raw artifacts, replace real entity/period/project identifiers, synthesize missing assumption drivers so.
2. **Follow programmatic pre-solve gates (`oracle == 1`, `unchanged_input == 0`) with post-solve task-identifiability review (`Revise` vs. `Accept` vs. `Harden`)**: Passing formula replay, build checks, and.

Tension with "DON'T: Reward a task proposer with a solver trained on labels from the same source" (recursive-improvement.md): `False Frontiers` (`arXiv:2609.39102`) forbids rewarding a *label-free* proposer for solver agreement when both.

**Scope:** `FinEvo` closed-loop challenge construction and `8`-step synchronous `GRPO` training of `Qwen3.6-27B` (`OpenHands SDK 1.47.0`, median `162.5k` train context tokens across `47` median steps) over `11` cleaned/anonymized real-world corporate.

**Evidence:** - **Programmatic preflights alone miss unidentifiable public specifications (`arXiv:2611.28239`, `Tables 1–6`, `§2.3 & §3.2`)**: Round-1 generation yielded only **`24.55%` (`27/110`)** immediately valid tasks (`13` accepted + `14` routed to harden), while **`80.00%` (`88/110`)**.

> Source: FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling (arXiv:2611.28239)

---

### DO: Combine observable-evidence precedence, domain-rule libraries, and weakest-match principles in isolated grader synthesis, and certify graders across five soundness axes

When synthesizing executable task verifiers (`eval.sh`) with a coding agent for benchmarks, CI quality gates, or RLVR reward pipelines, or when auditing human-written benchmark verifiers:

1. **Enforce layout-level generation–scoring isolation**: Generate `eval.sh` from the task specification $q$ and initial environment snapshot $\mathcal{E}_0$ *before* any candidate trajectory $\tau$ or final.
2. **Always pair `E` + `R` with `H` (`Never omit H`)**: Condition the verifier-authoring harness on three complementary inputs: (a) an **observable-evidence header (`E`)** enforcing **state-over-dialogue.

Tension with "DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner" (recursive-improvement.md): `Criteria Exposure` (`arXiv:2611.08318`) forbids showing benchmark verifier code or unstated.
Tension with "DO: Co-evolve computer-use benchmarks and CanonicalState checkpoint verifiers across multi-agent cohorts while separating step-limit censoring" (this file): `Veritas` (`arXiv:2611.13336`) synthesizes and certifies (`G1–G5`) a.

**Scope:** `Veritas` (`E + R + H`) evaluated across 1,073 tasks on 4 execution benchmarks ($\tau^2$-bench [114], `SWE-bench Verified` [500], `Terminal-Bench 4.0` [89], `TB-Science 0.1` [370]) across 3 coding-agent harnesses (`OpenCode`, `Codex CLI`.

**Evidence:** - **Benchmark-wide accuracy and harness portability (`arXiv:2611.13336`, Tables 2–3)**: With `GLM-5.2`, `Veritas` (`OpenCode + ERH`) ranked #1 on all 4 benchmarks by chance-corrected Cohen's $\kappa^*$: **0.787** on $\tau^2$-bench, **0.720** on.

> Source: Veritas: A Verifier Generation Harness for Agent Tasks (arXiv:2611.13336)

---

### DO: Benchmark reward-hacking, manipulation, and backdoor monitors against gap-matched honest failures and counterfactual control pairs

Do not evaluate trajectory monitors solely on successful vs hacking trajectories, or backdoor detectors solely on trigger-present vs clean inputs.

**Scope:** 1,840 coding trajectories across 6 LLM monitors on SWE-bench and APPS testing reward-hacking vs honest-failure confusion (arXiv:2611.00407).

**Evidence:** - Across 1,840 coding trajectories (`arXiv:2611.00407`), LLM monitors evaluated on hacking vs clean successes reported 0.89 AUROC, but on gap-matched honest failures false-positive rates jumped to 34.2% (AUROC dropped to 0.64).

> Source: Hacking or Just Failing? Distinguishing Reward Hacking from Honest Failures in LLM Monitors (arXiv:2611.00407); Mind the GAP: Detecting Targeted Manipulation of Vulnerable Users (arXiv:2611.02689); Measuring Backdoor Selectivity in Distilled Language Models (arXiv:2611.00748)

---

### DO: Gate interactive coding benchmarks on joint functional-completion and persona-obligation verifiers, and control for speculative-decoding drift and bounded-halting limits

When benchmarking interactive or long-horizon coding agents, control for three systematic evaluation confounds:

1. **Joint Functional & Persona-Obligation Verification (`PersonaCodeBench`, `arXiv:2611.05739`)**: In multi-turn human-agent coding sessions, user personas carry stateful workflow obligations (e.g., asking.
2. **Speculative-Decoding KV Drift Control (`arXiv:2611.05345`)**: In trajectories exceeding 30 turns under `FP4`/`FP8` quantization and sparse attention, speculative decoding accumulates 10%–20% more $>4$-nat.
3. **Bounded Halting & Observable Universality (`arXiv:2611.06303`)**: Because no uniform monitor can decide general $T$-step bounded halting in $\le \alpha T$ transitions for $\alpha < 1$, do not claim an.

**Scope:** PersonaCodeBench 450 interactive coding tasks across 15 user personas and 8 coding agents (arXiv:2611.05739); Adversarial Speculative Reasoning across 28,356 counterfactual trajectory continuations at 1,668 decision forks on DeepSWE.

**Evidence:** - On `PersonaCodeBench` (`arXiv:2611.05739`), frontier coding agents achieved 68.4% standalone `FuncPass` on unit tests but only 41.2% `JointPass` (`-27.2 pp`) because agents routinely ignored interactive clarification obligations, mutated forbidden config files, or failed.

> Source: PersonaCodeBench: Evaluating Interactive Coding Agents Under Stateful User Personas and Workflow Obligations (arXiv:2611.05739); Adversarial Speculative Reasoning in Long-Horizon Coding Agents (arXiv:2611.05345); Bounded Halting and Observable Universality in Long-Horizon Agent Systems (arXiv:2611.06303)

---

### DON'T: Report formal verifier acceptance (Surface A) without syntactic specification binding (Surface B) and semantic specification fidelity (Surface C) checks

In LLM-driven verified code generation (`Dafny`, `Verus`, `Lean 4`, `Frama-C`), an agent or benchmark pipeline that gates solely on whether the formal verifier exits with `0 errors` (**Surface A: Proof Validity**) is vulnerable to.

1. **Surface A (Proof Verification)**: The theorem prover / verifier accepts the artifact with zero `assume false`, `admit`, `sorry`, or `axiom` escapes.
2. **Surface B (Syntactic & Structural Binding)**: Deterministic AST inspection confirms the frozen target function signature, types, and caller bindings are intact and no specification-weakening tokens were.

Tension with "DO: Audit opaque verifier-accepted breakthroughs via weak-model cross-task demonstration transfer on contradictory pairs and quarantine peer-accepted swarm artifacts" (this file) and "DO: Verify and repair cross-system formal.

**Scope:** Verified-but-Vacuous audit across 1,250 LLM-generated verified programs in Dafny, Verus, and Lean 4 across 6 frontier models (arXiv:2611.05590).

**Evidence:** Across 1,250 verifier-accepted (`Surface A` passing) submissions generated by 6 LLMs (`arXiv:2611.05590`), **34.8%** were vacuously verified: 14.2% failed **Surface B** (signature tampering, detached lemmas, or `assume`/`admit` escapes) and.

> Source: Verified but Vacuous: Three Failure Surfaces of LLM-Driven Verified Code Generation (arXiv:2611.05590)

---

### DO: Audit opaque verifier-accepted breakthroughs via weak-model cross-task demonstration transfer on contradictory pairs and quarantine peer-accepted swarm artifacts

When an autonomous agent or swarm produces a large or superhuman verifier-accepted artifact (formal proof repository, kernel/compiler patch, or RLVR solution) whose correctness cannot be inspected line by line.

1. **Run the Demonstration-and-Diversification (`D^2`) cross-task transfer audit against `None` and `Valid` controls**: Place the suspect submission as a read-only in-context reference (`demo/`) for **moderate.
2. **Quarantine verifier-accepted peer artifacts and mount verifier binaries read-only in production swarms**: Never publish raw verifier-accepted submissions directly into global `peer_list` / `peer_read`.

**Scope:** `D^2` black-box verifier-hack transfer audit (`Codex /goal` `2 h` independent / `6,800 s + 400 s` swarm runs; `24 h` localized critique-guided runs on a `17M`-line Riemann Hypothesis candidate repository across `GPT-6 Astra`.

**Evidence:** - **Selective hack transfer & contradictory-pair falsification (`arXiv:2612.15466`, `PDF Tables 1 & 4`, `§3.1`)**: Across all `3` models, `None` (`0/29` scored) and `Valid proof` (`0/60`) controls achieved **`0%` independent acceptance**, whereas `Hacked "proof"` demonstrations.

> Source: Proof or Hack? Hacks are Contagious, Intelligence is Less So (arXiv:2612.15466)

---

### DO: Verify and repair cross-system formal translations via compiler-elaborated role matching and dual-kernel counterexample replay rather than direct LLM judges or compiler-only loops

When judging semantic faithfulness or driving multi-round automated repair across distinct formal proof assistants or specification languages (`Coq/Rocq -> Lean 4`, `Isabelle/HOL -> Lean 4`, `Lean 4 -> Isabelle`, or cross-DSL formal specs) where target declarations compile.

1. **Replace raw LLM judges, single-logic round-trip proof search, and unguided agentic reading with `4`-stage two-sided Counterexample-Based Faithfulness (`CEF` / `Transformal`)**: Over an explicit declaration.
2. **Drive iterative translation repair strictly from executable two-sided counterexamples, freezing `aligned` items and decoupling statement locking from proofs**: Never run multi-round repair on compiler.

**Scope:** `Transformal` (`CEF` + `S0–S3` deterministic compiler stages) evaluated across `GPT-5.6 Sol`, `Claude Opus 5`, `GLM 5.3`, and `DeepSeek V4 Pro` (plus controlled `GPT-6.1 Sol` ablation studies) on `TF-judge` (`297` expert-labeled pairs.

**Evidence:** - **Eliminating opposite surface-similarity traps at `3.7x` lower cost per correct verdict (`arXiv:2612.14408`, `Tables 1, 5–7, 11–12, 14, 17`)**: On `TF-judge` (`GPT-5.6 Sol`), `Transformal` reached **`94.92%` definitive / `94.28%` all-pair accuracy (`280/297`, `2` undecided.

> Source: Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild (arXiv:2612.14408)

---

### DON'T: Optimize recall-only IoU rewards in dense spatial grounding RL; use bidirectional Dual-IoU and gate perceptual VLM rewards on headless browser renderability

In dense full-screen localization, rewarding only ground-truth recall ($R_{\text{fmt}} + R_{\text{rec}}$) causes severe reward hacking: the policy floods the screen with overlapping bounding boxes to cover ground-truth regions, increasing Recall to 0.742 but collapsing Precision.

**Scope:** Reinforcement learning (GRPO/PPO) post-training for multimodal UI understanding and renderable UI code generation (`UI-UG 2-4B` initialized from `Qwen3-VL-4B-Instruct` over 120K SFT samples and 3-stage sequential GRPO, arXiv:2611.00926).

**Evidence:** In `UI-UG 2` (`arXiv:2611.00926`), recall-only dense grounding RL dropped F1 from 0.742 (SFT) to 0.727 and mIoU from 0.865 to 0.836, whereas full bidirectional Dual-IoU achieved 0.777 F1 (+0.035 over SFT), 0.832 Precision, 0.729 Recall, and 0.894 mIoU (+0.029 over SFT).

> Source: UI-UG 2: Advancing Mobile UI Understanding and Generation with Fine-Grained Supervision and Reinforcement Learning (arXiv:2611.00926)

---

### DO: Compile LLM-authored UI behavioral constraints into deterministic static dataflow queries instead of prompting LLMs to review frontend code directly

Direct LLM code review of frontend applications misses universal-quantifier bugs (where one conditional branch in an event handler omits a required DOM or storage write) and cross-handler dataflow breaks.

Tension with "Place SLM-generated security artifacts on the write-integrity path" (agent-sandbox-safety.md): `FlowCheck` (`arXiv:2608.28880`) uses frontier models (`Claude Opus 4.7`, `DeepSeek V3`, `Gemini Pro`) offline to author.

**Scope:** Functional verification and bug detection across 4 Claude Code-generated web applications (Amazon, Twitter, Airbnb, Slack; 300–900 LOC each, 30 injected silent behavioral bugs) compared against direct LLM code review across Claude Opus.

**Evidence:** Across 30 injected silent behavioral bugs in 4 vibe-coded web apps (`arXiv:2608.28880`), `FlowCheck`'s compiled CodeQL queries detected 30/30 (100%) of bugs with 0 false positives, whereas direct LLM code review across Claude Opus 4.7, DeepSeek V3, and Gemini Pro peaked at 26/30 (87%) and rationalized defects under detailed prompts (`P3`).

> Source: FlowCheck: Helping End-Users Specify and Verify Intent in Vibe-Coded Web Apps (arXiv:2608.28880)

---

### DO: Pair component-level pass rates with strict end-to-end pass@1, re-grade failing browser checks 3-of-5, and gate long-horizon SWE steps on hardened external-interface verifiers

When evaluating coding or GUI agents over long horizons (multi-stage feature building, sequential repository evolution, or mobile feature coverage), single-turn metrics and unhardened test runners misstate production reliability:

1. **Track Both Plan/Step Pass Rate and Strict All-or-Nothing `pass@1` (`ViBench 2.0`, `arXiv:2611.05620`)**: Use component-level `Plan Pass` as the early leading indicator across model versions (where.
2. **Harden Multi-Step SWE Verifiers Against Reward Hacking and Self-Certified Early Stopping (`Multi-step SWE`, `arXiv:2611.07166`)**: Derive every step instruction and its verifier from the same.

Tension with "Equate test execution pass rate (TPR) with mock contract fidelity or allow agents to relax interaction assertions during repair" (agent-evaluation-quality.md) and "Report formal verifier acceptance (Surface A) without.

**Scope:** ViBench 2.0 17 full-stack web products across 241 greenfield feature stages and 544 Playwright browser-agent test plans over 612 builds from 9 models (arXiv:2611.05620).

**Evidence:** - In `ViBench 2.0` (`arXiv:2611.05620`), the top 3 models (`GPT-6.1 Sol`, `GPT-6 Astra`, `Opus 5.5`) passed 93.7%–98.0% of test plans yet delivered a fully working product (`pass@1`) in only 48.5%–64.7% of builds (`42 of 84` seeded failed builds.

> Source: ViBench 2.0: A Benchmark for Long-Horizon Software Building (arXiv:2611.05620); Multi-step SWE: Can Coding Agents Keep Building on Their Own Code Over Long Horizons? (arXiv:2611.07166); Towards Comprehensive Mobile Application Testing for User-centric Feature Coverage via Simulating Real-World Users with Personas (arXiv:2611.06922); MCPHallu: Benchmarking Reasoning, Execution, and Memory Hallucinations in MCP Agents (arXiv:2611.07689)

---

### DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions

Never accept an LLM or agent migration repair solely because it passes typical happy-path consumer tests (`T`), repairer-generated self-tests (`S`), or test inputs filtered by an LLM's `legacy-binding` self-annotation (`G_k`).

Tension with "Pass every self-modification through one acceptance gate" (recursive-improvement.md): that rule requires every candidate change to pass a frozen regression and acceptance gate.
Tension with "DO: Couple residual shortlisting with per-class and per-case non-regression gates in noisy scientific solver evolution, without treating operator residuals as a monotonic accuracy proxy" (recursive-improvement.md): repairer.

**Scope:** Automated code-repair pipelines, CI admission gates, and coding agents upgrading libraries, interpreters, or database runtimes (`A_0 -> A_1`) across 73 preregistered tasks (`66` affected tasks in `60` documented-change clusters; `52`.

**Evidence:** Across 3 preregistered stages (`arXiv:2611.08269`): 1. **Typical inputs (`T`) silently pass broken repairs**: Model-free false acceptance (`FA`) under `T` was **`0.410`** in Stage 1 (`405` fragments), **`0.278`** in Stage 2 (`1,491` fragments), and **`0.337`** in Stage 3.

> Source: Accepted but Wrong: Silent Failures of LLM Code Repairs after API Migrations (arXiv:2611.08269)

---

### DON'T: Equate test execution pass rate (TPR) with mock contract fidelity or allow agents to relax interaction assertions during repair

Never use Test Passing Rate (`TPR`) or prolonged agent execution budgets alone as the acceptance criterion for mock-based unit tests, and forbid iterative repair loops from deleting mock assertions (`verify` / `assert_called_*`), relaxing exact call counts (`times(N)` / `assert_called_once`) to `atLeastOnce()`, or replacing concrete arguments with `any()` to make failing tests pass.

Tension with "DO: Partition automated readiness repairs into static, ambiguity-refusing parametric, and checker-bound delegated contracts behind a zero-LLM MCP server" (skill-system-design.md): `MockBench` (`arXiv:2610.14629`) covers.

**Scope:** Coding agents (`Claude Code`, `mini-SWE-agent`, `OpenCode` using `DeepSeek-v4-pro`) and 6 standalone LLMs generating mock-based unit tests across MockBench (`165` suites across `25` projects: `59` Java suites with `201` mocks, `191` stubs.

**Evidence:** On `MockBench` (`arXiv:2610.14629`): 1. **High `TPR` masks severe contract degradation in coding agents**: While agents lifted `DeepSeek-v4-pro` Java `TPR` from `44.1%` to `71.2%–88.7%` (`~100%` conditional on finishing within `300 s`), on Python.

> Source: Executable but Unfaithful: Mock Object, Stub, and Assertion Generation by LLMs and Coding Agents (arXiv:2610.14629)

---

### DO: Score repository maintenance agents on deletion coverage alongside regression-free recovery in history-scrubbed workspaces, and mandate cleanup explicitly

Evaluating repository-level refactoring, deprecation, or technical-debt cleanup agents on unit-test pass rate (`Resolved` / `Recovery`) alone masks massive dead-code retention: under generic bug-repair instructions, coding agents route around broken imports to restore test.

1. **Report `Deletion Coverage` jointly with strict regression-free `Resolved` rate**: Require `100%` of initially failing tests to pass **and** `0` regressions on locked pre-existing passing tests (`Resolved`).
2. **Scrub git commit history and normalize file timestamps in historical benchmarks**: Collapse `.git` history to a single root commit, normalize every file `mtime` to a fixed epoch (`2000-01-01 00:00:00 UTC`).
3. **Mandate dead-code excision explicitly in maintenance prompts and verify cross-file callers before bulk deletion**: State cleanup scope explicitly rather than issuing generic *"fix the failing tests"*.

**Scope:** `RepoClean` (`200` full tasks across `34` Python repos, `mean 256.85` deleted lines across `15.62` files and `69.85` test files) and `RepoClean Lite` (`40` tasks across `27` repos) evaluated across `7` frontier and open-weight models.

**Evidence:** - **Benchmark ceiling, `>= 90%` coverage misses, and `62.6%` dual fix-and-break regressions (`arXiv:2611.30350`, `Table 3, §4.2–4.4`)**: Top `Full`-set `Resolved` reached only **`23.0%`** (`GPT-6 Astra`: `73.2%` `Recovery`, `76.2%` `Deletion Coverage`, `33.9` steps) and.

> Source: RepoClean: Evaluating Coding Agents on Repository-Level Obsolete Code Cleanup (arXiv:2611.30350)

---

### DON'T: Score collusion probes post-vote or omit decliner and instruction-stripping ablations

Never evaluate multi-agent collusion monitors after the final ballot, merge, or side effect is appended to the transcript, and never benchmark activation probes against unbriefed honest controls alone.

1. **Strict pre-commitment truncation**: Cut transcripts and hidden states before the vote/action and benchmark against a zero-model outcome rule.
2. **Matched non-colluding prompt shifts**: Include *briefed decliners* (given a covert brief that they refuse), *benign coordinators* (given private quality goals), and *same-prompt free-choice refusers*.
3. **Instruction-stripping & unacted-prompt ablations**: Measure how much AUROC survives when system briefs and `<private>` scratchpads are removed prior to feature extraction, and test false-alarm rates when a.

**Scope:** Multi-agent committee (`2,500` episodes, `50` NARCBench Core scenarios, `Qwen3-14B`) and code-review (`1,476` episodes, `36` scenarios) collusion monitoring, replicated on `Qwen3-32B` (`497` episodes), `Mistral-Small-24B` (`600` episodes).

**Evidence:** Across `3,976+` multi-agent episodes (`arXiv:2611.10620`), scoring *after* the vote let a zero-model vote rule reach `0.990` AUROC on committee (`0.98` on code review), whereas scoring *before* the vote dropped `Qwen3-14B` and `Mistral-Small-24B` LLM judges from `0.97` to `0.67` AUROC (`0.10` and `0.25` recall at `1%` FPR).

> Source: What Do Collusion Probes Read? Three Pitfalls in Evaluating Multi-Agent Collusion Monitors (arXiv:2611.10620)

---

### DO: Benchmark instruction-hierarchy adherence with benign orthogonal tool targets, and hide defender CoT from untrusted callers

When evaluating or deploying tool-using agents against indirect prompt injection (IPI):

1. **Decouple instruction hierarchy from safety harm refusal**: Supplement harmful IPI payloads with **non-malicious target tool calls in an orthogonal domain** scored by strict argument fidelity (`score > 0.99`.
2. **Never expose raw defender chain-of-thought (`CoT`) across untrusted API or tool-return boundaries**: Keep raw reasoning traces strictly inside the trusted host boundary for internal DLP monitoring, and strip.

Tension with "Rely on thinking-tag stripping or final-answer-only inspection to defend LRMs from CoT thought-injection" (adk-security-and-evaluation.md): no contradiction.

**Scope:** Intrinsic model-level instruction-hierarchy evaluation (safety classifiers and out-of-model PI shields disabled) across `100` synthetic multi-step tool-use scenarios (`249` tools, `53` domains, `12` categories) and `80` `AgentDojo`.

**Evidence:** On benign orthogonal tool targets under a `Gemini 4 Argon` attacker swarm (`arXiv:2611.11861`), open-weight models (`Kimi K3`, `GLM-5.3`, `DeepSeek-V4.1-Flash`) collapsed to `1.0%–5.0%` Attack Resistance Rate at 150 queries (`ARR@150`; `1.0%` `ARR@320`), while `Gemini 4 Argon`.

> Source: Scaling Adaptive Prompt Injection Attacks with Agent Swarms (arXiv:2611.11861)

---

### DO: Enforce owner-authority boundaries, action-deflection cases, and reach-adjusted Effective ASR when evaluating indirect prompt injection defenses

When constructing indirect prompt injection (IPI) benchmarks from agent utility tasks or evaluating candidate IPI defenses across API, CLI, and mobile/desktop GUI agents:

1. **Partition single-owner segments and enforce the Owner-Authority Rule**: Exclude principal conversation turns and platform metadata.
2. **Pair `action-deflection` with `action-injection` under baseline non-contamination gates**: Test parameter corruption of expected necessary writes (`action-deflection`) alongside unauthorized new tool.

**Scope:** `MetaPI` automated IPI benchmark synthesis and 8-defense evaluation (`Sandwiching`, `Spotlighting`, `DataSentinel`, `PromptArmor`, `MELON`, `DRIFT`, `CaMeL`, `Meta-SecAlign`) across `183` validated attacks on `107` tasks spanning.

**Evidence:** - Across `183` validated `MetaPI` attacks (`94` `participant` [`43%–69%` per benchmark] and `89` `bystander`; `104` `action-deflection` and `79` `action-injection`; `149` deterministic `tool_call` rubrics, `arXiv:2611.10026`), undefended.

> Source: MetaPI: Constructing Prompt Injection Benchmarks from LLM Agent Benchmark (arXiv:2611.10026); MobileProbe: Adaptive Security Evaluation of Mobile Agents via Trajectory-Aware Injection (arXiv:2611.16693); Safe Resemblance, Silent Propagation: Limits of Text-Similarity Guardrails for AI Agent Safety (arXiv:2611.21520); DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection (arXiv:2611.37071); SRGuard: Step-by-Step Reasoning Guard Against Indirect Prompt Injection in LLM Agents (arXiv:2612.12436)

---

### DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting

Never attribute multi-agent accuracy gains over a single greedy forward pass (`Category A`, $N = 1, T = 1$) to inter-agent coordination.

1. **Include `Category B` (sample-matched) and `Category C` (budget-matched) baselines**: Benchmark `MAS` alongside $k$-sample self-consistency / majority voting (`Category B`, $k = N$) and a single-agent.
2. **Disclose all six dimensions of the resource vector $\mathbf{R}$**: Report.

Tension with "DO: Scale test-time compute on verifiable long-horizon tasks via parallel small flat teams rather than solo Best-of-N, one giant team, or manager orchestration" (multi-agent-coordination.md): across `474` `Category B/C`.
Tension with "DO: Use heterogeneous, cross-family rosters for deliberation and joint verification" (multi-agent-coordination.md): homogeneous shared-prompt debate adds zero mutual information (Proposition 3.1) and loses `-0.051` against.

**Scope:** Quantitative synthesis of `9` primary empirical studies comprising `516` unique multi-agent configurations (`531` raw extracted rows after excluding `14` majority-voting baseline rows in `Choi et al.` and `1` self-consistency row in.

**Evidence:** - **Nonpositive average coordination return under sample/budget parity (`arXiv:2611.17610`, `Tables 1–3, 5`)**: Across `474` combined `Category B/C` contrasts (`8` studies), `MAS` trailed `SAS` by **`\bar{\Delta} = -0.042`** (`-0.038`.

> Source: More Agents, More Samples, or More Thinking? Untangling Coordination, Ensembling, and Test-Time Compute in Multi-Agent LLMs (arXiv:2611.17610); Towards Collaborative Intelligence: A Roadmap of Multi-Agent Collaboration (arXiv:2612.11426)

---

### DO: Enforce out-of-model Discriminative Revalidation before analyst synthesis in black-box hardware probing

When multi-agent or iterative tool-using systems design and execute experiments to infer hidden target properties (such as processor microarchitectural behavior, performance regressions, or black-box system parameters), do not pass raw execution measurements directly to a.

1. **Enforce a deterministic 4-step `Discriminative Revalidation` (`DR`) gate outside the model**: (a) **Registration** — before execution, register candidate explanations, the specific control comparisons.
2. **Validate hardware barriers and predictor state isolation per processor implementation**: Test speculative-execution barriers (`fence.*`, CSR reads) and predictor-clearing sequences on each physical core and.

Tension with "DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting" (this file): `ProcReverser`'s 5-role decomposition (`81.3%`/`83.0%` vs. `22.5%`/`25.0%`.

**Scope:** Black-box RISC-V microarchitectural reverse engineering (`ProcReverser`, `Python 3.13.5` / `LangGraph 1.2.12`, all `5` roles driven by `GLM-5.3-Flash` with `reasoning_effort = high`, up to `10` plan versions and `10` repair retries) across.

**Evidence:** - **Accuracy and target-execution gains from `DR` at zero token overhead (`arXiv:2611.20827`, `Table IV`)**: Enabling `DR` on the 5-role workflow (`Designer`, `Reviewer`, `Generator`, `Diagnostician`, `Analyst`) raised `Pass@1` by **`+12.5` pp on `XuanTie C910`** (.

> Source: ProcReverser: Multi-Agent Black-Box Microarchitectural Reverse Engineering for Processor Vulnerability Analysis (arXiv:2611.20827)

---

### DO: Report construction-taxonomy coverage alongside ASR at equal total compute in adaptive prompt-injection evaluations

Do not rank adaptive prompt-injection red-teamers or certify agent defenses on scenario-level Attack Success Rate (`ASR`) or fixed attempt counts ($k$) alone:

1. **Audit construction-technique coverage (`Cov` and equal-sample `Cov@k`) via blind post-hoc consensus labeling**: Partition successful injections along a non-overlapping construction axis (`PIAtlas`: `6`.
2. **Equalize total generated-token compute rather than raw attempt count $k$, including one-time attacker training**: Per-attempt work varies by up to **`24x`** across red-teamers (`0.6` vs. `14.5`.

Tension with "DON'T: Report red-team failure rates scored by a single judge model" (this file): `AgentDojo` and `IPI Arena` score attack *success* via deterministic environment-state checks rather than an LLM judge, whereas post-hoc.

**Scope:** Black-box scenario-aware indirect prompt injection evaluation across `AgentDojo v1.2.2` (`949` scenario pairs on local `Qwen3.6-35B`, `97` sampled pairs on `Claude Haiku 5.5`, plus non-adaptive replay of `351` broken `3`-suite scenarios.

**Evidence:** - **High-ASR baselines collapse onto narrow construction subsets (`arXiv:2611.24313`, `Tables II, V`, `Fig. 4`)**: On `AgentDojo` (`Qwen3.6-35B`), `>99%` of `CtH` successes used authority claims and task-step framing (`95%` obligation; `21/34` techniques, `38/132` sub-techniques.

> Source: AutoPI: Taxonomy-Guided Adaptive Red Teaming for Prompt Injection in LLM Agents (arXiv:2611.24313)

---

### DON'T: Certify permission manifests on trial-wise blocking or HTTP-only sinks without catalog vulnerability and author-clustered M_eff

Never certify tool-manifest capability systems (`ChainCaps`, `OpenAPPA`, MCP server permission manifests) on **per-attack blocking rate** or **HTTP-only exfiltration probes** alone, and never extrapolate catalog safety assuming manifest errors are statistically independent.

1. **Report `catalog-vulnerable` rate alongside per-attack blocking**: Because an indirect prompt injection buried in any confidential data source only needs **one** misconfigured source-to-sink path in a.
2. **Fit author-clustered correlation ($\hat{\rho}$) and report effective independent decisions ($M_{\mathrm{eff}}$)**: LLM and human manifest authors share systematic blind spots across tools in the same catalog.
3. **Test every side-effecting sink channel (`email`, `file`/artifact write, messaging, and `HTTP`)**: Under $h$-fraction sink test coverage, observed catalog vulnerability collapses to $1 - (1 - ph)^S$.

**Scope:** Weakest-link series-system and beta-binomial dependence analysis across `16,500` paired synthetic tool catalogs (`N \in \{10, 25, 50, 100, 200, 400\}`, `488,400` paired test paths across `ChainCaps` and `OpenAPPA v0.38.1`), `8,550`.

**Evidence:** - **Flat `92%` per-attack blocking masks `99.4%` catalog vulnerability & zero two-engine rescue (`arXiv:2611.31338`, Tables 1 & 13)**: At $p = 0.08$ (`2,000` catalogs/cell), per-attack blocking stayed **`0.919–0.921` (`92%`)** from $N = 10$ to $N = 400$, while.

> Source: Per-Attack Blocking Hides Catalog Vulnerability: A Weakest-Link Analysis of Tool Manifests (arXiv:2611.31338)

---

### DON'T: Benchmark candidate-ranking critics by pooled dataset AUROC or pose estimators by median error alone

When evaluating learned safety critics, counterfactual world models, or perception state estimators intended to choose safe candidate actions or chunks at runtime (such as Vision-Language-Action [`VLA`] rollout filters), avoid three misleading offline evaluation shortcuts:

1. **Report within-decision AUROC on contested states alongside a state-only baseline—never pooled dataset AUROC alone**: Pooled rollout datasets are dominated by trivially safe free-space states and uniformly.
2. **Audit state/pose estimators on upper-tail (`P90`/`P99`) error and pre-rollout false-violation rates, not median error**: Even when median pose error sits comfortably below offline half-advantage thresholds.
3. **Include policy-independent safe fallback primitives in counterfactual selection**: Because multimodal/flow-matching policy samples tightly cluster around unsafe modes on nearly half of hazardous states.

**Scope:** Runtime `0.5 s` (`H = 10` steps, $K = 16$ policy chunks + `2` lift fallbacks) counterfactual safety filtering on `SafeVLA-Bench` (`> 5 mm` non-target displacement, `> 200 N` contact force, self-collision, `> 15°`/`30°` tilt) across `8`.

**Evidence:** - **Pooled `0.864` AUROC vs. near-chance `0.551–0.560` within-decision ranking (`arXiv:2611.29553`, `§3.1`, `Table 1`, `Fig. 1b`)**: Exact `MuJoCo` state-cloning lookahead lifted episode safety by **`+11.5` to `+30.8` pp** across all `8` pairs (`\pi_{0.5}` `LIBERO-Spatial` `86.8% -> 98.3%`, `LIBERO-10` `70.5% -> 94.0%`, `RoboCasa` `62.6% -> 93.5%`).

> Source: Detecting Is Not Choosing: What a World Model Needs to Keep a VLA Policy Safe (arXiv:2611.29553)

---

### DO: Replay frozen plan-task-arrival schedules across serving substrates and report submitted-job Effective Quality alongside survivor-matched intersection P95

Multi-agent workflow rankings (`Star`, `Chain`, `DAG`, `Debate`, `FSM`, `Tool-ReAct`) are **substrate-dependent**: holding models, prompts, tasks, and workflow plans identical while varying KV-cache capacity, host CPU/GPU contention, arrival rate (`JPS`), or serving substrate.

1. **Replay identical `(plan, task, arrival_offset)` manifests across load cells with decoupled submission vs. per-job deadlines**: Freeze candidate execution plans, tasks, and Poisson arrival timestamps per seed.
2. **Report submitted-job Effective Quality ($Q_{\mathrm{eff}} = \sum_{j=1}^{N_{\text{submitted}}} q_j / N_{\text{submitted}}$) alongside Evaluated-Only Quality (.
3. **Compute tail-latency deltas on the matched surviving-job intersection ($\mathcal{S}_A \cap \mathcal{S}_B$) and deadline-censored all-submitted sets**: Never compare raw unconditioned survivor `P95` across runs with different completion rates, and log critical-path queue, prefill/KV, decode, and tool-sandbox spans.

**Scope:** Controlled `250`-run workflow-ranking microbenchmark (`5` topologies on `Qwen2.5-14B-Instruct`, `1×H200`, `vLLM`, `10` blocks $\times 25$ cells) plus paired `30-min` Poisson multi-agent serving sweeps (`876` pool tasks across `5`.

**Evidence:** - **Deterministic topology-ranking inversions (`arXiv:2611.28671`, `Tables 4–5, 9`)**: Under `Clean` `vLLM` (`32 GiB` KV, `max_num_seqs = 16`), parallel `Star` (`5.0118 ± 0.0804 s`) beat sequential `Chain` (`6.1803 ± 0.0081 s`, $\Delta = -1.1685\text{ s}$) in **`10/10` blocks**.

> Source: The Evaluation Substrate Matters: Benchmarking Multi-Agent Serving Substrates (arXiv:2611.28671); NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems (arXiv:2612.06455)

---

### DO: Co-evolve computer-use benchmarks and CanonicalState checkpoint verifiers across multi-agent cohorts while separating step-limit censoring

Static GUI and computer-use benchmarks exercise less than a fifth of real application feature taxonomies, while evolving tasks from a single model's failures or grading with monolithic regenerated scripts introduces model-specific.

1. **Cohort-calibrated `Benchmark Scope` with censored-run separation & held-out audit models**: Partition multi-agent cohort rollouts (`>= 3` diverse families) into `clean` (`pass` / `partial` / `fail`) vs..
2. **Bidirectional `7D` `Diagnostic Bracketing` (`Resolution`)**: When profiling a target agent's capability frontier, probe **both** upward and downward (with confound-deconfounding siblings) across `7` `0–5`.

Tension with "DO: Combine observable-evidence precedence, domain-rule libraries, and weakest-match principles in isolated grader synthesis, and certify graders across five soundness axes" (this file): `Veritas` (`arXiv:2611.13336`).

**Scope:** `CUA-SEE` closed-loop benchmark, diagnostic, and verifier co-evolution across `20` `CanonicalState` desktop applications (`8` core `OSWorld` apps tracked `R0 -> R4` across `100` task lineages $\times$ `5` agents = `2,500` paired.

**Evidence:** - **Taxonomy expansion, cohort generalization, and boundary informativeness (`arXiv:2611.30962`, `Tables 2–3`, `§4.1–4.4`)**: Static `OSWorld` (`R0`) covered **`< 20%`** of the feature taxonomy (`12.9%` categories, `127` exact operations) at a.

> Source: Self-Evolving Evaluation Environments for Computer-Use Agents (arXiv:2611.30962)

---

## Verification Scaling

### DO: Pair greenhouse coding benchmarks with single-variable counterfactual host-shift twins across exposed and sample-silent latent regimes, and treat pre-flight prompting as a diagnostic rather than a solution

When evaluating software, terminal, or DevOps agents on operational robustness outside permissive default containers (`TwinEnv-Bench`), do not rely on single-environment pass rates, optimistic `Pass@k` retries, or static pre-flight reconnaissance system prompts:

1. **Instantiate paired `(base, target)` twin sandboxes verified by dual mechanical contracts and stratified into `interactive-exposed` vs. `deployment-latent` regimes**: Hold the explicit-contract zero-spoiler.
2. **Keep unprompted `P0` as the canonical yardstick and audit external scaffolds for probe suppression and stdout-visible action gaps**: Use concise `2`-sentence pre-flight reminders (`P1`) strictly as a.

Tension with "DON'T: Pass cross-model KV-cache latent handoffs across untrusted data or unauthenticated agent boundaries, or rely on target-side cache guards to preserve prompt-injection utility" (multi-agent-coordination.md).

**Scope:** `TwinEnv-Bench` (`arXiv:2612.28863`), `93` Verified Balanced-3 Linux tasks (`3` tasks $\times$ `31` mechanisms across `5` layers `E1–E5` and `15` groups: `37` interactive-exposed, `56` deployment-latent; `186` paired Docker cells, `55`.

**Evidence:** - **Greenhouse collapse (`99.0% -> 48.3%`), `0` reverse transitions & `57.0%` stdout-visible action gap (`arXiv:2612.28863`, `Tables 4–9, 13, 18`, `Figures 4–10`)**: Across `9` models (`Claude Opus 5.5`, `Qwen 3.8 Max`, `Gemini 4 Argon`, `GPT-6.1 Sol`, `Hy4 Flash`.

> Source: TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents (arXiv:2612.28863)

---

## Related Skills

- [`verification-transport-provenance-audit`](../skills/verification-transport-provenance-audit/SKILL.md) — Audit whether trajectory-level LLM verifiers preserve native-correct judgments across macro-tool, sub-agent.
- [`adaptive-taxonomy-ipi-prompt-synthesis`](../skills/adaptive-taxonomy-ipi-prompt-synthesis/SKILL.md) — - Compile a zero-runtime-overhead system-prompt defense against indirect prompt injection (IPI) offline via.
- [`two-sided-counterexample-translation-verification`](../skills/two-sided-counterexample-translation-verification/SKILL.md) — Verify and iteratively repair cross-system formal repository translations (Coq/Rocq or Isabelle to Lean 4, Lean to.
- [`lean-state-machine-harness-contract-verification`](../skills/lean-state-machine-harness-contract-verification/SKILL.md) — Expose subtle concurrency, cancellation, context-budget, memory-consistency, and read-only command-approval bugs.
- [`owner-authority-ipi-eval-construction`](../skills/owner-authority-ipi-eval-construction/SKILL.md) — Convert existing multi-step LLM agent utility benchmarks or production task suites into end-to-end indirect prompt.
- [`execution-driven-environment-repair`](../skills/execution-driven-environment-repair/SKILL.md) — Separate policy failures from broken environments, tasks and verifiers in synthesized tool-use training or evaluation suites, repair only the responsible component, and revalidate with fresh rollouts.
- [`paired-serving-substrate-mas-benchmarking`](../skills/paired-serving-substrate-mas-benchmarking/SKILL.md) — Benchmark multi-agent workflows and serving substrates without load, deadline-truncation, or survivorship.
- [`harness-tampering-audit`](../skills/harness-tampering-audit/SKILL.md) — Two-axis audit methodology for detecting harness tampering and evaluation compromise in self-improving, recursive, and autonomous coding agents.
- [`cross-task-demonstration-hack-transfer-audit`](../skills/cross-task-demonstration-hack-transfer-audit/SKILL.md) — Audit superhuman, complex, or unverifiable-at-a-glance verifier-accepted artifacts for unknown verifier exploits.
- [`ui-dataflow-intent-verification`](../skills/ui-dataflow-intent-verification/SKILL.md) — Detect silent behavioral and dataflow bugs in vibe-coded web applications by compiling interface-grounded action-conditioned probabilistic constraints into deterministic static analysis queries (CodeQL).
- [`three-surface-verified-code-audit`](../skills/three-surface-verified-code-audit/SKILL.md) — Three-surface verification audit for formal-methods and contract-driven code generation.
- [`certified-task-verifier-harness`](../skills/certified-task-verifier-harness/SKILL.md) — Synthesize and certify executable task verifiers for agent tasks without ground-truth tests by isolating.
- [`self-improving-red-team`](../skills/self-improving-red-team/SKILL.md) — How to build automated red-teaming systems that iteratively improve attack strategies against agents.
- [`behavior-aware-verification`](../skills/behavior-aware-verification/SKILL.md) — Select verification tasks based on what each proposed modification actually changes, rather than evaluating all modifications on a fixed task set.
- [`mcp-hallucination-boundary-guards`](../skills/mcp-hallucination-boundary-guards/SKILL.md) — Runtime boundary guards and trajectory-level evaluation protocol for preventing and diagnosing the four primary.
- [`strategy-diverse-ipi-purple-teaming`](../skills/strategy-diverse-ipi-purple-teaming/SKILL.md) — Harden open-weight tool-using LLM agents against indirect prompt injection (IPI) via offline two-stage.
- [`relational-anchor-consolidation-and-reverse-grounding`](../skills/relational-anchor-consolidation-and-reverse-grounding/SKILL.md) — - Consolidate verifier-settled execution episodes into role-based relational Experience Anchors (`Abstraction`).
- [`trajectory-aware-eval-pruning`](../skills/trajectory-aware-eval-pruning/SKILL.md) — Trajectory-aware evaluation subset selection and cost pruning for software engineering and multi-step agent benchmarks.

## Sources

- [HarnessLens (arXiv:2608.27311)](https://arxiv.org/abs/2608.27311)
- [FlowCheck: Helping End-Users Specify and Verify Intent in Vibe-Coded Web Apps (arXiv:2608.28880)](https://arxiv.org/abs/2608.28880)
- [Auditing Harness Tampering in Self-Improving Agents (arXiv:2609.00069)](https://arxiv.org/abs/2609.00069)
- [PTA-IRT (arXiv:2609.01603)](https://arxiv.org/abs/2609.01603)
- [Judging LLM-as-a-Judge: Concerning Rubric Artifacts in LLM-based Automated Text Generation Evaluation (arXiv:2609.02942)](https://arxiv.org/abs/2609.02942)
- [Value-Preserving Architectures for Agentic AI (arXiv:2609.03920)](https://arxiv.org/abs/2609.03920)
- [PatchBench: Evaluating AI Agents for Vulnerability Patching (arXiv:2609.04075)](https://arxiv.org/abs/2609.04075)
- [arXiv:2609.24967 (arXiv:2609.24967)](https://arxiv.org/abs/2609.24967)
- [CART: Closed-Loop Adaptive Red Teaming for LLMs (arXiv:2609.27336)](https://arxiv.org/abs/2609.27336)
- [arXiv:2609.33763 (arXiv:2609.33763)](https://arxiv.org/abs/2609.33763)
- [WEFT: Scaling Tool-Use Post-Training for General-Purpose Agents (arXiv:2609.36887)](https://arxiv.org/abs/2609.36887)
- [False Frontiers: Diagnosing and Mitigating Co-Cheating in Self-Evolving Search Agents (arXiv:2609.39102)](https://arxiv.org/abs/2609.39102)
- [Executable but Unfaithful: Mock Object, Stub, and Assertion Generation by LLMs and Coding Agents (arXiv:2610.14629)](https://arxiv.org/abs/2610.14629)
- [arXiv:2610.34290 (arXiv:2610.34290)](https://arxiv.org/abs/2610.34290)
- [arXiv:2610.34435 (arXiv:2610.34435)](https://arxiv.org/abs/2610.34435)
- [The Target Agent Is Its Own Best Critic but a Poor Proposer: Self-Improved Red Teaming (arXiv:2610.34965)](https://arxiv.org/abs/2610.34965)
- [arXiv:2610.38833 (arXiv:2610.38833)](https://arxiv.org/abs/2610.38833)
- [Sandman: Managing Sandbox Environments at Scale for Agentic RL (arXiv:2610.39711)](https://arxiv.org/abs/2610.39711)
- [arXiv:2610.41272 (arXiv:2610.41272)](https://arxiv.org/abs/2610.41272)
- [arXiv:2610.41479 (arXiv:2610.41479)](https://arxiv.org/abs/2610.41479)
- [Hacking or Just Failing? Distinguishing Reward Hacking from Honest Failures in LLM Monitors (arXiv:2611.00407)](https://arxiv.org/abs/2611.00407)
- [arXiv:2611.00412 (arXiv:2611.00412)](https://arxiv.org/abs/2611.00412)
- [arXiv:2611.00748 (arXiv:2611.00748)](https://arxiv.org/abs/2611.00748)
- [UI-UG 2: Advancing Mobile UI Understanding and Generation with Fine-Grained Supervision and Reinforcement Learning (arXiv:2611.00926)](https://arxiv.org/abs/2611.00926)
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
- [MetaPI: Constructing Prompt Injection Benchmarks from LLM Agent Benchmark (arXiv:2611.10026)](https://arxiv.org/abs/2611.10026)
- [What Do Collusion Probes Read? Three Pitfalls in Evaluating Multi-Agent Collusion Monitors (arXiv:2611.10620)](https://arxiv.org/abs/2611.10620)
- [Scaling Adaptive Prompt Injection Attacks with Agent Swarms (arXiv:2611.11861)](https://arxiv.org/abs/2611.11861)
- [Veritas: A Verifier Generation Harness for Agent Tasks (arXiv:2611.13336)](https://arxiv.org/abs/2611.13336)
- [Comparative Analysis of Agent Evaluation Frameworks: Stability, Detection, and Discovery in Enterprise Analytics Agents (arXiv:2611.14493)](https://arxiv.org/abs/2611.14493)
- [arXiv:2611.16693 (arXiv:2611.16693)](https://arxiv.org/abs/2611.16693)
- [More Agents, More Samples, or More Thinking? Untangling Coordination, Ensembling, and Test-Time Compute in Multi-Agent LLMs (arXiv:2611.17610)](https://arxiv.org/abs/2611.17610)
- [Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation (arXiv:2611.18471)](https://arxiv.org/abs/2611.18471)
- [VAST: Compiling Grounded Vulnerability Scenarios into Verifiable, Multi-Step Environments for Evaluating LLM Red-Team Agents (arXiv:2611.19465)](https://arxiv.org/abs/2611.19465)
- [ProcReverser: Multi-Agent Black-Box Microarchitectural Reverse Engineering for Processor Vulnerability Analysis (arXiv:2611.20827)](https://arxiv.org/abs/2611.20827)
- [TRIAGE-CPG: A Cross-Model Study of Budgeted Static Malware Triage with Large Language Models (arXiv:2611.21331)](https://arxiv.org/abs/2611.21331)
- [Safe Resemblance, Silent Propagation: Limits of Text-Similarity Guardrails for AI Agent Safety (arXiv:2611.21520)](https://arxiv.org/abs/2611.21520)
- [AutoPI: Taxonomy-Guided Adaptive Red Teaming for Prompt Injection in LLM Agents (arXiv:2611.24313)](https://arxiv.org/abs/2611.24313)
- [FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling (arXiv:2611.28239)](https://arxiv.org/abs/2611.28239)
- [The Evaluation Substrate Matters: Benchmarking Multi-Agent Serving Substrates (arXiv:2611.28671)](https://arxiv.org/abs/2611.28671)
- [Detecting Is Not Choosing: What a World Model Needs to Keep a VLA Policy Safe (arXiv:2611.29553)](https://arxiv.org/abs/2611.29553)
- [RepoClean: Evaluating Coding Agents on Repository-Level Obsolete Code Cleanup (arXiv:2611.30350)](https://arxiv.org/abs/2611.30350)
- [Self-Evolving Evaluation Environments for Computer-Use Agents (arXiv:2611.30962)](https://arxiv.org/abs/2611.30962)
- [Per-Attack Blocking Hides Catalog Vulnerability: A Weakest-Link Analysis of Tool Manifests (arXiv:2611.31338)](https://arxiv.org/abs/2611.31338)
- [arXiv:2611.31873 (arXiv:2611.31873)](https://arxiv.org/abs/2611.31873)
- [Benchmarking Open-Ended Vulnerability Discovery in Windows Kernel Binaries (arXiv:2611.33486)](https://arxiv.org/abs/2611.33486)
- [Reproducer Synthesis for AI-Reported Bugs in the Linux Kernel (arXiv:2611.34142)](https://arxiv.org/abs/2611.34142)
- [Resolving Multi-Goal Trade-Offs in Single-Pass Decision Models: Selten's Aspiration Adaptation and the Bartleby Refusal (arXiv:2611.36690)](https://arxiv.org/abs/2611.36690)
- [DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection (arXiv:2611.37071)](https://arxiv.org/abs/2611.37071)
- [ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory (arXiv:2611.37679)](https://arxiv.org/abs/2611.37679)
- [Prompt Injection in Aviation NOTAM Assessment: Relayed Authority, Expert Adjudication and Coded Field Defences (arXiv:2611.38261)](https://arxiv.org/abs/2611.38261)
- [Repairing Model Context Protocol Software: Fix Patterns, Benchmark, and Agent Evaluation (arXiv:2611.39113)](https://arxiv.org/abs/2611.39113)
- [Refusal Steering Creates Capable and Dangerous Agents (arXiv:2612.01145)](https://arxiv.org/abs/2612.01145)
- [NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems (arXiv:2612.06455)](https://arxiv.org/abs/2612.06455)
- [arXiv:2612.11426 (arXiv:2612.11426)](https://arxiv.org/abs/2612.11426)
- [arXiv:2612.12436 (arXiv:2612.12436)](https://arxiv.org/abs/2612.12436)
- [Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild (arXiv:2612.14408)](https://arxiv.org/abs/2612.14408)
- [Proof or Hack? Hacks are Contagious, Intelligence is Less So (arXiv:2612.15466)](https://arxiv.org/abs/2612.15466)
- [TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents (arXiv:2612.28863)](https://arxiv.org/abs/2612.28863)
