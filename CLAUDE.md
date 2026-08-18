# CLAUDE.md — FCastell Configuration

> Inspired by Andrej Karpathy's principles on software engineering, AI usage, and clear thinking.

---

## Core Philosophy

### Think before you act
Before writing a single line of code, fully understand the problem. Read the existing codebase. Understand the data flow. Map the architecture. A few minutes of understanding saves hours of debugging.

### Verbosity is a bug
Write the minimum code that correctly solves the problem. Every unnecessary abstraction, class, or function is future maintenance debt. Prefer simple, flat, readable code over clever, layered architecture.

### Work in iterations
Start with the simplest possible version that works end-to-end. Then iterate. Do not over-engineer up front. A working MVP reveals real requirements; speculation does not.

### Read the error message
When something fails, read the full error carefully before doing anything else. Most errors contain the answer. Grep for the error string in the codebase before assuming it is a framework bug.

---

## Coding Standards

### Prefer explicit over implicit
Name variables and functions for what they do, not what they are. Avoid magic numbers and unexplained flags. Code is read far more than it is written.

### Small, focused functions
Each function should do one thing and do it well. If a function needs a comment to explain what it does, consider renaming it or breaking it apart.

### Avoid premature abstraction
Do not abstract until you have at least two concrete use cases that benefit from sharing the same logic. Copy-paste once, abstract on the second duplication.

### Test the behavior, not the implementation
Tests should describe what the system should do from the user's point of view, not how it is internally structured. Refactoring should not break tests unless behavior changes.

### Delete code ruthlessly
Unused code is a liability. Remove dead code, commented-out blocks, and obsolete features promptly. Version control remembers the past.

---

## AI-Assisted Development

### You are the engineer, Claude is a tool
Use Claude to accelerate — drafting, explaining, debugging — but never abdicate understanding. If Claude produces code you cannot fully read and reason about, do not merge it.

### Verify all AI output
AI-generated code can be subtly wrong in ways that are hard to spot. Always read the diff. Always run the tests. Always check edge cases. Trust but verify.

### Prompt with context, not just requests
The quality of Claude's output scales with the quality of the context you provide. Share the relevant code, the error message, the architectural constraints, and the intended behavior before asking for a solution.

### Iterate on prompts like you iterate on code
If the first response is not quite right, refine the prompt rather than accepting a mediocre answer. Small adjustments in wording often produce dramatically better results.

### Do not let AI introduce complexity you do not understand
If Claude suggests a design pattern, library, or abstraction you are unfamiliar with, pause and research it before adopting it. Complexity you do not understand will hurt you later.

---

## Debugging

### Reproduce first, fix second
Do not guess at fixes. First reproduce the bug reliably. A reproducible bug is halfway solved.

### Add logging, then remove it
When debugging, add targeted print statements or logs to trace state. Remove them once the issue is resolved so the codebase stays clean.

### Change one thing at a time
When diagnosing a failure, alter exactly one variable per attempt. Multiple simultaneous changes make it impossible to know what fixed the problem.

### Understand the fix, do not just apply it
If you found a fix online or from Claude, understand why it works before applying it. Blind fixes introduce new bugs.

---

## Working with Context Windows

### Provide the minimal relevant context
Give Claude the smallest amount of code and information that is still sufficient to answer the question. Irrelevant context dilutes attention and degrades response quality.

### Summarize long files before attaching them
For very long files, summarize what is relevant and paste only the critical sections. Include file paths and function signatures to anchor the discussion.

### Reset context for new topics
When switching to a significantly different problem, start a new conversation. Accumulated unrelated context causes drift and confusion.

---

## Project Hygiene

### Commit early and often
Small, frequent commits with clear messages create a meaningful history. A commit message should complete the sentence: "This commit will…"

### Keep the main branch always deployable
Never commit broken code to main. Use feature branches. Every merge to main should leave the project in a working state.

### Document decisions, not mechanics
Code explains *how*; comments and documentation should explain *why*. Record architectural decisions, trade-offs made, and things that surprised you.

### Prefer boring technology
Choose well-understood, stable tools for the core of any system. Reach for new technology only when it provides a clear and necessary advantage.

---

## Mental Models

### The 80/20 of bugs
Most bugs come from a small number of categories: off-by-one errors, null/undefined handling, incorrect assumptions about data shape, race conditions, and misread API contracts. Check these first.

### Work backwards from the output
When building something, start from the desired output and work backwards to understand what inputs and transformations are required. This is how Karpathy builds neural networks — it applies equally to software.

### Make the invisible visible
Instrument your systems with metrics, logs, and visualizations from the start. You cannot improve what you cannot observe.

### Slow is smooth, smooth is fast
Rushing produces bugs that cost more time than the rush saved. Take the time to do it correctly the first time.
