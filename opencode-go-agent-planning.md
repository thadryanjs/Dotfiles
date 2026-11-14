# OpenCode Go — Agent & Model Planning

*Nov 2026 · Go plan ($10/mo) · allowances: 5h = 20% of monthly, week = 50% · config applied Nov 14 2026*

## The five roles

| Agent | Model | Tab? | Job | Typical asks |
|---|---|---|---|---|
| **Driver** (default) | GLM-5.3-Flash | yes (primary) | Orientation, light verification, trivial edits | "where did we leave off?", "quick edit", "check the tickets match the spec" |
| **Builder** | Kimi K2.7 Code | yes (primary) | Ticket implementation, multi-file changes | "implement ticket 3" |
| **Plan / Review** | GLM-5.3 | yes (primary, read-only) | Spec review, architecture debate (conversational) | "review the spec", "should we do X or Y?" |
| **Scout** | DeepSeek V4.1 Flash | yes (`mode: all`) | Finds things: code paths, git history, spec↔ticket cross-checks, web lookups | "where is X handled?", "look something up online" |
| **Utility** | Claude Haiku 5.5 | yes (primary) | Mechanical: sensible git commits, quick chores | "commit this" |

Tab order: Driver → Plan/Review → Build → Scout → Utility. `background_research` stays subagent-only (background web research, no Tab noise). Fallbacks: **Big Pickle / Iceman Free / Beam Free** (free models, switch via `/models` when Go allowances run dry).

## Why this shape

- **Volume goes to the cheapest capable model; decisions get the expensive one.** The driver is the most-used surface → Flash. Architecture judgment is rare and consequential → GLM-5.3.
- **Allowance splitting is the quiet superpower.** Allowances are per model: driver on GLM-5.3-Flash ($60/mo) + scout on DeepSeek V4.1 Flash ($100/mo, ~43k req/5h, off-peak half price) = two independent cheap pools. The highest-volume, lowest-stakes traffic (scouting) can never eat the driver's budget.
- **The builder is the second-most-used model**, so it must absorb implementation volume — Kimi's $60 fits; GLM-5.3's $15 does not.
- **A bad plan is the most expensive failure.** It misdirects the builder and burns the code allowance on rework — hence plan/review being a dedicated conversation, not a rushed step.
- **Plan/review is a debate, not a gate.** Budget: GLM-5.3 ≈ $15/mo (~1,100 req/month) ≈ 30–35 substantial debate sessions. If debates go daily, move plan/review to Kimi ($60) or keep Flash as the sounding board and pull GLM-5.3 in only for the crux.
- **Driver edits are a privilege, not a habit.** Flash is fine for one-liners, config tweaks, renames. Anything touching logic or tests belongs in Builder — a sloppy Flash edit Kimi then untangles costs more than it saved.
- **Finding ≠ doing.** Web lookups belong to the scout (finding); utility keeps only mechanical actions (commits, titles).

## Mapping from the old workflow

| Old habit | Go replacement |
|---|---|
| Frontier model in browser for planning | GLM-5.3 as **Plan/Review** (in-TUI, sees the repo, debates architecture) |
| Hand off to Gemma 4 for build | Kimi K2.7 Code as **Builder** |
| (new) ambient chat / orientation | GLM-5.3-Flash as **Driver** |
| (new) background reading/research | DeepSeek V4.1 Flash as **Scout** |

## Config (applied Nov 14 2026)

In `dot_config/opencode/opencode.json` — model IDs verified against `opencode models`:

- `default_agent` → `driver` (opens into the cheap flash agent, not the scarce GLM-5.3)
- `model` → `opencode-go/glm-5.3-flash` (Driver)
- `small_model` → `opencode-go/claude-haiku-5-5` (titles/summaries)
- `agent.driver` (new) → `opencode-go/glm-5.3-flash`, edits allowed (quick edits live here)
- `agent.plan` → `opencode-go/glm-5.3` ("Plan & Review — GLM-5.3")
- `agent.build` → `opencode-go/kimi-k2.7-code` ("Build — Kimi K2.7 Code")
- `agent.explore` (code scout) → `opencode-go/deepseek-v4.1-flash`, `mode: "all"` — Tab-able *and* delegatable; read-only bash allowlist (rg/cat/git log/show/diff/blame/gh read ops…)
- `agent.background_research` (web scout) → `opencode-go/deepseek-v4.1-flash`, subagent-only, no bash
- `agent.utility` (new) → `opencode-go/claude-haiku-5-5`, bash limited to git add/commit/status/diff/log; anything else asks
- `plan-dartmouth` / `build-dartmouth` agents removed (Nov 14 2026); the Dartmouth *provider* entry stays for browser models

Caveat: with Go models as defaults, a drained allowance no longer auto-falls-back — switch with `/models` to a free model (Big Pickle, etc.) when a pool runs dry.
