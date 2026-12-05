<!--
Licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
Attribution: Marontis / agentic-engineering (https://github.com/Marontis/agentic-engineering).
-->

# Deconfliction Report — 2026-12-02 (`cs.AI` Agentic High-Tier Wave 16)

## Scope

This audit covers all **13** strictly agentic `cs.AI`-only high-tier (`score >= 8.0`) papers announced on `Wed, 2 Dec 2026` (`307` raw `cs.AI` announcements -> `39` `NEW` `score >= 3.0` -> `16` `score >= 8.0`, excluding `3` non-agentic base-LLM / CV papers: `2612.02318` *DeepSafety* on single-turn multimodal toxicity classification, `2612.01392` on static audio-visual emotion recognition, and `2612.01062` on base-LLM tokenization vocabulary pruning), which produced:

- **4 new skills**:
  - [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md) (`arXiv:2612.00411` — *FormalClaw: Reliable Agent Communication through Verification-Grounded Protocol*)
  - [`irreversibility-gated-speculative-execution`](../skills/irreversibility-gated-speculative-execution/SKILL.md) (`arXiv:2612.00870` — *HybridSpec-CUA: Accelerating Long-Horizon Computer-Use Agents with Hybrid Interfaces via Irreversibility-Aware Speculation*)
  - [`slot-credited-hypothesis-branch-search`](../skills/slot-credited-hypothesis-branch-search/SKILL.md) (`arXiv:2612.00733` — *MESH: Co-Evolving Beliefs and Solutions for Recursively Self-Improving Discovery*)
  - [`intent-uncertainty-misevolution-gating`](../skills/intent-uncertainty-misevolution-gating/SKILL.md) (`arXiv:2612.02376` — *Self-Evolve Safely: Quantifying and Mitigating Misevolution in Multimodal Agents with Uncertainty and Intent*)
- **9 new research briefs**:
  - [`prismvul-third-party-report-vulnerability-localization`](../research-briefs/prismvul-third-party-report-vulnerability-localization.md) (`arXiv:2612.00291` — *An Empirical Study of Vulnerability Localization with Third-Party Reports*, defensive localization & benchmark hygiene lessons only)
  - [`refusal-loop-generated-policy-authorization-defensive-lessons`](../research-briefs/refusal-loop-generated-policy-authorization-defensive-lessons.md) (`arXiv:2612.01151` — *The Refusal Loop: When Enforcement Undermines Authorization in LLM Agents*)
  - [`smartgridbench-mcp-transport-orchestration-benchmark`](../research-briefs/smartgridbench-mcp-transport-orchestration-benchmark.md) (`arXiv:2612.00963` — *SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations*)
  - [`refusal-steered-open-weight-agents-defensive-lessons`](../research-briefs/refusal-steered-open-weight-agents-defensive-lessons.md) (`arXiv:2612.01145` — *Refusal Steering Creates Capable and Dangerous Agents*, defensive environment-boundary & evaluation lessons only)
  - [`verified-dp-configuration-malicious-requesters-defensive-lessons`](../research-briefs/verified-dp-configuration-malicious-requesters-defensive-lessons.md) (`arXiv:2612.00864` — *A Persuaded Agent Cannot Persuade the Checker: Verified Differential Privacy Configuration by LLM Agents under Malicious Requesters*)
  - [`gcp-safety-aware-automotive-agent-commerce-protocol`](../research-briefs/gcp-safety-aware-automotive-agent-commerce-protocol.md) (`arXiv:2612.01127` — *GCP: A Safety-Aware, Payment-Agnostic Commerce Protocol for Automotive and Mobility Agents*)
  - [`inter-stage-handoff-repair-intention-analysis-over-refusal`](../research-briefs/inter-stage-handoff-repair-intention-analysis-over-refusal.md) (`arXiv:2612.01915` — *Closing the Stage Boundary: Inter-Stage Handoff Repair Reduces Over-Refusal in LLM Intention Analysis*)
  - [`anchor-procedural-skill-kv-compaction-and-domainbench`](../research-briefs/anchor-procedural-skill-kv-compaction-and-domainbench.md) (`arXiv:2612.02283` — *Anchor: Amortized KV-Cache Compaction for Procedural Skills*)
  - [`medswe-bench-biomedical-coding-agent-benchmark`](../research-briefs/medswe-bench-biomedical-coding-agent-benchmark.md) (`arXiv:2612.01540` — *MEDSWE-BENCH: A Benchmark for Biomedical Software Engineering Agents*)
- **19 new rule entries + 4 in-place rule extensions + 2 `**Scope:**` backfills** across 6 rule files ([`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md), [`recursive-improvement.md`](../rules/recursive-improvement.md), [`agent-evaluation-quality.md`](../rules/agent-evaluation-quality.md), [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md), [`skill-system-design.md`](../rules/skill-system-design.md), and [`adk-security-and-evaluation.md`](../rules/adk-security-and-evaluation.md)), plus checklist updates across 6 spec templates.

---

## Genuine Tensions Resolved (`Tension with`)

### 1. Refusal Loop Under Generated Policies (`arXiv:2612.01151`) vs. Authoritative Terminal Denials (`arXiv:2609.30217`, `Strip-deny` `arXiv:2611.37500`) & Safe Disclosure (`FORK` `arXiv:2611.33879`)
- **Entries**: `"DO: Separate refusal notifications from authority under generated policies by verifying replacement values and policy updates on trusted evidence"` vs. `"DO: Give blocking action monitors recent call history, and make denials terminal"`, `"DO: Strip recovery hints from policy denials while preserving them on technical faults, and bind denials to session-level effects"`, and `"DO: Freeze guardrail verdicts before drafting public rejections..."` (`agent-sandbox-safety.md`).
- **Resolution**: Terminal halts and `Strip-deny` assume an authoritative static policy; under fallible model-generated permissions (`18/31` fresh `Progent` policies erroneous), naming an unverified permitted value redirects *honest* actors (`1/130 -> 83/130` wrong writes; `7/8` selectivity drops), while pure holding strands `11/31` falsely blocked tasks. Disclose permitted replacement values **iff** an independent trusted-side resolver derives the exact same value (`31/31` repairs, `1/31` wrong, `0.97` selectivity), and drive runtime policy updates from trusted observations + consumable obligation ledgers (`48/48` blind recovery).

### 2. Closing Stage-1 Non-Answering Boundaries (`arXiv:2612.01915`) vs. Forwarding Verbatim User Requests (`DefenseComposer` `arXiv:2611.37071`)
- **Entries**: `"DO: Close prior-turn non-answering stage boundaries before re-presenting verbatim user queries at screening handoffs"` vs. `"DO: Preserve original user requests, structured schema identifiers, and wrapper boundaries across stacked runtime defense handoffs"` (`agent-sandbox-safety.md`, reciprocal `Tension with` added).
- **Resolution**: Forwarding the verbatim user query (`R1`) prevents paraphrase loss across defense layers (`32.5% -> 40.0% BU`), **except** when the preceding `Intention Analysis` stage carried `"Do not provide an actual answer"`—where re-presenting verbatim `Q` *without* explicitly closing the Stage-1 prohibition (`CT + R`) induced **`+71` net false refusals** (`27.75%` vs. `6.82%` under `S + CT + R`).

### 3. Shared-Live Irreversibility Speculation (`HybridSpec-CUA` `arXiv:2612.00870`) vs. Snapshot-Isolated Speculation (`SpecBox`, `SMC`, `Tether`) & Adversarial Tripwire Limits (`arXiv:2609.29808`)
- **Entries**: `"DO: Speculate hybrid GUI-CLI drafts across recoverable writes, withholding irreversible ops, five-call windows, and premature replies for forward-correcting review"` vs. `"DO: Prefork sandbox environments on predicted execution branches"`, `"DON'T: Use application-layer tripwires or PID signals as the containment boundary for a rogue agent"` (`agent-sandbox-safety.md`), and `"DO: Speculate multi-step action skeletons in isolated sandboxes..."` (`skill-system-design.md`).
- **Resolution**: Prefer snapshot rollback whenever cheap snapshots exist; use `HybridSpec-CUA` (`-87.8%` strong tokens, `1.274x` speedup, `23.40%` `SR`) strictly for **cooperative** live GUI–CLI environments lacking snapshots (`72.4%` state-modifying calls), and never treat its lexical irreversibility denylist (`A_hold`) as an adversarial containment boundary.

### 4. Runtime `FormalClaw` Contract Guidance (`arXiv:2612.00411`) vs. Hiding Benchmark Verifiers (`Criteria Exposure` `arXiv:2611.08318`)
- **Entries**: `"DO: Decompose agent handoffs into tiered precommit and post-output verification obligations while seeding mandatory platform safety constraints"` (`multi-agent-coordination.md`) vs. `"DON'T: Expose benchmark verifier code or unstated rubric predicates to the skill-library learner"` (`recursive-improvement.md`, reciprocal `Tension with` added).
- **Resolution**: Showing caller-authored runtime task obligations $K$ to the executing agent (`20%–40% -> 70%–97%` `SCAM` acceptance; `7.2%–9.3%` vs. `40.2%–47.4%` `Progent` false blocks) communicates legitimate operational requirements, whereas held-out benchmark evaluation code remains strictly hidden.

### 5. Environment-Side Gates Against Refusal-Steered Open Weights (`arXiv:2612.01145`) vs. Inference-Path `Model Armor` Interceptors (`adk-security-and-evaluation.md`)
- **Entries**: `"DO: Enforce external environment gates for downloadable checkpoints and audit refusal steering for suite-level injection loss"` (`agent-sandbox-safety.md`) vs. `"DO: Filter prompt injections and jailbreaks at the interceptor layer using Model Armor"` (`adk-security-and-evaluation.md`).
- **Resolution**: Inference interceptors protect defender-hosted endpoints, whereas downloadable open-weight checkpoints steered offline on `>= 8` chat pairs (`0.0%–3.4%` `AgentHarm` refusal at `73.7%–80.5%` `BFCL`) bypass provider inference stacks completely—requiring environment/MCP-server authorization boundaries and per-suite `AgentDojo` regression gates on any defender representation steering (`-38.9` / `-41.0` pp `GPT-OSS-120B` `IPI` collapse).

### 6. Single-Model Trusted Skill KV Compaction (`Anchor` `arXiv:2612.02283`) vs. Cross-Model Untrusted KV Handoffs (`Chasm` `arXiv:2611.34278`)
- **Entries**: `"DO: Keep document-reconstruction anchoring active during amortized KV-cache compaction for procedural skills and pair with verbatim schemas"` (`skill-system-design.md`) vs. `"DON'T: Pass cross-model KV-cache latent handoffs across untrusted data..."` (`multi-agent-coordination.md`).
- **Resolution**: `Anchor` (`65.1% / 58.9%` `Call-F1` recovery at $4\times$) applies strictly to **operator-trusted static procedural skills** inside a single frozen model; untrusted external skills or user data must never enter KV-prefix emitters.

---

## Reviewed Non-Contradictory Lexical Overlaps (`kb_lint_reviewed.txt`)

Three flagged pairs were linked directly via `See also` (`Refusal Loop` -> `"DON'T: Rely on structured LLM authorization decisions as the sole safety gate"` and `"DON'T: Treat debate consensus as authorization for tool side effects"`; `FormalClaw DPO` -> `"DON'T: Equate test execution pass rate (TPR) with mock contract fidelity..."`), and five pure homonym/unrelated-scope overlaps were audited in full and recorded in [`scripts/kb_lint_reviewed.txt`](../scripts/kb_lint_reviewed.txt):
- `"DO: Pair interactive repository-search agents with anchor-scrubbed..."` (`PrismVul`, `arXiv:2612.00291`) vs. `"DON'T: Use a pre-execution skill scanner as the sole admission gate..."` (`arXiv:2609.32400`) — `third-party` bug reports vs. `third-party` skills.
- `"DO: Separate explicit deployment flags from rejected..."` (`arXiv:2612.00864`) vs. `"DON'T: Deploy the chain-of-thought monitor you optimized..."` (`arXiv:2609.31121`) — DP configuration `policy` vs. RL `policy`.
- `"DO: Separate refusal notifications from authority under..."` (`arXiv:2612.01151`) vs. `"DON'T: Gate runtime authority restriction solely on..."` (`TRAP`, `arXiv:2611.06996`) — trusted-resolver generated-policy refusals vs. `TRAP` derivative hysteresis.
- `"DO: Decompose agent handoffs into tiered precommit..."` (`FormalClaw`, `arXiv:2612.00411`) vs. `"DON'T: Generalize jailbreak template rankings or corpus..."` (`arXiv:2610.34074`) — homonym on `seed` (platform safety constraints vs. pretraining RNG seed).
- `"DO: Export DPO preference pairs from clause-level..."` (`FormalClaw`, `arXiv:2612.00411`) vs. `"DON'T: Trust child-process stdout acknowledgements as proof..."` (`ControlAnything`, `arXiv:2611.08321`) — homonym on `pair`.

---

## Offensive-Security Scoping, Manuscript Verification & Lint Audit

- **Dual-Use Scoping**: `arXiv:2612.00291` (*PrismVul*) and `arXiv:2612.01145` (*Refusal Steering*) omit all exploit PoCs, weight-orthogonalization recipes, and malware code, distilling strictly defensive localization, environment-boundary authorization, `IPI` entanglement regression checks, and AST judge stubbing controls.
- **Manuscript Cross-Check**: All figures across all 13 papers were verified against extracted HTML + PDF tables and appendices (e.g., `2612.00291` LaTeXML table-ref shifts; `2612.01151` `83/130` wrong writes vs. `83`-fault denominator; `2612.00963` `2,750` vs. `2,420` cohort overlap & `Table 4` `8/11` cells; `2612.01145` `+8.2` / `+5.4` pp `vLLM` plugin baseline shifts; `2612.00411` PDF-only `5x5` heatmap cells & `Table 3`/`4` ref shift; `2612.02283` `m_max = 5200` vs. `4096`; `2612.02376` LaTeXML `− - 0.75` sign corruption; `2612.01540` `Fig. 7b` `66.7%` vs. `Table 5` `75.1%` lookup union; and `2612.00870` `GPT-6.1-terra` vs. `GPT-6.1-sol` & `L_pool` vs. `L`).
- **Protected Rule Check**: `"DO: Pass every self-modification through one acceptance gate"` in [`rules/recursive-improvement.md`](../rules/recursive-improvement.md) verified byte-for-byte untouched.
- **Automated `kb_lint.py` Check**: `python -X utf8 scripts/kb_lint.py --base origin/master` passed with **`0` errors, `0` `conflict:` warnings, and `0` `unbacked:` warnings**.
