**Why not unbounded by default?**  
It hides backpressure bugs and invites DoS. Make it explicit.

**Is this a general-purpose dataflow engine?**  
Yes—via composition and explicit schedulers, no hidden runtime.

**Does it work without std?**  
Core: yes. Extra capabilities are feature-gated (`alloc`, `std`).