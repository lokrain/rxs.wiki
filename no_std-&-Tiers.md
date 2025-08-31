# no_std & Tiers

**Tier 0 (no_std)** — core traits, demand, subscription, scheduler traits  
**Tier 1 (+alloc)** — bounded buffers, lock-free MPSC, replay caches  
**Tier 2 (+std)** — threads, timers, OS clocks

**Features (example):**
- `default = ["std"]`
- `alloc` enables heap-backed operators
- `std` enables OS schedulers/time
- `nightly` gates experiments

Guideline: keep APIs coherent across tiers; no implicit global allocs in core.
