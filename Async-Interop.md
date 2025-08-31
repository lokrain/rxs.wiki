- **From Stream** — `Observable::from_stream` (bounded adapter).
- **To Stream** — `into_stream()` maps demand to wakers without unbounded buffers.
- **From Future** — emits once then completes.
- **Executors** — inject handles (no hard tokio dependency).

Determinism: avoid implicit unbounded channels at async boundaries.