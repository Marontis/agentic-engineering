<!-- License: CC BY 4.0 | Repository: https://github.com/Marontis/agentic-engineering -->

# Organizational AGI: Two-Axis Autonomy–Assurance Maturity, Cost-Benefit Structural Evolution & Cross-Turnover Protocol Persistence Across 210 Systems

> **Source**: *Organizational AGI: From Autonomous Agents to Self-Evolving Organizations* — Cheng Yang, Youjin Wang, Kun Liu, Haiyuan Wan, Xiang Liu, Yufei Lu, Taiheng Pan, Jieheng Zhang, Xingguo Xu, Xiao Sun, Xiaoying Tang, & Jiaxuan Lu (arXiv:2612.31967) (`src:2612-31967`)  
> **Category**: `cs.AI` / `cs.MA` (2026-12-19; NoetixAI Research, Renmin Univ., Tsinghua, Shanghai AI Lab, CUHK-Shenzhen)  
> **Triage**: **Research Brief** (formal institutional formulation, `4`-module reference architecture, analytical cascade/team-scaling bounds, and PRISMA-screened `210`-study quantitative meta-analysis across `1,250` candidate records, dual-reviewer Cohen's $\kappa = 0.9080$)  
> **Code / Index**: `https://github.com/NoetixAI/awesome-org-agi`

---

## Why Not a Skill?

Evaluated under `skill-design-methodology`:
- **Specificity**: `2.5/3` (`7/10`) — provides closed-form weakest-link cascade attenuation (`Proposition 1`), discrete/continuous team-size density thresholds (`Proposition 2`), an explicit cost-benefit structural self-evolution objective (`Equations 5, 8`), a `7`-dimensional non-compensatory evaluation vector $\mathbf{V}_{\mathrm{org}} = (C, I, T, Q, S, E, H)$, and Newcombe–Wilson uncertainty intervals across `16` benchmarked studies (`Tables 2–4, 8`).
- **Abstractness / Subtask Granularity**: `1/3` (`3/10`) — `arXiv:2612.31967` is a **monolithic architectural framework and `210`-paper meta-analysis** (`24` institutional foundations + `36` collective cognition + `56` environment execution + `39` self-evolving institutions + `29` safety governance + `26` organizational evaluation) rather than a single newly benchmarked subtask algorithm (`Figure 5b`'s scaling curves explicitly use uncalibrated didactic parameters $U_{\max} = 32, \lambda = 0.45, \kappa_{\mathrm{comm}} = 0.85 \pm 0.20$). Its concrete component subtasks—typed handoff verification ([`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md)), zero-trust capability leases ([`proof-carrying-capability-lease-authorization`](../skills/proof-carrying-capability-lease-authorization/SKILL.md)), project state takeover ([`history-grounded-project-takeover`](../skills/history-grounded-project-takeover/SKILL.md)), and sealed audit replay ([`sealed-replayable-agent-audit-log`](../skills/sealed-replayable-agent-audit-log/SKILL.md))—are already decomposed into dedicated skills.
- **Utility Score**: `2.5 × 1 = 2.5 / 9 < 6` (`7 × 3 = 21 / 100 < 60`). Its cross-system synthesis laws—the held-out + post-turnover cost-benefit gate for structural self-evolution, runtime-enforced collaboration protocols outliving member replacement, and longitudinal enterprise reliability cliffs—are captured here and in [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md).

---

## Core Concept

Static multi-agent LLM pipelines (`\mathcal{U}_4` teams) break down over multi-session enterprise horizons for three structural reasons: project context stays trapped in ephemeral chat buffers, unchecked concurrent writes to shared repos/tables trigger cascading state drift, and replacing even one agent erases unwritten collaboration habits (`§1`). Bridging classical Organization-Centered Multi-Agent Systems (`OCMAS`: `Gaia`, `AGR`, `MOISE+`, `Horling & Lesser`) with foundation-model tool environments, **Organizational AGI** shifts the unit of general intelligence to a persistent, self-evolving **Autonomous Agent Institution** ($\mathcal{U}_5$, profile $\sigma(\mathcal{U}_5) = (4, 4, 4)$ strictly dominating $\mathcal{U}_1 \text{ Artifact } (0,0,0) \prec \mathcal{U}_2 \text{ Task } (1,1,0) \prec \mathcal{U}_3 \text{ Workflow } (2,2,1) \prec \mathcal{U}_4 \text{ Team } (3,3,1)$):

$$\mathcal{O}_t = \langle \mathcal{M}_t,\ \mathcal{R}_t,\ \mathcal{G}_t,\ \Sigma_t,\ \Pi_t,\ \Gamma_t \rangle$$

decoupling active agent instances $\mathcal{M}_t$ from role contracts $\mathcal{R}_t$ and directed topology $\mathcal{G}_t = (\mathcal{R}_t, \mathcal{E}_t, \psi_t)$, versioned shared operational state $\Sigma_t$ (monotonic counter $v_t$), institution-owned executable collaboration protocols $\Pi_t$, and constitutional governance operator $\Gamma_t$:

1. **Two-Axis Autonomy–Assurance Plane `(A_0..A_4, R_0..R_4)` & Weakest-Link Attenuation (`§3.2`, `Proposition 1`)**:
   - Separates **Organizational Autonomy** ($A_0$ advisory $\to A_1$ single-task $\to A_2$ team workflow $\to A_3$ cross-workflow institution $\to A_4$ structural self-evolution of $\mathcal{R}_t, \mathcal{G}_t, \Pi_t$) from **Operational Assurance** ($R_0$ prototype $\to R_1$ versioned benchmark $\to R_2$ fault/permission sandbox $\to R_3$ monitored live deployment $\to R_4$ longitudinal resilience under drift, attacks, and turnover $\Delta M > 0$), anchored to operating context $\Omega = \langle A_i, R_j, \mathcal{W}, N, \rho, \tau, m_h, \Delta M \rangle$.
   - Across $L \ge 2$ serially dependent stages with conditional stage reliabilities $p_\ell$ ($p_{\min} = \min_\ell p_\ell$) and conditional schema-handoff fidelities $\eta_{\ell,\ell+1}$ (geometric mean $\bar{\eta}$), end-to-end completion $Q_{\mathrm{chain}}$ and $k$-trial all-pass reliability $R_k$ obey:
     $$Q_{\mathrm{chain}} = \Bigl(\prod_{\ell=1}^L p_\ell\Bigr)\Bigl(\prod_{\ell=1}^{L-1} \eta_{\ell,\ell+1}\Bigr) \le p_{\min}\cdot \bar{\eta}^{\,L-1} \le p_{\min}, \qquad R_k = (Q_{\mathrm{chain}})^k \le p_{\min}^k \cdot \bar{\eta}^{\,k(L-1)}$$
2. **Cost-Benefit Structural Self-Evolution Objective & Sparse-Channel Team Viability (`§3.3`, `§4.4.3`, `Proposition 2`)**:
   - Candidate edits $\Delta \mathcal{S}_t$ to $(\mathcal{R}_t, \mathcal{G}_t, \Pi_t)$ commit atomically (`Eq. 8`) **if and only if** $\Gamma_t(\Delta \mathcal{S}_t) = 1$ (enforcing permission non-escalation $\mathcal{E}_{\mathrm{allow}}(\Gamma_{t+1}) \subseteq \mathcal{E}_{\mathrm{allow}}(\Gamma_t)$, sandbox safety, and human sign-off whenever $\rho = \rho_{\mathrm{irrev}}$) **and** expected net payoff over **held-out tasks $\mathcal{P}_{\mathrm{next}}$ AND post-turnover replacement rosters $\mathcal{P}_{\mathrm{turn}}$** is strictly positive after subtracting incremental communication, verification, and human-review minutes $\Delta m_h$:
     $$\Delta J(\Delta\mathcal{S}_t) = \mathbb{E}_{\mathcal{D}\sim\mathcal{P}_{\mathrm{next}},\,\mathcal{M}'\sim\mathcal{P}_{\mathrm{turn}}}\bigl[U(\mathcal{S}_t \oplus \Delta\mathcal{S}_t; \mathcal{D}, \mathcal{M}') - U(\mathcal{S}_t; \mathcal{D}, \mathcal{M}')\bigr] - \Delta C_{\mathrm{comm}}(\Delta\mathcal{S}_t) - \Delta C_{\mathrm{ver}}(\Delta\mathcal{S}_t) - \kappa_{\mathrm{hum}}\Delta m_h(\Delta\mathcal{S}_t) > 0$$
   - Under bilateral synchronization density $\eta = |\overline{\mathcal{E}}_t| / \binom{N}{2} \in (0, 1]$ (`Eq. 6`), a discrete team of $N \ge 2$ roles beats a solo agent ($\Delta J(N, \eta) > 0$) iff $\eta < \eta_{\max}(N) = \frac{2U_{\max}(1 - e^{-\lambda(N-1)})}{\kappa_{\mathrm{comm}} N(N-1)}$, explaining why dense all-to-all meshes ($\eta = 1$) suffer quadratic collapse while sparse routing and compiled protocols ($\eta \ll 1$) shift optimal team size $N^\star(\eta)$ rightward ($\mathrm{d}N^\star / \mathrm{d}\eta < 0$).
3. **Four-Module Reference Runtime & Four-Stage Qualification (`§§4, 6`)**: Couples **Collective Cognition** (`3`-tier memory $\mathcal{M}_{i,t} / \Sigma_t / \Pi_t$ + side-effect-classified compensating recovery), **Environment Execution** (branch/container isolation across repos, MCP gateways, browsers, OS, and SaaS), **Organization Coordination** (dependency-matched topology selection `Eq. 7` + typed handoff packets $\mathcal{H}_{ij} = \langle \mathrm{id}, v_t, \phi_{\mathrm{pre}}, \phi_{\mathrm{post}} \rangle$), and **Safety Governance** (short-lived capability tokens, cognitive-executive separation, stateful sequence policies, Merkle logs), qualified across `4` hard-gated stages (`Stage 1` $k \ge 8$ fault-injected sandbox $\to$ `Stage 2` event-driven turnover $\Delta M > 0$ simulation $\to$ `Stage 3` $\rho_{\mathrm{read}}$ live shadow mode $\to$ `Stage 4` `30–90`-day $\rho_{\mathrm{rev}}$ live pilot) over non-compensatory $\mathbf{V}_{\mathrm{org}} = (C, I, T, Q, S, E, H)$.

---

## Key Findings From the `210`-System Meta-Analysis (`§§5–6`, `Tables 2–5, 8, 10–11`)

### 1. Paired Within-Study Structural Adaptation & Turnover-Transfer Gains (`Tables 3–4, 8`, `Figure 4`)

Across `1,250` retrieved records (`1,194` across `6` databases + `56` snowballed $\to 858$ deduplicated $\to 294$ dual-reviewed full texts at $p_o = 283/294 \approx 0.9626$, Cohen's $\kappa = 31{,}920/35{,}154 \approx 0.9080 \to N = 210$ included studies: `122` peer-reviewed, `82` arXiv technical reports, `6` NIST/MCP standards), **all current adaptive benchmarks remain at assurance tier `R_1`** (`(A_2..A_4, R_1)`), but strictly paired within-study ablations confirm four institutional mechanisms:

| Mechanism / System Study | Shared Evaluation Workload & Denominator (`Table 8`) | Static / Baseline | Adapted / Institutional | Paired Delta & Statistical Uncertainty (`Appendix B`) |
|:---|:---|:---:|:---:|:---|
| **Task-Matched Graph & Hub Placement (`OpenDGO` `[85]`)** | `6` domains, `9` graphs: `Sequential` (`Tree` peripheral vs. central expert; `ARG-Designer`) & `Parallel` (`Bridge` vs. `Community` vs. `GoAgent`) | Seq: `60.2%` periph. (`62.6%` fixed Tree); Par: `54.5%` bridge (`67.0%` fixed Comm.; `66.9%` Integ.) | Seq: **`67.7%`** central hub (`63.9%` `ARG-Designer`); Par: **`69.3%`** `GoAgent` | **`+7.5` pp** central coordinator placement on sequential chains; **`+14.8` pp** learned parallel graph over bridge placement |
| **Executable Orchestration Script Regeneration (`COS` `[56]`)** | `FrontierScience-Research` (`n = 60`, LLM-rubric) & `BrowseComp` (`n = 1,266`) | `31.66%` (`19/60`) & `87.28%` | **`53.33%` (`32/60`)** & **`89.65%`** | **`+21.67` pp** (`95%` Newcombe–Wilson CI **`[+3.98, +37.55]` pp**) on `FrontierScience`; `+2.37` pp (`[-0.12, +4.87]` pp n.s.) on `BrowseComp` |
| **Five-Contract Role Screening & Stagnation Restructuring (`SERO` `[44]`, `EAT` `[13]`)** | `SERO` unseen-task role selection (`n = 64`); `EAT` `FlashInfer` GPU kernels (`n = 47`) & `RoboDojo` | Fixed role pool; `1.00x` kernel baseline & `55.3` `RoboDojo` | **`65.6%` (`42/64`)** active reuse; **`1.20x` (`36/47 = 76.6%`)** & **`62.1`** | `SERO` `95%` Wilson CI `[53.41%, 76.07%]`; `EAT` `[62.78%, 86.40%]` (`3.01x–3.44x` on KDA prefill kernels) |
| **Runtime-Enforced Post-Turnover Protocols (`Relic` `[30, 43]`)** | Fresh-member replacement compliance, `360`-run software delivery, & `CooperBench` (`469` valid pairs + `47`-pair same-model match) | Turnover: **`25.4%`** (`0` rules) / **`34.6%`** (passive text rules); Delivery: `14.06%`; Solo `47`-pair: `55.3%` (`26/47`) | Turnover: **`41.2%`** (runtime-bound protocol); Delivery: **`19.76%`**; `CooperBench`: **`79.1%` (`371/469`)** (`59.6%` [`28/47`] matched) | **`+15.8` pp** over `0`-rule newcomers and **`+6.5` pp** (paired `95%` CI **`[+0.7, +15.6]` pp**) over passive text rules; `+5.70` pp `360`-run delivery (`47`-pair `+4.3` pp CI `[-15.20, +23.27]` is nominal) |
| **Codebase Archive & Stateful Call Policy (`DGM` `[195]`, `Sapien` `[136]`)** | `SWE-bench Verified` & `Polyglot` (`DGM`); `AgentDojo` hijack blocking (`Sapien`) | `20.0%` & `14.2%`; static allowlist | **`50.0%`** & **`30.7%`**; **`93%–95%`** hijack block | `+30.0` pp & `+16.5` pp archive evolution; stateful call-sequence gating |

### 2. Enterprise Complexity & Longitudinal Multi-Horizon Cliffs (`Tables 2, 5, 8`, `Figures 4c, 5c`)

- **Severe degradation from single-shot tasks to multi-turn / multi-year operations (`(A_1, R_1)` ceiling)**:
  - **Enterprise SQL (`Spider 1.0 -> 2.0` `[76]`)**: Drops **`-69.9` pp** from `91.2%` single-query SQL to **`21.3%` (`135/632 = 21.36%`, CI `[18.34%, 24.72%]`)** across multi-dialect codebase workflows.
  - **Enterprise CRM & Workplace Suites**: `CRMArena-Pro` `[62]` (`25` objects) drops **`-23.0` pp** from `58.0%` single-turn (`< 65.0%` `CRMArena`) to **`35.0%` multi-turn**; `TheAgentCompany` `[170]` completes **`30.0%` (`53/175 = 30.29%`, CI `[23.97%, 37.46%]`)**; `PaperBench` `[128]` (`20` ICML papers) averages **`21.0%`**; `Finch` `[27]` (`172` workflows / `384` tasks, `16.8 min` mean) passes **`38.4%` (`66/172 = 38.37%`)**; `BigFinanceBench` `[141]` (`928` tasks, `36,241` points) reaches **`58.8%`**; and `METR` `[73]` places `o3`'s `50%` autonomous software duration horizon near **`~110 min`**.
  - **Multi-trial consistency & `11`-year firm survival**: `\tau-bench` `[181]` (`115` retail tasks) drops from $\mathrm{pass}^1 < 50.0\%$ to **$\mathrm{pass}^8 < 25.0\%$**, and `EnterpriseArena` `[48]` **`132`-month (`11`-year) strategic survival across `11` models reaches only `16.0%`**. Furthermore, across `12` benchmark families mapped onto $\mathbf{V}_{\mathrm{org}}$ (`Table 5`), **`0 / 12` evaluate all `7` dimensions simultaneously** (and `9 / 12` omit human-oversight tractability $H$ entirely).

---

## HTML-vs-PDF & Manuscript Audit Notes

Cross-checking `100%` of LaTeXML HTML (`3,499` lines) against the `46`-page compiled PDF (`2,503` lines) surfaced three manuscript differences:
1. **Four Bibliography Index Swaps Between HTML and PDF (`[25]/[26]`, `[91]–[93]`, `[110]/[111]`, `[181]–[183]`)**: Because LaTeXML HTML re-sorted same-author entries differently from the PDF's compiled `.bbl` list, four citation groups swap numbers between HTML and PDF: `[25]`/`[26]` (`SWE-bench Pro` vs. `Mind2Web`), `[91]`/`[92]`/`[93]` (`TTE` vs. `FinToolBench` vs. `PathoTune`), `[110]`/`[111]` (`BFCL` vs. `Gorilla`), and `[181]`/`[182]`/`[183]` (`\tau-bench` is `[181]` in HTML vs. `[183]` in PDF, shifting `Tree of Thoughts` and `ReAct`). Always cite studies by name and arXiv/venue ID rather than bracket index.
2. **Exact Rational Counts vs. Rounded Headline Percentages**: `Appendix B` (`HTML lines 599–607` / `PDF pp. 23–25`) transparently supplies exact numerators behind main-text rounded summaries: `COS FrontierScience` `19/60 = 31.67%` (reported as `31.66%` in `Table 3`), `SERO` `42/64 = 65.62%` (`65.6%`), `Relic` turnover `+6.5` pp paired difference (`41.2%` vs. `34.6%`, `0.1` pp rounding offset), `TheAgentCompany` `53/175 = 30.29%` (`30.0%`), `Spider 2.0` `135/632 = 21.36%` (`21.3%`), and `Finch` `66/172 = 38.37%` (`38.4%`).
3. **LaTeXML Unexpanded Title Macros & Missing Figure Cross-Ref Word**: `HTML lines 36–46` leave `\authornote`, `\paperurl...`, and `\teaserbox` literal and `HTML line 98` renders `Organizational AGI (1)` (`(Figure 1)` on `PDF p. 3`), while PDF vector figures (`Figures 1–5`, `pp. 1, 6, 10, 17–18`) supply exact visual callouts (`Q_chain = 0.95, 0.86, 0.78` in `Fig. 4c`; signed deltas `-69.9` to `+30.0` pp in `Fig. 5c`).

---

## Relevance to Praxis

- **Institutional Persistence & Cost-Benefit Reorganization Rule (`multi-agent-coordination.md`)**: Grounds multi-agent reorganization in an explicit net-payoff gate over **both unseen tasks and post-turnover replacement rosters** ($\Delta J > 0$ after communication, verification, and human-review costs), mandates compiling recurring handoff failures into **runtime-enforced protocols** (`41.2%` vs. `34.6%` passive text rules and `25.4%` zero-rule newcomers), and requires `pass^8` / multi-turn qualification rather than single-run `R_1` accuracy before granting live irreversible tool authority ($\rho_{\mathrm{irrev}}$).

---

## Cross-References

- **Rules**:
  - [`multi-agent-coordination.md`](../rules/multi-agent-coordination.md) — `"DON'T: Default to a fixed multi-agent topology"`, `"DO: Anchor communication to persistent ledgers, not ephemeral agents"`, `"DO: Measure coordinator span limits on 8-to-32-agent pilots and decentralize via neighbor-scoped stigmergy and queue-threshold fallback"`, `"DO: Decompose agent handoffs into tiered precommit and post-output verification obligations while seeding mandatory platform safety constraints"`, and `"DO: Reconstruct inherited project state via deterministic requirement-event replay and verify physical artifact diffs on takeover"`
  - [`recursive-improvement.md`](../rules/recursive-improvement.md) — `"DO: Pass every self-modification through one acceptance gate"` and `"DON'T: Rely on global brevity directives or unamortized evolution for episode token efficiency"`
  - [`agent-sandbox-safety.md`](../rules/agent-sandbox-safety.md) — `"DO: Compose untrusted authority-transition proofs with deterministic eight-conjunct verifiers, transactional capability consumption, and sink-checked execution leases"`
- **Spec Templates**:
  - [`adk-multi-agent-a2a.spec.md`](../specs/adk-multi-agent-a2a.spec.md) — Role-vs-member decoupling ($\psi_t: \mathcal{R}_t \to 2^{\mathcal{M}_t}$), versioned handoff packets $\mathcal{H}_{ij}$, and cross-turnover protocol banks $\Pi_t$
  - [`self-improving-agent.spec.md`](../specs/self-improving-agent.spec.md) — Permission-non-escalating structural self-evolution gate $\Gamma_t(\Delta\mathcal{S}_t)$ and `4`-stage sandbox-to-pilot qualification
- **Related Skills**:
  - [`obligation-tiered-handoff-verification`](../skills/obligation-tiered-handoff-verification/SKILL.md) — Precommit and postoutput typed handoff contracts (`FormalClaw`, `arXiv:2612.00411`)
  - [`history-grounded-project-takeover`](../skills/history-grounded-project-takeover/SKILL.md) — Deterministic state reconstruction across agent/session handoffs (`arXiv:2611.07307`)
  - [`call-scoped-delegation-state-handoff`](../skills/call-scoped-delegation-state-handoff/SKILL.md) — Scoped executor views and shared transactional reservations (`arXiv:2612.18401`)
  - [`observational-equivalence-multi-agent-forensic-reporting`](../skills/observational-equivalence-multi-agent-forensic-reporting/SKILL.md) — Separating executor, initiator, and responsible-party propositions in institutional audit logs (`arXiv:2612.35142`)
- **Research Briefs**:
  - [`natureswarm-span-of-control-and-local-stigmergy-scaling.md`](natureswarm-span-of-control-and-local-stigmergy-scaling.md) — Empirical coordinator span-of-control thresholds $N^*$ up to `1,024` agents (`arXiv:2612.06455`)
  - [`frontier-autolab-org-simulation-pitfalls.md`](frontier-autolab-org-simulation-pitfalls.md) — Hindsight leakage and critic calibration pitfalls in simulated agent organizations

## Sources

- Yang, C., Wang, Y., Liu, K., Wan, H., Liu, X., Lu, Y., Pan, T., Zhang, J., Xu, X., Sun, X., Tang, X., & Lu, J. (2026). *Organizational AGI: From Autonomous Agents to Self-Evolving Organizations*. `arXiv:2612.31967` (`src:2612-31967`). Companion repository: `https://github.com/NoetixAI/awesome-org-agi`.
