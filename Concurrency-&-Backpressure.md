# Concurrency & Backpressure

## Backpressure (Permits)
- Downstream requests N → upstream decrements per emission.
- **Policies**: `BufferBounded(n)`, `DropOldest`, `DropLatest`, `Throttle`, `Sample`, `Window`.

## Cancellation
- Cooperative; check `is_cancelled()` at safe points.
- Composite subscriptions propagate to children.

## Schedulers
- **Local** — same-thread micro-queues.
- **Shared** — work-stealing with fairness tokens.
- **Virtual** — deterministic tests; manual time advance.

## Ordering
- Preserved intra-chain unless parallelized.
- No cross-chain guarantees without orchestration.

## Parallel Patterns
- `parallel_map` bounded in-flight; `merge_bounded`; shard-aware `group_by`.
