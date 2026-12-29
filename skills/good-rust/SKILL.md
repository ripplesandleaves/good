---
name: good-rust
description: Use when writing, reviewing, or refactoring Rust code — to apply high-impact principles for safety, clarity, and idiomatic design
---

# Good Rust

## Core Principle

**Let the compiler catch mistakes.** Apply alongside `good:good-code`.

## Make Invalid States Unrepresentable

```rust
// ❌ Allows connected with no session
struct Conn { connected: bool, session: Option<Session> }

// ✅ Cannot
enum Conn { Disconnected, Connected(Session) }
```

- Newtypes for values that must not be mixed: `UserId(u64)`
- Parse into a validated type once, at the boundary
- Match your own enums without `_`, so new variants fail to compile until handled

## Errors

- Return `Result` and use `?`. Panic only for bugs.
- No `unwrap()` in production paths. Use `expect("why this cannot fail")` for true invariants.
- Libraries expose typed errors (`thiserror`); applications add context (`anyhow`)
- Untrusted input: `get(i)` over `[i]`, `checked_add` over `+`

## Ownership

- Accept borrows: `&str` over `&String`, `&[T]` over `&Vec<T>`
- Take ownership when you need to keep the value
- A `clone()` added only to silence the borrow checker is a design hint
- Reach for `Rc<RefCell<T>>` or `Arc<Mutex<T>>` only when sharing is real

## Unsafe and Async

- Avoid `unsafe`. When required, keep it small, wrap it in a safe API, and add a `// SAFETY:` comment proving it is sound.
- Don't block an async executor: use async I/O or `spawn_blocking`
- Don't hold a `std::sync::Mutex` guard across `.await`

## Before Done

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## Red Flags
- `unwrap()` on input, I/O, or network results
- `unsafe` without a `// SAFETY:` comment
- Booleans and `Option`s that must be kept in sync by hand
- `String` used as an error type in a public API
- `#[allow(...)]` with no reason given
