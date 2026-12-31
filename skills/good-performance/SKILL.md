---
name: good-performance
description: Use when writing or reviewing code where speed, memory, or scale matter, or when something is slow — to apply high-impact principles for finding and fixing the costs that count
---

# Good Performance

## Core Principle

**Measure first, then fix the biggest cost.** Apply alongside `good:good-code`.

## Measure

1. State the symptom and the target
2. Profile to find where the time or memory goes
3. Change one thing and re-measure on the same workload
4. Revert if the gain doesn't justify the complexity

## No I/O Per Item

```python
# ❌ One query per order
for o in orders:
    o.customer = db.get_customer(o.customer_id)

# ✅ One query for all of them
customers = db.get_customers({o.customer_id for o in orders})  # keyed by id
for o in orders:
    o.customer = customers[o.customer_id]
```

Watch for hidden ones, such as ORM lazy loading.

## Design for Real Sizes

- Check complexity against production `n`: a nested scan is instant in tests
- Stream or paginate large data instead of loading it all
- Check query plans at production-like volume; index for real access patterns, since every index slows writes
- Keep slow I/O and heavy compute off the UI thread and event loop

## Latency

- Spend effort on the slowest layer: a network round trip dwarfs a memory access
- Judge by percentiles (p95, p99), not averages
- Fan-out amplifies the slow tail: one request waiting on 100 calls will often hit a slow one

## Caching

- Fix the underlying work first
- Decide the size limit, expiry and invalidation up front
- Make sure the system survives a cold or failed cache

## Red Flags
- "This should be faster", with no before and after numbers
- A query, RPC or file read inside a loop
- Loading an entire table or file when a slice would do
- A cache added before anyone profiled the slow path
- Performance judged only on toy data or averages
