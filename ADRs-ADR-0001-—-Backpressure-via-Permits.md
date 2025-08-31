# ADR-0001 — Backpressure via Permits
**Status:** Proposed

## Context
Consumers need to bound work; producers must not overshoot demand.

## Decision
- Introduce `Demand` with permit counts (and explicit `Unbounded` opt-in).
- All operators must honor permits; emissions decrement permits.
- Policies: `BufferBounded(n)`, `DropOldest`, `DropLatest`, `Throttle`, `Sample`, `Window`.

## Consequences
Deterministic resource use; composable flow-control operators.

## Notes
Virtual-time tests MUST include starved-demand scenarios.
