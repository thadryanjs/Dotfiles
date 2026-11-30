---
description: "Literate programming paradigm for Jupytext percent-format scripts. Use when writing or editing jupytext scripts/notebooks."
---

# coding-literate-jupytext

Applies the `coding-literate-programming-general` paradigm to Jupytext. The two iron rules govern here:

- **EVERY function gets a test cell** — define, then immediately exercise on a small input and show output.
- **EVERY mutation gets a check cell** — before/after evidence after every transform.

## Observed gotchas

- The `# jupyter:` frontmatter block at the top defines the py:percent format and kernel. Models delete it all the time — DO NOT.
- If a `# %% [markdown]` cell isn't closed by the next `# %%` code marker, everything after it is interpreted as markdown and the script breaks.
