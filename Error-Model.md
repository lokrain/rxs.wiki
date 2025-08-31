# Error Model

## Libraries
- Prefer typed error enums; avoid panics for recoverable cases.
- Constructors & pull-style APIs return `Result`.

## Streams
- An observable may terminate with `error(E)` exactly once.
- `on_error_resume_next` converts terminal errors into alternate streams.

## Infallible
- Use `core::convert::Infallible` for streams guaranteed not to error; eliminates branching.
