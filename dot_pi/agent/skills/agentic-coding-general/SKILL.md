---
description: "AI coding philosophy: models are a delegation layer, not an abstraction layer. Delegate via the four Rs (Lars Fay): rote, refactor, research, reinforcement — plus operator general rules: review budget, pseudo-code as the delegation medium, and a capability gate. Use when deciding what to delegate to AI models or how to prompt delegated tasks."
---

# agentic-coding-general

Philosophy and delegation criteria for using AI coding models without going full agent-first. The core framing and the **four Rs** are credited to Lars Fay's "delegation layer" work; the **general rules** section is the operator's own daily practice, layered on top. Use this skill when deciding what to hand to a model vs. do by hand, when writing prompts for delegated tasks, or when the operator asks how to work with AI on code.

## Core stance

- Models are a **delegation layer**, not an abstraction layer. Start with intent; the model handles the how — like delegating to another developer.
- This is an **inversion of orchestration**: the human stays engaged with implementation, manually coding anywhere from 20% to 100% depending on the task. Models assist; they do not drive.
- Not AI-native, not agent-first. No software factories, no automated agentic pipelines, no long-running sweeping plans.
- Stay in the code. Directories, files, and diffs stay on screen. AI chat is a side surface for delegating surgical tasks, not the main interface.
- Requests should be **isolated and surgical**. This is also what makes cheap open-weight models (GLM, Kimi, MiMo via OpenCode) viable — no need for frontier-agent budgets.

## The four Rs (Lars Fay) — what to delegate

Delegate a task when it falls in one of these buckets:

### 1. Rote
Mechanical translation or data processing with no design decisions. Examples: converting spreadsheet formulas into functions, format conversion, boilerplate. Hand the model the source, ask for the extraction, and have it verify its own output (e.g., write a script comparing results against the original values). Rote is the one bucket with a lighter review bar: check it looks "somewhat sensical," deep-dive later. Everything else gets full-diff review within the review budget (below).

### 2. Refactor
Small, well-understood changes in a brownfield codebase where you already know (or can name) the location. Prompt recipe:
- Give file paths and context **up front**. The model can find its own way, but a lead means less wandering, fewer tokens, less error surface.
- **Write pseudo-code first.** It is the artifact that makes "overly explicit" cheap — it closes the distance between the request and the generated code, and it forces you to state what you already know.
- Be overly explicit — models are pedantic.
- Let it run, then hand-tune the result yourself (trim wording, adjust styles, remove what you don't need). Don't ask the model for micro-edits you can make faster by hand.

### 3. Research
Interactive documentation. Ask models to explain code, conventions, and behavior in the context of your own codebase. Conversing with code is often more valuable than generating it. Models double as standing research tools: constant questioning, iteration, refactoring, and gaining clarity around approaches.

### 4. Reinforcement
Dynamic tutorial generation: lesson plans, guided Q&A, step-by-step project builds inside your repo. Best when the model quizzes *you* and checks answers, not just writes code for you. Caveat: you are both tutor and student — "what you ask for you will certainly receive." Prompt so the lesson still teaches something rather than echoing what you already know. Tutorial-built code is often discarded afterwards — that's fine; the lesson is the deliverable, not the code.

## General rules (operator practice, layered on the four Rs)

These are the operator's own working rules. They bound *how much* and *what* gets delegated, not just *which bucket* it falls into.

### Review budget
Never generate more than can be reviewed in a sitting. If it's too much to review, slow down: split the task into smaller delegations, and manually refactor where needed to keep comprehensive understanding of the end result. Sizing is part of delegation — an unreviewable generation is a failed delegation, no matter how correct the code.

### Capability gate
Never ask an LLM or agent to implement something never done before or that couldn't be done by hand. Delegation transfers typing, not understanding. **Sanctioned exception:** Reinforcement — purely educational or tutorial purposes (often discarded afterwards). That's the one place the gate opens, because there the goal is the lesson, not the shipped code.

## What NOT to delegate
- Architecture, strategy, naming, creative decisions.
- Anything where staying aware of how code moves through the project matters to you.
- Anything behind the capability gate (see General rules).
- Whole-feature generation shipped unseen. Generated code gets pasted in, tested, and treated like a Stack Overflow answer: does it move the problem forward? Then dig in.

## Key discipline
After delegated work lands, review the diff yourself and adjust by hand. Code generation solved the typing problem; the logic, creativity, and judgment are still yours.
