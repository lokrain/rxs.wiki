# Core Concepts

- **Observable** — a recipe for a (possibly finite) sequence: items → (error|complete).
- **Observer** — receives `next / error / complete`.
- **Subscription** — RAII cancel handle; idempotent.
- **Backpressure** — consumers authorize work via permits.
- **Cold vs Hot** — per-subscriber vs shared emission.
- **Subject** — both an Observer and an Observable.
- **Scheduler** — local/shared/virtual time execution.
