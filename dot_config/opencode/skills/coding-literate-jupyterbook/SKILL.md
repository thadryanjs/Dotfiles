---
description: "Literate programming paradigm for Jupyter Book / MyST projects. Use when building or editing Jupyter Book reports."
---

# coding-literate-jupyterbook

Applies the `coding-literate-programming-general` paradigm to Jupyter Book. The two iron rules govern here:

- **EVERY function gets a test cell** — define, then immediately exercise on a small input and show output.
- **EVERY mutation gets a check cell** — before/after evidence after every transform.

## Observed gotchas

- `_config.yml` / `_toc.yml` (MyST frontmatter, `version: 1`) drive the build. Do not delete or edit them unless the structure changes; regen TOC with `jupyter book init --write-toc` if needed.
- Order notebooks with zero-padded numeric prefixes (`00_`, `01_`, ...) so the TOC sorts correctly; for long projects use part-grouped ranges (`000_`, `100_`, `200_`).
