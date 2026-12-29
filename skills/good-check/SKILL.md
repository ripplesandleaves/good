---
name: good-check
description: Use when facing a decision or an unclear direction — to ask focused questions, with options and a recommendation, until there is high confidence in the choice
---

# Good Check

## Core Principle

**Keep asking until the decision is sound and the direction is clear. Only ask what could change the answer.**

## Before Asking

Look up what you can: code, docs, history. Ask only for what the user alone knows, such as goals, constraints, priorities and risk appetite.

## Each Question

- One at a time, biggest unknown first: goal, then constraints, then approach
- 2-4 distinct options, each with its trade-off
- A recommendation and why
- Room for an answer you didn't list

Use a question tool if there is one.

```
# ❌ Minor and open-ended
"What should we name the config file?"

# ✅ Changes the design
"Who needs to read this data?
 A) Only this service (recommended: simplest, easy to change later)
 B) Other internal services: needs a stable API
 C) Customers: needs versioning and access control"
```

## Listen

- Test answers: flag contradictions and risky assumptions plainly
- Disagree when you should, then respect the user's call
- Settle small details with a sensible default and say which

## When to Stop

Stop when all are true:

1. The goal and what success looks like are clear
2. Key constraints are known
3. The main alternatives were weighed
4. The biggest risk is named and accepted or handled
5. No open question would change the direction

Then summarize: **Decision, why, rejected options, risks, next step.** Ask the user to confirm before acting on it.

## Red Flags
- A list of questions all at once
- Options with no recommendation
- Asking about things that barely matter or that you could look up
- Stopping while a major unknown remains
- Asking on after the direction is clear
