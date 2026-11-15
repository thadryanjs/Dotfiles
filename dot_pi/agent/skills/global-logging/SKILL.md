---
name: global-logging
description: "One-line-per-event global log in ~/Vaults/Logs/YYYY-MM.md. Triggered by standing rule in meta-preferences — DO NOT wait to be asked."
---

# Global Event Log

Target: `~/Vaults/Logs/YYYY-MM.md` — one file per month (create when missing).
Per-project detail lives in `Projects/<proj>/LOG.md`; this file is the index.

## Trigger — DO, don't ask

After any significant event (task completed, config changed, decision made,
fix landed, bug found, session ending), append ONE line:

```
- HH:MM [project] what happened [→ Projects/<proj>/LOG.md]
```

The `[→ ...]` pointer is optional — only when detail exists in a project log.

## Rules

- Append-only. Never edit, delete, or reflow old lines.
- First entry of a new day starts with a section header: `## YYYY-MM-DD`
- New month = new file. Nothing is ever migrated.
- One line. If it needs a sentence more, it belongs in the project LOG.md.
- Prefer a targeted append (e.g. `cat >> file`) over read-modify-write so
  concurrent edits can't clobber existing entries.
- Gaps are fine. Never backfill or reconstruct history.
