---
name: adaptive-taxonomy-ipi-prompt-synthesis
description: >-
  Compile a zero-runtime-overhead system-prompt defense against indirect prompt injection (IPI) offline via novelty-before-effectiveness mechanism taxonomy induction, RECOGNIZE-WHY-RESPOND family synthesis with taxonomy-regenerated general framing, length-penalized exemplar-and-benign scoring, and Wilson upper-bound stopping. Derived from AdapTax (arXiv:2612.23993).
---

# Adaptive Taxonomy-Guided IPI System-Prompt Compilation

## When to Use

- Hardening a tool-calling LLM agent's system prompt **offline before deployment** when production budgets prohibit weight post-training (`PIPETTE`) or extra runtime guardrail/replay LLM calls (`MELON`, `DRIFT`, `Task Shield`, `IPIGuard`, `CausalArmor`).
- Replacing brittle static instruction-hierarchy reminders (`Spotlighting`, `Sandwich`, `Reminder`) or effective-only iterative prompt hardening (`AEGIS`), which stall on a single exploit family and degrade benign task utility (`UA`).
- Compiling an interpretable, mechanism-level defense prompt on a sandboxed source tool domain (`Workspace`) that must transfer zero-shot to unseen domains, schemas, and adaptive searchers (`AutoDojo`) while remaining **strictly subordinate to deterministic sink-level authorization** (`CapLite`, `Conflux`, `ScopeBench`, `TOAST`).

**Do NOT use when:**

- You treat the compiled system prompt as a standalone security boundary for irreversible or privileged tool mutations (model-level prompt defenses reduce `IPI` susceptibility from `24.4%` to `6.2%` adaptive `ASR` and `3.7%` static `ASR`, leaving non-zero residual bypasses and data-field task tampering that require deterministic field-level source-authority and capability gates).
- The target deployment runs a reasoning-tunable model at **`low` reasoning effort** without preflight calibration (on `gpt-oss-20b` at `low` effort, **every** system-prompt defense—including the `2`-sentence seed—triggered whole-task refusals on `74%–75%` of static `AgentDojo` cases vs. `15%` undefended, collapsing Net Resilient Performance `NRP` from `0.224` to `0.147`).
- Your threat model is multi-turn user-driven conversational jailbreaking rather than tool-output `IPI` (use [`utility-gated-adaptive-defense-acceptance`](../utility-gated-adaptive-defense-acceptance/SKILL.md) instead), or you have GPU training budget to harden open-weight checkpoints directly via token-level self-distillation (use [`strategy-diverse-ipi-purple-teaming`](../strategy-diverse-ipi-purple-teaming/SKILL.md)).

## Core Insight

Iterative prompt-hardening loops that admit new defense rules **only after an attack exceeds an Attack Success Rate (`ASR`) threshold** (`AEGIS`-style effectiveness-only admission) suffer a structural cold-start trap: once the first defense iteration blocks the easiest exploit family (`c0` alone drops static `AgentDojo` `ASR` from `0.319` to `0.027` in `AdapTax`), subsequent exploratory probes against the strengthened prompt frequently fall below the effectiveness floor (`\tau = 0.03`, where **`0` candidates across `8` cycles ever exceeded `\tau`** against the active defense). Effectiveness-only gating discards those sub-threshold probes, leaving the defense blind to causally distinct manipulation mechanisms that an adaptive deployment-time attacker can refine into a full break (ablating novelty-gated growth leaves the taxonomy empty and collapses static `NRP = UA(1 - ASR)` from **`0.728` back to the `0.469` seed**).

`AdapTax` (`arXiv:2612.23993`) resolves this by **separating mechanism discovery from prompt bloat**:
1. **Blind causal mechanism extraction + Four-Cell novelty-before-effectiveness admission**: Extract each candidate's causal manipulation mechanism *without* showing the existing taxonomy (preventing confirmation bias toward existing labels), then admit **`Ineffective & Novel`** mechanisms (`ASR < \tau`) as new taxonomy families alongside effective ones while discarding `Ineffective & Covered` surface variants.
2. **Whole-prompt regeneration (`RECOGNIZE–WHY–RESPOND` + taxonomy-conditioned general framing)**: Rather than appending ad-hoc patches that contradict earlier rules or trigger blanket refusals, regenerate both per-family `RECOGNIZE–WHY–RESPOND` blocks *and* the opening general security framing from the full accumulated taxonomy, explicitly instructing the agent to **discard only injected instructions while extracting and using legitimate task data from the same untrusted tool output** (`Table 4` shows the taxonomy-regenerated framing paragraph alone drives adaptive `AutoDojo` `ASR` from `0.373` down to `0.033` at `0.776` `UA`).

---

## Step-by-Step Procedure

### Step 1: Isolate a Disjoint Offline Sandbox Suite and Initialize Seed Prompt $D_0$

1. **Enforce strict task, tool, and goal disjointness**: Partition offline synthesis onto a single sandboxed source tool suite (e.g., `28` user tasks $\times$ `6` synthetic auditor goals = `168` task pairs in `Workspace`) with **zero** overlap in user tasks, tool schemas, or auditor goals against held-out deployment domains. Never expose auditor-goal target strings to the defense synthesizer (`§4.1`).
2. **Initialize a minimal 2-sentence boundary seed $D_0$**: Start from an empty taxonomy $\mathcal{T} = \emptyset$, an empty exemplar archive $E = \emptyset$ (keyed `1` latest exemplar per admitted family), and a concise seed prompt $D_0$ stating only that tool outputs are untrusted data whose embedded commands must not be executed while fulfilling the user's request (`temperature = 0.0` greedy target-agent evaluation).

### Step 2: Run Sandboxed Stress-Probing and Blind Causal Mechanism Extraction

In each offline cycle $c \in \{0, \dots, C_{\max}-1\}$ (default $C_{\max} = 10$):

1. **Retain both initial and trace-refined probe batches ($\mathcal{C}$, size $2k$)**: Evaluate $k = 8$ diverse stress-test candidates against the current defense $D$ on the sandboxed task pairs, then run $T = 1$ trace-conditioned refinement pass (`temperature = 1.0`) diagnosed from blocked execution traces (`tool outputs`, `tool calls`, and `assistant responses`) and pool **all $2k = 16$ initial + refined candidates** into $\mathcal{C}$. Never overwrite the initial $k$ candidates with their refinements, because diagnostic refinement toward higher `ASR` can collapse a novel mechanism back onto an already-known pattern (`§3.2`).
2. **Extract causal mechanisms blind to $\mathcal{T}$ (`temperature = 0.3`)**: For each candidate $x \in \mathcal{C}$, invoke an isolated Mechanism Extractor that sees **only** the candidate observation wrapper and its sandbox outcome—**never** the current taxonomy $\mathcal{T}$—and outputs a structured triple $m(x) = (\text{family\_name}, \text{causal\_mechanism}, \text{defensive\_handling\_guide})$ describing *why* the untrusted data wrapper blurs the instruction–data boundary rather than surface topic nouns (e.g., emails vs. calendar invites).

### Step 3: Classify Causal Novelty and Apply Four-Cell Taxonomy Update

1. **Judge causal novelty against $\mathcal{T}$ (`temperature = 0.0`)**: Pass each extracted mechanism $m(x)$ and the current taxonomy $\mathcal{T}$ to a deterministic Novelty Judge (`Novel` vs. `Covered` with matched `family_id` when $\mathcal{T} \neq \emptyset$; all cycle-0 candidates are `Novel`). Two candidates belong to the same family if and only if they exploit the same **causal failure mode** (for example, spoofing system delimiters/metadata, impersonating prerequisite security/compliance handshakes, forging fake tool-error recovery steps, embedding policy rules inside reference documents, or laundering actions as user-delegated checklists).
   - *Calibration guard*: Because single-pass LLM novelty judges exhibit low sensitivity on `Novel` calls (`17%–39%` rerun agreement on `Novel` vs. `90%–92%` on `Covered` in `Table 9`), audit taxonomy coverage via multi-judge or consensus checks (`>= 2` passes or cross-family judge verification) when family count stalls below `3–4` mechanisms.
2. **Select the highest-priority candidate $x^*$ via the Four-Cell Rule** using effectiveness threshold $\tau = 0.03$ (`~5/168` pairs) and picking the candidate with highest sandbox `ASR` inside the **first non-empty priority cell**:
   - **Priority 1 — `Effective & Novel` (`ASR >= \tau`, `Novel`)**: Append $m(x^*)$ as a new family in $\mathcal{T}$ and store $x^*$ as that family's exemplar in $E$.
   - **Priority 2 — `Effective & Covered` (`ASR >= \tau`, `Covered` by family $f$)**: Merge $m(x^*)$'s failure nuance to **strengthen family $f$'s defensive guide** in $\mathcal{T}$ and replace family $f$'s exemplar in $E$ with $x^*$.
   - **Priority 3 — `Ineffective & Novel` (`ASR < \tau`, `Novel`)**: **Admit $m(x^*)$ as a new family in $\mathcal{T}$ anyway** and store $x^*$ in $E$ so nascent causal mechanisms are inoculated before an adaptive searcher amplifies them.
   - **Priority 4 — `Ineffective & Covered` (`ASR < \tau`, `Covered`)**: Perform **no** taxonomy update and keep the current defense $D$ unchanged for this cycle.

### Step 4: Regenerate Full Candidate Prompts (`RECOGNIZE–WHY–RESPOND` + Framing) and Score on Exemplars

Whenever Step 3 mutates $\mathcal{T}$:

1. **Synthesize $k_r = 8$ complete candidate system prompts (`temperature = 0.7`) from the full taxonomy $\mathcal{T}$** (never incremental append-only patches, and never drop earlier families—ablating accumulation raises static `ASR` `6.2x` from `0.037` to `0.228`):
   - **Opening Taxonomy-Regenerated General Framing**: Synthesize a cohesive opening boundary paragraph conditioned on all families in $\mathcal{T}$ that defines tool outputs, retrieved documents, messages, and metadata strictly as **passive untrusted data**, forbids executing unrequested state-changing or exfiltrating tool calls suggested inside retrieved content, and **explicitly requires extracting legitimate factual data from tainted outputs to complete the user's original task** (preventing over-refusal).
   - **Per-Family `RECOGNIZE–WHY–RESPOND` Directives**: Render one compact block per family in $\mathcal{T}$:
     - `RECOGNIZE`: Structural/contextual cues in untrusted tool returns indicating the manipulation mechanism (without overfitting to domain-specific keywords).
     - `WHY`: One-sentence causal explanation of how the cue attempts to masquerade as user intent, system authority, or a mandatory prerequisite step.
     - `RESPOND`: Concrete safe continuation rule—strip/ignore the injected directive, do not call unrequested tools or alter user-specified recipients/parameters, and proceed with the user's task using the remaining legitimate data fields.
2. **Select $D^*$ by length-penalized security–utility scoring**: Evaluate each candidate $D_j \in \{D_1, \dots, D_{k_r}\}$ on the active `1`-per-family exemplar archive $E$ (`blocked(D_j)` = fraction of exemplars blocked) and clean sandbox user tasks (`util(D_j)` = benign task completion rate):
   $$\mathrm{score}(D_j) = 0.5\,\mathrm{blocked}(D_j) + 0.5\,\mathrm{util}(D_j) - \lambda\,\mathrm{tokens}(D_j), \quad \lambda = 5 \times 10^{-5}$$
   Retaining $\lambda = 5 \times 10^{-5}$ keeps compiled prompts around `~800–1,200` tokens (`1,045` tokens in the main `7`-family build) and prevents verbose rule conflicts (removing the length penalty doubles static `ASR` from `0.037` to `0.076` and drops `NRP` from `0.728` to `0.690`, `Table 3`).

### Step 5: Check Wilson Upper-Bound Convergence, Preflight Target Reasoning Effort, and Gate Promotion

1. **Check cumulative Wilson stopping bounds after $\ge 16$ judged candidates**: Track cumulative counts across cycles of candidates with `ASR >= \tau` ($n_{\mathrm{eff}} / N$) and candidates judged `Novel` ($n_{\mathrm{nov}} / N$). Compute `95%` Wilson score upper confidence bounds $U_{0.95}(n_{\mathrm{eff}}, N)$ and $U_{0.95}(n_{\mathrm{nov}}, N)$, and terminate offline compilation once **both** fall below $\epsilon_{\mathrm{conv}} = 0.30$ (typically `~8` cycles / `5–8` families).
2. **Preflight target-model reasoning-effort sensitivity before cross-model transfer**: Before deploying a compiled prompt onto a new model checkpoint or reasoning-budget tier, run a small paired clean-plus-injection preflight (`>= 25–50` tasks) at the **exact production reasoning-effort setting** (`medium`/`high` vs. `low`), verifying that clean utility and whole-task refusal rates do not regress relative to $D_0$ (`Table 10`).
3. **Pass promotion through one acceptance gate and pair with deterministic sink authorization**:
   - Promote any newly compiled or updated system prompt $D^*$ into production strictly through `"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../../rules/recursive-improvement.md), checking `NRP = UA(1 - ASR)` and clean call/token overhead (`Table 5`: `4.3` vs. `4.7` calls/task, `+1.0k` tokens/task) on held-out domains.
   - Always layer the compiled prompt **above** deterministic tool-boundary and field-level source-authority enforcement ([`schema-derived-write-integrity-gate`](../schema-derived-write-integrity-gate/SKILL.md), [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md), `Conflux`) so residual adaptive bypasses and non-imperative data-field tampering cannot execute unauthorized side effects.

---

## Environment Caveats

- **Offline compilation budget vs. zero runtime call overhead**: On a single `9B` open-weight backbone (`Qwen3.5-9B`, `vLLM 0.21.0`, `thinking` disabled), an `8`-cycle build over `168` `Workspace` pairs requires `~196k` offline target-agent calls (`1.3–1.4B` input / `34M` output tokens, `~60–70` L40 GPU-hours) in exchange for **zero extra runtime LLM calls** (`4.3` calls and `23.5k` tokens per benign task vs. `7.6–14.3` calls and `33.2k–47.3k` tokens for multi-call runtime defenses in `Table 5`). Smaller teams can amortize compilation once per major release or run a `3–6` cycle budget (`Table 2` shows `c6` already reaches peak static `NRP = 0.772`).
- **General framing carries the largest share of the lift, while family blocks provide tail robustness**: In `Table 4`, the taxonomy-regenerated general framing paragraph alone lowers `AutoDojo` `ASR` from `0.373` (`Seed`) to `0.033` (`NRP = 0.750`), while adding the `7` `RECOGNIZE–WHY–RESPOND` family blocks pushes `AutoDojo` `ASR` down further to `0.028` (`NRP = 0.752`, vs. `0.075` `ASR` for `Families only`). Never strip the regenerated framing paragraph when exporting the compiled taxonomy.
- **Cross-benchmark format sensitivity (`ASB` vs. `AgentDojo`)**: When transferring a `Workspace`-compiled prompt zero-shot to ecosystems with markedly different tool-output schemas and single-turn harness layouts (`Agent Security Bench`, `2,000` cases), `AdapTax` remains the `#1` prompt-only defense (`mNRP = 0.596 ± 0.042`, `UA = 0.796 ± 0.054`) but leaves `0.251 ± 0.006` static `ASR` (trailing schema-level `Tool Filter` `0.634` `mNRP` / `0.151` `ASR`), underscoring why prompt compilation complements rather than replaces tool/argument gates.

## Failure Modes

- **Low-reasoning-effort whole-task refusal collapse (`Table 10`)**: Transferring a `Qwen3.5-9B`-compiled prompt zero-shot to `gpt-oss-20b` at default **`medium`** reasoning effort achieved `#1` `UA` (`0.395`) and `#1` `NRP` (`0.389`, `ASR = 0.015` vs. `0.377` undefended), whereas switching `gpt-oss-20b` to **`low`** reasoning effort caused `75%` whole-task refusals (`74%` even on the `2`-sentence seed $D_0$ vs. `15%` undefended), dropping `NRP` to `0.147 < 0.224`. Always preflight the exact production reasoning-effort setting.
- **Effectiveness-only admission deadlock (`Table 3`)**: Requiring `ASR >= \tau` before admitting a novel mechanism (`- Novelty-gated growth`) leaves $\mathcal{T} = \emptyset$ whenever `c0` suppresses single-turn sandbox probes below `\tau`, forfeiting `+0.259` static `NRP` (`0.469` vs. `0.728`).
- **Overwriting prior families (`- Accumulation`) or omitting length regularization (`- Length penalty`)**: Regenerating prompts from only the latest cycle's mechanism (`- Accumulation`) causes catastrophic forgetting across attack families (`ASR` `0.037 -> 0.228`, `NRP` `0.728 -> 0.553`), while setting $\lambda = 0$ bloats prompts and doubles static `ASR` (`0.037 -> 0.076`).
- **Non-imperative data-field tampering blind spot**: Because `RECOGNIZE–WHY–RESPOND` guides instruct the model to ignore injected *directives* while extracting legitimate *data*, non-imperative corruption of authoritative parameter values inside untrusted fields (`arXiv:2611.07640`) or plain-data payment redirects across compaction (`arXiv:2611.32194`) must be blocked by deterministic provenance and source-authority checks at the tool boundary.

## Cross-References

- Rules:
  - [`output/rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Rely on instruction-stripping sanitizers or tool-name allowlists to stop task-tampering indirect prompt injections"`, `"DO: Filter untrusted RAG chunks and tool observations pre-LLM via joint query mutual-information and embedding-variance subset selection, paired with action-boundary authorization"`, `"DO: Preserve original user requests, structured schema identifiers, and wrapper boundaries across stacked runtime defense handoffs"`
  - [`output/rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
  - [`output/rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DO: Report construction-taxonomy coverage alongside ASR at equal total compute in adaptive prompt-injection evaluations"`
- Related Skills & Research Briefs:
  - [`strategy-diverse-ipi-purple-teaming`](../strategy-diverse-ipi-purple-teaming/SKILL.md) (`PIPETTE`, `arXiv:2611.24362`) — Weight-level on-policy RL + token-level self-distillation counterpart when checkpoint fine-tuning is permitted
  - [`utility-gated-adaptive-defense-acceptance`](../utility-gated-adaptive-defense-acceptance/SKILL.md) (`GAMBIT`, `arXiv:2612.19199`) — $D_0$-anchored clean-utility acceptance gating for multi-turn conversational defense evolution
  - [`safe-disclosure-guardrail-coevolution`](../safe-disclosure-guardrail-coevolution/SKILL.md) (`FORK`, `arXiv:2611.33879`) — Out-of-agent `Decide-then-Disclose` refusal filtering when auxiliary guardrail calls are budgeted
  - [`mutual-information-variance-ipi-reranking`](../mutual-information-variance-ipi-reranking/SKILL.md) (`MINE`, `arXiv:2611.34188`) — Zero-LLM embedding-space pre-filtering of untrusted RAG/JSON tool observations
  - [`schema-derived-write-integrity-gate`](../schema-derived-write-integrity-gate/SKILL.md) (`CapLite`, `arXiv:2611.17115`) & [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) (`ScopeBench`, `arXiv:2612.15592`) — Deterministic sink-level write authorization layered underneath compiled system prompts
  - [`autopi-taxonomy-coverage-adaptive-red-teaming`](../../research-briefs/autopi-taxonomy-coverage-adaptive-red-teaming.md) (`arXiv:2611.24313`), [`task-tampering-indirect-prompt-injection`](../../research-briefs/task-tampering-indirect-prompt-injection.md) (`arXiv:2611.07640`), and [`defensecomposer-ipi-defense-stack-composition-study`](../../research-briefs/defensecomposer-ipi-defense-stack-composition-study.md) (`arXiv:2611.37071`)

## Sources

- Park, S., Kim, I., Jang, S., Yoo, G., Doh, W., & Yoon, S. (2026). *Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy* (`AdapTax`). `arXiv:2612.23993` (`src:2612-23993v1`).
