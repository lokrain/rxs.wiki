# Architecture

## Layering
- **rxs-core** — traits: `Observable`, `Observer`, `Subscription`; demand permits; scheduler traits; **no_std**.
- **rxs-alloc** (opt) — bounded queues, replay caches.
- **rxs-std** (opt) — threads, timers, OS schedulers.
- **rxs-async** (opt) — `Future`/`Stream` interop.
- **rxs-ops** — operators.
- **rxs-subjects** — subjects (unicast/multicast/replay).
- **rxs-test** — virtual time, golden traces, model helpers.

## Data Flow
Producer → `Observable::subscribe(observer, demand)` → operators → (optional) scheduler hop → consumer.  
Demand flows upstream via permits; cancellation flows downstream via subscription.

## Core Signatures (illustrative)
```rust
pub trait Observer<Item, Err> {
    fn next(&mut self, item: Item);
    fn error(&mut self, err: Err);
    fn complete(&mut self);
}

pub trait Observable<Item, Err> {
    type Sub: Subscription;
    fn subscribe<O: Observer<Item, Err>>(self, observer: O, demand: Demand) -> Self::Sub;
}
```
