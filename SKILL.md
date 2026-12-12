---
name: token-pincher
description: Auto-detect weekly quota reset time in Claude Code, Codex, or Antigravity, explain cloud vs. local tradeoffs in plain English, automatically re-anchor if the reset date changes, ask once what to burn leftover tokens on during the final 6 hours, schedule natively (cloud or local), and hard-halt before reset so fresh weekly quota stays untouched. Use when the user invokes token-pincher or asks to burn, deplete, or schedule leftover weekly tokens.
---

# Token Pincher

Auto-detect when your weekly coding-agent quota resets, choose cloud or local execution cleanly, adapt if the reset date shifts, burn leftover tokens productively during the final 6 hours, and **hard-halt** before reset takes effect so zero tokens spill into the new week.

## 1. Auto-Detect Weekly Reset & Remaining Quota (Do Not Ask)

Before asking the user anything, detect their local IANA timezone (e.g., `America/Toronto`) and read their active agent's live **future** weekly `reset_time` (`> now`) plus remaining quota:

- **Antigravity:** Run `agy usage --json`. Read `command.data.groups[].buckets[]` where `window == "weekly"` for the active model group (or the weekly bucket with a non-empty future `reset_time`) for `reset_time` and `remaining_fraction`.
- **Codex:** Scan recent `*.jsonl` files under `~/.codex/sessions/` (newest first, opening with shared read on Windows) for the latest `token_count` event with a non-null, future `payload.rate_limits.secondary.resets_at` (Unix epoch seconds, `window_minutes == 10080`) and `used_percent`.
- **Claude Code:** Read `~/.claude.json` -> `cachedUsageUtilization.utilization.seven_day.resets_at` (ISO-8601) and `utilization`. If missing or stale (`<= now`), check any active `statusLine` JSON cache or ask the user to run `/usage` once so Claude Code refreshes the cache.

**Fallback (including pure cloud-only sessions):** Only ask the user for their reset day/time if local telemetry is unavailable or only contains a past timestamp.

*Done when:* a verified future `reset_time` (in the user's local IANA timezone and UTC) and remaining % are known, or fallback is triggered.

## 2. Compute Window, Sync Existing Schedules & Ask Once

Compute:
- `start_time = reset_time - 6 hours`
- `hard_stop = reset_time - 5 minutes` (5-minute buffer ensures in-flight turns finish before reset)

If an existing `token-pincher` schedule is already active and `reset_time` has changed, update/replace it in place (cancel the stale schedule so there are never duplicates) and report the new window.

If already inside the final 6 hours, set `start_time = now` (confirm before launching immediately; if `weekly`, also keep recurring tracking active).

Send **one compact message** that opens with a crisp 1-2 sentence plain-English intro explaining what Token Pincher does (it schedules an automated sprint during the last 6 hours before your weekly quota resets to put leftover tokens to work, saves progress incrementally so hitting 100% loses nothing, and hard-stops 5 minutes before reset so fresh weekly quota stays untouched; nothing is scheduled until you reply). Then show the auto-detected reset time, remaining quota, and sprint window (`start_time` -> `hard_stop`), and ask **only what is missing** (skip anything already provided):

1. **Burn target:** What exact task, repo/folder, guardrails, and cadence (`one-time` or `weekly`) should I spend these leftover tokens on?
2. **Where to run (always explain this tradeoff in clear, plain English):**
   - **On Claude Code or Codex:** offer **Cloud vs. Local** simply:
     - **Cloud** (Claude Cloud `/schedule` or Codex Cloud Automations): runs even with your laptop closed or off and commits to a GitHub branch/PR, **but** only sees pushed GitHub repos (no local uncommitted files, local DBs, or local MCPs) and cannot detect weekly reset-date drift on its own while your computer stays offline.
     - **Local** (Desktop scheduler or OS cron): accesses your local files, DBs, MCPs, and live reset-drift detection, **but** your computer needs to stay awake during the 6-hour window.
   - **On Antigravity:** state briefly in plain English that Antigravity runs **locally** (full access to local files, MCPs, and live reset-drift checks, **but** your computer or always-on host must stay awake during the 6-hour window).

Wait for the user's reply. Never ask multi-round follow-ups unless a guardrail is genuinely ambiguous.

*Done when:* burn task, working path/repo, guardrails, cadence (`one-shot` or `weekly`), and target (`cloud` or `local`) are confirmed.

## 3. Schedule Natively (Cloud or Local) & Handle Reset-Date Drift

Use whichever scheduler matches the running agent and chosen target:

- **Antigravity (Local):** Call the built-in `schedule` tool (`ExactTiming: true`, `IsDaemon: true`; cancel via `manage_task`). Schedule a one-shot run at `start_time` (`MaxIterations: 1`). If `weekly`, also schedule a lightweight daily sync cron (or re-anchor on wrap-up) that runs Step 1 and updates the one-shot sprint whenever `reset_time` shifts earlier or later.
- **Claude Code:**
  - **Cloud:** Use Claude Code Cloud `/schedule` (Remote Routine) targeting the GitHub repo/branch with the UTC `hard_stop` baked into the prompt (if `weekly`, note that re-running `token-pincher` locally or an optional 0-token local check keeps the cloud schedule synced if the reset date drifts).
  - **Local:** Use local `/schedule` / Desktop scheduled tasks / `CronCreate` if available; otherwise register an OS scheduler job (`launchd` on macOS, `schtasks` on Windows, `crontab` on Linux) launching `claude -p "<burn prompt>"` in the target directory at `start_time` with an OS timeout killing the process at `hard_stop` (plus a local `~/.claude.json` pre-check if `weekly`).
- **Codex:**
  - **Cloud:** Use Codex Cloud Automations targeting the GitHub repo/branch with the UTC `hard_stop` baked into the prompt (if `weekly`, note that re-running locally or an optional 0-token local check keeps it synced if the reset date drifts).
  - **Local:** Use local Codex Automations if available; otherwise register an OS scheduler job (`launchd` / `schtasks` / `crontab`) launching `codex exec "<burn prompt>"` in the target directory at `start_time` with an OS timeout killing the process at `hard_stop` (plus a local `~/.codex/sessions/` pre-check if `weekly`).

Always include the exact cancel command or task ID, plus the branch/PR target (for Cloud) or stay-awake reminder (for Local), when confirming the schedule.

*Done when:* one verified cloud or local schedule exists for `start_time` and the user has its exact start time, hard-stop time, target environment, and cancel command.

## 4. Embed the Hybrid Drift Guard & Hard-Halt Contract in Every Scheduled Prompt

Every scheduled burn prompt must explicitly enforce all six rules:

1. **Hybrid Drift Guard (before burning anything):** Try Step 1 live auto-detection. If local quota telemetry is available and `reset_time - now > 6 hours 15 min` (reset moved later or already rolled into a fresh week), **do not burn**: reschedule/update the job to the new `reset_time - 6 hours` and stop immediately; if shifted inside the window, recompute `hard_stop = live reset_time - 5 minutes`. If running inside a Cloud VM without local quota telemetry, skip rescheduling and strictly enforce the baked-in UTC `hard_stop`.
2. **Check wall-clock time before every mini-batch** (in the user's IANA timezone and UTC).
3. **Fan out in parallel to maximize throughput:** When the task splits cleanly into independent chunks (separate modules, test suites, research cohorts, bug sweeps, or review angles) and meaningful weekly quota remains, run parallel subagents/teams natively (`Agent` / Agent Teams in Claude Code, parallel subagents in Codex, parallel `invoke_subagent` or `run_workflow` in Antigravity) with non-overlapping file ownership or isolated worktrees so you complete as much real work as possible before the cutoff. Keep parallelism purposeful (no duplicate or junk work) and stop spawning new workers 15 minutes before `hard_stop` so every in-flight subagent finishes and merges cleanly before `reset_time`.
4. **Persist incrementally** after each small unit of work (local files, commits, DB writes on Local; branch commits/PR updates on Cloud) so hitting 100% quota mid-run loses zero work.
5. **HARD HALT at `hard_stop` (`reset_time - 5 min`):** begin final wrap-up at `hard_stop`, ensure all child agents have stopped, write a concise summary of completed work, and stop cleanly before `reset_time` so fresh weekly quota is untouched.
6. **Stay strictly within guardrails:** never push directly to `main`, send external emails/messages, or run destructive commands unless explicitly authorized by the user.

*Done when:* the scheduled prompt contains the Hybrid Drift Guard, parallel fan-out & drain rule, exact UTC + IANA `hard_stop` timestamp, incremental persistence rule, and user guardrails.
