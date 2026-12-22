<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Submit the Transcripts (`peasant`, `village`, `schema`): Provenance, Fail-Closed Redaction & Association-vs-Attribution Governance for Coding-Agent Sessions

> **Source**: *What if We All Just Submit the Transcripts? Provenance and Auditability for AI-Native Research Processes* — David Huu Pham, Vitor H. A. Welzel, Patrick Zhao, Matthew Liu, Ananya Singh, Yogya Agrawal, & Nicholas Vincent (arXiv:2612.30764) (`src:2612-30764`)  
> **Category**: `cs.CY` / `cs.SE` / `cs.AI` (NeurIPS 2026 Workshop: *AI-Native Academia: Authorship, Peer Review, and Conference Governance under AI*)  
> **Triage**: **Research Brief** (three-repository systems architecture—`peasant` local multi-harness harvester/redactor, `village` envelope-encrypted transcript commons, and `schema` versioned OpenAPI contract—turning coding-agent logs into auditable, commit-associated, contributor-governed provenance artifacts)  
> **Code & Collective**: `https://github.com/peasant-labs/peasant`, `https://github.com/peasant-labs/village`, `https://github.com/peasant-labs/schema`; Transcripts: `https://village.peasantlabs.org/collectives/bc114d04-3dcb-45a9-9665-39d32a1f674c`

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `1.5/3` (`5/10`) — defines concrete data-model invariants and OpenAPI JSON wire schemas (`Listings 1–6`, `urn:ingestor:publish-request:0.13.0`), including `M + N` multi-harness normalization, mutable `session_commits` vs. immutable `session_commit_associations` ledgers, `ISO/IEC 11179` `human | agent | rule` annotator provenance, dual-stage ingest+upload fail-closed redaction metadata, `private | shared | public` visibility states, and `pushContractVersion` / `contentCapabilities` negotiation. However, as explicitly documented in the `NeurIPS Paper Checklist` (`Items 3–8 = [N/A]` or `[No]`), the paper presents **systems design rationale with zero quantitative benchmarks** (no redaction precision/recall rates, no commit-association heuristic rules or accuracy measurements, no envelope-encryption key-hierarchy protocol, and no venue-scale load tests).
- **Abstractness / Subtask Granularity**: `1.5/3` (`4/10`) — `peasant` + `village` + `schema` is a **monolithic three-repository task-level platform** spanning local CLI harvesting, PII/secret redaction, Git association, OpenAPI codegen, cloud blob governance, and Creative Commons licensing (`Rule 1` anti-pattern if bundled into one skill), while tamper-evident replayable agent run sealing already exists as [`sealed-replayable-agent-audit-log`](../skills/sealed-replayable-agent-audit-log/SKILL.md) (`NovaFabric`, `arXiv:2610.34594`).
- **Utility Score**: `1.5 × 1.5 = 2.25 / 9 < 6` (`5 × 4 = 20 / 100 < 60`). Its transferable architectural invariants—especially separating *detected commit-session association* from *provenance-tagged attribution claims*, reclassifying harness-injected pseudo-user context, recording per-turn `observedModel` and nested subagent depth, enforcing dual-stage fail-closed redaction with unset-license/private defaults, and recognizing why surviving Git commit hashes break double-blind anonymization (`~9 GiB` DB / `~17 GiB` raw logs)—are captured here and in [`agent-human-interaction.md`](../rules/agent-human-interaction.md).

---

## Core Concept

Free-text LLM disclosure statements in academic publishing and open-source software governance are unstructured, socially penalized, and unauditable—yet naive `"submit a transcripts.zip"` mandates fail across five operational axes (`§2`, `Table 1`):
- **`C1` Safe publication**: Raw harness logs contain API keys, home directories, collaborator identifiers, and unreleased paths, and regex redaction rules evolve over time (making transcripts redacted at ingest stale by upload time).
- **`C2` Meaningful evidence**: Coding harnesses write incompatible local formats (`Claude Code` per-project JSONL + `{project}/{uuid}/subagents/`, `Codex` `rollout-*.jsonl`, `OpenCode` SQLite, `Cursor`, `Strike`; `Gemini CLI` and `Antigravity` declared but not yet ingested), creating an $M \times N$ harness-to-consumer matrix and frequently mislabeling harness-injected system context as `user` text or hiding mid-session model switches behind a single session-level model string.
- **`C3` Traceability & auditability**: Grouping sessions across clones, worktrees, forks, and renamed remotes without leaking local paths, while distinguishing *temporal/author co-occurrence with a Git commit* from *causal authorship or credit*.
- **`C4` Data governance**: Managing `private | shared | public` visibility, incomparable/irrevocable Creative Commons grants (`CC-BY-SA` vs. `CC-BY-NC`), confidential peer-review shares (`404-by-omission` to authors while visible to program chairs), deletion requests, sharing revocation, and actor-verified access audit logs.
- **`C5` Contract stability**: Ensuring months-old local CLIs and upgraded commons servers negotiate optional evidence fields (`contentCapabilities: ["observed_model_v1"]`) without silent field dropping or retroactive schema drift.

---

## Key Architectural Invariants & Findings

### 1. Three-Part Architecture (`§3`, `Figure 1`, `Listings 1–6`)

| Component | Trust & Storage Role | Key Provenance & Safety Mechanisms |
|:---|:---|:---|
| **`peasant` (`§3.1`)** | Local-first CLI, SQLite store & review dashboard/TUI (pre-network boundary) | Converts $M \times N \to M + N$ across `5` harnesses while **keeping raw harness logs untouched as source evidence**; reclassifies harness-injected context mislabeled as `user`; preserves nested subagents (`depth`, `agentName`) and per-turn `observedModel`; redacts **twice** (at ingest and again at upload under current `rule_set_version` + `content_hash_at_redact`), **failing closed** on unknown or weaker protection policies; requires explicit consent (`automation consent` flag for non-interactive runs) and caches server `publishReceipt` (`requestOperationFingerprint` + `contentHash`) for idempotent no-op retries |
| **`village` (`§3.2`)** | Governed transcript commons (outside trust boundary for bodies via per-write envelope encryption; inside for indexed metadata) | Separates encrypted, immutable, content-addressed transcript blobs from indexed governance metadata (`owner`, `visibility`, `collective`, `license`, `receipt`, `contentHash`); enforces a closed `private -> shared -> public` state machine (`private` and **unlicensed** by default—never imposing a fallback license); separates irrevocable prior `Creative Commons` grants from mutable distribution/revocation/deletion/opt-out states; logs downloads/pulls via a **fail-closed audit writer** that refuses to write any event lacking a concrete actor identity |
| **`schema` (`§3.3`)** | Leaf OpenAPI specification (`urn:ingestor:publish-request:0.13.0`) with test-verified `Go` & `TypeScript` codegen + `EveryEvalEver` export | Defines self-describing `TranscriptContent` envelopes; requires version bumps on breaking changes while keeping retired contract versions immutable; negotiates `/api/v1/schema/version` (`pushContractVersion`, `minPushContractVersion`, `pullContractVersion`, `minPullContractVersion`, `contentCapabilities`) so optional evidence fields are never silently dropped |

### 2. Association Before Attribution & Typed Annotator Provenance (`§§3.1, 4.1`, `Listings 5–6`)

- **Two-Table Commit Traceability Separation**: `peasant` splits Git linkage into `session_commits` (a mutable projection rebuilt on re-ingestion) and `session_commit_associations` (an append-only identity ledger assigning one durable opaque ID, e.g., `assoc_demo_9f3c1ad`, per `(session, observedCommitHash)` pair, **never rewritten** across branch changes or history rewrites). Crucially, **ingest is forbidden from auto-minting attribution claims**: a detected `(session, commit)` association records co-occurrence evidence only, never proof that the session produced or authored the commit.
- **`ISO/IEC 11179` Annotation Model With Non-Human Provenance**: Turn-, part-, and commit-association annotations explicitly tag `annotatorKind` $\in$ `{human, agent, rule}`. Every `agent` or `rule` annotation must carry structured `provenance: {method, function, version}` (e.g., `{method: "heuristic", function: "tool-exit-classifier", version: "..."}` in `Listing 6`), ensuring automated classifier or reviewer-agent labels remain mechanically distinguishable from human reviewer judgments and map cleanly onto `W3C PROV` (`session` as `Activity`, `human`/`agent` as qualified `Agents`, `commit` as `Entity`).

### 3. Practical Anonymization & Scale Limits Surfaced by Self-Hosting (`§6`, `Appendix A`, `LLM Disclosure`)

- **Dogfooded Multi-Model Build**: The authors built `peasant`, `village`, `schema`, and the initial manuscript draft (`fable-5` $\to$ `gpt-5.5` $\to$ human revision) almost entirely via coding agents (`sonnet-4.5`, `sonnet-5`, `opus-4.5/4.6/4.8/5`, `fable-5` in `Claude Code`; `gpt-5.5` and `gpt-5.6-{luna,terra,sol}` in `Codex` and `OpenCode`), accumulating a **`~9 GiB` local SQLite database** and **`~17 GiB` raw transcript sync directory**.
- **Critical Privacy Caveat — Commit Hashes Defeat Regex Redaction (`§6`, `Appendix A`)**: Even after redacting API keys, emails, local paths, and selected Git remotes, **a single surviving real Git commit hash inside shell output or metadata uniquely identifies a public/known repository and deanonymizes its authors**, and manual verification of best-effort pattern redaction across `9–17 GiB` of execution logs proved untenable during double-blind submission. Furthermore, web-chat LLM usage outside local harnesses leaves zero local trace, per-turn `observedModel` fields rely on local harness honesty, and public transcript corpora create a genuine pre-training extraction trade-off by exposing researchers' exploratory workflows.

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of the LaTeXML HTML (`1,981` lines) against the `26`-page NeurIPS Workshop PDF (`1,255` lines) surfaced four concrete manuscript discrepancies:
1. **Broken `\ref{C1..C5}` Labels in LaTeXML HTML (`Table 1` & `§3`)**: Every LaTeX challenge reference `\ref{C1}` through `\ref{C5}` renders in LaTeXML HTML as bare section number `2` (`2. Safe publication`, `Ingest (2)`, `Review and annotation (2, 2)`), whereas the compiled PDF (`pp. 4–6`) prints the true challenge identifiers `C1`..`C5` (`C1. Safe publication`, `Ingest (C2)`, `Traceability for git commits and subagents (C3)`, `Fail-closed redaction (C1)`, `Review and annotation (C1, C2)`, `Publication (C1, C4)`—though note even the PDF prints `Versioning (C2, C4)` on `p. 6` instead of `C5`!).
2. **De-Anonymized Main Text vs. Double-Blind Appendix/Checklist**: `§1` and `LLM Assistance Disclosure` (`HTML lines 105–134, 626` / `PDF pp. 2–3, 9`) contain live camera-ready `peasant-labs` GitHub URLs and the public `village.peasantlabs.org` collective link, whereas `Appendix A`, `Appendix B` (`"anonymous artifact names used here"`), and `NeurIPS Paper Checklist Item 5` (`Answer: [No]`, `pp. 11, 22`) retain the double-blind submission text stating that repository links and transcript archives are withheld during review.
3. **Unexpanded `\workshoptitle` Macro & Rendered Trace Screenshot**: LaTeXML HTML (`line 47`) prints raw `\workshoptitle` above the workshop name and omits the full-page demo trace canvas (`Figure 2` for `sess_dem`, rendered on `PDF p. 12`).
4. **Verbatim Manuscript Typos**: Both HTML and PDF contain `"cross-language supo."` at the end of the `schema` bullet (`§1`, `PDF p. 3`) and `"produced a particular commit commit"` in `§4.1` (`PDF p. 7`).

---

## Relevance to Praxis

- **Human-Facing Auditability & AI-Disclosure Governance (`agent-human-interaction.md`)**: Extends `"DO: Make agent reasoning auditable and navigable"` and `"DO: Restrict architecture-documentation agents to read-only drift auditing and factual scaffolding while requiring humans to author rationale"` with concrete provenance boundaries for multi-harness coding-agent transcripts: preserving untouched raw logs while normalizing harness-injected context and per-turn `observedModel`, separating immutable `(session, commit)` association ledgers from provenance-tagged (`human | agent | rule`) attribution claims, re-redacting fail-closed at upload under versioned rules with private/unlicensed defaults, and stripping or hashing Git commit SHA literals whenever repository anonymity is required.

---

## Cross-References

- **Rules**:
  - [`agent-human-interaction.md`](../rules/agent-human-interaction.md) — `"DO: Make agent reasoning auditable and navigable"`, `"DON'T: Treat agent output as implicit authorization"`, and `"DO: Restrict architecture-documentation agents to read-only drift auditing and factual scaffolding while requiring humans to author rationale"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Route all agent invocations through a single auditable pipeline"` and `"DO: Enforce a 2D trust-by-sensitivity taint lattice, disk provenance ledger, and dual-key encrypted audit logs in Ring-0 coding kernels"`
  - [`adk-security-and-evaluation.md`](../rules/adk-security-and-evaluation.md) — `"DO: Redact PII in tool inputs and outputs with Sensitive Data Protection (SDP)"`
- **Spec Templates**:
  - [`agent-sandbox.spec.md`](../specs/agent-sandbox.spec.md) — Pre-egress dual-stage transcript redaction, fail-closed actor audit logging, and idempotent publication receipts
  - [`nextjs-public-agent-app.spec.md`](../specs/nextjs-public-agent-app.spec.md) — Envelope-encrypted body storage separated from indexed governance metadata and OpenAPI contract-version negotiation
- **Related Skills**:
  - [`sealed-replayable-agent-audit-log`](../skills/sealed-replayable-agent-audit-log/SKILL.md) — Hash-chained tamper-evident black-box recording of agent runs (`NovaFabric`, `arXiv:2610.34594`)
  - [`governed-knowledge-graph`](../skills/governed-knowledge-graph/SKILL.md) — Provenance tracking, admission review, and audit metadata for governed artifacts (`MAGG`, `arXiv:2608.28642`)
  - [`nlip-agent-message-envelope`](../skills/nlip-agent-message-envelope/SKILL.md) — Versioned cross-language semantic envelopes reducing $M \times N$ adapter matrices (`arXiv:2609.04135`)
- **Research Briefs**:
  - [`cognitive-tours-understanding-deliverable-swe.md`](cognitive-tours-understanding-deliverable-swe.md) — Preserving human architectural rationale alongside high-velocity AI coding sessions (`arXiv:2611.08456`)
  - [`agentlogs-cloud-agent-traces.md`](agentlogs-cloud-agent-traces.md) — Empirical structure of real-world cloud coding-agent execution traces
  - [`ai-paper-review-arms-race.md`](ai-paper-review-arms-race.md) — Governance dynamics of AI-assisted authoring and peer review

## Sources

- Pham, D. H., Welzel, V. H. A., Zhao, P., Liu, M., Singh, A., Agrawal, Y., & Vincent, N. (2026). *What if We All Just Submit the Transcripts? Provenance and Auditability for AI-Native Research Processes*. NeurIPS 2026 Workshop (*AI-Native Academia*), `arXiv:2612.30764` (`src:2612-30764`). Repositories: `https://github.com/peasant-labs/peasant`, `https://github.com/peasant-labs/village`, `https://github.com/peasant-labs/schema`.
