**Levels**  
- Unit — operator laws & properties  
- Integration — chains across schedulers; virtual time  
- Model-check (selective) — backpressure/cancel state machines  
- Fuzzing — input storms for deadlock/livelock resistance

**Harness**  
- Virtual scheduler (manual time)  
- Golden traces (fixture diffs)  
- BDD naming (Given/When/Then), stable RNG seeds

**Coverage**  
- Exercise error, cancel, and demand-starved paths explicitly.