---
name: token-pincher
description: Schedule an automated sprint during the final 6 hours before weekly quota reset to burn leftover tokens on one chosen task, then hard-halt before reset so fresh weekly quota stays untouched. Use when the user invokes token-pincher or asks to burn, deplete, or schedule leftover weekly tokens in Claude Code, Codex, or Antigravity.
---

# Token Pincher

Turn unused weekly coding-agent quota into productive work during the final 6 hours before reset, then **halt** before reset takes effect so zero tokens spill into the new week.

## 1. Ask Once

Before scheduling anything, ask **one single compact message** covering only what is missing (skip anything the user already stated; auto-detect and state their local timezone so they only confirm):

1. **Reset time:** What day and time does your weekly quota reset (and one-time or every week)?
2. **Burn target:** What exact task, repo/folder, and guardrails should I spend the final 6 hours on?

Wait for the user's reply. Never ask multi-round follow-ups unless a guardrail is genuinely ambiguous.

*Done when:* reset timestamp (with IANA timezone, e.g., `America/Toronto`), recurrence (`one-shot` or `weekly`), burn task, working path, and guardrails are confirmed.

## 2. Compute the Exact Window

- `start_time = reset_time - 6 hours`
- `hard_stop = reset_time - 5 minutes` (5-minute buffer guarantees in-flight turns finish before reset)

If the user is already inside the final 6 hours, confirm and start immediately (if `weekly`, also schedule next week's recurring run).

*Done when:* exact `start_time`, `hard_stop`, and IANA timezone are computed.

## 3. Schedule Natively for the Active Agent

Use whichever scheduler belongs to the running agent:

- **Antigravity:** Call the built-in `schedule` tool with `CronExpression` for `start_time` (local wall-clock minute/hour/day-of-month/month for one-shot, or day-of-week for weekly), `ExactTiming: true`, `IsDaemon: true`, and `MaxIterations: 1` for one-shot (omit for weekly). Cancel via `manage_task`.
- **Claude Code:** Use native scheduled tasks (`/schedule` or `CronCreate`) if available; otherwise register one OS scheduler job (`schtasks` on Windows, `launchd` on macOS, `crontab` on Linux) that launches `claude -p "<burn prompt>"` in the target directory at `start_time` with an OS timeout killing the process at `hard_stop`.
- **Codex:** Use native Codex Automations if available; otherwise register one OS scheduler job (`schtasks` / `launchd` / `crontab`) that launches `codex exec "<burn prompt>"` in the target directory at `start_time` with an OS timeout killing the process at `hard_stop`.

Always include the exact cancel command or task ID when confirming the schedule.

*Done when:* one verified schedule exists for `start_time` and the user has its exact start time, hard-stop time, and cancel command.

## 4. Embed the Hard-Halt Contract in Every Scheduled Prompt

Every scheduled burn prompt must explicitly enforce all four rules:

1. **Check wall-clock time before every mini-batch** in the user's IANA timezone.
2. **Persist incrementally** after each small unit of work (files, branch commits, DB writes) so hitting 100% quota mid-run loses zero work.
3. **HARD HALT at `hard_stop` (`reset_time - 5 min`):** begin final wrap-up at `hard_stop`, write a concise summary of completed work, and stop cleanly before `reset_time` so fresh weekly quota is untouched.
4. **Stay strictly within guardrails:** never push to `main`, send external emails/messages, or run destructive commands unless explicitly authorized by the user.

*Done when:* the scheduled prompt contains the exact `hard_stop` timestamp, timezone, incremental persistence rule, and user guardrails.
