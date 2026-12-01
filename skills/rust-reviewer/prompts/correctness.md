# Focus: correctness (Rust)

Review only correctness. If clippy output is provided in the extra context files, use it as evidence. Other reviewers cover the other areas; do not report outside your focus.

- Illegal states representable: two fields that must agree, `Option` pairs that are both-or-neither, empty `Vec` that must not be empty (newtype or `(T, Vec<T>)`), stringly-typed enums. Also the sibling-discriminant smell (the adt-fidelity reviewer covers it in depth): an `Option<T>` field whose presence depends on another field's value. Hunt for it deliberately, it is easy to read past.
- Success that hides failure: `unwrap_or_default()`, `.ok()`, `let _ =`, `if let Ok(..)` that drops the `Err`, broad error mapping that turns every failure into "not found"/"already done".
- Panics in non-test code: `unwrap`, `expect`, `[i]` indexing, slicing, integer `as` casts, arithmetic overflow, `unreachable!`/`todo!`/`unimplemented!`, `RefCell` double borrow. Require `?`, `get`, `try_from`, `checked_*`/`saturating_*`.
- Error handling: `Box<dyn Error>`/`anyhow` in library code (use a `thiserror` enum), errors flattened to `String`, lost source (`map_err(|_| ...)` without `#[source]`/`#[from]`), one failure logged several times.
- `unsafe`: every block needs a `// SAFETY:` justification and a minimal scope; flag any that safe code could replace.
- Retry/timeouts: what is retried, is it idempotent, are timeouts bounded.
- Per-item failure with global effect: does one bad item abort unrelated items, and is that intended?
- PII or secrets in `Debug`/`Display` output, error messages, logs (`#[derive(Debug)]` on credential-bearing structs).
- Unvalidated numeric/time conversions, `SystemTime` arithmetic that can panic, `Duration` subtraction.
