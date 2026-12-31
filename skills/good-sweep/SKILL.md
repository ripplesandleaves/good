---
name: good-sweep
description: Use when auditing an existing codebase for security, performance, and robustness issues — to find, prioritize, and fix the highest-impact problems proactively
---

# Good Sweep

## What It Does

A workflow, not a checklist: what to look for lives in `good:good-security`, `good:good-performance`, and `good:good-robustness`.

Orchestrates a parallel subagent scan of an existing codebase, triages findings by severity, and fixes the top issues worth fixing. Accepts an optional count: `/good:good-sweep 5` fixes the top 5 qualifying issues. Without a count, fixes all critical and high issues; medium issues are fixed only when a count reaches them.

## Severity Model

Priority = **blast radius × likelihood**. Only medium or higher severity is ever fixed; lower-severity findings are reported.

| Severity | Definition | Fix when |
|----------|------------|----------|
| **Critical** | Full compromise, data loss or corruption, or an outage, reachable in normal operation | Immediately |
| **High** | Needs specific conditions; significant exposure, disruption, or degradation for many users or sensitive data | This sprint |
| **Medium** | Needs uncommon conditions; limited impact on individual users or low-sensitivity data | Next cycle |
| *Low / Info* | Theoretical; negligible real-world impact | Not in scope |

For security findings, CVSS 3.1 is a guide: Critical ≥ 9.0, High 7.0–8.9, Medium 4.0–6.9.

**Performance evidence bar:** fix only what has a measurement, or a cost that clearly grows without bound on a realistic path. Otherwise report it and suggest what to measure.

## Phase 1: Scan (Parallel Subagents)

Spawn three subagents simultaneously. Each invokes its skill and applies it across the codebase:

| Subagent | Skill |
|----------|-------|
| Security | `good:good-security` |
| Performance | `good:good-performance` |
| Robustness | `good:good-robustness` |

Each returns a list of issues with: file path, line range, severity, blast radius estimate, likelihood, evidence, and a one-line description.

## Phase 2: Triage

1. Merge findings from all three subagents; deduplicate overlaps
2. Rank by severity, then blast radius, then likelihood
3. **Diminishing returns check:** If nothing meets the bar (high without a count, medium with one), report the full list with reasoning and stop — the cost of fixing issues below the bar (PR noise, regression risk) exceeds the benefit
4. Apply the count: take the top N issues from the ranked list

Do not attempt to fix issues where the root cause is architectural (wrong boundaries, circular dependencies, shared mutable global state). Flag these with a note and skip them — architectural sweeps require `good:good-architecture` and deliberate design work, not point fixes.

## Phase 3: Fix

For each selected issue, one at a time — never batch:

1. **Diagnose** — apply `good:good-debug`: understand root cause before writing a line of code; confirm it is real (exploitable, reproducible, or measured), not just a pattern match
2. **Fix** — apply `good:good-fix`: minimal complete fix; no refactoring, no cleanup of adjacent code
3. **Quality check** — apply `good:good-code`: fix must not introduce its own smell or reduce clarity
4. **Verify** — run tests; confirm the fix passes and does not regress anything. For performance, measure before and after

If a fix attempt reveals the root cause is deeper than it appeared (requires changing more than 2–3 call sites, or touches core abstractions), stop. Flag it as architectural and move to the next issue.

## Phase 4: Communicate

Apply `good:good-review` — read the full diff before opening a PR, as a reviewer would. Catch anything that looks worse from the outside than it did while writing.

Apply `good:good-pr` to write the description:
- What was found, what was fixed, and why each was prioritized
- Severity and blast radius of each fix
- How each fix was verified
- What was found but not fixed, and why (too architectural, below the bar, or outside the count)

## Diminishing Returns

**Skip an issue and report it when:**

- Fixing it requires architectural change
- The blast radius of the fix (risk of regression) exceeds the blast radius of the issue

**Stop when:**

- All remaining issues are below the bar: high without a count, medium with one
- The count has been reached

## Red Flags
- Fixing an issue based on code pattern alone without confirming it is real
- Optimizing without a measurement or a clearly unbounded cost
- Batching multiple issue fixes into a single commit
- Skipping `good:good-debug` because "the fix is obvious"
- Treating architectural root causes as point fixes
- Fixing low-severity issues when medium-or-higher ones remain unfixed
