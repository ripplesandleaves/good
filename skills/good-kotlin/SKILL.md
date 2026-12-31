---
name: good-kotlin
description: Use when writing, reviewing, or refactoring Kotlin code — to apply high-impact principles for coroutine safety, null safety, and idiomatic design
---

# Good Kotlin

## Core Principle

**Respect cancellation and keep nullability honest.** Apply alongside `good:good-code`.

## Never Swallow Cancellation

```kotlin
// ❌ Cancellation is logged as a failure and the coroutine carries on
try { repo.sync() } catch (e: Exception) { log(e) }

// ✅ Cancellation propagates
try { repo.sync() }
catch (e: CancellationException) { throw e }
catch (e: Exception) { log(e) }
```

- `runCatching` and `catch (e: Throwable)` swallow it too
- `withTimeout` throws a subclass of it: use `withTimeoutOrNull` to handle a timeout

## Coroutines

- Launch in `coroutineScope`, `supervisorScope` or a scope that something cancels, not `GlobalScope`
- A failing child cancels its parent and siblings; `supervisorScope` keeps independent children apart
- `try` around `launch` does not catch what happens inside it
- Suspend functions must be safe to call from the main thread: wrap blocking work in `withContext`, with an injected dispatcher
- No `runBlocking` inside coroutine code
- Cancellation is cooperative: call `ensureActive()` in CPU-bound loops
- Suspending cleanup in `finally` needs `withContext(NonCancellable)`
- Guard shared mutable state with `Mutex`, atomics or confinement. `@Volatile` does not make `x++` safe.

## Types

- No `!!`: use `?:` or `requireNotNull` with a message. For casts, prefer `as?` to `as`
- Java return values have unchecked nullability: declare `T` or `T?` at the boundary
- `when` over sealed types and enums without `else`, so new cases fail to compile
- Expose `StateFlow` and `List`, keeping the mutable versions private

## Before Done

```bash
./gradlew check          # compile checks and tests
./gradlew ktlintCheck    # if configured
./gradlew detekt         # if configured
```

## Red Flags
- `!!`
- `runCatching` around a suspend call
- `catch (e: Exception)` in suspend code with no cancellation rethrow
- `GlobalScope`, or a new `CoroutineScope` that nothing cancels
- `runBlocking` or `Thread.sleep` in a suspend function
