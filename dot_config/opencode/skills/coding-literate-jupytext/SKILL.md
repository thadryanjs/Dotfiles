---
description: "Literate programming paradigm applied to Jupytext percent-format scripts (.py with # %% cells). Use when writing or editing jupytext scripts/notebooks."
---

# coding-literate-jupytext

Applies the `coding-literate-programming` paradigm to Jupytext percent-format scripts. Read that skill first — the two iron rules govern here:

- **EVERY function gets a test cell**: after `# %%` cell defining a function, next `# %%` cell must call it on a small input and show the result.
- **EVERY mutation gets a check cell**: after any `# %%` cell that filters/transforms/mutates data, next `# %%` cell must print before/after evidence (`head()`, `shape`, counts).

Jupytext-specific application:

- Cell markers: `# %%` for code, `# %% [markdown]` for prose (prose lines prefixed with `# `; header level = number of `#`). If you forget to close a markdown cell with a code marker, everything after it becomes markdown — breaking the script.
- Frontmatter block at top (`# ---` / `# jupyter:` ...): models delete it constantly. DO NOT. It defines the py:percent format and kernel.
- One claim per cell; end a cell once it produces output.
- PROSE PROTECTION: never delete or summarize `# %% [markdown]` cells — only edit prose when explicitly asked.
- INTEGRITY: never hardcode results; every printed number must be computed.

Full syntax and style spec (frontmatter example, spacing): `fmt-jupytext`.
