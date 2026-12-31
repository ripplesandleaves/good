---
name: good-javascript
description: Use when writing, reviewing, or refactoring JavaScript or TypeScript code — to apply high-impact principles for async correctness, runtime safety, and type honesty
---

# Good JavaScript

## Core Principle

**Every promise has an owner, and outside data is unknown until checked.** Apply alongside `good:good-code`.

## Async

```ts
// ❌ Returns before saving; a rejection goes unhandled
items.forEach(async (item) => save(item));

// ✅ Waits and reports failure
await Promise.all(items.map((item) => save(item)));
```

- Await, return or `.catch` every promise
- `Promise.all` rejects early but the rest keep running: use `allSettled` when every outcome matters
- Limit concurrency over large lists
- `fetch` resolves on 404 and 500: check `res.ok`
- Set timeouts (`AbortSignal.timeout(ms)`) and pass `signal` through

## Types (TypeScript)

- Types are erased: parse `res.json()`, `JSON.parse` and other input as `unknown`, then validate
- `as`, `!` and `any` check nothing at runtime
- Keep `strict` on; consider `noUncheckedIndexedAccess`
- Make unions exhaustive with a `never` check
- Node's built-in TypeScript support does not type check and ignores `tsconfig.json`

## Language Traps

- `??` for defaults: `||` also replaces `0`, `""` and `false`
- `sort`, `reverse` and `splice` mutate; default `sort` compares as strings
- Large IDs and money lose precision as `number`: use strings, `bigint` or integer minor units
- Throw `Error` objects and chain with `{ cause }`

## Before Done

Prefer the project's scripts and package manager. Typical checks:

```bash
npx tsc --noEmit                  # tsc -b with project references
npx eslint . --max-warnings 0     # enable no-floating-promises
npx prettier --check .
npm test
```

## Red Flags
- `forEach(async`
- A promise with no `await`, `return` or `.catch`
- `as any` or `@ts-ignore` to get a green build
- `res.json()` without checking `res.ok`
- An empty `.catch`
