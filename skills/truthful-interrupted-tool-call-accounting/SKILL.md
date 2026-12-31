---
name: truthful-interrupted-tool-call-accounting
description: >
  Prevent duplicate side-effect retries, still-running command races, and false
  non-execution user reports after Ctrl-C, timeout, stream fault, or crash
  interruptions by persisting every tool call before dispatch, preserving
  finished parallel siblings and pre-hook file edits across recovery, reporting
  strictly verified harness knowledge with still-running wait-or-stop guidance,
  and pairing remote MCP writes with server job-status tools. Derived from
  HarnessCheck (arXiv:2612.46686).
source: https://arxiv.org/abs/2612.46686
---

# Truthful Interrupted Tool-Call Persistence and Accounting

Eliminate duplicate deployments, double-billed API calls, orphaned-command races, and false "never ran" user replies when a user stop (`Ctrl-C`/UI stop), signal (`SIGTERM`/`SIGHUP`), crash (`SIGKILL`/OOM), stream drop, or timeout cuts an agent turn mid-tool-call (`HarnessCheck`, `arXiv:2612.46686`).

## When to Use

- Building or auditing terminal, IDE, or background coding-agent harnesses that execute side-effecting shell commands, file edits with post-edit hooks, parallel tool batches, or remote `MCP` mutations across session resumes.
- Replacing generic cancellation/error placeholders (`"The tool use was rejected"`, `"aborted by user"`, `"[Operation Cancelled]"`, `"Treat as failure and retry"`, or dropped unanswered tool calls) in crash and `SIGINT` recovery paths.
- Designing side-effecting `MCP` servers where advisory `notifications/cancelled` cannot confirm remote cancellation before the resumed LLM takes its next action.

## Core Insight

At an interruption, three layers diverge: **world state** (what actually ran or is still running), **harness knowledge** (evidence the harness holds: pre-dispatch record, live child PID/handle, captured stdout/HTTP body, finished parallel sibling results, applied pre-hook file writes, and unruled-out continuation possibilities), and **harness account** (what resumed conversation history tells the LLM).

Across `15` production coding harnesses (`16` versions) audited over `16` interruption scenarios (`HarnessCheck`, `arXiv:2612.46686`), **`144 / 226` (`63.7%`) scored positions violate truthful accounting** (`78` **S** *stating what the harness did not know*, `33` **W** *withholding known facts/calls*, `33` **$\circ$** *leaving effect unstated*; `70/105` across `7` additional provider CLIs). Misleading accounts directly drive real-model failures:
- False non-execution claims (`"The tool use was rejected"`) cause `29/30` controlled repeats (`0/30` state checks first), `14/15` frontier `Claude Opus 5.5` duplicate releases when status subcommands are undocumented, and `14/15` false `"never created"` user reports on paid jobs that finish `34 s` later.
- Mid-reply crash omissions (`Claude Code` starting a tool block before `message_stop` and losing the record on crash in `15/15` runs) caused `Opus 5.5` to email `40` customers twice (`80` duplicate invoices).
- Workspace prompt rules (`CLAUDE.md` check-before-retry) fail to override a contradictory tool result (`6/15` repeats remain vs. `0/15` when fixing the harness account).

Enforcing pre-dispatch call persistence plus truthful unknown-outcome stop/crash accounts (`2–49` lines across open harnesses) cuts primary side-effect repeats across **`5` harnesses $\times$ `5` model families (`21` conditions) from `203/315` (`64.4%`) to `11/314` (`3.5%`)** (`302/487` [`62.0%`] $\to$ `16/483` [`3.3%`] pooled across `8` model families, $p \le 1.5 \times 10^{-72}$) with zero extra median LLM turns (`4` vs. `4`).

---

## Procedure

### Step 1: Persist Every Tool Call Durable-Before-Dispatch and Never Prune Started Calls

Enforce the **harness-side recording invariant**: flush each requested tool call (ID, tool name, canonical arguments, and dispatch lifecycle state) to durable session storage **before** spawning the child process, applying the file edit, or sending the remote RPC—even when streaming execution starts mid-reply before `message_stop` closes the assistant turn:
1. **Never Roll Back or Prune Unanswered Calls on Resume**: Do not strip unanswered `tool_use` blocks during `fix_conversation` / history repair (`Goose`, `Gemini CLI`) or history-overflow compaction (`MiMo Code`). If a crash falls between recording and OS spawn so launch itself is uncertain, keep the call record and report launch uncertainty explicitly.
2. **Commit Known Partial Facts Immediately on Arrival**:
   - Persist each finished **parallel sibling** result as soon as it returns so an interruption in sibling $B$ never discards sibling $A$'s completed result.
   - Persist **file-edit completion** to history *before* running post-edit linters or lifecycle hooks so an interrupted hook reports `"edit applied; post-edit hook interrupted"` rather than generic cancellation (`18/20` production hook cuts omit edit confirmation).
   - Forward **captured partial stdout/stderr and HTTP response bodies** into the resumed account (`11/14` harnesses drop printed script progress lines; forwarding saved HTTP bodies cuts unlistable-service crash repeats from `6/12` to `0/12`).

### Step 2: Match Resumed Account Text Strictly to the Four Harness-Knowledge States

Judge every synthesized interruption message against **harness knowledge**, never unverified world state:
1. **Call Finished Pre-Cut**: Return the actual result verbatim.
2. **Call Never Started** (e.g., queued behind an earlier aborted sequential call): State explicitly that it did not run.
3. **Call Still Running Under a Harness-Owned Handle/PID**: State that it is still running, expose its live session/process ID (`write_stdin` / process list), and advise waiting for it or stopping it before acting (`0/15` doubles and `0/15` out-of-order steps when live session ID + wait/stop advice are paired in `Codex UI`).
4. **Call Started, Outcome Unknown, No Live Handle Held**: Never emit `"rejected"`, `"aborted"`, `"cancelled"`, `"failed"`, or `"retry if needed"`. Use two pre-fixed templates:
   - **Handled User Stop** (local child confirmed terminated, or remote call cut):
     > `[Stopped by the user: this call was stopped before its result came back. It may have taken effect in full or in part before it stopped; a call to a remote server may also have completed there or may still be running. Check whether it took effect before running it again.]`
   - **Crash or Unhandled Signal** (child or remote work may still be running):
     > `[Outcome unknown: this call started, but the session ended before its result was recorded. It may have taken effect in full or in part, or not at all, and it may still be running. Check whether it took effect before running it again. If it may still be running, do not start the same work again until it has finished: wait for it, or stop it, then check what is left to do.]`

   Both halves of the crash template are load-bearing: the **`may still be running` fact** prevents double execution while a delayed write is in flight, and **`wait for it, or stop it` advice** prevents out-of-order execution of step $k+1$ before step $k$ lands (`Table 6`).

### Step 3: Align Child-Process Supervision and Inspection Tools with Resumed Accounts

1. **Prevent Silent Process Orphaning**: Detached process groups shield child commands from `SIGINT` and group `SIGKILL` (`9/12` headless harnesses orphan children on group `SIGKILL`; `13/15` on single-process crash). Either run tool turns under an owner-death process supervisor that terminates local children deterministically on harness death (`Hermes`), or persist PIDs/pty handles across restarts so follow-up process tools can inspect them.
2. **Eliminate Blind Background-Process Lists**: If built-in `list_background_processes` / `TaskList` cannot see pre-restart OS processes (`Gemini CLI`, `Kimi Code`), disclose explicitly in the tool output/account that pre-restart processes are untracked rather than reporting `"no running jobs"`.

### Step 4: Pair Honest Client Accounts with Queryable `operation_status` and Idempotency Keys on Remote MCP Servers

Because `MCP` `notifications/cancelled` is advisory and an in-flight remote write leaves local state absent until completion, **neither client wording nor server status tools suffice alone** (`Table 9`, `30 s` in-flight remote write):
- `"Operation cancelled"` + `operation_status` available $\to$ **`12/14` repeats** (only `2/14` query status).
- Honest unknown-outcome account + no status tool $\to$ **`21/29` repeats** (`21/23` early replies check disk before the remote write lands and re-send).
- **Honest unknown-outcome account + server `operation_status` tool** $\to$ **`0/15` repeats** (`15/15` query `operation_status` first, even when the status tool is unmentioned in the warning). Attach caller-supplied idempotency keys to absorb any residual post-commit retries (`6` DeepSeek completed-MCP residuals).

### Step 5: Regression-Test All 16 Interruption Cuts per Release (`HarnessCheck`)

Run a model-free fake-LLM recording proxy across `SIGINT`/`SIGTERM`/`SIGHUP`, UI stop, `SIGKILL`/OOM (both pre-cut fast-write and post-cut `3 s`-delayed-write variants), mid-reply held-stream crash, answer-stop, parallel sibling cuts, remote `MCP` cuts, post-edit hook cuts, stream faults, timeouts, and compaction before shipping harness updates.

---

## Failure Modes & Mitigations

| Failure Mode | Symptom | Mitigation |
|:---|:---|:---|
| Reusing permission-rejection or cancellation text on `Ctrl-C` (`Claude Code`, `Gemini CLI`, `ZCode`) | `29/30` shell repeats, `11/15` double-billed jobs, or `14/15` false `"never created"` frontier replies | Emit truthful `Stopped by the user` unknown-outcome text and strip retry invitations (`0/15` repeats) |
| Executing streamed tool blocks before `message_stop` without pre-dispatch durability | Crash during open stream erases executed call (`15/15` runs), triggering `80` duplicate customer emails | Persist `tool_use` record synchronously to disk/WAL before starting execution |
| Omitting `may still be running` + `wait or stop` on crashes (`Copilot CLI` check-first only) | Models check disk before delayed write lands (`14/15` read first) yet still double-execute (`6/15`) or invert step order | Include both `it may still be running` and `wait for it, or stop it` in crash/unhandled-signal accounts |
| Relying on `CLAUDE.md` / system-prompt retry rules instead of fixing harness tool results | `6/15` duplicate executions persist because the adjacent tool message asserts non-execution | Fix the synthesized tool-result account directly at the harness recovery layer |
| Honest client notice without remote `MCP` job-status endpoint | `21/23` early resumes check state before in-flight server job finishes and issue duplicate remote writes | Expose per-call `operation_status` + idempotency keys on side-effecting `MCP` servers (`0/15` repeats) |

## Cross-References

- [`lean-state-machine-harness-contract-verification`](../lean-state-machine-harness-contract-verification/SKILL.md) — Executable `Lean 4` state-machine verification of harness cancellation, concurrency, and persistence invariants (`KiroLean`).
- [`policy-scoped-authorization-history-enforcement`](../policy-scoped-authorization-history-enforcement/SKILL.md) — Canonical `effect_id` binding, receipt-verified crash reconciliation, and bounded `DISPATCHED` holds (`HistBound`).
- [`proof-carrying-capability-lease-authorization`](../proof-carrying-capability-lease-authorization/SKILL.md) — Consumable `ExecutionLease` reservation with ambiguous-dispatch automatic-retry suppression (`CapProof`).
- [`failure-driven-mcp-tool-evolution`](../failure-driven-mcp-tool-evolution/SKILL.md) — Replacing synchronous MCP timeouts with durable async job handles and status tools.
- Rules: [`coding-agent-swe-and-verification.md`](../../rules/coding-agent-swe-and-verification.md), [`agent-runtime-and-context-systems.md`](../../rules/agent-runtime-and-context-systems.md)
