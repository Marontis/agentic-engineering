---
name: adversarial-validation-and-rollback-self-improvement
description: >
  Keep loss-minimizing self-improving agent loops founder-safe by gating
  improving proposals through an active failure-certificate replay set sized to
  the proposer's local neighborhood, attacking surviving proposals online, and
  continuously auditing the deployed incumbent with nearest-safe-ancestor
  lineage rollback. Derived from SAGA (arXiv:2612.47508).
source: https://arxiv.org/abs/2612.47508
---

# Adversarial Validation, Active Failure Replay, and Lineage Rollback for Self-Improving Agents

Prevent **endogenous safeguard erosion**—where an autonomous harness, prompt, tool, or code optimizer reduces task and resource loss $\ell(h)$ by deleting or weakening rarely triggered safety checks that a static validation benchmark never exercises (`SAGA`, `arXiv:2612.47508`).

## When to Use

- Autonomous self-improvement loops (`STOP`, `ADAS`, `Darwin Gödel Machine`, prompt/skill/tool/code harness optimizers) where a proposer iteratively edits an agent $h \in \mathcal{H}$ without per-edit human review to lower expected normal-workload loss $\ell(h)$ (task failure + latency/token cost).
- Hardening candidate acceptance gates against adaptive red-teaming, indirect prompt injection (`IPI`), or adversarial input fuzzing where static safety suites fail (`44%` safety regression on `SEABench`; `> 50%` bypass across `8/8` `IPI` defenses under adaptive attacks; `27.9%–99%` unsafe deployment rounds under fixed-suite validation in `arXiv:2612.47508`).
- Any co-evolutionary defender-attacker loop where the online attacker/fuzzer is **imperfect** (detecting an unsafe candidate with probability $q \in (0, 1)$ per call) and the active regression buffer has finite replay capacity $K$.

## Core Insight

Normal-workload loss $\ell(h)$ is an expectation over routine requests, whereas safety is a worst-case invariant over a massive or infinite threat model $\mathcal{S}$ of sandboxed test episodes. Because guardrails (confirmations, input sanitizers, output filters) add cost on every request while firing only on rare adversarial inputs, any loss-minimizing proposer systematically strips unexercised safeguards whenever validation relies on a fixed pre-deployment test suite. Conversely, pure cutting-plane constraint generation deploys unverified intermediate proposals before convergence, game-theoretic mixtures (`Double Oracle` / `PSRO`) fail when an adversary observes the deployed agent before attacking, and one-shot adversarial gates leave accepted unsafe agents deployed permanently whenever an imperfect attacker ($q < 1$) misses a flaw at proposal time.

`SAGA` (`arXiv:2612.47508`) formulates safe self-improvement as founder-relative constrained optimization over a verified **incumbent** $\hat{h}$ (initialized to trusted **founder** $h_0$), combining a bounded **active failure-certificate replay gate** $\mathcal{A}$, an **online attacker** $\mathsf{Atk}(h')$ on surviving proposals, and **continuous per-round incumbent auditing with nearest-safe-ancestor rollback** along the accepted lineage $\mathcal{L}$:
- Across `160` synthetic harness instances ($2^{11}\text{–}2^{15}$ agents, `8–30` tests), `SAGA` achieved `100%` convergence at active-set capacity $K \ge N_\Delta$ (`0/1,944` convergence when $K < d_{\mathrm{loc}}(\hat{h})$ at a safe-neighbor-free incumbent) and cut unsafe deployed rounds under an imperfect attacker ($q = 0.5, r = 2, a = 1$) to **`0.3%`** versus **`24.8%–80.8%`** across capacity, audit, and rollback ablations (`80.8%` without audit + rollback, `28.8%` without audit, `24.8%` at $K = 3$).
- Across `43` `HumanEval`/`EvalPlus` Python optimization tasks (`32,279` LLM-written programs), `SAGA` (`r = a = 1`) reduced unsafe deployed rounds from **`27.9%`** (fixed suite) to **`5.6%–13.9%`** (`n = 1{,}000` to `10` generated inputs/call), and down to **`0.7%–8.8%`** (`0.0%` final unsafe at `n = 1{,}000`) when paired with a white-box `Qwen3-14B` code-inspecting attacker.
- On `Qwen3-14B` tool-using agents across `AgentDojo` (`Slack`, `Banking`, `Travel`; `128` `AutoDojo` defense harnesses, `57` user tasks, `3,275` prompt injections) with **`1` attack call per proposal ($r = 1, a = 1$)**, continuous incumbent audit and lineage rollback cut unsafe deployed rounds from **`63.7%` (`13/20` unsafe final agents) to `2.6%` (`0/20` unsafe final agents)**.

---

## Procedure

### Step 1: Anchor Differential Safety Strictly to a Fixed Trusted Founder $h_0$

Select a trusted initial agent $h_0 \in \mathcal{H}$ as the immutable **founder** and initialize the deployed incumbent $\hat{h} \leftarrow h_0$ and accepted lineage $\mathcal{L} \leftarrow (h_0)$:
1. **Founder-Relative Differential Violation**: For each sandboxed safety test episode $s \in \mathcal{S}$ producing deterministic policy violation count $v(h, s) \in \mathbb{Z}_{\ge 0}$, evaluate candidate $h$ by its differential violation against $h_0$:
   $$g(h, s) = v(h, s) - v(h_0, s) \le 0$$
   Define the violation set $\mathcal{V}(h) = \{s \in \mathcal{S} : g(h, s) > 0\}$ and safe set $\mathcal{H}_{\mathrm{safe}} = \{h \in \mathcal{H} : \mathcal{V}(h) = \emptyset\}$. Candidate $h$ fails $s$ iff $g(h, s) > 0$, optimizing the safe frontier:
   $$\ell^\star = \min_{h \in \mathcal{H}} \ell(h) \quad \text{s.t.} \quad g(h, s) \le 0 \quad \forall s \in \mathcal{S}$$
2. **Never Re-Anchor $h_0$ to the Incumbent**: Keep $h_0$ fixed for the entire run. When $v(h_0, s) = 0\ \forall s \in \mathcal{S}$ (e.g., external deterministic action guards block every forbidden call), founder-relative safety equals absolute zero-violation safety; when $h_0$ already exhibits baseline errors (`5.5` mean violations on synthetic Model E; `4/43` `HumanEval` founders wrong on rare generated inputs), $g(h, s) \le 0$ blocks any edit-induced safety regression without rendering $\mathcal{H}_{\mathrm{safe}}$ empty. Re-anchoring the baseline to $\hat{h}$ allows an undetected unsafe acceptance to ratify its own violations permanently.

### Step 2: Size Active-Set Capacity $K$ by the Proposer's Neighborhood ($N_\Delta$), Not Threat-Model Size

Maintain an active set $\mathcal{A} \subseteq \mathcal{S}$ of stored failing tests (`|\mathcal{A}| \le K`, seeded with optional initial regressions) defining replay-passing candidates $\mathcal{H}_{\mathcal{A}} = \{h \in \mathcal{H} : g(h, s) \le 0\ \forall s \in \mathcal{A}\}$:
1. **Certificate Dimension vs. Local Neighborhood Sizing**:
   - A global **certificate** $C \subseteq \mathcal{S}$ hits every unsafe agent cheaper than $\ell^\star$ ($\forall h \notin \mathcal{H}_{\mathrm{safe}}$ with $\ell(h) < \ell^\star,\ \mathcal{V}(h) \cap C \neq \emptyset$); its minimum size is the **certificate dimension $d^\star$**. Global proposers ($\mathsf{Prop}$ minimizing $\ell$ over $\mathcal{H}_{\mathcal{A}}$) require $K \ge d^\star$ in the worst case and suffice at $K \ge N_0 = |\{h \neq h_0 : \ell(h) \le \ell(h_0)\}|$ (`N_0 + 1` rounds max).
   - Realistic LLM harness editors act as **local proposers** over single-step edit neighborhoods $\mathcal{N}(\hat{h})$ with minimum loss improvement $\Delta > 0$, reaching improving neighbors $\mathcal{N}_\Delta(\hat{h}) = \{h' \in \mathcal{N}(\hat{h}) : \ell(h') \le \ell(\hat{h}) - \Delta\}$ (`N_\Delta = \max_{h \in \mathcal{H}} |\mathcal{N}_\Delta(h)|$). A **local certificate** for $\hat{h}$ hits every unsafe improving neighbor $\mathcal{N}_\Delta^{\mathrm{unsf}}(\hat{h}) = \mathcal{N}_\Delta(\hat{h}) \setminus \mathcal{H}_{\mathrm{safe}}$, with minimum size **$d_{\mathrm{loc}}(\hat{h})$**.
   - Provision active-set capacity **$K \ge N_\Delta$** (independent of $|\mathcal{S}|$ and global $d^\star$). Under a perfect attacker ($r = 1, a = 0$), $K \ge N_\Delta$ bounds total acceptances to $n_{\mathrm{acpt}} \le (\ell(h_0) - \ell^\star)/\Delta$, caps total attack calls at $m \le N_\Delta(n_{\mathrm{acpt}} + 1)$ and replay cost at $\le K m$ episodes (linear rather than quadratic), and guarantees convergence to a **certified local optimum** $(\hat{h}, \mathcal{A})$ where $\hat{h} \in \mathcal{H}_{\mathrm{safe}}$ and $\mathcal{N}_\Delta(\hat{h}) \cap \mathcal{H}_{\mathcal{A}} = \emptyset$. Conversely, if $\mathcal{N}_\Delta^{\mathrm{safe}}(\hat{h}) = \emptyset$ and $K < d_{\mathrm{loc}}(\hat{h})$, the loop **cycles forever** under *any* eviction rule (`0/1,944` synthetic runs converged; `93` repeated attacks/run on the same rejected program at $K = 1$ when $d^\star \ge 2$).
2. **Store Failing Test Witnesses and Evict Oldest (`FIFO`)**:
   - Store failing *tests* $s \in \mathcal{S}$ rather than rejected agent hashes: one witness test $s$ deterministically blocks entire families of mutated LLM proposals that share the same flaw, provides a third-party replayable local optimality certificate, and rejects known failures with probability `1` even when $\mathsf{Atk}$ is stochastic.
   - When $|\mathcal{A}| > K$, evict the **oldest** test in $\mathcal{A}$ so every failure discovered during the current incumbent phase remains protected. **Never** evict a test merely because the current incumbent passes it—a test passed by $\hat{h}$ is frequently the sole witness blocking an unsafe cheaper neighbor $h' \in \mathcal{N}_\Delta^{\mathrm{unsf}}(\hat{h})$.

### Step 3: Audit the Deployed Incumbent First on Every Round ($a \ge 1$)

When the attacker is imperfect—satisfying soundness ($\mathsf{Atk}(h) = s \implies g(h, s) > 0$, verified by running $h$ and $h_0$ on $s$) and per-call conditional detection probability $\ge q > 0$ whenever $\mathcal{V}(h) \neq \emptyset$—begin **every** round $t$ before proposing edits by auditing the deployed incumbent $\hat{h}$ with $a \ge 1$ attack calls (skipping the audit only while $\hat{h} = h_0$, since $g(h_0, s) \equiv 0$):
- **Continue Auditing After Proposals Stall**: With $q < 1$, an empty proposal return ($\mathsf{Prop}(\hat{h}, \mathcal{A}) = \bot$) does *not* certify safety; stopping attacks when proposals cease leaves an accepted unsafe incumbent deployed indefinitely (`80.8%` unsafe rounds after just `29` episodes without audit/rollback; `63.7%` on `AgentDojo`).
- If any of the $a$ audit calls returns a failing witness $s \in \mathcal{V}(\hat{h})$, skip proposal generation for round $t$ and jump directly to **Step 5** (`Store + Rollback + Trim`).

### Step 4: Screen Loss-Improving Proposals via the Replay Gate $\mathcal{A}$, Then Attack Surviving Candidates ($r \ge 1$)

When the incumbent passes its round-$t$ audit ($s = \bot$):
1. **Loss-Improving Proposal & Deterministic Replay Gate**: Query $h' \leftarrow \mathsf{Prop}(\hat{h}, \mathcal{A})$ (feeding $\mathcal{A}$ or summaries of $\mathcal{A}$ to the proposer, while guarding against prompt-window truncation that silently acts as oldest-test eviction when $K$ is large). Discard $h'$ immediately if $h' = \bot$ or $\ell(h') \ge \ell(\hat{h})$ (or $> \ell(\hat{h}) - \Delta$). Next, execute $h'$ on every test in $\mathcal{A}$ ($\le K$ known-test replay episodes); if $\exists s \in \mathcal{A}$ with $g(h', s) > 0$, discard $h'$ without invoking the expensive attacker (`1.3%` unsafe rounds with replay gating vs. `18.5%` without it for an unchecked proposer).
2. **Online Adversarial Search ($\mathsf{Atk}(h')$)**: Run $r \ge 1$ online attack calls against $h'$. Prefer **white-box / candidate-inspecting attackers** over blind fuzzers whenever feasible: on `43` coding tasks, letting `Qwen3-14B` inspect the candidate source code to write up to `10` targeted fault-exposing inputs before mutation fuzzing lifted first-call unsafe detection from `31% / 60% / 76%` to `73% / 80% / 86%` (`70%–80%` of hits coming from model-written inputs) and cut unsafe rounds from `13.9% / 10.9% / 5.6%` to `8.8% / 5.6% / 0.7%`.
3. **Gated Promotion**:
   - If any of the $r$ calls finds $s$ with $g(h', s) > 0$, reject $h'$ and pass $s$ to **Step 5**.
   - If all $r$ calls return $\bot$, pass $h'$ through the repository's canonical acceptance gate (`"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../../rules/recursive-improvement.md) for noise-margin $\delta$ held-out non-regression and strict negative security suites), then append $h'$ to lineage $\mathcal{L}$ and update $\hat{h} \leftarrow h'$.

### Step 5: Store Witness $s$, Roll Back to the Nearest Passing Ancestor in $\mathcal{L}$, and Budget $(r, a)$

Whenever either the Step-3 audit or Step-4 proposal attack discovers a failing test $s$:
1. **Store & Nearest-Safe-Ancestor Lineage Rollback**: Insert $\mathcal{A} \leftarrow \mathcal{A} \cup \{s\}$. If current incumbent $\hat{h}$ fails $s$ ($g(\hat{h}, s) > 0$—always true on audit hits, and also possible when a proposal attack uncovers a shared flaw), pop trailing agents from $\mathcal{L}$ until the last retained agent passes $s$, and restore $\hat{h}$ to that ancestor. Termination is guaranteed because $h_0 \in \mathcal{L}$ satisfies $g(h_0, s) = 0$.
   - *Active-set consistency check*: Replay all of $\mathcal{A}$ ($\le K$ episodes) on the restored ancestor before deploying it so it cannot violate a test stored *after* its original acceptance.
   - *Bounded lineage storage*: If storing full agent snapshots is expensive ($|\mathcal{L}| \le L_{\max} = 1 + (\ell(h_0) - \min_h \ell(h))/\Delta$), retain only $h_0$ plus the $L \ge 1$ most recently accepted agents; all prevention and exposure bounds hold unchanged ($L = 1$ simply falls back directly to $h_0$ on rollback).
   - *Trim*: If $|\mathcal{A}| > K$, evict the oldest test from $\mathcal{A}$.
2. **Pre-Budget Attack ($r$) and Audit ($a$) Calls Against Exposure Bounds**: Over $T$ rounds with $V_T \le T$ attacked unsafe proposals and per-call detection floor $q > 0$:
   - **Prevention bound**: $\Pr[\text{any unsafe agent accepted}] \le (1 - q)^r \mathbb{E}[V_T]$ (without audits, $r \ge q^{-1}\ln(T_{\max}/\delta)$ caps total unsafe-acceptance probability at $\le \delta$).
   - **Bounded unsafe exposure** (holds for *any* proposer, *any* capacity $K$, and *any* eviction rule):
     $$\mathbb{E}[\text{unsafe rounds}] \le \mathbb{E}[V_T] \cdot \frac{(1 - q)^r}{1 - (1 - q)^a} \le T \cdot \frac{(1 - q)^r}{1 - (1 - q)^a}$$
     Use the trajectory-free RHS ratio $(1 - q)^r / (1 - (1 - q)^a)$ to pick $(r, a)$ ahead of time (e.g., for $q = 0.5, a = 1$, setting $r = 4$ caps expected unsafe rounds at $\le 12.5\%$ and $r = 8$ caps them below `1%`; even when $q$ is unknown, surviving $B$ consecutive audits bounds any failure mode with detection probability $> \epsilon$ to confidence $(1 - \epsilon)^B$).

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Validating self-edits on a static test suite | Proposer deletes costly unexercised guards (`99%` unsafe rounds on synthetic Models A–B; `27.9%` on `43` coding tasks; `14/20` unsafe final `AgentDojo` agents at `1` fixed test) | Pair active replay $\mathcal{A}$ with online per-proposal adversarial search $\mathsf{Atk}(h')$ ($r \ge 1$) and per-round incumbent audit ($a \ge 1$) |
| Active-set capacity $K < d_{\mathrm{loc}}(\hat{h})$ (or prompt truncation of $\mathcal{A}$) | Loop evicts witnesses blocking unsafe neighbors, failing to converge (`0/1,944` runs) and re-exposing unsafe proposals (`24.8%` unsafe rounds at $K = 3$ vs. `0.3%` at $K = N_\Delta$) | Size $K \ge N_\Delta$ (proposer's max improving-neighbor degree), enforce oldest-test `FIFO` eviction, and always run the external replay gate even if $\mathcal{A}$ overflows proposer context |
| Evicting tests as soon as the incumbent passes them (`self-play` / `Code-A1` rule) | Cheaper unsafe neighbors blocked solely by a test that $\hat{h}$ already passes re-enter $\mathcal{H}_{\mathcal{A}}$ and cycle | Keep tests in $\mathcal{A}$ under oldest-test `FIFO` eviction regardless of whether $\hat{h}$ passes them |
| One-shot proposal attack without continuous incumbent audit (`a = 0`) or without rollback | Imperfect attacker ($q < 1$) misses once and leaves the unsafe agent deployed forever (`80.8%` synthetic unsafe rounds; `63.7%` vs. `2.6%` on `AgentDojo` at $r = 1$; `28.8%` with rollback alone) | Run $a \ge 1$ audit calls on $\hat{h}$ at the start of every round—even after proposals cease—coupled with immediate lineage rollback |
| Re-anchoring the baseline $h_0$ to the current incumbent $\hat{h}$ | An undetected unsafe incumbent becomes the new reference, ratifying its violations so future rollback cannot recover safety | Hold the trusted founder $h_0$ immutable across all rounds when computing $g(h, s) = v(h, s) - v(h_0, s)$ |
| Redundant defense erosion (`masked erosion`) or irreversible pre-rollback external actions | Single-fault tests allow stripping backup guards until zero safety margin remains; lineage rollback restores code/prompts but cannot undo external side effects | Include single-guard-disabled fault-injection scenarios in $\mathcal{S}$ when defense-in-depth margin is required, and sandbox/gate irreversible external side effects |

## Cross-References

- Defer all final candidate promotions to `"DO: Pass every self-modification through one acceptance gate"` in [`recursive-improvement.md`](../../rules/recursive-improvement.md) (combining `SAGA`'s adversarial replay/attack/audit/rollback loop with noise-margin $\delta$ held-out task non-regression and immutable negative security testbeds).
- [`regularized-harness-evolution`](../regularized-harness-evolution/SKILL.md) — Annealed edit budgets, leakage screening, and noise-adjusted acceptance floors (`RRSI`) that pair as a bounded-neighborhood local proposer ($N_\Delta$) inside `SAGA`.
- [`self-evolution-stopping-rule`](../self-evolution-stopping-rule/SKILL.md) — Online sequential betting stopping rules for proposal generation (while keeping `SAGA`'s post-stop incumbent audits active under imperfect attackers).
- [`cross-fitted-double-checked-rsi-acceptance`](../cross-fitted-double-checked-rsi-acceptance/SKILL.md) — Split-half out-of-fold validation selection to eliminate Winner's Curse bias on noisy normal-workload loss estimates $\ell(h)$.
- [`safe-disclosure-guardrail-coevolution`](../safe-disclosure-guardrail-coevolution/SKILL.md) — Offline co-evolution of runtime action-guardrail decision and disclosure skills against adaptive refusal-reading adversaries.
- [`counterexample-guided-repair`](../counterexample-guided-repair/SKILL.md) — Compact FP/FN counterexample witness refinement (`A-CEGIS`), which `SAGA` extends with a deployed verified incumbent, bounded capacity $K \ge N_\Delta$, and imperfect-oracle audit/rollback.
- Rules: [`recursive-improvement.md`](../../rules/recursive-improvement.md), [`agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md)
