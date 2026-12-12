# token-pincher

Never waste leftover weekly tokens again.

**token-pincher** is an ultra-lightweight skill for **Claude Code**, **Codex**, and **Antigravity**. It **auto-detects your weekly quota reset time** and remaining quota on its own, **automatically re-anchors if your reset date changes**, asks you **once** what to burn the final 6 hours on, schedules the sprint natively, saves progress incrementally, and **hard-halts 5 minutes before reset** so your fresh weekly quota stays untouched.

## Install (1 Command)

Works across Claude Code, Codex, Antigravity, Cursor, and any Agent Skills client:

```bash
npx skills add EF08/token-pincher
```

Or just paste this directly into Claude Code, Codex, or Antigravity:

```text
Install this skill: https://raw.githubusercontent.com/EF08/token-pincher/main/SKILL.md
```

## Usage

Say:

```text
Run token-pincher
```

It automatically reads your weekly reset time and picks up any future reset-date shifts:
- **Antigravity:** via `agy usage --json`
- **Codex:** via `~/.codex/sessions/` rate-limit telemetry (`secondary.resets_at`)
- **Claude Code:** via `~/.claude.json` (`seven_day.resets_at`, or `/usage` if stale)

Before every scheduled sprint starts, a built-in **Drift Guard** re-checks the live reset time: if your reset date shifted later (or rolled over early), it automatically reschedules to the new 6-hour window instead of burning at the wrong time; if it shifted inside the window, it dynamically updates the hard-stop timer so fresh weekly quota stays untouched.

## License

MIT
