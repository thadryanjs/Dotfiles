---
description: "Scaffold a new Work Vault project matching the established structure, including its tmuxinator session"
---

# scaffold-project

Create a new project skeleton under `~/Vaults/Projects/Work/Primary/<Area>/<ProjectName>/`,
plus the tmuxinator session file that goes with it.

## Trigger
Use when starting a new project and the user asks to scaffold/create the structure.

## Inputs (ask for if missing)
- ProjectName (PascalCase, e.g. `PrQAlgo`)
- Area (e.g. `TheoryProject`)
- Repo origin URL (optional)
- Type: `data-science` | `code-only` — decides the Quarto layer

## Project skeleton (all types)
```
<ProjectName>/
  <ProjectName>.org        # master org-mode todo
  Code/
    Repo/                  # the actual codebase
  General/                 # optional
  Math/Repo/               # optional, secondary codebase
```

Master org file must contain exactly one top task named for the project — the
org-mode queue anchor:

```org
** TODO [#B] <ProjectName> :project:
    SCHEDULED:  <YYYY-MM-DD Ddd>
```

Inside `Code/Repo/` (framework-agnostic conventions):
- `spec/main.md` — project overview / spec
- `queue/implement/`, `queue/comprehend/`, `queue/closed/{implement,comprehend}/` —
  tickets; one ticket = one file = one file edited
- `comprehension/` — filed understandings (owner explains in own words)
- `context/log.md` — session log with keys: summary / conceptual / key files / resume
- `readme.md` — layout summary
- `justfile` — all project commands live here

## Data-science extras (ONLY if type=data-science)
- Numbered Quarto books: `00-<core>.qmd`, `01-<next>.qmd`, `02-...` (2-digit zero-pad)
- `_quarto.yml` (type: book)
- `src/repo/` shadow `.py` modules auto-exported from `.qmd` via
  `src/utils/export-omd-code.py`; Python files are NEVER edited directly
- Per-function test cells in qmd (`{python, export=false}`); a function without a
  passing test cell does not exist
- `uv` venv, `.python-version`, `pyproject.toml`
- justfile recipes: `export-code`, `render-book BOOK` (html→outputs/→pdf),
  `run-<chapter>` per book, `run-book`
- For non-data-science projects: no numbered books, no quarto, no shadow-src layer.

## Tmuxinator session (always part of scaffold)
Create `~/.config/tmuxinator/<project>-code.yml` (and `<project>-math.yml` if a
Math/ repo exists). File lives in BOTH `~/.config/tmuxinator/` (live) and
`~/Vaults/Projects/Dotfiles/dot_config/tmuxinator/` (chezmoi source) — write the
chezmoi source first, then `chezmoi apply` (or write both and `chezmoi re-add`).

Minimal session shape (match existing projects like `prqalgo-code.yml`):

```yaml
name: <project>-code
root: <ProjectDir>/Code/Repo
windows:
  - local:
      layout: main-vertical
      panes:
        - bash -c "nvim; exec bash"
        - bash
  - org:
      panes:
        - bash -c "cd <ProjectDir> && nvim <ProjectName>.org; exec bash"
  - git-overview:
      panes:
        - bash -c "lazygit; exec bash"
  - git-diff:
      panes:
        - bash -c "hunk diff --watch; exec bash"
  - bash:
      panes:
        - bash
```

Rules:
- `root` always points at the code repo, never the project root; use an `org`
  window (or a pane) to reach the master `<ProjectName>.org` at the project root.
- Every pane path must exist on this machine at scaffold time — verify with `ls`
  before writing (a `server`/mirror path that doesn't exist yet = broken panes).
- Data-science projects may add a `render`/`server` window; nothing external
  (e.g. `/mnt/Workspace` mirrors) unless the user confirms it exists.

## Wrap-up (all types)
- `git init` in `Code/Repo/`, set origin if URL given, initial commit
- Run `chezmoi add` on any new live file under `~/.config/` (tmuxinator yml) —
  otherwise it is lost on next `chezmoi apply`
- Do NOT overwrite existing directories; abort if the target project dir exists
