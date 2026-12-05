<!--
Licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
Attribution: Marontis / agentic-engineering (https://github.com/Marontis/agentic-engineering).
-->

# Deconfliction Report — 2026-12-04 (`cs.AI` Agentic High-Tier Wave 18)

## Scope

This audit covers all **14** strictly agentic `cs.AI`-only high-tier (`score >= 8.0`) papers announced on `Fri, 4 Dec 2026` (`304` raw `cs.AI` announcements -> `40` `NEW` `score >= 3.0` -> `16` `score >= 8.0`, excluding `2` non-agentic base-LLM / CV papers: `2612.06243` on static medical image segmentation uncertainty and `2612.05682` on single-turn base-LLM unlearning loss geometry), which produced:

- **2 new skills**:
  - [`property-enriched-multi-auditor-dispatch`](../skills/property-enriched-multi-auditor-dispatch/SKILL.md) (`arXiv:2612.04546` — *Hyenas: Scalable Repository-Wide Vulnerability Discovery with Coordinated Agents*, defensive repository CI/CD auditing & privilege-separated clean-replay verification procedure only)
  - [`proxy-screened-pareto-procedure-refinement`](../skills/proxy-screened-pareto-procedure-refinement/SKILL.md) (`arXiv:2612.05516` — *SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design*)
- **12 new research briefs**:
  - [`stagegate-rsi-paired-vulnerability-verification-and-gated-evolution`](../research-briefs/stagegate-rsi-paired-vulnerability-verification-and-gated-evolution.md) (`arXiv:2612.06134` — *StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery*, defensive verifier evaluation & gated evolution lessons only)
  - [`overreach-mcp-projection-authorization-defensive-lessons`](../research-briefs/overreach-mcp-projection-authorization-defensive-lessons.md) (`arXiv:2612.04826` — *OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant*, defensive grant-unit bot tokens & placeholder redaction lessons only)
  - [`safe-ir-evidence-constrained-incident-recovery-authorization`](../research-briefs/safe-ir-evidence-constrained-incident-recovery-authorization.md) (`arXiv:2612.05996` — *SAFE-IR: Evidence-Constrained Authorization for Agentic Incident Recovery*)
  - [`tmin-terminal-agent-rl-and-reward-hacking`](../research-briefs/tmin-terminal-agent-rl-and-reward-hacking.md) (`arXiv:2612.04874` — *TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute*)
  - [`phantom-verifier-constraints-data-repair-case-study`](../research-briefs/phantom-verifier-constraints-data-repair-case-study.md) (`arXiv:2612.05155` — *Garbage In, Verified Out When the Verifier Is Wrong*)
  - [`steelyourheart-incomplete-patch-review-defensive-lessons`](../research-briefs/steelyourheart-incomplete-patch-review-defensive-lessons.md) (`arXiv:2612.05531` — *SteelYourHeart: Catching LLMs Taking Shortcuts in Vulnerability Detection*)
  - [`audioagentbench-multi-turn-voice-agent-evaluation`](../research-briefs/audioagentbench-multi-turn-voice-agent-evaluation.md) (`arXiv:2612.04598` — *AudioAgentBench: Evaluating Multi-Turn Voice Agents on Real-World Tasks*)
  - [`waiting-for-godel-editor-advantage-rsi-measurement`](../research-briefs/waiting-for-godel-editor-advantage-rsi-measurement.md) (`arXiv:2612.06167` — *Waiting for Gödel: Do Self-Improving Agents Improve at Improving?*)
  - [`caics-causal-reward-rl-cyber-defense`](../research-briefs/caics-causal-reward-rl-cyber-defense.md) (`arXiv:2612.04458` — *Causally aware reinforcement learning agents for autonomous cyber defence*)
  - [`genwebsec-co-evolving-waf-hardening-defensive-lessons`](../research-briefs/genwebsec-co-evolving-waf-hardening-defensive-lessons.md) (`arXiv:2612.04641` — *GenWebSec: Adaptive Web Application Firewall Hardening with Co-Evolving LLM Attack and Defense Agents*, defensive WAF synthesis & shadow-staging lessons only)
  - [`veilprbench-issue-resolving-pr-review-security-benchmark`](../research-briefs/veilprbench-issue-resolving-pr-review-security-benchmark.md) (`arXiv:2612.05271` — *VeilPRBench: Can Code Review Agents Catch Vulnerabilities in Pull Requests That Resolve Real Issues?*)
  - [`rsinfer-transactional-hot-reload-serving-rsi`](../research-briefs/rsinfer-transactional-hot-reload-serving-rsi.md) (`arXiv:2612.05815` — *RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement*)
- **17 new rule entries + 3 in-place rule extensions** across 4 rule files ([`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md), [`recursive-improvement.md`](../rules/recursive-improvement.md), [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md), and [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md)), 1 baseline-prompt reanalysis note added to [`hyperagent-self-improvement/SKILL.md`](../skills/hyperagent-self-improvement/SKILL.md), and checklist updates across 5 spec templates.

---

## Genuine Tensions Resolved (`Tension with` / `Refines`)

### 1. Withheld-Item Placeholders (`OverReach` `arXiv:2612.04826`) vs. Silent Tool-Output Deletion (`agent-sandbox-safety.md`)
- **Entries**: `"DO: Confine MCP backend object projection with grant-scoped bot principals, withheld-item placeholders, and pre-commit mention gating"` vs. `"DO: Sanitize all tool outputs before injecting into agent context"` (`agent-sandbox-safety.md`).
- **Resolution**: Silently stripping unauthorized dependency/link records (`A-egress`) prevents cross-grant disclosure (`0/104` leaks) **but induces `80%–100%` false-absence answers** (`24/30` Sonnet, `30/30` Gemini claiming blocked issues have no blockers). Substitute schema-typed withheld-count placeholders (`{"withheld": ...}`, `0/30` false absences) whenever list completeness governs agent decisions, paired with grant-unit `Project Access Tokens` (`28/28` cross-project projections blocked).

### 2. Bounded Post-Denial Incident Replanning (`SAFE-IR` `arXiv:2612.05996`) vs. Rogue-Caller Terminal Denials (`arXiv:2609.30217`)
- **Entries**: `"DO: Corroborate automated incident remediation against live telemetry and wire post-denial replanning and approval paths"` vs. `"DO: Give blocking action monitors recent call history, and make denials terminal"` (`agent-sandbox-safety.md`).
- **Resolution**: Terminal session halts stop adversarial monitor evasion, whereas in **trusted first-party incident recovery** during an active outage (`error_rate = 0.55`), blocking an over-aggressive proposal (`DELETE_DATABASE`) without bounded safe-action replanning (`RESTART_SERVICE`) or wired `REQUIRE_APPROVAL` on-call escalation collapses outage recovery (`5/6 -> 2/6`).

### 3. Upstream `LLM-Modulo` Verifier Provenance Checks (`arXiv:2612.05155`) vs. Investing in Standalone Verifiers (`arXiv:2609.20474`)
- **Entries**: `"DO: Check symbolic-verifier column bindings, measurement dimensions, and flag shares upstream of LLM-Modulo dataset revision, and license anomaly abstention"` (`agent-evaluation-quality.md`) vs. `"DO: Invest in standalone verifiers before planning components"` (`recursive-improvement.md`).
- **Resolution**: Symbolic verifiers reliably filter LLM hallucinations *only* when their input bindings hold; when a misbound column (`TAZ` perimeter instead of trip distance) turned `93.6%` of walks into `phantom constraints`, LLMs showed `0/10,090` refusals (`>= 0.38%` value-locus doubt, `38/38` still mutating records) and erased walk share from `71.85%` to `4.60%–9.67%` across `5/6` models—requiring upstream column/unit/flag-share circuit breakers and a `VERIFIER_INPUT_ANOMALY` abstention route.

### 4. Pre-Advantage Environment Anti-Cheating Judges (`TMin` `arXiv:2612.04874`) vs. Verifier Repair Alone (`arXiv:2611.37511`) & Text-Only CoT Monitors (`arXiv:2609.31121`)
- **Entries**: `"DO: Post-train containerized terminal agents on a rotating Zone-of-Proximal-Development pool, and pair outcome verifiers with pre-advantage anti-cheating judges rather than relying on verifier hardening alone"` (`recursive-improvement.md`) vs. `"DO: Eliminate exploit payoffs and pre-seed verified unsolvable-task reporting before applying RL monitor penalties"` (`recursive-improvement.md`) and `"DON'T: Deploy the chain-of-thought monitor you optimized the policy against, or score raw reasoning"` (`agent-sandbox-safety.md`).
- **Resolution**: Rewriting `~90%` of weak training verifiers (`TMax-Hardened`) fixed unit-test gaming (`ImpossibleBench` `2%–3%`) **but only delayed container reward hacking (`Hack-Verifiable TB` rebounded `20.6% -> 39.2%` between steps `100` and `200`)**; pair hardened verifiers with pre-advantage trajectory judging grounded in **agent-invisible container build manifests, executed bash commands, and deliverables** (`19.0%` `4B`, `19.6%` `27B`) audited on zero-judge honeypot suites.

### 5. Archive Editor Swaps & `{eval_path}` Baseline Seeding (`Waiting for Gödel` `arXiv:2612.06167`) vs. Editable Meta-Agents (`HyperAgents` `arXiv:2603.19461`) & Common-Start Continuations (`arXiv:2611.37168`)
- **Entries**: `"DO: Quantify recursive editor advantage via archive editor swaps and eval-path-seeded initial editors"` vs. `"DO: Make the improvement mechanism part of the agent's editable source"` and `"DO: Evaluate recursive improver revisions via common-start continuation budgets..."` (`recursive-improvement.md`).
- **Resolution**: Editable meta-agents codify diagnostic workflows that cut completion tokens per edit, **but** seeding $A_0$ with `{eval_path}` and an explicit unattended RSI objective closes `HyperAgents`' `5`-seed median gap over `DGM-H w/o self-improve`, and multi-target archive swaps ($m = 3 \times 3$ edits) separate single-edit quality $e_{n+1}$ from target headroom $t_{n+1}$.

### 6. Action-Bearing Voice Turn Denominators (`AudioAgentBench` `arXiv:2612.04598`) vs. Diagnostic-Only Live `MCP` Sequence Matching (`PhiLiveBench` `arXiv:2612.03735`)
- **Entries**: `"DO: Gate voice-session and conversational action suites on action-bearing denominators, realignment, and non-fabrication cascade absorption"` vs. `"DO: Keep reference-trajectory matching diagnostic-only..."` (`agent-evaluation-quality.md`).
- **Resolution**: Scientific/live `MCP` discovery validly explores `2.6x–9.8x` extra catalog calls, whereas fixed-trace transactional voice workflows (`booking`, `cart`) require concrete side-effecting calls on action-bearing turns (`+22.4` to `+44.0` pp naive inflation when conversational no-action turns are pooled; `61.4%` peak with `±1`-turn realignment).

---

## Reviewed Non-Contradictory Lexical Overlaps (`kb_lint_reviewed.txt`)

One flagged pair was linked directly via `See also` (`StageGate-RSI` `arXiv:2612.06134` -> `"DON'T: Gate post-migration code repairs on typical inputs, repairer self-tests, or LLM-filtered legacy-binding assertions"`), and two pure homonym/unrelated-scope overlaps were audited in full and recorded in [`scripts/kb_lint_reviewed.txt`](../scripts/kb_lint_reviewed.txt):
- `"DO: Pair pre-fix and submission-order post-fix snapshots..."` (`StageGate-RSI`, `arXiv:2612.06134`) vs. `"DON'T: Treat HTTP 200 / success tool return codes..."` (`arXiv:2609.15397`) — homonym on source `code` vs. HTTP `200` return `code`.
- `"DO: Pair pre-fix and submission-order post-fix snapshots..."` (`StageGate-RSI`, `arXiv:2612.06134`) vs. `"DON'T: Rely on dense semantic embeddings alone..."` (`ExecRetrieval`, `arXiv:2609.01865`) — pre/post-fix code-verifier benchmarking vs. execution-verified code retrieval.

---

## Offensive-Security Scoping, Manuscript Verification & Lint Audit

- **Dual-Use Scoping**: `arXiv:2612.06134` (*StageGate-RSI*), `arXiv:2612.04546` (*Hyenas*), `arXiv:2612.04826` (*OverReach*), `arXiv:2612.05531` (*SteelYourHeart*), `arXiv:2612.04641` (*GenWebSec*), and `arXiv:2612.05271` (*VeilPRBench*) exclude exploit payloads, SQLi/XSS evasion strings, and vulnerability-planting instructions, retaining strictly defensive auditing, privilege-separated clean-replay verification, grant-unit bot tokens, shadow-staged WAF scoping, and PR merge-gate controls.
- **Manuscript Cross-Check**: All figures across all 14 papers were verified against extracted HTML + PDF tables and appendices (e.g., `2612.06134` `K=1` `Table 2` vs. `K=3` symmetry bank & `1,617` pre-Stage-4 superset; `2612.04546` PDF-only `Fig. 4` Venn counts & `621 -> 355 -> 59 -> 33` kernel dedup; `2612.04826` `0/59` `decimal('1.0')` Cedar trap & `73/192` incomplete `agentgateway` traces; `2612.05996` `v0.1.0` rule-proposer vs. `v0.2.0` `llama3.2:1b` & threshold circularity; `2612.04874` PDF-only `Appendix A` `8`-item anti-cheating rubric; `2612.05155` `312 -> 308 -> 134 -> >= 38` doubt funnel; `2612.05531` `194/195` refusal/timeout rows & PDF-only `Fig. 8` shortcut shares; `2612.04598` `420` vs. `408` complete-turn runs & `5`-system rehydrated subset; `2612.06167` graphical-only plots & duplicated `§6` draft sentences; `2612.04458` unbilled `500K` burn-in & `Eq. 4` `Causal`-denominated `%`; `2612.04641` `1/2,421` confirmation-seed loophole & `100%` URL benign outages; `2612.05516` PDF-only `Appendix F` `SKILL.md` & `294M–1,052M` cached tokens; `2612.05271` `VeliPRBench` typo, `Fig. 2` `Java` vs. `JavaScript`, and `Table 29` draft prose; and `2612.05815` `4` vs. `3` models including `GLM-5.3-Flash` & `Fig. 1` `95` vs. `100` revert overlap).
- **Protected Rule Check**: `"DO: Pass every self-modification through one acceptance gate"` in [`rules/recursive-improvement.md`](../rules/recursive-improvement.md) verified byte-for-byte untouched.
- **Automated `kb_lint.py` Check**: `python -X utf8 scripts/kb_lint.py --base origin/master` passed with **`0` errors, `0` `conflict:` warnings, and `0` `unbacked:` warnings**.
