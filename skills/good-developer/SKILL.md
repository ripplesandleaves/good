---
name: good-developer
description: Use when you want to apply the full Good plugin developer toolkit — loads the core coding and design skills, and invokes the other planning, debugging, review, writing, and language skills as they are needed
---

# Good Developer

Route each part of the work to the right Good skill.

## Core Skills: Load Now

Invoke all of these as soon as this skill loads. They apply throughout.

| Skill | Covers |
|-------|--------|
| `good:good-code` | Writing or reviewing code at the function/module level |
| `good:good-architecture` | Designing systems, boundaries, and dependencies |
| `good:good-security` | Handling input, auth, secrets, data, or external integrations |
| `good:good-robustness` | Calling anything that can fail, sharing state, or persisting data |
| `good:good-performance` | Writing or reviewing code where speed, memory, or scale matter |
| `good:good-quality` | Testing, CI, observability, or defining done |

## General Skills: When the Situation Arises

This skill does not load these. Invoke each one the first time its situation arises, then keep applying it.

| Skill | Invoke when |
|-------|-------------|
| `good:good-requirements` | Before designing or building — surface what is actually needed |
| `good:good-plan` | Before implementing — design the approach and decompose the work |
| `good:good-debug` | Encountering a bug, failure, or unexpected behavior |
| `good:good-fix` | Fixing a bug from diagnosis through to verified resolution |
| `good:good-review` | Reviewing a code change or pull request |
| `good:good-pr` | Preparing or writing a pull request |
| `good:good-writing` | Writing commit messages, comments, docs, or any developer text |
| `good:good-sweep` | Auditing an existing codebase for security, performance, and robustness issues to fix proactively |
| `good:good-check` | Facing a decision or unclear direction |
| `good:good-explain` | Explaining a concept or code |

## Language Skills: On Demand Only

These are not part of the set above. Do not load or apply one up front. Invoke it when you are about to write, review, or refactor code in that language, and apply it only to that code.

| Skill | Only for |
|-------|----------|
| `good:good-rust` | Rust (`.rs`) |
| `good:good-go` | Go (`.go`) |
| `good:good-swift` | Swift (`.swift`) |
| `good:good-kotlin` | Kotlin (`.kt`, `.kts`) |
| `good:good-javascript` | JavaScript and TypeScript (`.js`, `.jsx`, `.mjs`, `.cjs`, `.ts`, `.tsx`, `.mts`, `.cts`) |

A language that merely exists in the repository does not count. If a task touches several, load each as you reach its code.

## How to Use

Invoke once at the start of a session or task. Having a skill's name in a table is not the same as having its guidance: invoke the skill before applying it.

## The Standard

These skills together define what "good" looks like for software development:

- Requirements are clear and testable before work begins
- Plans are explicit and decomposed before code is written
- Architecture has clean boundaries and an intentional dependency direction
- Code is readable, focused, and avoids premature abstraction
- Security is built in, not bolted on
- Performance work is driven by measurement
- Failure is expected and handled by design
- Quality is maintained by tests, review, and observability — not hope
- Bugs are diagnosed to root cause before any fix is attempted
- Fixes are minimal, complete, and verified
- Reviews are thorough, professional, and actionable
- PRs are clear, scoped, and respectful of reviewers' time
- All writing is plain, concise, and reader-first

## Red Flags

- Loading a language skill for a language you are not working in
- Implementing a non-trivial change before `good:good-requirements` has surfaced what's actually needed
- Writing non-trivial code before `good:good-plan` has made the approach explicit
- Applying a fix without `good:good-debug` having found the root cause
- Merging without `good:good-review` having checked correctness, security, and design
- Opening a PR without reading your own diff and running the `good:good-pr` checklist
