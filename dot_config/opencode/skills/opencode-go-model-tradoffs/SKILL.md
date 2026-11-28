---
name: opencode-go-model-tradoffs
description: "Weigh pros/cons of model and agent choices for pi: paid vs free opencode/opencode-go models, cost vs capability vs allowance pools. Use when picking a model for a task or agent, deciding whether a free twin is good enough, auditing catalog prices, or when the user asks 'which model should I use' or mentions the OC Go table, allowances, or opencode-go-agent-planning."
---

# Model Tradeoff

Decision helper for choosing models/agents in this setup. Read this skill before recommending a model.

## Authoritative sources (in order)

1. **Resolved catalog:** `~/.pi/agent/models-store.json` — providers `opencode` (Zen, credit-billed) and `opencode-go` (Go plan). The `cost` block (input/output/cacheRead/cacheWrite, USD per M tokens) is the only ground truth for price. The `-free` id suffix is *not parsed by pi* — a model is free only because its cost block is zeros. Never infer from the name.
2. **Agent roster:** `~/.pi/agent/agents/*.md` (chezmoi source: `~/Vaults/Projects/Dotfiles/dot_pi/agent/agents/`). Current roles: `driver`, `build`, `plan`, `explore`, `utility`. (Free variants `explore-free`, `driver-free`, `test-driver` were removed 2026-11-23.)
3. **Strategy doc:** `~/Vaults/Projects/Dotfiles/opencode-go-agent-planning.md` — the Go-plan role design (Nov 2026): volume to cheapest capable model, decisions to the expensive one, per-model allowance pools, driver edits kept trivial, plan/review as a debate. Read it before advising anything that touches role assignment or allowance strategy.

## Ask before trusting stale data

Catalog snapshots and pasted pricing tables drift. If a discussion mentions a model, price, or model count not present in `models-store.json` (e.g. `gemini-decision-1` and `fledge-alpha-free` appeared in a pasted table but not the catalog), **stop and ask the user to post the updated OC Go table** (from the opencode pricing page) before making cost claims. Mark stale numbers explicitly in the answer.

## The tradeoff axes

Weigh, and state explicitly:

- **Price.** Same model, different provider prefix = different price (`deepseek-v4-pro`: 1.74/3.48 on `opencode` vs 0.66/1.98 on `opencode-go`). Check both entries.
- **Capacity.** Free twins are often cut-down: `deepseek-v4.1-flash-free` and `glm-5.3-flash-free` drop to 200k ctx / 32k max output (paid: 1M / 131k–384k). Exceptions with no downgrade: `minimax-m3.1-flash-free` (1M/512k, identical spec to paid twin), `longcat-2.5-free` (1M/262k), `beam-free`/`inkling-2-small-free` (1M/131k).
- **Thinking support.** Check `thinkingLevelMap` / `reasoning`. `mimo-v2.6-flash-free` and `longcat-2.5-free` have no thinking map; `minimax-m3.1-flash-free` maps low→max like its paid twin.
- **Modality.** `input: ["text","image"]` vs text-only. Scout/verification tasks usually need text only.
- **Allowance pools, not wallet.** On the Go plan, allowances are per model. A free or cheap twin on a *separate* model id preserves the scarce pool. Recommend moves that keep the driver's GLM-5.3-Flash pool and the scout's DeepSeek pool independent.
- **Downstream cost of cheapness.** A sloppy cheap edit the builder must untangle costs more than it saved (planning doc: "Driver edits are a privilege, not a habit"). Prefer free models for read-only roles (explore, test-driver) and one-off subagents; keep logic edits on `build`.
- **Invisible rate limits.** Free-tier throttling never shows in pi until a 429 retry. Warn when a recommendation fans out many parallel subagents on one free model.
- **Cost reporting asymmetry.** Free models show $0 in footer/`/session` but tokens still count (context bar, compaction, session token totals).

## Default recommendations (when in doubt)

- Read-only scouting, git history, quick lookups → `explore-free` (`opencode/deepseek-v4.1-flash-free`) or `test-driver` (`opencode/minimax-m3.1-flash-free`) for anything needing bash.
- Ambient chat / trivial edits on a budget → `driver-free` (`opencode/glm-5.3-flash-free`).
- Implementation, multi-file changes, spec review → paid roles (`build` = kimi-k2.7-code, `plan` = glm-5.3). No free twin exists.
- Never use `jev-1.13-free` for chat — it is a 32k-ctx classifier model for codemode `classify()`.

## Output format

Verdict first (model/agent + one-line why), then a compact table of the axes above, then named risks (rate limits, capacity, staleness). If data was stale, say what you assumed.
