# token-pincher

Never waste leftover weekly tokens again.

**token-pincher** is an ultra-lightweight skill for **Claude Code**, **Codex**, and **Antigravity**. It **auto-detects your weekly quota reset time** and remaining quota on its own, asks you **once** what you want to burn the final 6 hours on, schedules the sprint natively, saves progress incrementally, and **hard-halts 5 minutes before reset** so your fresh weekly quota stays untouched.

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

It automatically reads your weekly reset time:
- **Antigravity:** via `agy usage --json`
- **Codex:** via `~/.codex/sessions/` rate-limit telemetry (`secondary.resets_at`)
- **Claude Code:** via `~/.claude.json` (`seven_day.resets_at`, or `/usage` if stale)

Then it shows your exact 6-hour sprint window, asks one question (what to burn the tokens on), schedules the sprint natively, persists every chunk incrementally, and hard-halts cleanly before reset kicks in.

## License

MIT
