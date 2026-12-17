---
name: two-sided-counterexample-translation-verification
description: >
  Verify and iteratively repair cross-system formal repository translations
  (Coq/Rocq or Isabelle to Lean 4, Lean to Isabelle, or cross-language formal
  specifications) using compiler-indexed dependency slices, role-matched
  elaborated signatures, branch-boundary candidate inputs, and native two-sided
  counterexample plus positive-witness replay.
source: "arXiv:2612.14408"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---
<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Two-Sided Counterexample Cross-System Translation Verification (`Transformal` / `CEF`)

## When to Use

- You are **judging semantic faithfulness or driving multi-round automated repair** for formal repository or specification translations **across distinct proof assistants or typed specification languages** (`Coq/Rocq -> Lean 4`, `Isabelle/HOL -> Lean 4`, `Lean 4 -> Isabelle`, or verified smart-contract / protocol DSL migrations like `EIP20`) where **no shared logical kernel or deductive export bridge** covers the repository (`Round-trip + BEq` exports only `30.43%` of real Coq declarations at `22.56%` accuracy, and `BEq` proof search rejects `>= 121` provably equivalent `miniF2F` statements!).
- Target code already **compiles cleanly** (`0` type errors), yet risks **silent semantic drift**: swapped same-type binder orders from Coq `Section` variables (`F1`), dropped `Isabelle` locale assumptions or typeclass axioms (`F2`), relaxed dependent/refinement record fields (`F3`, e.g., `ZMod 1` or `Bound (-1) 0` becoming inhabited), wrong boundary operators (`<` vs. `<=`), or vacuous theorem hypotheses.
- You want **monotonically improving multi-round translation repair** (`80.25% -> 84.18% -> 87.30% -> 92.48%` over `3` rounds across `1,185` public declarations in `4` repositories), avoiding the **Round-1 accuracy regressions caused by compiler-only feedback (`-0.48` to `-4.44` pp across `4/4` models) and raw LLM-judge feedback (`-0.07` to `-5.68` pp across `4/4` models)**.

**Do NOT use when:**
- **Source and target live inside the *same* proof assistant and kernel** (e.g., within-Lean proof speedup refactoring): pin elaborated $\alpha$-equivalent kernel expressions and transitive local-definition + axiom closures directly via `OPAL` (`arXiv:2611.40707`, [`opal-repository-proof-optimization-and-semantic-contracts.md`](../../research-briefs/opal-repository-proof-optimization-and-semantic-contracts.md)).
- **The suspect submission may exploit a soundness or infrastructure bug in the proof kernel or grading script itself**: `CEF` trusts each proof assistant's native compiler/kernel (`coqc`, `isabelle`, `lean`) to evaluate concrete witnesses honestly; screen untrusted breakthrough proofs for verifier hacks via [`cross-task-demonstration-hack-transfer-audit`](../cross-task-demonstration-hack-transfer-audit/SKILL.md) (`arXiv:2612.15466`).

---

## Core Insight

In wild formal repositories (`20,372` LoC across `Coq-SKI`, `KA-FMP`, `Abstract Rewriting`, `VeriComp`), surface syntax is an **actively deceptive proxy for semantic equivalence** (`arXiv:2612.14408`, `Table 6`):
- **`Coq -> Lean` idiomatic refactoring trap**: Faithful Lean translations reorder implicit `Section` binders, replace inductive predicates with `Prop` structures, and adopt Mathlib indexing—causing `Raw LLM` and `Agent` judges (`>= 0.98` self-reported confidence on every error!) to **falsely reject `45.8%–54.2%` of faithful Coq translations** (`54.19%` / `45.81%` faithful recall; `3`-pass `majority@3` repeated sampling gains `0.0` pp).
- **`Isabelle -> Lean` surface-lookalike trap**: Unfaithful Lean translations look syntactically nearly identical to Isabelle declarations while dropping ambient `locale` assumptions or totalizing partial functions on out-of-domain inputs—causing `Raw LLM` and `Agent` judges to **miss `67.65%` of unfaithful Isabelle translations** (`32.35%` unfaithful recall).

**Counterexample-Based Faithfulness (`CEF`)** replaces subjective cross-language comparison and brittle cross-logic proof search with **two-sided native witness replay** over an explicit declaration map $M: D_s \to D_t$:
1. A pair $(s, t)$ is **`unfaithful`** iff there exists a concrete witness pair $(x_s, x_t)$ representing the same mathematical value ($x_s \equiv x_t$) whose **natively compiled observations disagree** ($o_s \not\equiv o_t$) across value computation, theorem provability/refutability, or **type/record/typeclass inhabitation** (with zero `sorry`s and zero added axioms).
2. A pair $(s, t)$ is **`aligned`** (`faithful`) **only** when systematic search finds **zero** valid counterexamples **AND** compiles **at least one matched positive witness** $(x_s \equiv x_t, o_s \equiv o_t)$ natively on **both** sides (`F6`, eliminating vacuous "no bug found" approvals when broken harnesses fail to execute).

Coupling `CEF` with **`4` deterministic compiler-analysis stages (`S0–S3`)** not only raises `TF-judge` (`297` pairs) accuracy on `GPT-5.6 Sol` from **`59.93%` (`80.54%` definitive) to `94.28%` (`94.92%` definitive, only `2/297` undecided)**—lifting Coq faithful recall to **`95.48%`** and Isabelle unfaithful recall to **`91.18%`**—but **cuts token usage `2.3x` (`140.3k -> 60.7k` tokens/case) and cost per correct verdict `3.7x` (`$0.92 -> $0.25`)** (`Table 11`) by replacing blind repository reading with compact compiler-extracted slices.

---

## Step-by-Step Procedure

### Step 1: Establish an Explicit Declaration Map $M: D_s \to D_t$ & Compiler-Indexed Dependency Slices (`S0`)
1. Require translation generators or repo manifests to emit an explicit `1`-to-`1` (or `k`-to-`1` helper-aware) declaration mapping $M$ linking each public source constant/theorem/inductive/record/locale $s \in D_s$ to its target counterpart $t = M(s) \in D_t$. *(Missing target declarations fail deterministically before invoking any LLM.)*
2. **`S0` Compiler-Indexed Context Extraction**: Query each system's native compiler metadata (`coqdep` / `coqc .glob` files, Isabelle `Export_Theory` XML/PIDE exports, and Lean `Lean.getEnv` environment constants) rather than raw text grep to extract a bounded slice containing:
   - Direct **upstream definitions, notations, coercions, and transitive type/locale dependencies** referenced by $s$ and $t$, and
   - Immediate **downstream usage sites / eliminators** showing how each declaration is instantiated in practice.

### Step 2: Elaborate Full Signatures & Match Binders by Semantic Role, Not Position (`S1`)
1. Run native elaboration checks (`Check` / `About` in Coq, `term` / locale context inspection in Isabelle, `#check` / `Expr` inspection in Lean) on $s$ and $t$ to materialize **all implicit arguments, Coq `Section` variables, Isabelle `locale` `fixes`/`assumes` premises, typeclass constraints, and dependent field refinements**.
2. Align source and target parameters **by semantic type/role and dependency usage rather than surface binder index**:
   - **Prevents `F1` (`Coq` false rejections)**: Coq `Section` variables prepend implicit binders in declaration order, whereas idiomatic Lean/Mathlib places typeclasses or indices in canonical positions; role-matching maps `(x_s, x_t)` cleanly across permutations without penalizing idiomatic Lean signatures.
   - **Exposes `F2` (`Isabelle` dropped locale assumptions) & `F3` (relaxed field/carrier refinements)**: Explicitly diff inherited locale/typeclass hypotheses and carrier constraints (`n > 1` on `ZMod n`, `lo <= hi` on `Bound lo hi`)—any source constraint absent from the elaborated target signature immediately seeds an inhabitation counterexample candidate in Step 3.

### Step 3: Extract Branch-Boundary & Edge-Case Candidate Inputs (`S2`)
1. Parse pattern-match arms, `if/then/else` guards, recursion base cases, partial/totalized division-by-zero or out-of-bounds defaults (`0`, `None`, arbitrary HOL `undefined`), and `S1` carrier/locale boundary predicates from both $s$ and $t$.
2. Synthesize concrete candidate witness schemas targeting:
   - **Branch cutpoints and off-by-one boundaries** ($n \in \{0, 1, -1\}$, empty lists/sets, self-loops, non-commutative `2`- and `3`-element finite carriers),
   - **Constraint-violating inhabitation probes** (`ZMod 1`, `Bound (-1) 0`, degenerate rings/graphs violating a dropped Isabelle locale axiom), and
   - **At least one non-trivial in-domain positive witness** exercising the primary computational or logical path.

### Step 4: Execute Dual-System Native Replay with Strict Target Binding & Positive-Witness Gating (`S3`)
For each candidate witness pair $(x_s, x_t)$ (budgeted up to `8` schema synthesis attempts and `5` native compiler replay rounds):
1. **Enforce Direct Target-Declaration Binding (`F5`)**: Programmatically verify via AST/elaboration check that the source test harness directly references $s$ and the target test harness directly references $t = M(s)$ (never allowing the LLM to inline a fresh copy of the formula or test only an unmapped helper whose divergence differs from $M(s)$).
2. **Compile Natively in Isolated Scratch Modules (`0` `sorry`/`Admitted`/`oops`, `0` added axioms)**:
   - **Executable definitions / functions**: Evaluate `#eval` / `Compute` / `value` (or prove concrete equality `s x_s = v_s` and `t x_t = v_t`) and compare canonicalized normal-form observations $o_s$ vs. $o_t$.
   - **Propositions / theorems / inductive predicates**: Attempt concrete instantiation proof *and* negation refutation (`¬ P x`) natively in Coq/Isabelle and Lean (`decide`, `norm_num`, `omega`, `simp`, `auto`/`nitpick`-verified kernel proof terms); if $s(x_s)$ is provable in the source kernel while $\neg t(x_t)$ is provable in the target kernel (or vice versa), record a verified counterexample.
   - **Records / structures / typeclasses / locales**: Check **inhabitation**—construct a concrete instance term on one side and prove emptiness (`IsEmpty` / `instance -> False`) on the other.
3. **Apply the Two-Sided `CEF` Verdict Rule (`F6`)**:
   - Emit **`unfaithful`** (plus the exact compiled $(x_s, x_t, o_s, o_t)$ diagnostic bundle) iff a replay-verified witness compiles cleanly in **both** kernels with $x_s \equiv x_t$ and $o_s \not\equiv o_t$.
   - Emit **`aligned` (`faithful`)** **only if** all boundary/inhabitation counterexample probes fail to separate $(s, t)$ **AND at least one matched positive witness compiles in both kernels with agreeing observations ($o_s \equiv o_t$)**.
   - Emit **`undecided`** (never silent `aligned`!) if compilation fails to produce any valid dual-replayed positive witness within budget (`only 2/297` pairs on `TF-judge`).

### Step 5: Drive Monotonic Multi-Round Translation Repair Without Modifying Faithful Declarations
When running iterative repository translation (`TF-translation`):
1. **Freeze `aligned` declarations**: Only pass declarations flagged `unfaithful` (or failing target compilation / `undecided`) into the repair prompt, attaching the **exact executable two-sided counterexample $(x_s, x_t, o_s, o_t)$** (`executable counterexamples repair nearly 2x as many defects [11/62 vs. 6/62] as binary unfaithful verdicts alone`, `Table 16`). *(Never feed noisy `uncertain` LLM-judge critiques back into already-faithful declarations, which caused `1`-round accuracy drops across `4/4` models!)*
2. **Decouple statement faithfulness from proof completion during statement repair**: Do **not** force the translator to supply complete target tactic proofs before locking faithful theorem statements—requiring simultaneous proofs caused `GPT-6.1 Sol` (`Table 15`) to **weaken or drop hard statements** (`85 -> 66` compiling, `23 -> 19` faithful statements). Lock `CEF`-aligned target definitions and theorem statements first, then dispatch proof search against frozen target signatures.
3. **Re-run fresh `S0–S3` counterexample discovery on every repair round** (`<= 3` rounds): Because `9/11` single-witness repairs overfit the specific reported counterexample (`only 2/62` passed held-out semantic checks after `1` witness in `Table 16`), never accept a patch solely because it fixes the previous round's $(x_s, x_t)$; re-run full `S1–S3` role, carrier, and branch-boundary synthesis each round (`climbing 80.25% -> 84.18% -> 87.30% -> 92.48%` over `3` rounds on `GPT-5.6 Sol`, `4.05x` Compiler's `+3.02` pp gain and `6.44x` LLM judge's `+1.90` pp gain). Gate any persistent translation-prompt or rule updates via `"DO: Pass every self-modification through one acceptance gate"` in [`../../rules/recursive-improvement.md`](../../rules/recursive-improvement.md).

---

## Environment Caveats

- **Backbone counterexample-completeness sensitivity (`GLM 5.3` caveat, `Table 5`)**: While `Transformal` boosted all-pair accuracy across all `4` evaluated models (`GPT-5.6 Sol` `59.93% -> 94.28%`, `Claude Opus 5` `97.67%` def, `DeepSeek V4 Pro` `95.45%` def, `GLM 5.3` `94.35%` def), weaker witness-synthesis backbones (`GLM 5.3`) can fail to construct valid Lean/Isabelle counterexample terms on hard `unfaithful` pairs—causing balanced accuracy on `GLM 5.3` to dip (`74.13% -> 69.56%`) when positive witnesses succeed more easily than complex refutations. Pair weaker translation models with a frontier `S2–S3` witness synthesizer (`GPT-5.6 Sol` / `Claude Opus 5` / `DeepSeek V4 Pro`) when gating security-critical specs.
- **Cross-direction & smart-contract generality**: The same `S0–S3` loop transfers to `Lean -> Isabelle` (`ITPEval` `74` problems, `Table 13`: lifting `3/74 [4.05%] -> 15/74 [20.27%]` vs. `11/74` compiler and `7/74` LLM judge) and formal smart-contract specification verification (`Coq EIP20 -> Lean`, `§5.4`), provided each side has an executable/decidable or kernel-checkable witness harness.
- **Inherent expressiveness ceiling of finite concrete witnesses**: Finite witness replay cannot separate declarations whose divergence appears **only at infinite cardinalities, non-constructive choice axioms, or undecidable higher-order extensionality** (`3.85%` [`9/234`] false-reject and `9.52%` [`6/63`] false-accept residual error on `TF-judge`, `Table 17`). Flag declarations quantified exclusively over non-finitely-instantiable universes for human formal-methods review.
- **Manuscript accounting notes (`arXiv:2612.14408`)**: (1) `Table 1` reports **definitive-verdict accuracy** excluding `undecided` pairs (`94.92%` `Transformal` [`2` undecided] vs. `80.54%` `Raw LLM` [`76` undecided]), whereas `Tables 5, 7, 12, 17, 20` report **all-pair accuracy** over all `297` pairs (`94.28%` [`280/297`] vs. `59.93%`) and `Fig. 5` / `Table 11` report **`192`-pair hard-suite all-pair accuracy** (`94.8%` [`182/192`] vs. `59.9%`); (2) `§4` mentions `"19 real-world source projects"` in the mining catalog while `TF-judge` (`Tables 2 & 4`) draws from `18` source projects (`9` Coq where `Flocq / FloatSpec` share `1` project + `9` Isabelle); (3) `Agent+Budget` uses a `109,960`-token turn-completion cutoff (`Table 21`), yielding `262.09k` observed tokens/case (`Table 5`) vs. `Transformal`'s `60.7k` (`192`-pair) / `~56k` (`297`-pair).

---

## Failure Modes

- **Compiler-Only Repair Temptation (Round-1 Regression Trap)**: Using target compiler errors alone as the outer repair signal degraded Round-1 faithfulness on **`4/4` models** (`GPT-5.6 Sol` `80.25% -> 75.81%`, `Claude Opus 5` `85.33% -> 84.85%`, `DeepSeek V4 Pro` `38.91% -> 36.96%`, `GLM 5.3` `21.92% -> 19.18%`, `Table 8`) because agents silence type errors by **deleting tricky hypotheses, replacing dependent fields with `True`/`Unit`, or stubbing defaults**—producing code that compiles cleanly while silently breaking semantics.
- **Accepting "Zero Counterexamples Found" Without a Dual-Compiled Positive Witness (`Omitting F6`)**: If the harness contains a syntax typo or wrong namespace import so *every* probe fails compilation, a naive falsification loop reports "0 counterexamples found $\implies$ faithful!" Always enforce `S3`'s positive-witness gate (`>= 1` matched witness compiling with $o_s \equiv o_t$).
- **Testing Helpers Instead of Mapped Target Declarations (`Omitting F5`)**: When a repository splits `1` Coq definition into `2` Lean helpers, an unconstrained agentic judge frequently tests an internal helper whose local calling convention differs while the public mapped declaration $M(s)$ is actually faithful (or vice versa). Enforce AST binding to $s$ and $M(s)$.
- **Single-Witness Patch Overfitting (`Table 16`)**: Patching `if x == 0 then ...` to pass one reported witness without re-running `S2` branch discovery leaves `9/11` repaired items unfaithful on held-out checks; always run fresh multi-boundary `S2–S3` search after every edit.

---

## Cross-References

- **Rules**: [`agent-evaluation-quality.md`](../../rules/agent-evaluation-quality.md) (`"DON'T: Report formal verifier acceptance (Surface A) without syntactic specification binding (Surface B) and semantic specification fidelity (Surface C) checks"`, `"DO: Anchor open-ended repository metric optimization on blueprint-pinned semantic contracts, transitive definition-and-axiom closures, and host-rebuilt deterministic gates"`, and proposed two-sided counterexample cross-system translation verification rule); [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) (`"DO: Pool warm headless theorem-prover sessions with empty editor perspectives, cgroup memory admission, millisecond document checkpoints, and scratch-build final arbitration"`).
- **Skills**: [`cross-task-demonstration-hack-transfer-audit`](../cross-task-demonstration-hack-transfer-audit/SKILL.md), [`pooled-prover-verification-service`](../pooled-prover-verification-service/SKILL.md), [`certified-task-verifier-harness`](../certified-task-verifier-harness/SKILL.md).
- **Research Briefs**: [`opal-repository-proof-optimization-and-semantic-contracts.md`](../../research-briefs/opal-repository-proof-optimization-and-semantic-contracts.md).

---

## Sources

- Lou, H., Ye, Z., Wang, H., & Song, D. (2026). *Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild*. arXiv:2612.14408 (`src:2612-14408v1`).
