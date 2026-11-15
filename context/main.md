# Dotfiles — Read First

This repo is a chezmoi-managed dotfiles project, treated as a software project
with the agentic-workflow conventions (one ticket, one file, one branch, one PR).

## Entry points

- `context/log.md` — session log, newest entry on top. Read this first when resuming.
- `context/spec/general.md` — fixed contracts across tickets.
- `context/tickets/open/` — available work; `closed/` is archive.
- `comprehension/` — the human's understanding, filed Socratically.

Comprehension work here is often lighter or optional. This repo is mostly
declarative config (dotfiles), not evolving analysis code — tickets may skip the
comprehension counterpart more freely than in a typical software project.

## Repo shape

- `dot_*` files and dirs are chezmoi source state; live paths resolve under `$HOME`
  (see `dotfiles.toml`, `dotfiles-guidelines.md`).
- Mutable pi agent state lives under `dot_pi/agent` (settings, guardrails, skills).
- `Pi-owned mutable state` in `~/.pi/agent` may drift from this source; the
  `config-context` skill documents the apply/re-add workflow.
