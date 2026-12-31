---
name: good-robustness
description: Use when writing or reviewing code that calls anything that can fail, shares state, persists data, or rolls out changes — to apply high-impact principles for surviving failure without outages or data loss
---

# Good Robustness

## Core Principle

**Assume it will fail halfway, and decide what happens next.** Apply alongside `good:good-code`.

## Remote Calls

A timeout means the outcome is unknown, not that it failed.

```python
# ❌ No timeout, immediate retry: a lost response charges twice
for _ in range(3):
    try:
        return api.charge(total)
    except NetworkError:
        pass

# ✅ Bounded attempts, one key per operation, backoff with jitter
for attempt in range(3):
    try:
        return api.charge(total, idempotency_key=order.payment_key, timeout=5)
    except TransientError:
        if attempt == 2:
            raise  # still unknown: reconcile using the same key
        sleep(random.uniform(0, 2 ** attempt))
```

- Every call that leaves the process has a timeout, inside an overall deadline
- Retry only transient errors, and side effects only if idempotent
- Retry at one layer: check whether the SDK already does

## State and Data

- Assume a crash between any two writes: use a transaction, an outbox, or a resumable, reconcilable process
- Make check-then-act atomic: constraint, conditional update, lock or version check. A transaction alone may not be enough.
- Don't overwrite important files in place: write a temp file, sync it, rename it over, sync the directory
- Messages can arrive twice: deduplicate

## Limits and Lifecycle

- Bound queues, concurrency, caches, payloads and result sets. When full, reject or slow the producer.
- Release what you acquire on every path, including cancellation
- On shutdown, stop taking work and drain. Recovery must still work after a hard kill.
- Handle empty, missing, oversized and overflowing data. One bad record must not crash-loop the service.

## Change

- Treat config, flags and generated files like code: validate, stage, keep the last good version
- Schema and format changes must work with the version still running: expand, migrate, then contract

Test the failure paths, not only the happy one.

## Red Flags
- A network, database or subprocess call with no timeout
- Retrying a create, charge or send with no idempotency key
- Retries nested across client, SDK and service
- Two writes that must both happen, with nothing to finish or undo them
- A config or schema change that reaches everything at once
