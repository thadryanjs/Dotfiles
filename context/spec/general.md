# Contracts — Dotfiles

What's fixed across tickets. Agents must stop and ask rather than change these.

## Chezmoi layout

- Source state lives at repo root as `dot_*` entries. Chezmoi maps `dot_foo` → `~/.foo`.
- Target mapping defined by `dotfiles.toml` / chezmoi defaults; verify with
  `chezmoi managed` before assuming a path.
- Editing live files under `~/.pi/agent` or `~/.config` requires the
  `config-context` skill workflow: edit chezmoi source, `chezmoi apply`, or
  `chezmoi add` drifted live state back into source.
