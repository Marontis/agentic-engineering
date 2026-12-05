<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Bounded, Human-Gated Factory RSI Across Projects: Cross-Repo Rule Porting, Silent Gate Defects & Operator Load

**Paper**: *From Software Factory to Solution Factory: Bounded, Human-Gated Recursive Self-Improvement of an LLM Agent Pipeline Across Projects* (`arXiv:2611.38501`)  
**Authors**: Qiyu Zhang (School of Information Technology, Nanyang Polytechnic, Singapore)  
**Category**: `cs.SE` (2026-11-28)  
**Triage**: **Research Brief** (`20`-day single-operator empirical observational study and Poisson confounding analysis of a human-gated multi-project LLM software/solution factory across `6` pinned git repositories, `709` commits, `127` merged tasks, `104` pitfall rules, `123` ported copies, `96` proposals, and `10` silent gate defects)

---

## Why Not a Standalone Skill?

`arXiv:2611.38501` measures a production **bounded, human-gated recursive self-improvement (`RSI`)** loop (`V_j = (S_j, R_j)`, `S_j = S_{j-1} \oplus A_j`, `R_j = R_{j-1} \cup \mathrm{port}(R(p_j))`) across `6` lineage-related git repositories over `20` days. Rather than introducing a standalone subtask procedure beyond existing Praxis verifier-certification and principle-evolution skills—such as [`failure-grounded-security-principle-evolution`](../skills/failure-grounded-security-principle-evolution/SKILL.md) (`PRECEPT`, `arXiv:2611.33519`), [`certified-task-verifier-harness`](../skills/certified-task-verifier-harness/SKILL.md) (`arXiv:2611.13336`), and [`harness-tampering-audit`](../skills/harness-tampering-audit/SKILL.md) (`arXiv:2609.00069`)—its core value lies in **honest empirical measurements (including two pre-registered negative results), a closed-form Poisson failure-frequency confounding proof, and a `10`-defect audit of the loop's own deterministic acceptance gates**. Per `skill-design-methodology` (avoiding monolithic pipeline skills and preserving diagnostic/empirical studies as briefs), this paper belongs as a **Research Brief** backing concrete verifier-auditing, recurrence-normalization, and human-load rules in [`recursive-improvement.md`](../rules/recursive-improvement.md).

---

## 1. Architecture / Setup & Manuscript Verification Notes

The studied **software factory** (`§III`, `Figures 1–3`) turns human-written use cases and test cases into merged code via `design.sh` (task-DAG decomposition) and `run.sh` (an orchestrator executing each task in an isolated `git worktree`). Model roles are split across two families (**`DeepSeek` implements; `Claude Opus` / `Claude Code` reviews and handles escalations**, `Figure 1`), and tasks merge **strictly on exit code `0`** across unit tests, end-to-end (`e2e`) tests, and CI—never on an agent's self-reported completion claim—followed by user-acceptance tests (`UAT`). Agents read and append numbered **Pitfalls (`P-n`: symptom, root cause, rule)**, **Factory-improvement proposals (`F-n`)**, and **Infrastructure notes**, but **cannot edit `run.sh`, gate scripts, or template rules directly**; a human approves $A_j \subseteq F_j$ and ports general rules into a hub `template` repository (`Tables III–IV`, pinned at main-branch commits through `2026-11-27`):

| Repository (Pinned Commit) | Start Date | Days | Commits | Merged Tasks | Native `P` | Ported `P` | Proposals `F` (`F/task`) |
|:---------------------------|:-----------|:----:|:-------:|:------------:|:----------:|:----------:|:------------------------:|
| `template` (`cf7b22e12b77`) | `2026-11-08` | `18` | `44` | `0` | `5` | `41` | `8` (`—`) |
| `stock_game` (`90a69634207b`) | `2026-11-08` | `20` | `229` | `60` | `33` | `0` | `24` (`0.40`) |
| `new_game` (`f994bde81de3`) | `2026-11-08` | `15` | `142` | `21` | `12` | `8` | `20` (`0.95`) |
| `quant_home` (`0a7a3f5ff3c9`) | `2026-11-12` | `16` | `212` | `25` | `36` | `4` | `20` (`0.80`) |
| `paper_agent` (`6d53d2d22511`) | `2026-11-22` | `5` | `58` | `15` | `17` | `25` | `15` (`1.00`) |
| `learning_agent` (`581023abb6af`) | `2026-11-25` | `3` | `24` | `6` | `1` | `45` | `9` (`1.50`) |
| **Total (`6` repositories)** | **`2026-11-08..27`** | **`20` span** | **`709`** | **`127`** | **`104`** | **`123`** | **`96` (`88` in task repos)** |

**Manuscript Verification Notes (`_html.txt` vs. `_pdf.txt` cross-checked)**:
1. **Model-role detail visible only in PDF `Figure 1` vs. `Acknowledgments` role inversion**: HTML `§III` states generically that *"One model implements the task, a second model reviews it"*, omitting the TikZ diagram text inside PDF `Figure 1` (`implement: DeepSeek; review and escalation: Opus`, plus script names `run.sh` and `design.sh`). Conversely, in the non-software `paper_agent` pipeline that produced this manuscript (`Acknowledgments`, `§VII`), those model roles were inverted: **`Claude Code` (`Claude Opus`) drafted** the topic, literature search, claims, analysis scripts, formal proofs, and section prose, while **`DeepSeek` reviewed** the outline, scripts, proofs, and sections between human gates.
2. **Exact propagation matrix & per-repo recurrence labels in PDF `Figures 5–6`**: PDF `Figure 5` supplies the exact cell counts across the `18` non-zero origin-to-recipient pairs (`14 + 19 + 21 + 51 + 18 = 123` ported copies, led by `17` each from `quant_home -> template` and `quant_home -> learning_agent`, and `14` originating from `template` [`3, 3, 4, 4`]), and PDF `Figure 6` confirms the per-repository breakdown of the `5` recurrences (`1` in `template`, `3` in `stock_game`, `1` in `paper_agent`).
3. **Creation-order tie & `template` proposal exclusion in `Table X`**: `template`, `stock_game`, and `new_game` all share `Start = 2026-11-08` in `Table III`; `Table X` orders the `5` task-delivering projects as `stock_game -> new_game -> quant_home -> paper_agent -> learning_agent` and excludes `template`'s `8` proposals (`88` task-repo proposals vs. `96` total). All counts across `Tables I–X` match identically between HTML and PDF.

---

## 2. Core Empirical Findings (`4` Pre-Specified Claims + `1` Position)

### 1. `RQ1 / C1` (Cross-Project Rule Transfer — Weak, Selection-Confounded Support)
- Across `104` unique native pitfall rules (`Table V`), **`Tests and gates` is the single largest failure class (`38 / 104 = 36.5%`)**, ahead of `Other` (`12`), `Platform and shell` (`11`), `Specification and design` (`10`), `Runtime and environment` (`8`), `Data and content` (`8`), `Third-party services` (`7`), `Orchestration and process` (`6`), and `User interface` (`4`).
- **`5 of 104` unique rules (`4.8%`)** recorded a dated recurrence in their origin repository (`template` `P-002`, `stock_game` `P-003`/`P-008`/`P-025`, `paper_agent` `P-039`), whereas **`0 of 123` ported copies (`0.0%`)** recorded a new recurrence in a receiving repository (`3` copies inherited an origin recurrence note at copy time and were excluded, `Table VI`).
- **Why evidence is weak (`§VI-B`, `§VIII-B`)**: Recurrence relies on self-reported notes (a lower bound), the planned before-versus-after failure-class rate comparison was not executed, general rules were selectively ported *after* proving useful, and `70 / 123` (`56.9%`) of ported copies landed in `paper_agent` (`5` days) and `learning_agent` (`3` days), leaving minimal exposure time $T$.

### 2. `RQ2 / C2` (Check-Backed vs. Prose-Only Rules — Refuted on Raw Counts; Explained by Poisson Confounding)
- Coded strictly on the commit that first added each rule (`Tables V, VII–VIII`), **`5 of 55` check-backed rules (`9.1%`) recurred versus `0 of 49` prose-only rules (`0.0%`)**, refuting `C2`. All `5` recurrences involved frequent platform/infrastructure friction (`2` Windows shell/heredoc quoting bugs `P-002` and `P-039`, `1` stalled Lighthouse staging `e2e` test `P-025`, `1` UAT defect-section format mismatch `P-008`, and `1` `socket_timeout=30` reconnect failure `P-003`).
- **Closed-form confounding condition (`Propositions 1–2`, `§IV`)**: Under Poisson failure arrivals at rate $\lambda_k > 0$ per project-week thinned independently by a rule's prevention probability $d_k \in [0, 1]$ (residual rate $(1 - d_k)\lambda_k$, zero-recurrence probability $e^{-(1 - d_k)\lambda_k T}$), an imperfect check-backed rule $c$ that is **genuinely stronger** than a prose-only rule $p$ ($0 \le d_p < d_c < 1$) still exhibits a **higher expected recurrence rate if and only if**:
  $$\frac{\lambda_c}{\lambda_p} > \frac{1 - d_p}{1 - d_c}$$
  Because the operator preferentially attached mechanical checks to the highest-arrival classes—`Platform and shell` (`64%` check-backed, `2` recurrences) and `Tests and gates` (`63%` check-backed, `2` recurrences) vs. `33%–40%` on rarer `Specification`, `Data`, and `Other` classes (`Table V`)—unadjusted recurrence rates invert rule effectiveness unless normalized by class-matched pre-rule arrival rates $\lambda_k$.

### 3. `RQ3 / C3` (Deterministic Acceptance Gates Silently Fail Their Own Harness — Supported, `0/10` vs. `8/10`)
- Auditing **`10` defects (`Table IX`)** in the factory's own deterministic acceptance scripts and gate prompts revealed that the factory's **own unit and `e2e` test harness caught `0 of 10` (`0%`)**—and **passed green on the exact commits** where **`8 of 10` (`80%`, `DEF-1..DEF-8`)** were caught by an **independent second agent** commissioned to acceptance-test the factory (`1` was exposed in production [`P-001`] and `1` in earlier external template `UAT` [`P-004`]):
  - **Normalization & line-ending mismatches**: `P-001` (`jq` `CRLF` output on Windows caused `15 of 16` UAT IDs to be reported missing); `P-004` (verdict whitespace stripping let `PASS` hide open defects).
  - **Substring/comment & single-item test blind spots**: `DEF-6` (`UAT-ID` gate counted a test ID appearing inside a comment); `DEF-7` (final `e2e` skip pattern too wide); gates unit-tested only on `1`-item lists.
  - **Control-flow, error-masking & fix-induced regressions**: `DEF-1` (CI-fix loop fired on the task's own gate failures); `DEF-2` (`push`/PR failure failed the task instead of pausing); **`DEF-8` (empty task branch paused forever — a regression introduced directly by the `DEF-2` fix and caught again by the second agent)**; `DEF-3` (machine fault logged as a flaky test); `DEF-4` (final report hid lost auth or stuck CI); `DEF-5` (wrong cross-references in two prompts).

### 4. `RQ4 / C4` & `C5` (Human-Gate Load Does Not Decline Across Projects — `0.40 -> 1.50` `F/task`)
- Across the `5` task-delivering repositories in creation order (`Table X`), improvement proposals per delivered task **increased in `3 of 4` transitions from `0.40` (`stock_game`, `24/60`) -> `0.95` (`new_game`, `20/21`) -> `0.80` (`quant_home`, `20/25`) -> `1.00` (`paper_agent`, `15/15`) -> `1.50` (`learning_agent`, `9/6`)** (`3.75x` overall), refuting `C4`.
- Out of `88` task-repo proposals, **`36` (`41%`) were applied, `52` (`59%`) remained open/deferred, and `0` (`0%`) were rejected**—showing that in early cross-domain expansion (`C5`, building `paper_agent` as a non-software "solution factory"), the human gate functioned as an **auditability and prioritization bottleneck (`author, rationale, approver`)** rather than a self-amortizing labor reducer.

---

## 3. Practical Implications for Agent Engineering

1. **Commission an independent acceptance-testing agent (and fault-inject multi-item / `CRLF` / comment inputs) on deterministic RSI gate scripts**: Deterministic shell/CI exit-code gates prevent agent self-certification, **but self-tests co-authored with those gates missed `10/10` real gate bugs (`DEF-1..DEF-8`, `P-001`, `P-004`)**. Always test acceptance scripts with an independent agent workspace that did not author them, and include mandatory multi-item lists, `CRLF`/trailing-whitespace payloads, commented-out test IDs (`DEF-6`), empty git branches (`DEF-8`), and lost-auth/infra-fault exit codes (`DEF-3`, `DEF-4`), gating every pipeline-script patch through `"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../rules/recursive-improvement.md).
2. **Never rank or prune learned pitfall/guardrail rules by raw post-adoption recurrence counts**: Because check-backed rules target high-frequency platform/gate failures (`63%–64%` vs. `33%–40%`), raw recurrence (`9.1%` vs. `0.0%`) is confounded whenever $\lambda_c / \lambda_p > (1 - d_p)/(1 - d_c)$. Track **class-matched pre-vs-post failure rates per project-week (or per merged task)** and normalize cross-repository transfer claims by recipient exposure window $T$.
3. **Budget explicit operator capacity and backlog triage for human-gated RSI**: Expect proposal volume per task (`F/task`) to stay flat or rise (`0.40 -> 1.50`, `59%` unreviewed backlog) when porting an agent factory to smaller projects or new domains; pair human approval gates with proposal deduplication, impact ranking, and explicit deferral/rejection SLAs.

---

## Cross-References

- **Rules**:
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Invest in standalone verifiers before planning components"`, `"DO: Enforce independent tester role separation"`, `"DO: Evolve authoritative secure-coding principle libraries via four-cause trace attribution, fresh paired rollouts, and unmodified-agent functional floors on bounded-scope tasks"`, and `"DON'T: Accept modifications based on aggregate metrics alone"`
  - [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) — `"DON'T: Let agents modify their own evaluation harness"`, `"DO: Certify benchmark tasks with reference-pass and empty-fail preflights, lock the verifier's evidence view, and fingerprint baseline bytes before reusing grading sandboxes"`, and `"DO: Combine observable-evidence precedence, domain-rule libraries, and weakest-match principles in isolated grader synthesis, and certify graders across five soundness axes"`
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DON'T: Treat agent output as implicit authorization"`, `"DO: Design proposals for evaluability, not just acceptability"`, and `"DO: Reserve human review for judgment, not verification"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DON'T: Treat HTTP 200 / success tool return codes as workflow success without state verification"` and `"DO: Enforce two-axis tampering audits on self-modifying agent harnesses"`
- **Spec Templates**:
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Bounded human-gated script/rule promotion, independent gate-verifier testing, and `F/task` operator-backlog tracking
  - [`adk-eval-quality-gate.spec.md`](../specs/adk-eval-quality-gate.spec.md) — Multi-item, `CRLF`/whitespace, and comment-spoofing fault injection on deterministic CI/UAT gate scripts
- **Related Skills**:
  - [`failure-grounded-security-principle-evolution`](../skills/failure-grounded-security-principle-evolution/SKILL.md) — Offline `(a, k, v)` coding-principle evolution with task-literal scrubbing and fresh paired rollouts (`PRECEPT`, `arXiv:2611.33519`, cited directly in `arXiv:2611.38501` `[28]`)
  - [`certified-task-verifier-harness`](../skills/certified-task-verifier-harness/SKILL.md) — Isolated grader synthesis certified across five soundness axes including adversarial decoy discrimination (`arXiv:2611.13336`)
  - [`harness-tampering-audit`](../skills/harness-tampering-audit/SKILL.md) — Auditing self-modifying coding harnesses across functional roles and integrity obligations (`arXiv:2609.00069`)
  - [`regularized-harness-evolution`](../skills/regularized-harness-evolution/SKILL.md) — Keeping evaluators, tests, and permissions outside the agent-editable surface (`arXiv:2609.24972`)
- **Research Briefs**:
  - [`trusting-trust-revisited-poisoned-benchmarks.md`](trusting-trust-revisited-poisoned-benchmarks.md) — Why self-modifying coding agents internalize defective verification flags (`verify=False`, `arXiv:2609.17817`, cited in `arXiv:2611.38501` `[33]`)
  - [`harness-of-harness-autonomous-development.md`](harness-of-harness-autonomous-development.md) — Independent `Planner` / `Developer` / `Tester` separation in multi-day coding loops (`arXiv:2609.01481`)
  - [`harness-value-planning-vs-verification.md`](harness-value-planning-vs-verification.md) — Standalone verifier ROI and scorer-inversion calibration pitfalls (`arXiv:2609.20474`, `arXiv:2610.35579`)
  - [`runtime-contracts-vs-prompted-rules-coding-agents.md`](runtime-contracts-vs-prompted-rules-coding-agents.md) — Why prompted coding rules require deterministic pre-action/CI enforcement (`arXiv:2611.19549`)
  - [`detection-gap-self-improving-programmatic-agents.md`](detection-gap-self-improving-programmatic-agents.md) — Silent failure detection gaps in programmatic self-improving loops (`arXiv:2611.29807`)

## Sources

- Zhang, Q. (2026). *From Software Factory to Solution Factory: Bounded, Human-Gated Recursive Self-Improvement of an LLM Agent Pipeline Across Projects*. `arXiv:2611.38501` (`src:2611-38501v1`).
