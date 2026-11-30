# Dotfiles — Read First

This repo is a chezmoi-managed dotfiles project, treated as a software project
with the agentic-workflow conventions (one ticket, one file, one branch, one PR).

## Bootstrap (do this before any task, in order)

1. Read `context/log.md` (top entry) — what happened last, what's pending.
2. Read `context/spec/general.md` — fixed contracts.
3. Load the `agentic-coding-workflow-core` skill. This is mandatory, not optional;
   one ticket, one file, one branch, one PR applies to every task here.
4. Read the ticket you were given, or pick one from `context/tickets/open/`.
5. Required reading per ticket type:
   - Editing chezmoi source / live config: `dotfiles-guidelines.md`, `dotfiles.toml`,
     plus the `config-context` skill.
   - Reviewing a PR: also `agentic-coding-workflow-review` (+ `code-review` for deep
     technical audit).
   - Writing or revising spec/tickets: also `agentic-coding-workflow-write-docs`.

You do **not** need the `agentic-coding-all` meta-skill for normal work —
`agentic-coding-workflow-core` covers the loop; pull the extras above per task.

**No ticket fits / queue empty:** report repo state, optionally run
`agentic-coding-workflow-maintenance` checks, then stop and ask. Do not invent work.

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
