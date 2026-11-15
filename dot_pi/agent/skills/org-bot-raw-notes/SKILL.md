---
description: "Append a timestamped summary of the current conversation to the Knowledge Inbox scratchpad (raw-notes-in-progress.md). Use whenever work is mid-flight and context might be lost — before a session ends, before switching topics, on 'save notes', or when the user asks to capture raw progress. New entries go at the top; the file is additive only."
---

# org-bot-raw-notes

Append a raw, fast snapshot of the current conversation to
`~/Vaults/Knowledge/Inbox/raw-notes-in-progress.md` so any later agent or human
can pick up the thread without re-deriving context.

This is a **scratchpad, not a finished note**: additive only, never delete or
edit prior entries. Entries may later be filed properly by
org-bot-file-notes / file-from-staging and cleaned up in a separate pass —
not here.

## Format

One `##` section per chat/session, **newest at the top** (below the header
block). Push everything older down. Never delete old sections.

```markdown
# Raw Notes In Progress

Updated: YYYY-MM-DD HH:MM

## YYYY-MM-DD HH:MM — <one-line topic>

**What we're doing**
<2-4 sentences: task, goal, why>

**State**
- <what's done, with file paths / commands / key evidence>
- <what's pending or blocked>
- <last command run / last tool output if relevant>

**Key decisions & findings**
- <load-bearing facts, root causes, URLs, versions>
- <verified vs assumed — mark uncertainty explicitly>

**Next steps**
- <concrete next actions>

**Open questions**
- <unknowns, things to ask the human>
```

## Guidance

- Prepend the new `##` section directly after the `Updated:` line.
- Update the top-level `Updated:` timestamp.
- If the file or header block doesn't exist, create it.
- Never rewrite, reorder, summarize, or delete existing sections.
- Keep each entry under ~40 lines; compress aggressively.
- Preserve exact commands, error strings, file paths — they are the payload.
- Mark uncertainty explicitly (`unverified`, `assumed`).
