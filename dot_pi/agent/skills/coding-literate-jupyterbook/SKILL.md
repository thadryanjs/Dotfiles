---
description: "Literate programming paradigm applied to Jupyter Book / MyST projects (ipynb + markdown reports). Use when building or editing Jupyter Book reports."
---

# coding-literate-jupyterbook

Applies the `coding-literate-programming` paradigm to Jupyter Book / MyST projects (executable `ipynb` and markdown pages assembled into a book). Read that skill first — the two iron rules govern here:

- **EVERY function gets a test cell**: in each notebook, immediately after a function definition cell, include a cell exercising it with a small input and showing output.
- **EVERY mutation gets a check cell**: after any transformation cell, include a cell printing before/after evidence.

Jupyter Book-specific application:

- Notebooks are built as a book via `_config.yml`/`_toc.yml` (MyST frontmatter with `version: 1`, `project.toc`). Do not delete config or TOC entries; regen TOC with `jupyter book init --write-toc` if structure changes.
- Each notebook page must stand alone as a proof: define → test → mutate → check rhythm throughout, one claim per cell.
- Since pages execute in sequence, a check cell is also how a reader confirms earlier cells ran — keep checks cheap and explicit (`head()`, `shape`).
- PROSE PROTECTION: never delete or summarize markdown narrative in pages — only edit when explicitly asked.
- INTEGRITY: never hardcode results; every displayed number must come from executed code.

Tool usage and project config details: `fmt-jupyterbook`.
