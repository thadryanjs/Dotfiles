---
name: config-context
description: "Chezmoi dotfiles context for this machine: live-path to source mapping, Pi-owned mutable state in ~/.pi/agent (settings.json, guardrails.json, trust.json), and the chezmoi apply/re-add workflow. Use before editing files under ~/.pi/agent or ~/.config, and whenever a live file has drifted from the Dotfiles repo."
---

# Config Context

This environment uses [chezmoi](https://www.chezmoi.io/) to manage dotfiles.

## Source of truth

| Live path | Chezmoi source |
|---|---|
| `~/.pi/agent/` | `~/Vaults/Projects/Dotfiles/dot_pi/agent/` |
| `~/.config/` | `~/Vaults/Projects/Dotfiles/dot_config/` |

For any file that exists in both places, the chezmoi-managed version is intentional.
If the live file drifts, prefer `chezmoi apply` to restore intent — unless the drift is itself intentional, in which case run `chezmoi re-add <path>` and commit.

## Pi mutable-state quirk

Pi writes user config and runtime bookkeeping into the same file: `~/.pi/agent/settings.json`.
After `pi install`, `pi update`, or changelog dismissal, Pi mutates fields such as:

- `lastChangelogVersion`
- `extensionChangelogVersions`
- `packages`
- `enabledModels`

This is not a chezmoi bug. It is a Pi design choice. The practical workaround:

- Run `chezmoi re-add ~/.pi/agent/settings.json` after Pi mutations.
- Then commit the updated source.

## Guardrails & trust

`~/.pi/agent/extensions/guardrails.json` and `~/.pi/agent/trust.json` are also updated by Pi at runtime. Apply the same `re-add` workflow when they drift.

## Static files

Files that are authored directly and never mutated by Pi (e.g. `keybindings.json`, skills, agent definitions) should simply be kept in sync through normal chezmoi commits.

If you create or rename a skill/agent directory under `~/.pi/agent/` or `~/.config/` directly in the live tree (for example, during skill authoring or deduplication), run `chezmoi add <live-path>` to capture the new tree into the Dotfiles source. Then commit the source. Without this, the new directory is live-only and will be lost on the next `chezmoi apply`.

## Skill source of truth

Pi skills (`~/.pi/agent/skills/`) are the daily-driver canonical set. Opencode skills (`~/.config/opencode/skills/`) should track them, plus opencode-only additions like `caveman*`.

When you find divergence between a pi skill and its opencode counterpart, **ask whether the difference is intentional**. If the human doesn't specify, construct the plan assuming pi is canonical and opencode should be brought into sync. Do not assume opencode's older `context/`-style variants are authoritative unless the human says so.
