---
description: "AI coding philosophy: models are a delegation layer, not an abstraction layer. Delegate via the four Rs (rote, refactor, research, reinforcement); stay surgical, stay in the code. Use when deciding what to delegate to AI models or how to prompt delegated tasks."
---

# agentic-coding-general

Philosophy and delegation criteria for using AI coding models without going full agent-first. Based on Lars Fay's "delegation layer" framing. Use this skill when deciding what to hand to a model vs. do by hand, when writing prompts for delegated tasks, or when the operator asks how to work with AI on code.

## Core stance

- Models are a **delegation layer**, not an abstraction layer. Start with intent; the model handles the how — like delegating to another developer.
- Not AI-native, not agent-first. No software factories, no automated agentic pipelines, no long-running sweeping plans.
- Stay in the code. Directories, files, and diffs stay on screen. AI chat is a side surface for delegating surgical tasks, not the main interface.
- Requests should be **isolated and surgical**. This is also what makes cheap open-weight models (GLM, Kimi, MiMo via OpenCode) viable — no need for frontier-agent budgets.

## The four Rs — what to delegate

Delegate a task when it falls in one of these buckets:

### 1. Rote
Mechanical translation or data processing with no design decisions. Examples: converting spreadsheet formulas into functions, format conversion, boilerplate. Hand the model the source, ask for the extraction, and have it verify its own output (e.g., write a script comparing results against the original values). Review that it looks "somewhat sensical"; deep-dive later.

### 2. Refactor
Small, well-understood changes in a brownfield codebase where you already know (or can name) the location. Prompt recipe:
- Give file paths and context **up front**. The model can find its own way, but a lead means less wandering, fewer tokens, less error surface.
- Be overly explicit — models are pedantic.
- Let it run, then hand-tune the result yourself (trim wording, adjust styles, remove what you don't need). Don't ask the model for micro-edits you can make faster by hand.

### 3. Research
Interactive documentation. Ask models to explain code, conventions, and behavior in the context of your own codebase. Conversing with code is often more valuable than generating it.

### 4. Reinforcement
Dynamic tutorial generation: lesson plans, guided Q&A, step-by-step project builds inside your repo. Best when the model quizzes *you* and checks answers, not just writes code for you. Caveat: you are both tutor and student — "what you ask for you will certainly receive." Prompt so the lesson still teaches something rather than echoing what you already know.

## What NOT to delegate
- Architecture, strategy, naming, creative decisions.
- Anything where staying aware of how code moves through the project matters to you.
- Whole-feature generation shipped unseen. Generated code gets pasted in, tested, and treated like a Stack Overflow answer: does it move the problem forward? Then dig in.

## Key discipline
After delegated work lands, review the diff yourself and adjust by hand. Code generation solved the typing problem; the logic, creativity, and judgment are still yours.
