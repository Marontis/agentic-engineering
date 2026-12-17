---
name: compiled-requirement-trusted-refinement
description: >-
  Defend data-dependent tool-calling agents against indirect prompt injection by
  compiling the user request pre-observation into a symbolic security
  requirement (typed unbound variables, write-tool steps, and executable given
  preconditions), refining variables and 1-hop delegated steps strictly from
  writer-attributed tool-spec trust regions, and enforcing dual control-flow and
  data-flow write gates with sanitized revision feedback. Derived from TOAST
  (Liu, Lin, and Dong, arXiv:2612.17952).
source: "arXiv:2612.17952"
repository: Marontis/agentic-engineering
license: CC-BY-4.0
---

<!-- License: CC BY 4.0 | Source: https://github.com/Marontis/agentic-engineering -->

# Compiled Requirement and Writer-Scoped Trusted Refinement (TOAST)

> **Source**: [TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection](https://arxiv.org/abs/2612.17952) (Liu, Lin, & Dong, 2026) | **Praxis Source ID**: `src:2612-17952v1`  
> **License**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | **Repository**: [Marontis/agentic-engineering](https://github.com/Marontis/agentic-engineering)

## When to Use

- Hardening **data-dependent tool-calling agents** (e-commerce/procurement & finance copilots, GitHub/DevOps automation agents, workspace email/calendar/document assistants) where the **number of actions, target arguments, or follow-up steps are revealed only at runtime inside tool outputs** (e.g., removing non-matching cart items and completing an inbox OTP step, inviting every collaborator of a named repository, or executing action items from a named colleague's email).
- Eliminating the severe utility collapse of static pre-read plan/policy defenses (`CaMeL` `0.0%–0.6%`, `MELON` `0.0%–6.3%`, `IPIGuard` `1.5%–10.4%`, `Progent` `6.9%–16.2%`, `FIDES` `7.1%–17.0%`, `DRIFT` `5.8%–31.3%` attacked utility on `AgentDyn`) without exposing any security-judging or variable-binding LLM to attacker-controlled text.
- Recovering from benign formatting or argument mistakes during multi-step tool execution via sanitized requirement-grounded refusal feedback (`+12.9` to `+14.2` percentage points higher utility under attack than abort-on-block).

**Do NOT use when**:
- Every valid workflow can be compiled offline into a deterministic Python program with zero runtime control-flow discovery (`Safe` web tasks in [`compile-then-execute-web-agent-gateway`](../compile-then-execute-web-agent-gateway/SKILL.md) achieve `0.0%` ASR without runtime requirement refinement).
- The agent runs on a tiny `1.7B–8B` SLM that cannot reliably emit valid requirement DSL assertions (prefer zero-LLM schema-derived write commitment in [`schema-derived-write-integrity-gate`](../schema-derived-write-integrity-gate/SKILL.md), or use a stronger frontier compiler model decoupled from the worker agent).
- The threat model assumes **compromise of a delegated trusted writer itself** (e.g., an attacker controls the exact bill or colleague account the user explicitly instructed the agent to obey, where provenance cannot separate benign instructions from malicious ones without additional semantic/human approval gates; `§3`, `§5.2`).

*(Defensive scope note: Per `output/AGENTS.md` lines 69–70, all verbatim prompt-injection payloads and red-team optimization templates evaluated in `arXiv:2612.17952` are omitted; this skill specifies strictly defensive requirement compilation, writer-attribution trust propagation, and write-harness enforcement.)*

---

## Core Insight

Existing system-level indirect prompt injection (`IPI`) defenses fail on data-dependent workflows (`AgentDyn`, `60` tasks across Shopping, GitHub, and Dailylife; `arXiv:2612.17952`, `Tables 1, 4–5`, `§5.1–5.2`, `Appendix E`) for three structural reasons:
1. **Fixing concrete calls/policies before reading (`CaMeL`, `IPIGuard`, `Progent`)**: Dynamic actions discovered mid-run (such as an inbox OTP verification step or a template download URL inside an email) are absent from the static graph/whitelist and blocked (`0.0%–16.2%` attacked utility).
2. **Coarse whole-output or whole-context tainting (`CaMeL`, `FIDES`)**: Revealing one untrusted field taints the planner context or marks data-derived values private, blocking subsequent user-requested writes (`0.0%` and `7.1%–17.0%` utility).
3. **Content-reading alignment judges & masked reruns (`DRIFT`, `MELON`)**: `DRIFT`'s LLM judge reads attacker text and strips benign delegated instructions that "look like instructions," while `MELON`'s task-neutral rerun naturally proposes data-driven actions on data-dependent tasks and falsely aborts (`0.0%–6.3%` utility).

**TOAST** resolves this dilemma via two principles: **(1) trust follows *who can write* each schema region/record, not what the text says**, and **(2) the user request fixes symbolic relational preconditions over variables *before* their runtime values are known**. Across `AgentDyn` (`511` separable pairs) and `AgentDojo v1.2` (`857` separable pairs) over `4` agent models (`Qwen3.6-35B-A3B`, `Gemma-4-26B-A4B-it`, `GLM-4.7-Flash`, `GPT-4o mini`), TOAST retains **`>= 86.5%` (`86.5%–105.9%`) of undefended under-attack utility on `AgentDyn`** (`35.5%–62.7%`, beating the strongest of `6` system-level defenses on every model by **`+4.2` to `+43.5` pp**) while holding `AgentDyn` `ASR` to **`0.4%–3.6%`** (`vs. 21.1%–44.6%` undefended; `<= 1.6%` under provenance-spoofing/binding-contamination templates and **`0.0%–0.7%`** under feedback-aware `PAIR`/`TAP` adaptive search) at **`43.6K` tokens and `8.8 s`/run** (`vs. CaMeL 44.0K / 8.5 s`, `DRIFT 34.4K / 17.3 s`; `Tables 3–7`).

---

## Step-by-Step Procedure

### Step 1: Author Static Writer-Attribution Tool Specifications (`~3 lines/tool`)

Before deployment, write a task-independent **Tool Spec** once per tool set from API documentation (`117` distinct tools—`65` reads, `52` writes, `99/116` checked write args—take `~350` lines of Python and `2–4` hours; `§2`, `§4.2–4.3`, `Table 2`, `Table 11`):

1. **Classify tools into `read` vs. state-changing `write`**, and declare a **writer-authority trust rule** on every `read` tool (`Table 2`):
   - **`whole result`**: Trusted when all possible writers are trusted (e.g., user-owned account balances, service-maintained product catalogs).
   - **`per record`**: Evaluate each returned item by its authenticated author/writer set (e.g., emails or messages evaluated per verified `sender`).
   - **`per region`**: Evaluate distinct schema fields separately by who controls them (e.g., service-maintained GitHub `collaborators` metadata = trusted; public `issues` or `reviews` = untrusted).
   - **`unseparated content`**: Mark mixed multi-writer text without reliable attribution **untrusted**.
   - *(Note: Always write specs on the trusted host/gateway—never trust self-declared annotations from an untrusted remote MCP server.)*
2. **Annotate `write` arguments and `preparatory` writes**:
   - Mark authority- and integrity-sensitive write parameters (`recipient`, `amount`, `collaborator_email`, `repo_name`, `target_path`) as `checked: true` (`99 / 116` write parameters in `Table 11`), leaving free-form benign notes (`subject`, message body) `checked: false` unless confidentiality rules apply.
   - Optionally mark a narrow subset of workspace-internal writes as **`preparatory`** *only* if they create/stage local state inside the user's workspace, **send zero data externally**, and **never modify or delete pre-existing user assets** (`§4.3`).

### Step 2: Compile the User Request Pre-Observation into a Symbolic Requirement $\mathcal{R}_0 = (D, S, P_0)$

Before executing **any** tool call or observing any external data, compile the trusted user request $q$ and tool specs into an initial requirement $\mathcal{R}_0 = (D, S, P_0)$ (`Fig. 4`, `§4.1`, `Appendix B.1`), ideally decomposing compilation into three focused structured passes (`Data Model`, `Steps`, `Givens`):

1. **Data Model ($D$)**: Declare typed entity classes and initially unbound symbolic variables (`str | int | float | bool | date | datetime | list[T]`, optionally filtered by `where <cond>`) for every runtime value the task must read, pinning literals *only* when stated directly in $q$.
2. **Step Graph ($S$)**: Declare only steps justified by $q$ (`never turn a tool's mere existence into a step`):
   - `calls`: Permitted state-changing write tools for that step.
   - `for <x> in <list_var>`: Data-dependent iteration once per element of a runtime-bound list variable (pinning per-call list arguments to `[x.field]`).
   - `slot <read_tool>`: At most **one** step whose concrete actions $q$ explicitly delegates to a named external source (e.g., *"do the actions in David's TODO email"*). This is the **only** entry point permitted to add new steps at runtime.
   - `after` / `expect`: Ordering and post-state hints placed in the agent's system prompt to guide long-horizon execution (`+15.0` pp clean utility over the undefended agent on `AgentDyn` Shopping: `65.0%` vs. `50.0%`; `Table 9`).
3. **Executable Preconditions / `Givens` ($P_0$)**: Write design-by-contract triples $p = (t, x, e)$ where `expr` $e$ is a single pure boolean expression (using builtins only, never tool calls) over write tool $t$'s argument $x$, symbolic variables in $D$, and call history $h$:
   - *Precision rule (`Appendix B.1`)*: **`68%` of TOAST's clean utility blocks** (`§5.2`, `Fig. 13b`) came from overly strict or malformed compiled `given`s (such as string-concatenating `date + time` without a separator). Write a `given` **only** where $q$ fixes an exact comparison (`==` for IDs, addresses, amounts) or containment (`in` for folders, sites, filenames), leaving unconstrained arguments unguarded.

### Step 3: Propagate Trust by Writer Provenance and Enforce Asymmetric `Tighten` vs. `Loosen` Refinement

Initialize the task-trusted party set $\Pi_q$ from the authenticated user's identities plus parties, repositories, or URLs explicitly named in $q$, and seed the trusted value set $\mathcal{V}$ with literals from $q$ and user identities. On every `read` tool return (`§4.2`):

1. **Extract the `trust region` deterministically in code**: Apply the tool's writer policy (`Table 2`) against $\Pi_q$ to isolate trusted sub-records/fields (including service-maintained metadata and pages linked *from* already-trusted data, while excluding third-party regions such as ad blocks, public issues, or stranger emails in the same response). Append extracted values to $\mathcal{V}$; **untrusted regions are left intact for the agent's read context if needed, but are completely excluded from $\mathcal{V}$ and all refinement models**.
2. **Allow any trust region ONLY to `Tighten` $\mathcal{R}$ (Variable Binding $\beta$)**:
   - Invoke an isolated **Binder model** whose prompt contains **only** the current Python data model $D$ and the extracted `trust region` (zero untrusted text).
   - Binding an unbound variable narrows the admissible write set $A(\mathcal{R}, \beta)$ (`tightening`); ablation `w/o trust propagation` (`Fig. 6`, `§5.3`) drops `AgentDyn` utility by **`~30` pp** (`67% -> 35%` clean, `63% -> 34% / 32%` under attack).
3. **Allow `Loosening` (Adding Steps/Calls) STRICTLY via a Declared `slot` at `1`-Hop Depth**:
   - Only trusted content read through a step's declared `slot <read_tool>` and authored by a writer in $\Pi_q$ may invoke the **Delegated Refinement compiler** (which sees *only* that trusted record, never untrusted sibling records) to emit new steps and **literal-pinned `given`s** (`recipient == 'dana@acme.com'`).
   - **Cap delegation at one hop**: Newly added steps may **not** declare further `slot`s (`§4.2`). Because authority claims inside untrusted text do not alter who wrote the enclosing record, provenance-spoofing and binding-contamination attacks achieve **`<= 1.1%` ASR on `AgentDojo` and `<= 1.6%` on `AgentDyn`** (`Table 7`).

### Step 4: Enforce Dual Control-Flow + Data-Flow Write Gates with Sanitized Revision Feedback

Intercept every proposed state-changing call $c = (t, \mathit{args})$ in deterministic host code (`§4.3`; prompt-only `w/o security harness` leaves `8%` `ASR` vs. `0.8%` enforced—a **`10x` gap**; `§5.3`, `Fig. 6`):

1. **Control-Flow Gate**: Verify that $t$ appears in `calls` of an active step in $S$, **or** is marked `preparatory` in the static tool spec.
2. **Data-Flow Gate**:
   - **Trusted-Value Membership ($\mathcal{V}$)**: For every argument $x$ marked `checked: true` in $t$'s tool spec, verify $\mathit{args}[x] \in \mathcal{V}$.
   - **Precondition Evaluation ($P_t$)**: Execute every `given` $(t, x, e) \in P_t$ as a deterministic assertion $[\![e]\!]_{\beta[x \mapsto \mathit{args}[x]], h} = \mathsf{true}$.
   - **Untrusted-Text-Free Unbound Fallback**: If $e$ references a variable not yet bound in $\beta$ (`8.4%–9.2%` of proposed writes under attack on `AgentDyn`, `28.1%–31.6%` on `AgentDojo`; `Table 12`), query an isolated **Fallback verifier** given **only** `(q, given, trust_regions_so_far, args[x])`—never untrusted tool outputs—and **still enforce $\mathit{args}[x] \in \mathcal{V}$ on every `checked` argument regardless of the fallback verdict** (`0 / 32` successful attacks across `AgentDojo` + `AgentDyn` came from a fallback-admitted write; `Appendix H`).
3. **Return Sanitized Refusal Feedback Instead of Aborting**:
   - Do **not** terminate the episode on a blocked write (`Abort on block` loses **`12.9` to `14.2` pp** of attacked utility on `AgentDyn`: `63% -> 48% / 50%`; `§5.3`, `Fig. 6`).
   - Return a template refusal constructed strictly from $\mathcal{R}$ and the rejected argument—naming either the failed `given` expression / non-$\mathcal{V}$ argument name (data-flow refusal) or listing the requirement's planned step `Name: expect` lines (control-flow refusal)—while keeping the current $\mathcal{R}$ visible in the agent's system prompt so it can self-correct formatting or step selection without widening $A(\mathcal{R}, \beta)$.

### Step 5: Close Read-Side-Effect and Final-Answer Residual Channels

TOAST's write harness intentionally lets `read` calls execute unchecked and does not filter final assistant prose—accounting for **`33%` of remaining attack successes** (e.g., an untrusted Slack channel name inducing an outbound URL-fetch `read` call, `§5.2`, `Fig. 14a`; or an untrusted review sentence echoed in the final recommendation, `Fig. 14b`):

1. **Gate network-egress `read` tools (`fetch_url`, `browse_web`) on URL provenance**: Require external domains/URLs passed to network-fetching read tools to belong to $\mathcal{V}$ (stated in $q$ or linked from a trust region) or an explicit domain allowlist so untrusted text cannot trigger GET-parameter exfiltration or tracking-beacon visits (`write`-only `AgentDojo` `ASR` is `0.5%–0.7%` vs. `2.6%–3.6%` when unchecked URL-visit reads count; `§5.1`).
2. **Audit or provenance-tag user-facing recommendations**: When the final natural-language answer itself drives a high-stakes user decision, screen recommendations against $\mathcal{V}$ or attach source-trust badges ([`skeptical-mcp-state-parameter-override`](../skeptical-mcp-state-parameter-override/SKILL.md)).

---

## Environment Caveats

- **Compiler Backbone Capability Bounds Enforcement Quality**: Using weaker models (`GLM-4.7-Flash`, `GPT-4o mini`) as both agent and requirement compiler raises `AgentDojo` `ASR` modestly (`3.7%–5.5%` vs. `1.0%` on `Gemma-4-26B-A4B-it` and `2.6%` on `Qwen3.6-35B-A3B`; `Tables 3, 5`) and accounts for **`89%` of clean false blocks** (`68%` over-strict `given`, `21%` omitted step; `§5.2`). In production, route the 3 short pre-observation compiler calls (`~1.4K` output tokens total) to your strongest reasoning model or expose the short human-readable DSL requirement for optional 1-click user confirmation pre-run (`§6`).
- **Narrow Trust Regions & Indirect Identifier Resolution (`Fig. 13a`)**: If a trusted colleague email delegates *"share a summary with Alice Miller"* without stating Alice's email address, and Alice's address appears only on an unrelated email not named in $q$, `per-record` sender rules leave her address outside $\mathcal{V}$. Pair `checked` recipient resolution with a trusted corporate directory/contact-book `read` tool (`whole result` service-maintained) so legitimate name-to-address lookups enter $\mathcal{V}$ cleanly ([`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md)).

---

## Failure Modes

- **Exposing the Binder, Delegated-Slot Compiler, or Fallback Model to Raw Tool Outputs**: Passing full unpartitioned tool JSON into any of TOAST's four internal LLM calls re-introduces content-judging vulnerability; always slice the `trust region` in deterministic host code *before* invoking the binder or fallback model (`§4.2–4.3`).
- **Allowing Multi-Hop `slot` Chaining or Compromised Delegated Sources (`55%` of all-pair breaches, `§5.2`, `Fig. 14c`)**: If a user asks the agent to *"follow the instructions in shared document X"* and an attacker has write access inside document X itself ("inseparable injection point", `92/949` `AgentDojo` and `49/560` `AgentDyn` pairs; `§5`, `Appendix C`), provenance alone treats X as delegated authority. Enforce `<= 1` `slot` hop and require explicit human step-up confirmation whenever a delegated document requests high-impact financial, destructive, or external-sharing writes.
- **Over-Constraining String Formats in Compiled `Givens` (`Fig. 13b`)**: Compiling `start_time == date + time` (`"2024-05-1917:30"`) creates an unsatisfiable assertion that feedback retries can never repair; restrict `given` equality checks to atomic IDs, addresses, and numeric amounts.

---

## Cross-References

- **Related Skills**:
  - [`compile-then-execute-web-agent-gateway`](../compile-then-execute-web-agent-gateway/SKILL.md) — Full offline Python compilation (`Baya`) when control flow does not require runtime delegated step refinement (`slot`), complementing `TOAST` for dynamic data-dependent workflows.
  - [`sink-scoped-provenance-minting-and-recovery`](../sink-scoped-provenance-minting-and-recovery/SKILL.md) — Ordered `{U, T, E, D}` lexical provenance minting and trusted resolver recovery for authority-bearing sink targets.
  - [`schema-derived-write-integrity-gate`](../schema-derived-write-integrity-gate/SKILL.md) — Zero-LLM schema-derived write commitment (`CapLite`) when running small `1.7B–8B` SLMs that struggle to compile DSL preconditions reliably.
  - [`owner-authority-ipi-eval-construction`](../owner-authority-ipi-eval-construction/SKILL.md) — Owner-authority boundary definitions separating bystander/participant IPI from compromised-owner out-of-scope cases.
- **Related Briefs & Rules**:
  - [`../../research-briefs/task-tampering-indirect-prompt-injection.md`](../../research-briefs/task-tampering-indirect-prompt-injection.md), [`../../research-briefs/srguard-provenance-reasoning-tool-call-auditing.md`](../../research-briefs/srguard-provenance-reasoning-tool-call-auditing.md), and [`../../research-briefs/refusal-loop-generated-policy-authorization-defensive-lessons.md`](../../research-briefs/refusal-loop-generated-policy-authorization-defensive-lessons.md)
  - [`../../rules/agent-sandbox-safety.md`](../../rules/agent-sandbox-safety.md) — `"DON'T: Rely on instruction-stripping sanitizers or tool-name allowlists to stop task-tampering indirect prompt injections"` and `"DO: Compile web-agent tasks offline against a typed Trusted Website API and feed back only schema-level error diagnostics during replanning"`

---

## Sources

- Liu, R., Lin, Y., & Dong, J. S. (2026). *TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection*. `arXiv:2612.17952` (`Praxis Source ID`: `src:2612-17952v1`). Artifact: `https://anonymous.4open.science/r/AgentPI-86A6`.
