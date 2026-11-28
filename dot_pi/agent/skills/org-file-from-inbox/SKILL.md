---
description: "Route notes sitting in the Knowledge Inbox to their correct vault locations"
---

# org-file-from-inbox

Process `~/Vaults/Knowledge/Inbox/` by reading each note, deciding where it belongs, and moving it to the right place in the vault. Contrast with `org-clear-inbox`, which clears all landing zones (Inbox, FileMe, Working Memory) in one batch; this skill is a focused filing pass over Inbox only.

## Process

1. **Audit**: List all files in `~/Vaults/Knowledge/Inbox/`.
2. **Analyze**: Read each note and determine its topic and nature (Knowledge vs Project vs Home).
3. **Locate**: Find the correct folder under `~/Vaults/Knowledge/` (or `~/Vaults/Home/`) based on the structure defined in `org-capture`.
4. **Propose**: Present a mapping to the user before moving anything.
5. **Execute**: Move the files only after user confirmation.

## Conventions

- Follow `org-capture/SKILL.md` for folder/file naming: `CamelCase` folders, `lower-kebab-case` files.
- Ask for clarification when the right location is not obvious.
- Do not delete Inbox files; move them.
