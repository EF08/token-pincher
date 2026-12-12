---
name: token-pincher
description: Auto-detect weekly quota reset time in Claude Code, Codex, or Antigravity, automatically re-anchor if the reset date changes, ask once what to burn leftover tokens on during the final 6 hours, schedule the sprint natively, and hard-halt before reset so fresh weekly quota stays untouched. Use when the user invokes token-pincher or asks to burn, deplete, or schedule leftover weekly tokens.
---

# Token Pincher

Auto-detect when your weekly coding-agent quota resets, automatically adapt if the reset date shifts, burn leftover tokens productively during the final 6 hours, and **hard-halt** before reset takes effect so zero tokens spill into the new week.

## 1. Auto-Detect Weekly Reset & Remaining Quota (Do Not Ask)

Before asking the user anything, detect their local IANA timezone (e.g., `America/Toronto`) and read their active agent's live **future** weekly `reset_time` (`> now`) plus remaining quota:

- **Antigravity:** Run `agy usage --json`. Read `command.data.groups[].buckets[]` where `window == "weekly"` for the active model group (or the weekly bucket with a non-empty future `reset_time`) for `reset_time` and `remaining_fraction`.
- **Codex:** Scan recent `*.jsonl` files under `~/.codex/sessions/` (newest first, opening with shared read on Windows) for the latest `token_count` event with a non-null, future `payload.rate_limits.secondary.resets_at` (Unix epoch seconds, `window_minutes == 10080`) and `used_percent`.
- **Claude Code:** Read `~/.claude.json` -> `cachedUsageUtilization.utilization.seven_day.resets_at` (ISO-8601) and `utilization`. If missing or stale (`<= now`), check any active `statusLine` JSON cache or ask the user to run `/usage` once so Claude Code refreshes the cache.

**Fallback:** Only ask the user for their reset day/time if auto-detection fails or only finds a past timestamp.

*Done when:* a verified future `reset_time` (in the user's local IANA timezone) and remaining % are known, or fallback is triggered.

## 2. Compute Window, Sync Existing Schedules & Ask Once

Compute:
- `start_time = reset_time - 6 hours`
- `hard_stop = reset_time - 5 minutes` (5-minute buffer ensures in-flight turns finish before reset)

If an existing `token-pincher` schedule is already active and `reset_time` has changed, update/replace it in place (cancel the stale schedule so there are never duplicates) and report the new window.

If already inside the final 6 hours, set `start_time = now` (confirm before launching immediately; if `weekly`, also keep recurring tracking active).

Send **one compact message** showing the auto-detected reset time, remaining quota, and sprint window (`start_time` -> `hard_stop`), then ask **only what is missing** (skip if already provided):

> What exact task, repo/folder, guardrails, and cadence (one-time or weekly) should I burn these leftover tokens on?

Wait for the user's reply. Never ask multi-round follow-ups unless a guardrail is genuinely ambiguous.

*Done when:* burn task, working path, guardrails, and cadence (`one-shot` or `weekly`) are confirmed.

## 3. Schedule Natively & Handle Reset-Date Drift

Use whichever scheduler belongs to the running agent:

- **Antigravity:** Call the built-in `schedule` tool (`ExactTiming: true`, `IsDaemon: true`; cancel via `manage_task`). Schedule a one-shot run at `start_time` (`MaxIterations: 1`). If `weekly`, also schedule a lightweight daily sync cron (or re-schedule next cycle on wrap-up) that runs Step 1 and re-anchors the one-shot sprint whenever `reset_time` shifts earlier or later.
- **Claude Code:** Use native scheduled tasks (`/schedule` or `CronCreate`) if available; otherwise register an OS scheduler job (`schtasks` on Windows, `launchd` on macOS, `crontab` on Linux) launching `claude -p "<burn prompt>"` in the target directory at `start_time` with an OS timeout killing the process at `hard_stop`. If `weekly`, include a lightweight local pre-check that reads `~/.claude.json` and skips or re-anchors the job whenever `seven_day.resets_at` changes.
- **Codex:** Use native Codex Automations if available; otherwise register an OS scheduler job (`schtasks` / `launchd` / `crontab`) launching `codex exec "<burn prompt>"` in the target directory at `start_time` with an OS timeout killing the process at `hard_stop`. If `weekly`, include a lightweight local pre-check that reads `~/.codex/sessions/` and skips or re-anchors the job whenever `secondary.resets_at` changes.

Always include the exact cancel command or task ID when confirming the schedule.

*Done when:* one verified schedule exists for `start_time` (with drift re-anchoring if `weekly`) and the user has its exact start time, hard-stop time, and cancel command.

## 4. Embed the Drift Guard & Hard-Halt Contract in Every Scheduled Prompt

Every scheduled burn prompt must explicitly enforce all five rules:

1. **Drift Guard (before burning anything):** Re-run Step 1 live to read the current `reset_time`. If `reset_time - now > 6 hours 15 min` (reset moved later or already rolled into a fresh week), **do not burn**: reschedule/update the job to the new `reset_time - 6 hours` and stop immediately. Otherwise, recompute `hard_stop = live reset_time - 5 minutes` dynamically.
2. **Check wall-clock time before every mini-batch** in the user's IANA timezone.
3. **Persist incrementally** after each small unit of work (files, branch commits, DB writes) so hitting 100% quota mid-run loses zero work.
4. **HARD HALT at live `hard_stop` (`reset_time - 5 min`):** begin final wrap-up at `hard_stop`, write a concise summary of completed work, and stop cleanly before `reset_time` so fresh weekly quota is untouched.
5. **Stay strictly within guardrails:** never push to `main`, send external emails/messages, or run destructive commands unless explicitly authorized by the user.

*Done when:* the scheduled prompt contains the live Drift Guard, exact `hard_stop` timestamp, IANA timezone, incremental persistence rule, and user guardrails.
