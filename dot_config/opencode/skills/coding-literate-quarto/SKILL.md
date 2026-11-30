---
description: "Literate programming paradigm applied to Quarto manuscripts (.qmd). Use when writing or editing .qmd reports."
---

# coding-literate-quarto

Applies the `coding-literate-programming` paradigm to Quarto (`.qmd`) documents. Read that skill first — the two iron rules govern here:

- **EVERY function gets a test cell**: define a function in a `{python}`/`{r}` chunk, immediately follow with a chunk calling it on a small input and showing output.
- **EVERY mutation gets a check cell**: after any filter/transform/mutation chunk, immediately follow with a chunk printing before/after evidence (`head()`, `shape`, counts).

Quarto-specific application:

- Chunk syntax: ```` ```{python} ```` / ```` ```{r} ````. One claim per chunk; end the chunk after output-producing code.
- Math precedes implementation: formulas in `$$...$$` markdown immediately above the chunk that implements them.
- Frontmatter YAML at top: never delete; it holds render options and metadata.
- PROSE PROTECTION: never delete or summarize markdown narrative — only fix prose when explicitly asked.
- INTEGRITY: never hardcode computed values into prose or code. Everything shown must be produced by a chunk.

Full syntax and style spec (chunk spacing, structure): `fmt-quarto`.
