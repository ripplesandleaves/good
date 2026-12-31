---
name: good-swift
description: Use when writing, reviewing, or refactoring Swift code — to apply high-impact principles for safe concurrency, optionals, and memory management
---

# Good Swift

## Core Principle

**Let the type system and concurrency checker prove it safe; don't override them.** Apply alongside `good:good-code`.

## Actors Are Reentrant

State can change across every `await`.

```swift
// ❌ Two callers both miss the cache and fetch twice
func load(_ url: URL) async throws -> Data {
    if let data = cache[url] { return data }
    let data = try await fetch(url)
    cache[url] = data
    return data
}

// ✅ Record the work before suspending
func load(_ url: URL) async throws -> Data {
    if let task = tasks[url] { return try await task.value }
    let task = Task { try await fetch(url) }
    tasks[url] = task
    do { return try await task.value }
    catch { tasks[url] = nil; throw error }
}
```

## Concurrency

- `@unchecked Sendable`, `nonisolated(unsafe)` and `assumeIsolated` need a real, stated invariant, not just a failing build
- Prefer `async let` and task groups. `Task {}` is not cancelled for you: keep the handle and handle its errors.
- Cancellation is cooperative: call `Task.checkCancellation()` in long work, and don't let `try?` or a broad `catch` hide it
- Resume a continuation exactly once on every path
- Never block on a semaphore or sync I/O in async code
- Check the module's isolation settings before assuming where async code runs. Use `@concurrent` (6.2+) to move heavy work off the caller's actor.

## Types and Memory

- No `!`, `try!` or `as!` on runtime data: use `guard let`, `try` or `as?`
- Model states as enums with associated values; switch on your own enums without `default`
- Break retain cycles: `[weak self]` in stored or long-running closures and tasks, `weak` delegates
- `unowned` only when the lifetime is provably longer
- Never let a pointer escape its `withUnsafe…` closure

## Before Done

```bash
swift build
swift test                            # add --sanitize=thread after concurrency changes
swift format lint --strict -r .       # if the project uses swift-format
```

Xcode projects use `xcodebuild test` with the project's scheme.

## Red Flags
- `@unchecked Sendable` added to silence an error
- `!` or `try!` on network, file or user data
- State checked before an `await` and assumed afterwards
- A `Task {}` whose handle and errors are both dropped
- `DispatchSemaphore.wait` near `async` code
