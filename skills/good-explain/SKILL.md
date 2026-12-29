---
name: good-explain
description: Use when asked to explain a concept, code, error, or decision — to start simple in plain language, then go deeper one step at a time as the reader follows
---

# Good Explain

## Core Principle

**Start simple. Go one step deeper only when the reader is ready.**

Write with `good:good-writing`: short sentences, everyday words.

## The Ladder

Give one level per reply, then stop.

| Level | Give | Leave out |
|-------|------|-----------|
| 1. Gist | What it is and why it matters, in 2-4 sentences. One analogy if it helps. | Jargon, edge cases, code |
| 2. How it works | The main parts and how they connect, with one small example | Internals, exceptions |
| 3. Details | Real code or mechanics, proper terms defined on first use | Rare cases |
| 4. Depth | Trade-offs, edge cases, failure modes, alternatives | Nothing relevant |

```
# ❌ Level 1
"A mutex is a synchronization primitive enforcing mutual exclusion."

# ✅ Level 1
"A mutex is like the key to a single bathroom. Only the person holding it
gets in. Everyone else waits. It stops two parts of a program from changing
the same thing at once."
```

## Each Turn

- End with a short check and a choice: "Make sense? Go deeper, or try it another way?"
- Acknowledged: move down one level. Build on what was said; don't repeat it.
- Confused: stay on the level. Use a new angle or example, not the same words.
- Asked about one part: go deeper on that part only.
- Asked for full detail, or already fluent: skip to the level that fits.

## Explaining Code

Read the code first. Start with its purpose, then the flow, then the lines that matter. If you are inferring intent, say so.

## Red Flags
- Everything delivered in the first reply
- A term used before it is defined
- Going deeper without any sign the reader followed
- Simplifying until it is wrong
- Explaining code you haven't read
