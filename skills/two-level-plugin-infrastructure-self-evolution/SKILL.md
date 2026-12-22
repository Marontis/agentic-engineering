---
name: two-level-plugin-infrastructure-self-evolution
description: >
  Build and evolve an agent's complete domain action infrastructure by packaging
  front-end stepwise workflow skills and tool/MCP declarations with containerized
  back-end reference services into versioned harness plugins, combining
  namespace-isolated inner step-proposer plugin commits, human-supplied licensed
  resource requests, multi-benchmark validation-gated cycle rollback, and
  validation-leakage-checked outer meta-proposer strategy evolution (`med-e1`).
source: "arXiv:2612.35112"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Two-Level Plugin Action-Infrastructure Self-Evolution With Role/Service Isolation and Validation-Gated Rollback

## When to Use

Use this procedure (`med-e1`) when an autonomous agent's bottlenecks span its **entire domain action infrastructure**—not only prompt instructions or text skills, but also the search/calculator/lookup tools, MCP servers, containerized back-end services, and curated or licensed reference datasets those skills depend on—especially when:
- Domain tasks **lack executable per-task unit tests** during inference (e.g., clinical decision-making, regulatory/legal consultation, specialized engineering support), making naive trace-reading proposers prone to fitting rules or examples directly to training tasks.
- Authoritative domain knowledge requires **human-mediated acquisition** (institutional licenses, database dumps, offline point-of-care server snapshots, credentials, or publisher permissions) that an autonomous proposer can request on demand and later integrate into reproducible service containers.
- You want evolved action infrastructure to **transfer zero-shot across model families** without weight updates by pairing progressive stepwise workflow skills with deterministic reference-lookup tools while isolating task, step-proposer, and outer-proposer filesystem/network visibility at the OS namespace layer.

**Do NOT use when:**
- **Low-latency single-turn replies matter more than reference-grounded accuracy**: Consulting containerized reference indexes and progressive step files increases median model steps (`3 / 4 / 3 -> 8 / 12 / 7`) and total wall-clock session time by **`2.6x` (`72.3 -> 188.6` hours across `4,190` tasks on `Qwen3.8-27B`, averaging `7.2`, `13.5`, and `1.5` tool calls/session)**.
- **Target deployment models struggle with structured delivery contracts or context budgets under multi-turn tool use**: Models that write final answers in chat messages rather than the required delivery file (`MedGemma 2`: unanswered rate `11.0% -> 24.3%`), echo `>= 80` normalized characters of task text into outbound tool calls (`161 / 2,450` `MedGemma 2` `MedXpertQA` tasks zeroed), or exhaust output/context limits (`Sage-Med`: unanswered rate `4.6% -> 29.6%`, output-limit hits `120 -> 986`) lose aggregate points unless screened first with a delivery/plugin-usage preflight (`Table A4`) or adapted via [`capability-matched-skill-adaptation`](../capability-matched-skill-adaptation/SKILL.md).
- **You can jointly update open-weight policy adapters on verifiable single-turn reasoning tasks without external service containers**: Use [`stage-credited-skill-policy-coevolution`](../stage-credited-skill-policy-coevolution/SKILL.md) (`Skill-pi`, `arXiv:2612.32245`) or [`dual-role-model-harness-coevolution`](../dual-role-model-harness-coevolution/SKILL.md) (`MedicalRSI`, `arXiv:2611.26806`) when parametric policy co-evolution is the primary lever.

## Core Insight

Distilling text skills alone leaves an agent helpless when a required reference source is unindexed, a lookup tool mishandles inputs, or a domain server runtime is missing; conversely, letting an autonomous harness editor inspect training tasks with answers and freely edit shared environments risks **task memorization, validation leakage, and environment entanglement**.

**`med-e1`** (`arXiv:2612.35112`) makes **the full-stack plugin**—combining a **front end** (stepwise skills, direct tools, MCP servers, hooks, prompts, subagents) and a **back end** (`Dockerfile`-built service containers and indexed reference data)—the atomic unit of version-controlled **harness checkpoints**, governed by a two-level recursive loop with OS-enforced role isolation:
1. **Inner Step-Proposer Loop (`3` steps/cycle) + Human Resource Bridge**: A namespace-isolated `step proposer` (blind to validation existence) inspects `evolve`-task sessions, requests missing licensed datasets/servers from humans via webhook into a shared `resource index`, consults a read-only **domain norms catalog** hidden from task sessions, and commits one structural/leakage-gated plugin update per step.
2. **End-of-Cycle Multi-Benchmark Validation Rollback + Outer Strategy Proposer**: Every `3` steps, repeat-variance-calibrated validation compares cycle-end checkpoint `B` against cycle-start `A` (`R = 2` runs/task), rolling back regressions (`Cycles 2` and `7` rolled back; `15 / 21` step commits kept in `Cycle 6`). A stateless `outer proposer` inspects both `evolve` and `validation` histories (including rolled-back branches) to diagnose *why* evolve gains did or did not generalize, revising **only** the `strategy` prompts for future step proposers behind a strict zero-validation-content commit gate.

| Evaluation Dimension (`arXiv:2612.35112`) | `MedXpertQA` (`n = 2,450`) | `HealthBench Prof.` (`n = 525`, Unadj. / Len.-Adj.) | `MentalHealthBench` (`n = 1,215`) | Key Architectural / Ablation Finding |
|:---|:---:|:---:|:---:|:---|
| **Source Model (`Qwen3.8-27B`, All `4,190` Tasks, `Table 1`)** | `42.16 -> 49.39` (**`+7.22`**, SE `0.95`) | `48.75 -> 63.22` (**`+14.47`**) / `44.20 -> 53.36` (**`+9.16`**, SE `2.45`) | `45.45 -> 56.26` (**`+10.81`**, SE `1.16`; `1.15` clustered) | Session time `72.3 -> 188.6 h` (`2.6x`); median steps `3/4/3 -> 8/12/7`; difficult `+19.52` & red-team `+20.04` pts (`Fig. 4`) |
| **Proposer-Unseen Holdout (`n = 3,310`, `Tables 3, A6`)** | `43.48 -> 48.84` (**`+5.36`**, SE `1.10`, `n = 1,810`) | `49.26 -> 63.51` (**`+14.25`**, SE `2.71`) / **`+8.97`** (`2.69`) adj (`n = 405`) | `45.79 -> 56.11` (**`+10.32`**, SE `1.22`, `n = 1,095`) | Judged (`n = 3,710`) `+6.05 / +14.03 / +10.24` clear `+3 / +5 / +3` pre-fixed thresholds by `3.0, 3.5, 6.1` SEs |
| **Top Cross-Family Transfers (`Tables 2, A7`)** | `Mistral-5-Nano`: **`+13.47`** (`+12.93` unseen); `Qwen4-35B-A3B`: **`+7.31`** (`+7.73` unseen); `GLM-4.7-Flash`: **`+6.86`** (`+8.12` unseen) | `Mistral-5-Nano`: **`+15.50`** (`+8.29` adj); `GLM-4.7-Flash`: **`+12.46`** (`+9.77` adj); `Qwen4-35B-A3B`: **`+12.41`** (`+5.46` adj) | `LingSante-3.1-air-VL`: **`+10.12`**; `Qwen4-35B-A3B`: **`+9.97`**; `GLM-4.7-Flash`: **`+5.59`** | **`8 / 10` deployments** improve across all `3` full benchmarks (`5 / 10` clear all `3` pre-fixed judged thresholds) |
| **Delivery-Limited Deployments & Jointly-Delivered Subset (`Tables A8, A10–A11`)** | `MedGemma 2`: `-2.61` (`+4.11` when both deliver); `Sage-Med`: `-4.98` (`+6.09` when both deliver) | `MedGemma 2`: `+3.65` (`+14.06` both deliver); `Sage-Med`: `-4.94` (`+7.70` both deliver) | `MedGemma 2`: `+2.62` (`+5.39` both deliver); `Sage-Med`: `-2.16` (`+1.71` both deliver) | Losses stem from non-delivery (`24.3%` `MedGemma 2`, `29.6%` `Sage-Med`); **`med-e1` wins `30 / 30` cells where both arms deliver** |

*(Manuscript verification note: All `16` tables [`Tables 1–3, A1–A13`] match verbatim between LaTeXML HTML [`1,901` lines] and the `35`-page PDF [`2,105` lines]. LaTeXML renders custom title-block macros literally [`hku,slai]Yizhou Yu`, `\metadata[Code]...` at `HTML lines 31–44`], shifts footnote numbering by `1` while omitting Footnote `1`'s self-hosted `vLLM` license-compliance note [`PDF p. 7`], and orders contributors differently from `PDF p. 16`'s surname sort; `§5.4.2` and `Fig. 5` [`PDF p. 13`] report single-skill load shares [`74.5%` `clinical decision` on `MedXpertQA`, `96.0%` `clinical question` on `HealthBench Prof.`], whereas `Table A9` reports any-skill load rates [`74.6%` and `97.0%`].)*

## Step-by-Step Procedure

### Step 1: Package Skills, Tools, and Containerized Reference Services Into Versioned Harness Plugins

Structure every editable capability as a self-contained plugin under version control so front-end guidance and back-end infrastructure evolve atomically (`§3`, `§4`, `Appendix H`):
1. **Couple progressive stepwise workflow skills with domain lookup/computation tools**:
   - Store each workflow skill as a concise top-level step outline that directs the agent to open individual step files **progressively as it reaches each step** (e.g., `med-e1`'s `4` skills span `26` step files—`6`, `8`, `6`, and `6` steps—specifying *what* to verify and *which* reference tools to call while delegating concrete doses, thresholds, and criteria to the reference tools).
   - Expose provenance metadata (`source name`, `edition/date`, `license`, `document ID`, `section headings`) in every search/reader tool output so skills can require explicit source-and-date citations and surface cross-guideline disagreements rather than inventing missing values.
2. **Containerize every back-end service inside the checkpoint**: Build each reference index, calculator runtime, or offline snapshot MCP server from the plugin's own `Dockerfile` as an independent container image recorded in the harness checkpoint, preventing runtime/dependency collisions across heterogeneous services (`67` full-text indexed sources + `8` external/live lookup sources in `med-e1`).
3. **Wire an asynchronous human-resource request ledger and a proposer-only norms catalog (`§3.2`, `§4`)**:
   - Expose a structured request tool (e.g., webhook notification + on-disk `resource index`) so step proposers can request licensed documents, database dumps, server images, or credentials that humans procure and mark usable (`79 / 95` usable resources, `11` requests filed).
   - Mount a read-only **domain competency and standards catalog** (`109` norms, `57` full-text in `med-e1`) **exclusively into step-proposer sessions** (never task sessions) to ground skill authoring in established professional protocols.

### Step 2: Enforce OS Namespace Isolation Across Task, Step-Proposer, and Outer-Proposer Roles

Enforce information boundaries through separate OS users and mount, process, and network namespaces rather than prompt instructions (`§3.3`, `§3.4`, `Tables A1–A2`):
1. **Stratify benchmarks deterministically into `evolve`, `validation`, and `proposer-unseen` splits**: Hash-rank items (`SHA-256(<code>:<id>)`) within domain strata without using answers or model scores, and keep multi-cut pairs of the same conversation in the same split (`264` `MentalHealthBench` pairs) so no conversation read by a proposer leaks into `proposer-unseen`.
2. **Mount strictly role-scoped views**:
   - **Task agent**: Mount only the single task prompt and read-only plugin checkpoint (`0` access to checks, sibling tasks, history, records, strategy, or native web search). Score any trajectory **`0`** if it invokes a native web tool, contacts a host outside the service cluster, names a benchmark dataset in a tool call, or transmits `>= 80` normalized characters of task/conversation text in an outbound call (`Appendix B`).
   - **Step proposer**: Mount `evolve` tasks (with answers/checks), current-cycle task sessions and commit records, read-only `strategy` text, harness docs, domain norms, the `resource index`, web search, and an isolated container runtime. **Never mount `validation` or `proposer-unseen` tasks—and never inform the step proposer that a validation split exists.**
   - **Outer proposer**: Start a fresh, stateless session after cycle selection with read-only access to the entire git history (including rolled-back branches) and both `evolve` and `validation` tasks/results, **no** `proposer-unseen` access, and **no** web tool, resources, or container runtime.

### Step 3: Run the Inner Step-Proposer Loop Behind Structural, Composition, and Leakage Commit Gates

Within each cycle of $S$ steps ($S = 3$ in `med-e1`):
1. **Execute `evolve` tasks and diagnose infrastructure vs. skill gaps**: Run one isolated task-agent session per `evolve` task on the current checkpoint. Have the step proposer trace failures to missing reference coverage (request resource or index data), broken tool/MCP input handling (patch front-end/back-end plugin code or container image), or omitted reasoning checks (revise stepwise skill files).
2. **Require generalizable, task-agnostic edits**: Prohibit verbatim task text, patient/case data, answers, or session-copied query literals inside plugin code, skill files, and **tool descriptions** (note `Appendix E` & `G`: verbatim text scanners catch exact question stems, *not* paraphrased examples or evolve queries copied into tool descriptions—audit tool descriptions explicitly for evolve-query examples!).
3. **Enforce the Step Commit Gate with at most one fresh-proposer repair (`§3.3`, `Appendix G`)**:
   - Require a single commit on the current checkpoint modifying **only** plugins, within version-control file-size bounds, preserving all prior records, attaching a change-and-evidence record for every touched plugin, containing **zero** model/resource access keys, and passing an automated **container-load and task-session composition check**.
   - On rejection, spawn one fresh repair proposer with the gate error in the same working copy; if repair fails, leave the checkpoint unchanged.

### Step 4: Select or Roll Back Checkpoints on Repeat-Calibrated Validation Tasks

At the end of each cycle, compare cycle-start checkpoint `A` against cycle-end checkpoint `B` on the `validation` split (`§3.1`, `Appendix B`):
1. **Run $R \ge 2$ independent sessions per validation task per checkpoint** (reusing cached validation scores for `A` from run start or the prior kept cycle) and estimate per-benchmark repeat-variance of the mean difference:
   $$\hat{\sigma}_L^2 = \frac{1}{R N^2}\sum_{i=1}^N v_{i,L}, \qquad \hat{\sigma}_{\mathrm{diff}} = \sqrt{\hat{\sigma}_A^2 + \hat{\sigma}_B^2}$$
   where $v_{i,L}$ is the sample variance across the $R$ repeats of validation task $i$ under library $L$ (measuring *between-repeat noise on fixed tasks*, not cross-task SE).
2. **Keep `B` iff all three cycle-selection conditions hold; otherwise roll back to `A`**:
   - **Strictly higher equal-weight cross-benchmark mean** for `B` over `A`;
   - **No per-benchmark drop exceeding $z\,\hat{\sigma}_{\mathrm{diff}}$** (preventing a large gain on one benchmark from masking a statistically clear regression on another);
   - **Zero validation-task content** across unpacked plugin files, linked large artifacts, and Docker service images.
3. **Defer final production promotion to the repository acceptance gate**: Cycle-end validation selection is an inner evolutionary filter (`Dwork et al., 2015`); before shipping a final checkpoint (`med-e1` Cycle `6`) or deploying to a new model family, run a **`24`-task-per-arm delivery & plugin-use trial gate** (`>= 40 / 48` normal delivered sessions and `>= 12 / 24` plugin-using library sessions, `Table A4`) and pass the final library through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) on `proposer-unseen` tasks.

### Step 5: Evolve the Step-Proposer `Strategy` via a Validation-Leakage-Gated Outer Proposer

After keeping `A` or `B`, invoke one stateless `outer proposer` session (`§3.1`, `§3.3`, `§5.4.3`, `Appendix G`):
1. **Contrast evolve gains against validation transfer**: Have the outer proposer compare per-step rewards and tool/skill trajectories across `evolve` vs. `validation` tasks (including rolled-back branches) to identify *procedural habits* of step proposers that caused overfitting—writing short, general rules into the `strategy` prompt files (e.g., `med-e1` Edit 1: *"judge every change on tasks it was not written for, and select a reference source by the clinical function it serves rather than how many tasks in the current batch touch its topic"*).
2. **Enforce the Strategy Commit Gate (`0` validation leakage)**:
   - Permit edits **only** to `strategy` files (never plugins or anything visible to the task agent) with a record citing the specific `evolve` steps motivating each rule.
   - Scan both `strategy` and record to verify rendering, zero credentials, and **zero validation leakage**: no validation task IDs/names, no text spans present in `validation` tasks but absent from `evolve` tasks, no dataset names, and no task-category labels derived from validation. Allow at most one fresh outer-proposer repair attempt on failure.

## Environment Caveats

- **Latency & token budget scaling (`§5.3`, `§6`, `Table A8`)**: Reference-grounded plugin execution multiplies wall-clock session hours (`1.56x–2.61x` across the `8` gaining models; `7.24x` [`62.2 -> 450.2 h`] on `Sage-Med` due to `986` output-limit hits). When latency matters, add session-time ceilings or score-per-hour trade-offs to cycle selection (`§7`) and instruct stepwise skills when external lookup is unnecessary.
- **Context-compaction thinking-mode mismatch (`Appendix C`)**: If the harness triggers automatic context summarization without forwarding the step-level `thinking` / `reasoning_effort` flag (`Sage-Med` ran steps with `thinking=off` at `temp=0.01`, yet `466` compactions across `127` library sessions defaulted to `thinking=on`), compaction behavior diverges between bare and plugin arms—pin identical model flags across normal steps and compaction calls.
- **Jurisdiction & live-source drift (`§6`, `Appendix H`)**: Three sources in `med-e1` (`openFDA`, `PubMed/PMC`, `Europe PMC`) are queried live at call time—checkpoints pin client code, not remote API responses—and US-centric guideline snapshots (`AHA`, `IDSA`, `USPSTF`, `DailyMed`, `ICD-10-CM`) require swapping local national guidelines via the human-resource index before non-US clinical use.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Evolve-query example leakage in tool descriptions** | Gains on `evolve` tasks (`+13.54` `MedXpertQA`) exceed `proposer-unseen` (`+5.36`) because proposers paste session queries as examples in tool schemas (`Appendix E`, `G`) | Extend commit-gate scanners beyond verbatim task stems to forbid `evolve`-session query literals inside tool descriptions; require synthetic domain-generic examples (Step 3) |
| **Target model fails file/form delivery contract under multi-step tool use** | `MedGemma 2` loses `-2.61` on `MedXpertQA` (`1,002 / 1,019` undelivered sessions wrote answers in chat messages instead of the output file, despite `+4.11` gain when both arms deliver, `Tables A8, A11`) | Run the `48`-session preflight delivery/plugin gate (`Table A4`) and attach a deterministic output-extraction or format-recovery reminder before full deployment (Step 4) |
| **Outbound tool calls leak task/conversation text** | `161 / 2,450` `MedGemma 2` and `14` `Mistral-5-Nano` sessions are scored `0` for sending `>= 80` normalized task characters to live external search tools (`§3.3`, `Appendix B`, `F`) | Enforce an outbound tool-call pre-filter inside the plugin wrapper that rejects or rewrites `>= 80`-char verbatim prompt substrings with an actionable schema error before dispatch (Step 2) |
| **Domain-pretrained model ignores skills/tools at high baseline confidence** | `LingSante-3.1-air-VL` (`50.24` bare `MedXpertQA`) calls tools in only `38.4%` and loads skills in `18.0%` of sessions, yielding `+0.00` unseen gain vs. `+10.66 / +9.37` on conversation suites (`Tables A7, A9`) | Monitor per-benchmark tool/skill invocation rates (`Table A9`) and add uncertainty/guideline-verification triggers when baseline parametric recall plateaus |
| **Aggregate multi-benchmark gain masks single-suite or runtime collapse** | Unrolled cycle edits regress one specialty benchmark or inflate output-limit truncations (`Cycles 2 & 7` rolled back; `Sage-Med` `120 -> 986` output-limit hits) | Enforce per-benchmark repeat-noise drop ceilings ($\Delta_b \ge -z\hat{\sigma}_{\mathrm{diff}}$) plus session-time and answer-delivery floors during cycle selection (Step 4) |

## Cross-References

- **Rules**:
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — `"DO: Evolve skills with stronger models, deploy to weaker ones"`, `"DO: Separate persistent knowledge from executable skills"`, `"DO: Ground unverified skill revisions in AST-indexed script contracts aligned with trace gaps while freezing bundled code"`, and `"DO: Pair tool-scoped MCP experience repositories with diagnostic parity on agent-callable checks and per-stage invariant gates across file handoffs"`
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`, `"DO: Return only accept/reject decisions to the proposer when the acceptance set is reused across rounds"`, `"DO: Make the improvement mechanism part of the agent's editable source"`, and `"DO: Zero-impute validation crashes, equalize deterministic JSON-coercion adapters, and strip retrieval metadata before attributing workflow-evolution lift to structural edits"`
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — OS user/mount/network namespace isolation between task execution and harness-editing proposers
- **Spec Templates**:
  - [`../../specs/skill-library.spec.md`](../../specs/skill-library.spec.md) — Progressive step-file loading, provenance-citing tool wrappers, and containerized plugin packaging
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Two-level `step proposer` / `outer proposer` separation, repeat-variance cycle rollback, and leakage commit gates
- **Related Skills**:
  - [`stage-credited-skill-policy-coevolution`](../stage-credited-skill-policy-coevolution/SKILL.md) — Parametric MLLM policy + skill-library co-evolution with stage-masked selection, utilization, and delayed-reuse evolution credit (`Skill-pi`, `arXiv:2612.32245`)
  - [`dual-role-model-harness-coevolution`](../dual-role-model-harness-coevolution/SKILL.md) — Shared-weight `Improver` + `Solver` clinical harness co-evolution (`MedicalRSI`, `arXiv:2611.26806`)
  - [`staged-capability-registration`](../staged-capability-registration/SKILL.md) — Staged registration and validation gating for medical self-evolving capabilities (`MedRSI`, `arXiv:2609.24838`)
  - [`decision-only-sequential-acceptance`](../decision-only-sequential-acceptance/SKILL.md) — Preventing adaptive overfitting when a validation split is reused across evolution cycles (`Reuse`, `arXiv:2609.33180`)
  - [`capability-matched-skill-adaptation`](../capability-matched-skill-adaptation/SKILL.md) — Adapting evolved skills across heterogeneous target executor bottlenecks (`arXiv:2610.33024`)
  - [`failure-driven-mcp-tool-evolution`](../failure-driven-mcp-tool-evolution/SKILL.md) — Production MCP tool-description and async-service hardening from trace failures (`AIRun`, `arXiv:2612.21382`)
  - [`hyperagent-self-improvement`](../hyperagent-self-improvement/SKILL.md) — Meta-level modification of the self-improvement mechanism (`HyperAgents`, `arXiv:2603.19461`)
- **Research Briefs**:
  - [`../../research-briefs/rsi-icd-clinical-coding-workflow-self-improvement.md`](../../research-briefs/rsi-icd-clinical-coding-workflow-self-improvement.md) — Zero-imputed full-cohort validation and delivery-adapter parity in clinical workflow RSI (`RSI-ICD`, `arXiv:2612.21618`)
  - [`../../research-briefs/pallas14-mcp-tool-experience-engineering-handoffs.md`](../../research-briefs/pallas14-mcp-tool-experience-engineering-handoffs.md) — Server-scoped MCP procedural repositories and multi-container engineering handoffs (`Pallas14`, `arXiv:2612.23474`)

## Sources

- Xu, H., Huang, Z., Gao, S., Du, Y., Ji, C., Li, J., Lin, W., Liang, C., Tang, W., Wang, Z., et al. [ME Contributors; Yu, Y., & He, J., Corr.]. (2026). *med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement*. `arXiv:2612.35112` (`src:2612-35112`). Code: `https://github.com/uni-medical/med-e1`.
