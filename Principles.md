# Principles

- **Determinism by Default** — same inputs → same outputs, including scheduling and cancellation.
- **Zero-Cost Abstractions** — no hidden allocations unless explicit.
- **no_std-first** — core works without `std`.
- **Backpressure Is Mandatory** — demand/permit tokens everywhere.
- **Composability > Magic** — operators are small, orthogonal, testable.
- **Safety Before Cleverness** — RAII cancellation, explicit invariants.
- **Observability Without Cost** — tracing hooks compile out.
- **Predictable Errors** — typed errors in libs, contextual errors in bins.

*Non-goals:* kitchen-sink FRP; global hidden runtimes.
