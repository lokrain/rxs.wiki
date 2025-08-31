1. Run preflight: fmt, clippy (pedantic), deny, audit, tests.
2. Add tests for error, cancel, and backpressure behaviors.
3. Update ADR Index if contracts change.
4. Document operator laws and edge cases.

House style: `#![forbid(unsafe_code)]` in core; `#![deny(missing_docs)]` in public crates.