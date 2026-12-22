---
name: lean-state-machine-harness-contract-verification
description: >
  Expose subtle concurrency, cancellation, context-budget, memory-consistency,
  and read-only command-approval bugs in production agent harnesses by building
  dependency-free executable Lean 4 extended state-machine models, checking
  correspondence via differential testing against live stores/executables,
  auditing proof axioms (`no sorryAx`), and running directed counterexample
  replay before proving repaired models (`KiroLean`).
source: "arXiv:2612.33911"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Lean 4 Extended State-Machine Contract Verification and Counterexample Replay for Agent Harnesses (`KiroLean`)

## When to Use

Use this `8`-stage verification-guided workflow (`KiroLean`, `arXiv:2612.33911`) when auditing, hardening, or gating modifications to **stateful agent-harness runtime primitives** (Python/TypeScript/Go/Rust task queues, session turn permits, background/cron job cancellation lifecycles, persistent memory stores, context-window builders, and read-only CLI command classifiers) where:
- Components couple through **asynchronous events, teardown/replacement races, shared SQLite/disk state, and platform-specific option/operand CLI parsing**—causing safety and isolation failures *even when all memory and prompt content is trusted* (`§I`, `§IV-C`), and eluding unit tests or settled-between-events randomized fuzzers (`§III-C`).
- Automated harness optimizers (`Meta-Harness`, `MILO`, `MESH-Harness`, [`behavioral-rubric-guided-harness-evolution`](../behavioral-rubric-guided-harness-evolution/SKILL.md)) or human PRs propose structural edits to runtime primitives that must preserve **inductive ownership, cancellation finality, character/byte budget accounting, and read-only approval soundness** over *all* modeled event sequences.

**Do NOT use when:**
- You assume a compiled Lean proof of a **model** automatically certifies the **production host-language patch** or defends against **prompt injection / memory poisoning**: `KiroLean` proofs hold over the modeled transition system under explicit atomicity/parsing assumptions (`Agreement on sampled inputs does not establish refinement; repaired-model proofs do not verify production patches`, `§II-C`, `§V-C`), and memory consistency proofs (`M1–M5`) do **not** establish retrieval quality or untrusted-memory poisoning resistance (pair with [`proof-carrying-capability-lease-authorization`](../proof-carrying-capability-lease-authorization/SKILL.md), `arXiv:2612.28569`, or `PerMIT` provenance mediation for untrusted content).
- You treat **failed proof attempts or unvalidated model counterexamples** as confirmed production bugs without **directed replay on the unmodified implementation**: an input validator in `KiroCrew` stripped the `NUL` separator required by `M2`'s raw-key model counterexample (`0` reproduction), and `3 / 6` `CronAt.lean` counterexamples did not reproduce in `5–10` trials (`§III-D`, `§V-A`).

## Core Insight

Agent harnesses are **interacting extended state machines** whose bugs hide in state distinctions that casual abstractions erase: **reusable session keys vs. unique session identities** (`Permits.lean`), **pending vs. awakened waiters across async suspension points**, **pre-start vs. post-start one-shot job cancellation** (`CronAt.lean`), **displacement of content by an omission notice itself** (`CTX-C2-F1`), **UTF-16 code units vs. UTF-8 byte caps** (`1.5x` CJK cap overrun), and **bare `-` or BSD post-operand option tokens acting as output filenames** (`uniq - output.txt` in `Uniq.lean`).

**`KiroLean`** (`arXiv:2612.33911`, `Lean 4.28.0` with zero external `Lake` dependencies, driven by `Kiro CLI v3` + `Claude Opus 5.5` with human specification/reachability review) bridges formal Lean transition models $M$ and unmodified Python harness code $I$ through two bidirectional checks:
1. **Sampled Differential Correspondence (`Eq. 1`)**: $\forall x \in S,\ E_Y(I(x)) = M(E_X(x))$ comparing **both return outputs and post-operation state** against real SQLite stores and real OS executables (`uniq`, `Git 2.50.1`) to repair model/driver drift before trusting proofs.
2. **Kernel-Checked Inductive Proofs + Directed Counterexample Replay**: Auditing compiled proofs strictly to `{propext, Classical.choice, Quot.sound}` (**never `sorryAx`**, with joint-satisfiability witnesses and `native_decide` flagged separately), while enforcing violating counterexample event orderings (mock providers, slowed disk writes, controlled hand-off interleavings) against unmodified code so **only observed implementation failures count as findings**—leading directly to merged production fixes (`PR #25130` and `PR #26128` in Apache-2.0 `KiroCrew`).

| `KiroCrew` Property Category (`Table I`, `19` Lean 4.28.0 models: `5` core + `14` supplemental) | Target Contracts | Reproduced Findings | Verified Invariants, Differential Probes & Reproduced Production Defects (`arXiv:2612.33911`) |
|:---|:---:|:---:|:---|
| **Concurrency** (`TaskQ`, `Permits`, `CronAt`; commits `909e0fc19382`, `1b91dd96bc36`) | `16` | **`2`** | **`TaskQ`**: Proved `stale_writer_fenced_out` & `claim_exclusive` via generation-incrementing `TaskStore.claim`; **`0` mismatches across `20,333` SQLite calls in `4,500` sequences**. **`Permits.lean` (Finding 1 -> merged `PR #26128`)**: Session teardown while turn `A` held key `k` + replacement turn `B` under `k` let `A`'s stale `release(k)` free `B`'s permit, allowing turn `C` to overlap `B` (plus blocked waiters & double release; missed by settled randomized driver, reproduced via directed ordering). **`CronAt.lean` (Finding 2 -> merged `PR #25130`)**: `delete_after_run` one-shots cancelled *before* first step or during pre-execution checks stayed enabled (`3 / 6` model witnesses reproduced, `1` via slowed disk write). |
| **Tool Permissions** (`Uniq`, `GitFlags`; commit `909e0fc19382`) | `9` | **`3`** | **`Uniq.lean` (`2` findings)**: (a) Treating bare `-` as an option approved read-only execution of pipeline `... \| uniq - output.txt` (**arbitrary file write**); (b) BSD `uniq` treats option-shaped tokens *after* an input operand as output filenames (both reproduced; `6,300` differential output comparisons = `3` runs $\times$ `700` shared inputs across operand extraction, classification & BSD write target). **`GitFlags.lean` (`1` finding)**: Missing write-flag entry for `git blame` (bounded to `Git 2.50.1` tested commands/spellings). |
| **Context Management$^\dagger$** (`C1–C5`; commit `373d2be8eaec`) | `5` | **`1`** | Scoped proofs + pinned-source probes (`4,608` skill-delivery rollback/resend transitions `C1`, `2,916` whole-block admissions `C2`, `441` span-remapping pairs `C3`, partition attribution `C4`, `72` config/scope reader-exclusion cases `C5`). **`CTX-C2-F1` (`1` finding)**: `ContextBuilder` omission notice ignored the text it displaced (`101,355`-char input at `96,410`-char budget kept `96,179` chars + `231`-char notice: **`5,176` chars removed, only `4,945` reported**). |
| **Memory & Persistence$^\dagger$** (`M1–M5`, `H1–H4`; commit `373d2be8eaec`) | `9` | **`0`** | Proved preview-revision edit tokens + idempotent retry receipts (`M1`), non-aliasing lesson keys (`M2`, where `NUL`-separator model witness was blocked by production input validator $\to$ `0` repro), record-index consistency (`M3`), fixed-snapshot pagination (`M4`), edit-identity retention (`M5`), single-occurrence frozen history prefix (`H1`), flushed-marker replay clearing (`H2`), disk-revision CAS summary publication (`H3`), and distinct-content archive-before-publish (`H4`). |
| **`KiroCrew` Catalog Total (+ Exploratory CLI Audits, `§V-B`)** | **`39`** (`25` core + `14` supp.) | **`6`** (+`4` out-of-catalog CLI bugs) | Exploratory `Kiro` harness/CLI audits (`§V-B`) additionally surfaced **UTF-16 code-unit vs. UTF-8 byte-limit confusion** (allowing CJK text to reach **`1.5x` the cap**), live-vs-reloaded spec-mode rule placement drift, **literal approval paths interpreted as globs**, and concurrent startup registration loss. |

*(Manuscript verification note: `100%` of `Table I`, the `fixed_P2` theorem listing, numbers, and prose match verbatim between the `626`-line LaTeXML HTML and `6`-page [`549`-line] IEEE PDF. `PDF Figure 1` [`p. 2`] supplies the `8` numbered pipeline stage boxes [`1. Recover contracts` through `8. Model and prove repair`] omitted from HTML figure text, and `PDF References [4, 5, 9–12]` [`p. 5`] print explicit URLs [`https://github.com/kirodotdev/KiroCrew/pull/26128`, `.../pull/25130`] rendered as generic `Link` anchors in LaTeXML.)*

## Step-by-Step Procedure

### Step 1: Recover Tractable Contracts and Build Dependency-Free Executable Lean 4 Transition Models (`Stages 1–2`)

Target stateful lifecycle, concurrency, context-budget, and permission-classifier modules pinned to an exact Git commit (`§II-B`, `§II-C`, `§III-A`):
1. **Preserve bug-critical semantic distinctions in the state type `St`**:
   - Separate **immutable session/job identities `s : Nat`** from **reusable lookup keys `k`** (`Permits.lean`), **generation numbers** from worker IDs (`TaskQ`), **pending vs. awakened waiters** across every `await` / async suspension boundary (splitting each multi-step async method into atomic transitions at suspension points), **character/code-unit counts vs. UTF-8 byte lengths vs. notice-displaced text** (`C2`), and **POSIX/GNU vs. BSD post-operand option parsing** (`Uniq.lean`).
2. **Keep models executable in standard `Lean 4` (`Lean 4.28.0`) without external `Lake` dependencies**: Record an explicit manifest mapping every modeled transition to its host source lines and listing every environmental/atomicity assumption (e.g., single-statement SQLite atomicity, modeled restart points).

### Step 2: Validate Model–Implementation Correspondence via Stateful Differential Testing (`Stage 3`)

Before trusting any proof to reflect production code, test correspondence (`Eq. 1`: $\forall x \in S,\ E_Y(I(x)) = M(E_X(x))$):
1. **Feed identical generated operation sequences and option/operand matrices to both the executable Lean oracle and the unmodified host module**:
   - Exercise stale worker generations, teardown/re-registration sequences, and flag/operand permutations against **real temporary SQLite stores** (`20,333` calls across `4,500` sequences in `TaskQ`) and **real platform binaries** (`uniq`, `git` `2.50.1` across `700` base inputs $\times$ `3` extraction/classification/target checks, noting shared-input dependence) with network access disabled and out-of-scope background timers/workers cleanly paused (`§V-A`).
2. **Compare both return values AND post-step internal state** after every operation. Whenever $E_Y(I(x)) \neq M(E_X(x))$, fix the model abstraction or test-driver encoding before attempting proofs.

### Step 3: Attempt Inductive Proofs, Audit Kernel Axioms, and Extract Checked Refutations (`Stages 4–5`)

Formalize the target contract $P_M$ over reachable states (`Steps init st`, `§II-B–II-D`):
1. **Separate failed proof search from checked refutations**: Never report a stuck tactic or unproved obligation as a bug—investigate whether the claim is false, the model omitted a precondition, or proof search needed an inductive strengthening lemma. When a contract is violated in $M$, construct an explicit witness trace $w$ and machine-check the refutation $\neg P_M(w)$.
2. **Enforce strict kernel axiom & non-vacuity audits (`§II-D`)**:
   - Require `lean` to exit `0` with **only** `{propext, Classical.choice, Quot.sound}` in the axiom audit—**reject `sorryAx` unconditionally**.
   - Provide **concrete joint-satisfiability witnesses** proving theorem hypotheses are non-vacuous (preventing vacuous `False -> P` "proofs").
   - Report finite table/command checks using `native_decide` **separately** as bounded compiler-trusted checks rather than pure kernel proofs, and have a human review theorem statements for specification faithfulness (`FVSpec` / `claimcheck` hazard, `§IV-B`).

### Step 4: Run Directed Counterexample Replay on Unmodified Production Code and Prove Repaired Models (`Stages 6–8`)

Connect model refutations $\neg P_M(w)$ to real runtime behavior (`§II-C`, `§III-C–III-E`):
1. **Enforce counterexample event orderings via directed replay drivers (`Stages 6–7`)**: Because randomized test drivers that settle pending futures between events miss hand-off races (`§III-C`), build directed harnesses using controlled task interleavings, mock providers, and injected I/O delays (e.g., slowed disk writes in `CronAt.lean`) against the **unmodified** repository commit, and verify caller/configuration reachability (`M2`'s `NUL`-key witness was unreachable due to upstream input sanitization; `3 / 6` `CronAt` witnesses reproduced). Classify **only observed implementation failures** as confirmed findings.
2. **Prove the repaired model before merging production fixes (`Stage 8`)**: Model the proposed fix (e.g., retaining removed sessions' holder records across teardown verbs in `Permits.lean` $\to$ `fixed_P2` mutual exclusion; disabling cancelled `delete_after_run` one-shots before payload start in `CronAt.lean`; forbidding bare `-` and BSD post-operand write targets in `Uniq.lean`), check that narrower candidate repairs don't leave residual counterexamples (`§III-C`), re-prove safety + preservation of unaffected behaviors, re-run differential checks against the patched host code, and gate any automated harness self-modification through `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

## Environment Caveats

- **Platform & version specificity of CLI read-only classifiers (`§III-E`, `§V-B`, `§V-C`)**: Read-only command-approval soundness depends on the **exact target OS/binary parser**—BSD `uniq` parses option-shaped tokens after an input operand as an output filename (unlike GNU-only assumptions), bare `-` shifts positional operand indices (`uniq - output.txt`), `GitFlags.lean` coverage is bounded to `Git 2.50.1` tested spellings, and glob-interpreting approval matchers mishandle literal file paths containing `[` or `*`. Re-run differential executable probes on every target deployment OS (macOS/BSD vs. Linux/GNU) and tool upgrade.
- **Character, UTF-16 code-unit, UTF-8 byte, and omission-notice accounting (`§V-A`, `§V-B`)**: Measuring budgets in Python characters or UTF-16 code units does **not** bound UTF-8 wire bytes (`CJK` text reaches **`1.5x` the UTF-8 byte cap**) or provider BPE tokens, and inserting a `231`-char truncation/omission notice without subtracting its own displaced span under-reports omitted content (`5,176` removed vs. `4,945` reported in `CTX-C2-F1`, and can overflow tiny remaining allowances).
- **Scoped subcontract boundaries (`§III-B`, `§V-A`, `§V-C`)**: `TaskQ` generation-fencing proofs assume atomic SQLite store transitions and do **not** guarantee service-level exactly-once external side effects (pair with [`proof-carrying-capability-lease-authorization`](../proof-carrying-capability-lease-authorization/SKILL.md) `AMBIGUOUS` retry suppression); liveness proofs (`waiter progress`) assume scheduler fairness; and cross-writer cache freshness, pre-marker crash windows, and duplicate-occurrence history archival remain open unless explicitly modeled.

## Failure Modes

| Failure Mode | Symptom / Root Cause | Mitigation |
|:---|:---|:---|
| **Keying turn permits or locks solely by reusable session/channel key `k`** | Teardown + re-registration under `k` lets a departing turn's `release(k)` unlock the new session's active permit, causing concurrent turn corruption (`Permits.lean`, `PR #26128`) | Bind permits and holder records to monotonically unique session/turn identities `s` distinct from reusable routing keys `k`, settling held permits on every teardown verb (Steps 1, 4) |
| **Coupling one-shot cancellation finality to post-start failure hooks** | Cancelling a `delete_after_run` job *before* step 1 or during pre-checks leaves the job enabled for future dispatch (`CronAt.lean`, `PR #25130`) | Model pre-schedule, pre-check, running, and persistence states explicitly and prove cancellation finality across every lifecycle state before payload start (Steps 1, 4) |
| **Approving "read-only" shell commands via naive flag-prefix scanning** | `uniq - output.txt`, BSD post-operand tokens, missing `git blame` write flags, or literal paths parsed as globs grant silent file-write primitives (`§III-E`, `§V-B`) | Differential-test classifier models against real target-OS executables across bare `-`, `--`, post-operand tokens, and literal-vs-glob paths (Step 2) |
| **Relying on settled-between-events random fuzzing or un-replayed model proofs** | Settled random drivers miss async hand-off races (`§III-C`), while `sorryAx`, vacuous hypotheses, or upstream-sanitized model witnesses (`M2` `NUL` key) produce false confidence/alarms | Split transitions at async suspension points, audit `{propext, Classical.choice, Quot.sound}` + satisfiability witnesses, and require directed replay on unmodified code (Steps 3–4) |
| **Accounting truncation notices or UTF-16 lengths outside byte caps** | Omission notices under-report removed text (`5,176` vs. `4,945` chars, `CTX-C2-F1`) and UTF-16 counts let CJK payloads hit `1.5x` UTF-8 byte limits (`§V-A–V-B`) | Deduct notice length from retained budget before emission and enforce byte- and tokenizer-accurate caps end to end |

## Cross-References

- **Rules**:
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DO: Prove bidirectional guard equivalence against locked formal SOP specifications over harness-owned call history and differentially validate translated harness plugins"`, `"DO: Classify every agent command before execution"`, and `"DO: Enforce two-axis tampering audits on self-modifying agent harnesses"`
  - [`../../rules/agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) — `"DON'T: Report formal verifier acceptance (Surface A) without syntactic specification binding (Surface B) and semantic specification fidelity (Surface C) checks"`
  - [`../../rules/skill-system-design.md`](../../rules/skill-system-design.md) — Context-assembly budget invariants and skill-delivery rollback
  - [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"`
- **Spec Templates**:
  - [`../../specs/agent-sandbox.spec.md`](../../specs/agent-sandbox.spec.md) — Read-only command-classifier option/operand verification, generation-fenced worker writes, and session-permit teardown isolation
  - [`../../specs/self-improving-agent.spec.md`](../../specs/self-improving-agent.spec.md) — Formal state-machine contract checks on structural harness edits
- **Related Skills**:
  - [`compositional-coding-harness-reference-monitor`](../compositional-coding-harness-reference-monitor/SKILL.md) — Runtime reference monitoring for coding-agent harnesses (`ActiveSecHarness`, `arXiv:2611.13960`)
  - [`harness-tampering-audit`](../harness-tampering-audit/SKILL.md) — Two-axis audit of self-modifying harness functional roles and integrity obligations (`arXiv:2609.00069`)
  - [`two-sided-counterexample-translation-verification`](../two-sided-counterexample-translation-verification/SKILL.md) — Dual-kernel counterexample replay against unfaithful formal translations (`Transformal`, `arXiv:2612.14408`)
  - [`counterexample-guided-repair`](../counterexample-guided-repair/SKILL.md) — Iterative repair from executable counterexample witnesses (`A-CEGIS`, `arXiv:2609.02892`)
  - [`pooled-prover-verification-service`](../pooled-prover-verification-service/SKILL.md) — Warm pooled theorem-prover verification infrastructure (`arXiv:2611.24788`)
  - [`protocol-preserving-context-trimming`](../protocol-preserving-context-trimming/SKILL.md) — Preserving structural invariants during context-window trimming (`arXiv:2609.16461`)
  - [`behavioral-rubric-guided-harness-evolution`](../behavioral-rubric-guided-harness-evolution/SKILL.md) — Behavioral rubric-guided structural and guidance harness evolution (`RHE`, `arXiv:2612.33053`)
- **Research Briefs**:
  - [`../../research-briefs/tap-formal-verification-sop-harness-governance.md`](../../research-briefs/tap-formal-verification-sop-harness-governance.md) — Bidirectional Lean 4 `SOPOK` guard equivalence and Lean-to-TypeScript differential validation (`TAP`, `arXiv:2612.19882`)

## Sources

- Kharkov, Y., Erata, F., Omidvar-Tehrani, B., & Mukherjee, R. (2026). *KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses*. `arXiv:2612.33911` (`src:2612-33911`). Target repository & merged fixes: `https://github.com/kirodotdev/KiroCrew` (`PR #25130`, `PR #26128`).
