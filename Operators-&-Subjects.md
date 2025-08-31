# Operators & Subjects

## Core Operators
- Creation: `just`, `empty`, `error`, `from_iter`, `defer`
- Transform: `map`, `filter`, `scan`, `flat_map`(bounded), `concat_map`
- Flow: `buffer(n)`, `window(n|time)`, `sample`, `take`, `skip`, `distinct_until_changed`
- Merge/Join: `merge`, `concat`, `zip`, `combine_latest`(bounded)
- Time (std/alloc): `debounce`, `throttle`, `interval`, `timeout`
- Error: `catch`, `retry(backoff)`, `on_error_resume_next`

## Subjects
- **UnicastSubject** — one subscriber, minimal overhead.
- **MulticastSubject** — fan-out with backpressure coordination.
- **ReplaySubject (bounded)** — window/size constrained, deterministic.
