# token-pincher

Never waste leftover weekly tokens again.

**token-pincher** is an ultra-lightweight skill for **Claude Code**, **Codex**, and **Antigravity** (macOS, Windows, and Linux). It **auto-detects your weekly quota reset time** and remaining quota on its own, explains **Cloud vs. Local** tradeoffs in plain English, **automatically re-anchors if your reset date changes**, asks you **once** what to burn the final 6 hours on, fans out parallel subagents/teams when useful to maximize real output before the cutoff, saves progress incrementally, and **hard-halts 5 minutes before reset** so your fresh weekly quota stays untouched.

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

It automatically detects your weekly reset time:
- **Antigravity:** via `agy usage --json`
- **Codex:** via `~/.codex/sessions/` rate-limit telemetry (`secondary.resets_at`)
- **Claude Code:** via `~/.claude.json` (`seven_day.resets_at`, or `/usage` if stale)

## Cloud vs. Local (Explained Upfront When Scheduling)

- **Cloud (Claude Cloud `/schedule`, Codex Cloud Automations):** runs even with your laptop closed or off and commits to a GitHub branch/PR. Tradeoff: only sees pushed GitHub repos (no local files, local DBs, or local MCPs) and cannot detect weekly reset-date drift while your machine stays offline.
- **Local (Antigravity, Desktop schedulers, or `launchd` / `schtasks` / `crontab`):** full access to local files, DBs, MCPs, and live **Drift Guard** auto-reanchoring whenever your reset date shifts. Tradeoff: your machine needs to stay awake during the 6-hour sprint window.

## License

MIT
