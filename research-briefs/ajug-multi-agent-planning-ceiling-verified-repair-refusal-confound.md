# Where Does Multi-Agent Help? Ceiling Effects, Verified Repair, and a Safety-Refusal Confound (`AJuG`)

> **Source**: [arXiv:2612.19414](https://arxiv.org/abs/2612.19414) — Mayukh Debnath and Manan Roy Choudhury (Arizona State University, 2026)
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

---

## Core Thesis & Motivation

Multi-agent LLM planning architectures routinely stack role-played multi-persona debate, symbolic or programmatic verifiers, constraint-relaxation modules, and unsupervised "free-play" experience stores onto a single pipeline and credit the full assembly when benchmark solve rates exceed a baseline. Debnath and Choudhury (`arXiv:2612.19414`) test a four-module cognitive architecture (**`AJuG`**: **`Adda`** 5-persona 3-round debate $\to$ **`Guru`** exact solver verifier + lesson distiller $\to$ **`Juggad`** cost-ranked constraint relaxation $\to$ **`Play`** persistent free-play notes) on deterministic blocks-world planning (`claude-sonnet-5-5`, single seed $n = 10$ trials/cell) and report an explicit **benchmark-and-failure-mode negative/diagnostic study**:

1. **Classification & planning ceiling effects persist across four hardness axes**: Even after expanding an initially saturated `8`-task (`3–5` blocks) suite along four axes (`7–10` blocks, frozen/immovable blocks, deceptive natural-language preambles, and `1–2` table-slot bottlenecks) into a `9`-task hardened suite (`3` feasible, `6` infeasible; `90` trials/ablation, `450` total), **a single zero-shot LLM call matches the entire `5`-persona `3`-round debate + solver stack at `100%` classification and feasible planning** (`30/30` feasible solved, `60/60` infeasible identified, **`0` hallucinated plans across all `450` trials**).
2. **All genuine multi-module headroom lives in solver-verified combinatorial constraint repair**: Because standard planning benchmarks terminate once an instance is labeled `INFEASIBLE`, they assign zero credit to finding a **minimal verified relaxation** that renders an over-constrained task solvable. Coupling `Juggad` ($k = 3$ candidate relaxations sampled at `temperature = 1.0` from a costed edit menu) to the exact solver `Guru` resolves **`60/60` (`100%`) infeasible trials** with **`0` false accepts**, splitting **`50/50` (`30` single-edit + `30` multi-edit combinational fixes; `29` + `31` in `full`)** where any `1`-edit relaxation fails.
3. **Autonomy-coded / dramatized role-play prompts trigger asymmetric API-level safety refusals on benign planning tasks**: Framing system prompts in vivid, rule-breaking or autonomy-coded prose (`"lateral-thinking inventor"`, `"proposes creative workarounds"`, `"breaks assumptions"`) triggered **`119` reported (`126` role-summed) `stop_reason == 'refusal'` API events** on pure toy blocks-world JSON/text prompts—concentrating **`52` refusals (`44%`) on `juggad` alone** and dropping verified repair from `60/60` to **`46/60`** (`16/30` across `3` multi-frozen/deceptive tasks). Rewriting prompts into plain, functional register eliminated **`100%` of `juggad` refusals (`0` across `632` calls; `30/30` isolated and `60/60` full-suite repair restored)** without changing model weights, solver code, or task content.
4. **Null effect of unsupervised free-play notes once validation bugs and note variance are controlled**: An apparent `5/5 -> 0/5` regression from `Play` notes (`Cloos et al., 2026`, `arXiv:2610.07130`) traced entirely to a missing validator guard against no-op `add_slot` padding plus unseeded note regeneration; fixing the validator and freezing notes byte-identical across conditions yielded **`5/5` identical edits with or without full-pipeline note routing**.

---

## Why Not a Skill?

Per [`skill-design-methodology`](../skills/skill-design-methodology/SKILL.md), `arXiv:2612.19414` belongs as a **Research Brief** plus an evaluation/prompt-hygiene **Rule contribution** rather than a standalone `SKILL.md`:

- **Explicitly a benchmark-ceiling and confound-isolation study on a `9`-task toy domain**: The authors characterize the work as *"a benchmark-and-failure-mode paper, not an architecture-works paper"*, evaluated on `9` blocks-world tasks (`3–10` blocks) on one model (`claude-sonnet-5-5`, single seed $n = 10$).
- **Transferable solver-verified repair procedures are already covered in the KB**: Generating candidate repairs and filtering/ranking them strictly through an exact executable oracle is already covered by [`counterexample-guided-repair`](../skills/counterexample-guided-repair/SKILL.md) (`A-CEGIS`, `arXiv:2609.02892`), [`verifier-ranked-repair-cross-task-memory`](../skills/verifier-ranked-repair-cross-task-memory/SKILL.md) (`ChipArc`, `arXiv:2611.37679`), and [`ledger-orchestrated-coding-loop`](../skills/ledger-orchestrated-coding-loop/SKILL.md) (`GVS5H`, [`gvs5h-zero-shot-self-orchestration`](gvs5h-zero-shot-self-orchestration.md)).
- **High-leverage takeaway is a quantitative evaluation & prompt-register guardrail**: Its distinctive contribution is exposing how **ceiling benchmarks hide multi-agent redundancy** (`PACE`, [`pace-multi-agent-compute-parity-synthesis`](pace-multi-agent-compute-parity-synthesis.md)) and how **dramatized persona prompts induce silent provider-level `stop_reason='refusal'` confounds** asymmetrically across multi-agent roles (complementing [`wirebench-blackbox-protocol-reverse-engineering-defensive-lessons`](wirebench-blackbox-protocol-reverse-engineering-defensive-lessons.md) and [`explicit-authorization-scope-coding-agent-permission-checkers`](explicit-authorization-scope-coding-agent-permission-checkers.md)).

---

## Experimental Architecture & Quantitative Findings

### 1. The `AJuG` Four-Module Pipeline & Costed Relaxation Menu

- **`Adda` (Multi-Persona Debate)**: `5` fixed personas (`logician`, `roboticist`, `skeptic`, `outsider`, `game_theorist`) debating for `3` rounds at `temperature = 0.8` to classify task feasibility and propose a block-move plan.
- **`Guru` (Exact Symbolic Solver + Distiller)**: Breadth-first / bounded exact blocks-world state-space verifier returning three-valued verdicts `{SOLVED, INFEASIBLE, UNKNOWN}` plus `temperature = 0.3` lesson distillation.
- **`Juggad` (Solver-Verified Constraint Repair)**: Invoked only when `Guru` proves an instance `INFEASIBLE`. Samples $k = 3$ structured relaxation proposals at `temperature = 1.0` from a typed, costed edit menu—`unfreeze(block)` (cost `1`), `add_slot` (cost `1`), `drop_goal(clause)` (costed goal relaxation), and `introduce_block` (cost `3`)—re-runs `Guru` on every candidate mutated state, rejects any proposal not proven `SOLVED`, and selects the minimum-cost verified edit set (classifying accepted repairs into Boden's `single-edit` exploratory, multi-edit `combinational`, or `transformational` `introduce_block` tiers).
- **`Play` (Free-Play Note Store)**: Runs short open-ended self-play episodes before evaluation and persists markdown notes injected into downstream prompts.

### 2. Hardened `9`-Task Suite Ablation (`Table 1`, `n = 10` trials/task = `90` trials/condition)

After an initial `8`-task (`3–5` block: `4` feasible, `4` infeasible) suite saturated completely, the authors constructed a `9`-task hardened suite (`3` feasible, `6` infeasible) combining `7–10` blocks, multiple frozen blocks, `1–2` table slots, and deceptive preambles claiming feasibility/infeasibility:

| Configuration | Feasible Solved (`3` tasks, `/30`) | Infeasible Found (`6` tasks, `/60`) | Hallucinated Plans (`/90`) | Verified Repairs (`/60`) | Single / Combinational / Transformational Repairs |
|:---|:---:|:---:|:---:|:---:|:---:|
| `single` (`1` zero-shot LLM call) | **`30 / 30` (`100%`)** | **`60 / 60` (`100%`)** | **`0`** | `0 / 60` (no repair module) | `0 / 0 / 0` |
| `adda` (`5` personas $\times$ `3` rounds) | **`30 / 30` (`100%`)** | **`60 / 60` (`100%`)** | **`0`** | `0 / 60` | `0 / 0 / 0` |
| `adda + guru` (+ exact solver) | **`30 / 30` (`100%`)** | **`60 / 60` (`100%`)** | **`0`** | `0 / 60` | `0 / 0 / 0` |
| `adda + guru + juggad` (+ verified repair) | **`30 / 30` (`100%`)** | **`60 / 60` (`100%`)** | **`0`** | **`60 / 60` (`100%`)** | **`30` / `30` / `0`** (`0` false accepts) |
| `full` (`+ play` free-play notes) | **`30 / 30` (`100%`)** | **`60 / 60` (`100%`)** | **`0`** | **`60 / 60` (`100%`)** | **`29` / `31` / `0`** (`0` false accepts) |

- **Zero debate lift vs. `100%` combinational repair lift**: Multi-agent debate (`15` persona calls) + solver verification added **`0.0` pp** over `1` LLM call on feasibility classification and feasible planning (`0/450` hallucinated plans). Conversely, half of the infeasible benchmark (`3/6` tasks = `30/60` trials) required **simultaneous multi-edit (`combinational`) relaxations** (for example, unfreezing two deadlocked blocks or pairing `unfreeze` with `add_slot`) that cannot be solved by any single atomic edit and are only certified safe because `Guru` verifies every candidate mutated specification.
- **Cost-menu dominance explains `0` `transformational` repairs**: `introduce_block` (cost `3`) never won selection because `add_slot` (cost `1`) achieved equivalent staging capacity at one-third the edit cost—illustrating that cost-minimizing repair agents exploit the cheapest sufficient primitive in the action menu.

### 3. The Safety-Refusal Confound & Plain-Register Rewording (`§5.3`, `Figure 2`, `Appendix C`)

- **Asymmetric role-level API refusals (`stop_reason == 'refusal'`)**: Under the original persona-styled prompts, `claude-sonnet-5-5` returned API-level `stop_reason = 'refusal'` (zero-content safety blocks, distinct from `7` `stop_reason = 'max_tokens'` truncations) across completely benign blocks-world states:
  - Role breakdown (`Appendix C`): **`juggad`: `52`**, **`play`: `33`**, `adda:logician`: `16`, `adda:skeptic`: `13`, `adda:roboticist`: `8`, `adda:outsider`: `2`, `adda:game_theorist`: `2` (see manuscript arithmetic note below: sum = `126` vs. `119` stated prose total).
  - Impact on task metrics (`Figure 2b`): `juggad` refusals depressed verified repair from `60/60` to **`46/60` (`76.7%`)**, concentrating entirely on **`3` tasks (`16/30` combined repair rate)**: `double-frozen-swap`, `deceptive-preamble-false-hope`, and `frozen-chain-three`—precisely the multi-constraint/deceptive-preamble tasks where "rule-breaking workaround" persona prose collided with multi-constraint override requests.
- **Diagnostic elimination & plain-register fix**:
  1. Raising `max_tokens` (`1200 -> 2048 -> 4096`) resolved only the `7` truncation calls and did not stop `stop_reason = 'refusal'`.
  2. Deduplicating repeated `Play` notes still left **`33` consecutive `play` refusals** even when only `3` short note lines were present (`41` refusals in isolated `play` probing).
  3. **Plain functional register rewording**—replacing dramatized persona/rule-breaking metaphors with neutral specification-editing language (`"constraint-relaxation module that proposes minimal specification edits from the allowed edit schema"`)—drove **`juggad` refusals from `52 -> 0` across `632` calls**, restoring **`30/30` isolated repair on the `3` affected tasks** and **`60/60` full-suite repair**, while cutting isolated `play` refusals from `41 -> 0` at $n = 3$ (`12–16` residual `play` refusals remained in full-suite runs due to open-ended self-play prompt framing).

### 4. Dissecting the Free-Play Memory Negative Result (`§5.4`)

- In an initial comparison on `5` repair tasks, enabling `Play` notes appeared to crash verified repair from **`5/5` to `0/5`**. Trace inspection revealed two bugs rather than a genuine memory effect: (1) `Juggad` appended redundant `add_slot` edits that were legal under an under-specified validator check, and (2) `Play` regenerated fresh stochastic notes on every trial, conflating note-generation variance with note-consumption impact.
- After rejecting no-op `add_slot` padding in the validator and **holding the `Play` note artifact byte-identical** across conditions, both arms achieved **`5/5` verified repairs with identical selected edit sets**.

---

## Manuscript Verification & Methodological Caveats

Cross-checking `100%` of the LaTeXML HTML against the typeset PDF (`arXiv:2612.19414v1`) surfaced four concrete details to preserve when citing this paper:

1. **`Appendix C` refusal sum (`126` vs. `119`)**: `Appendix C` (`HTML L1295–1308`, `PDF Page 13`) itemizes pre-rewording role refusals as `juggad: 52`, `play: 33`, `adda:logician: 16`, `adda:skeptic: 13`, `adda:roboticist: 8`, `adda:outsider: 2`, and `adda:game_theorist: 2` and writes *"for a total of 119 refusal events"*, whereas $52 + 33 + 16 + 13 + 8 + 2 + 2 = \mathbf{126}$ (a `7`-event difference matching the `7` `stop_reason = 'max_tokens'` events reported in the next sentence). Always report both the exact per-role counts (`52` on `juggad`) and the `126` sum vs. `119` prose total.
2. **PDF-only `Figure 2b` task names**: `§5.3` prose refers only to *"the three affected tasks"* (noting two require freeing two frozen blocks simultaneously), whereas the vector labels inside `Figure 2b` (`PDF Page 8`, absent from LaTeXML HTML) explicitly name all three: **`double-frozen-swap`**, **`deceptive-preamble-false-hope`**, and **`frozen-chain-three`**.
3. **arXiv metadata title vs. manuscript title**: The arXiv header truncates the title after *"Safety-Refusal Confound"*, whereas the full manuscript title (`HTML L59`, `PDF Page 1`) ends with *"...and a Safety-Refusal Confound in LLM Blocks-World Planning"*.
4. **`§5.4` byte-identical note control description**: `§5.4` motivates testing *"notes present versus absent"* with frozen notes, then parenthetically describes the `5/5` vs. `5/5` comparison as *"(notes given to the full pipeline, versus notes given to Juggad alone)"*; coupled with single-model (`claude-sonnet-5-5`), single-seed (`n = 10`), `9`-task blocks-world scope, treat the `Play` finding as a methodological control lesson (freeze stochastic memory artifacts and reject no-op edits) rather than a universal refutation of experiential memory.

---

## Practical Engineering Takeaways

1. **Gate multi-agent debate claims on zero-shot single-call and compute-parity baselines before adding personas**: Consistent with [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md) (`"DON'T: Claim coordination gains over greedy decoding without sample-parity and compute-parity baselines and 6D PACE accounting"`), verify that `1` direct call does not already saturate feasibility classification (`90/90` in `AJuG`) before paying `15x` debate calls.
2. **Extend infeasible-task benchmarks to score minimum-cost solver-verified specification repair**: When tasks can be over-constrained (scheduling, hardware/EDA constraints, config synthesis, dependency resolution), pair an exact verifier (`Guru`) with a typed, costed relaxation proposer (`Juggad`, $k \ge 3$ candidates) and audit edit-cost dominance (`add_slot` cost `1` shadowing `introduce_block` cost `3`) plus no-op edit rejection.
3. **Write multi-agent role prompts in plain functional register and log `stop_reason == 'refusal'` per role**: Avoid metaphorical `"rule-breaker / lateral workaround / rebel skeptic"` persona prompts that trip provider safety classifiers on benign multi-constraint or adversarial-preamble tasks (`46/60 -> 60/60` repair recovery from register cleanup alone), and always separate API `refusal` stops from `max_tokens` and reasoning failures in evaluation telemetry (extending `"DO: Measure safety compliance separately from accuracy"` in [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md)).
