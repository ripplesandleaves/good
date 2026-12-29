---
name: good-go
description: Use when writing, reviewing, or refactoring Go code — to apply high-impact principles for simplicity, error handling, and safe concurrency
---

# Good Go

## Core Principle

**Simple and obvious beats clever.** Apply alongside `good:good-code`.

## Errors

```go
// ❌ Logged and returned, no context
if err != nil {
    log.Println(err)
    return err
}

// ✅ Handled once, with context
if err != nil {
    return fmt.Errorf("load config %s: %w", path, err)
}
```

- Never discard an error with `_` without a reason
- Check with `errors.Is` and `errors.As`, not string matching
- `panic` is for bugs, not expected failures

## Concurrency

- Every goroutine needs a known way to stop, and someone who waits for it
- Pass `context.Context` as the first argument to anything that blocks or does I/O
- `defer cancel()` after creating a cancellable context
- Guard shared state with a mutex, or give it one owner and use channels
- Only the sender closes a channel
- Prefer synchronous functions; let the caller add concurrency

## Design

- Define small interfaces where they are used; return concrete types
- Don't add an interface until something needs it
- Make the zero value useful
- Pass dependencies in; avoid mutable globals and `init()` side effects
- Package names say what they provide: not `util` or `common`

## Resources

- `defer resp.Body.Close()` right after the error check
- Set timeouts: `http.DefaultClient` and `http.ListenAndServe` have none

## Before Done

```bash
gofmt -l .
go vet ./...
go test -race ./...
```

## Red Flags
- `_ = err` or an unchecked error
- A goroutine with no exit path
- `context.Context` stored in a struct
- `time.Sleep` used to synchronize
- An interface with one implementation and no consumer that needs it
