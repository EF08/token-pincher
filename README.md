# token-pincher

Never waste leftover weekly tokens again.

**token-pincher** is an ultra-lightweight skill for **Claude Code**, **Codex**, and **Antigravity**. It asks you **once** when your weekly quota resets and what you want to burn leftover tokens on, schedules an automated sprint for the **final 6 hours** before reset, saves progress incrementally, and **hard-halts 5 minutes before reset** so your fresh weekly quota stays untouched.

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

It asks two things once:
1. When your weekly quota resets (and one-time vs. weekly)
2. What to burn the last 6 hours of tokens on (task, repo/folder, guardrails)

Then it schedules the sprint natively for your agent, saves every chunk incrementally (so hitting 100% quota loses nothing), and halts cleanly before reset kicks in.

## License

MIT
