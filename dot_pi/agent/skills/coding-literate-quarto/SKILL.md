---
description: "Literate programming paradigm for Quarto (.qmd) manuscripts. Use when writing or editing .qmd reports."
---

# coding-literate-quarto

Applies the `coding-literate-programming-general` paradigm to Quarto. The two iron rules govern here:

- **EVERY function gets a test cell** — define, then immediately exercise on a small input and show output.
- **EVERY mutation gets a check cell** — before/after evidence after every transform.

## Observed gotchas

- YAML frontmatter at the top holds render options and project metadata. Models delete it — DO NOT.
