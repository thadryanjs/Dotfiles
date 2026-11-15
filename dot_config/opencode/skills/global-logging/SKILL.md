---
name: global-logging
compatibility: opencode
description: "One-line-per-event global log in ~/Vaults/Logs/YYYY-MM.md. Triggered by standing rule in meta-preferences — DO NOT wait to be asked."
---

# Global Event Log

Target: `~/Vaults/Logs/YYYY-MM.md` — one file per month (create when missing).
Per-project detail lives in `Projects/<proj>/LOG.md`; this file is the index.

## Trigger — DO, don't ask

After any significant event (task completed, config changed, decision made,
fix landed, bug found, session ending), add ONE line:

```
- HH:MM [project] what happened [→ Projects/<proj>/LOG.md]
```

**New entries go at the TOP of the file** — newest first, old entries pushed down.
The `[→ ...]` pointer is optional — only when detail exists in a project log.

## Rules

- Additive-only. Never edit, delete, or reflow existing lines — new content goes at the top.
- Prepend with a targeted edit: read the file, write `new_lines + existing_content`.
  Do not round-trip the file through a parser that could reshape it.
- A new day starts a section header `## YYYY-MM-DD` — also placed at the top.
- New month = new file. Nothing is ever migrated.
- One line. If it needs a sentence more, it belongs in the project LOG.md.
- Gaps are fine. Never backfill or reconstruct history.
