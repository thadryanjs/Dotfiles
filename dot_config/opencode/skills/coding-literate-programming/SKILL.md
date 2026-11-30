---
description: "Literate programming paradigm for executable notebooks/reports: every function gets a test cell, every mutation gets a check cell. Use when writing or reviewing notebooks (.qmd, jupytext percent scripts, ipynb) or any literate code document."
---

# coding-literate-programming

General paradigm for literate programming documents: Quarto (`.qmd`), Jupytext percent scripts, Jupyter notebooks, Jupyter Book. Tool-specific syntax lives in the `coding-literate-{quarto,jupytext,jupyterbook}` skills and the `fmt-*` formatting specs. This skill carries the paradigm itself.

## The two iron rules

**RULE 1 — EVERY FUNCTION GETS A TEST CELL.** The moment a function is defined, the very next cell must exercise it and demonstrate it works: call it on a small, representative input and show the output. An untested function in a literate document is an unverified claim. No exceptions — not "obvious" functions, not helpers, not one-liners.

**RULE 2 — EVERY MUTATION GETS A CHECK CELL.** Every time data is mutated, filtered, joined, transformed, or reassigned, the next cell must show the change: a before/after print (`head()`, `shape`, `dtypes`, counts — whatever proves the mutation did what you intended). The reader must be able to watch state change step by step. A mutation with no check cell is a blind spot in the proof.

These two rules are the paradigm. Formatting, syntax, and prose style are secondary to them.

## Why

A literate document is a proof, not a script. Each cell is a claim; each test/check cell is evidence. The document should read like: define → verify → mutate → verify → define → verify. If a reviewer can't trace a result back through verified steps, the document fails.

## Supporting discipline

- **Atomic output**: one claim per cell. If a cell prints something, end the cell there. Never stack multiple prints/transforms in one cell — output must map to the exact line that produced it.
- **No hardcoded results**: never write `print(f"Target: 1.02")`. Every number shown must be computed by the code. Hardcoding is a lie and an automatic hard-fail.
- **Prose is load-bearing**: narrative cells carry context and interpretation. NEVER delete, overwrite, or summarize prose unless explicitly asked.
- **Math precedes code**: if code implements a formula, the formula goes in a markdown cell immediately above the implementation.
- **Demo immediately**: tests belong directly after the definition, not collected at the end of the document.

## Cell rhythm

```
[cell] define function
[cell] test cell: call it, show output          <- Rule 1
[cell] mutate / filter / transform data
[cell] check cell: show before/after evidence   <- Rule 2
[cell] next transformation
[cell] check cell
...
```

## For agents

When generating or refactoring a literate document, audit it against the two rules: any function without a following test cell and any mutation without a following check cell is a defect to fix, not a style preference. When asked to "clean up" a notebook, cleaning means adding missing evidence — never removing it.
