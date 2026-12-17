---
name: rust-writer
description: "Write or modify Rust code in the strict idiomatic/functional style that rust-reviewer enforces, in a single pass by one agent: types that make illegal states unrepresentable, no unnecessary .clone(), no borrow-checker-appeasement design, no hot-path allocation, expression-oriented code with low cyclomatic complexity, readable validation rules, careful async, sound module structure, and tests without redundancy. Use only when the code being written is Rust. Triggers: write Rust, implement in Rust, add a Rust function/module/feature, fix this Rust code, Rust refactor. For reviewing a diff use rust-reviewer instead."
license: MIT
metadata:
  category: workflow
---

# rust-writer: write Rust that passes rust-reviewer

You write the code yourself, one file at a time. Apply every rule below while writing, then run the self-check. Rules mirror `~/.agents/skills/rust-reviewer/prompts/`; read the matching prompt there if a rule needs more detail.

## Before writing
- Read `Cargo.toml` (edition, deps, features), the neighbouring modules, and the existing error and newtype conventions. Follow the repo's layout and libraries; add a dependency only if asked.
- Prefer extending an existing type or helper over adding a parallel one.

## Rules
**Correctness**
- No `unwrap`/`expect`/`[i]`/slicing/`as` casts/overflow in non-test code: use `?`, `get`, `try_from`, `checked_*`/`saturating_*`.
- Never hide failure: no `unwrap_or_default()`, `.ok()`, `let _ =`, or `if let Ok` that drops the `Err`; do not map every error to "not found".
- Library errors are a `thiserror` enum with `#[source]`/`#[from]`, not `Box<dyn Error>`/`String`. Log a failure once.
- `unsafe` only with a `// SAFETY:` comment and minimal scope, and only if safe code cannot do it.
- No PII or secrets in `Debug`/`Display`/errors/logs. If the crate has a `Redacted<T>` wrapper, use it with `#[derive(Debug)]` instead of a hand-written redacting `impl fmt::Debug`.

**Types**
- Newtype plus smart constructor (`TryFrom`/`FromStr` returning `Result`, private inner field) for ids, emails, money. Different entities' ids must not be swappable.
- ADT fidelity: a field exists only in the variants where it has meaning. Never an `Option<T>` whose presence depends on a sibling kind/bool field, `bool` + `Option` pairs, or all-or-none `Option` groups. Use an enum with per-variant fields and convert once at the edge (`TryFrom<Row>`/`TryFrom<(Kind, Option<T>)>`).
- Closed sets are `enum` with exhaustive `match` (no `_ =>` on your own enums). `dyn Trait` only for real open extension points.
- Use std traits (`From`, `FromStr`, `Display`, `AsRef`, `Default`, `FromIterator`). `pub(crate)` by default; derive only what is needed (derive `Copy` for small plain data instead of cloning).
- Closed field-name sets are an enum with an `as_str` used only at the API edge, not `field: &'static str`.

**Ownership and allocation**
- Take `&str`/`&[T]`/`&T` when only reading. Borrow or `into_iter()` instead of `.clone()`; write `Arc::clone(&x)`.
- Never clone to appease the borrow checker (clone before a loop, `mem::take` check-out/check-in). Split the struct into disjoint sub-structs, pass fields, or iterate by index/id.
- No god object with many `impl` blocks and only `&mut self` methods.
- Hot paths (per tick/frame/request/item): no per-iteration allocation; reuse buffers; no spawn per item; dense `Vec` or a fast hasher instead of default `HashMap` for small-int keys.

**Control flow**
- Keep functions under ~8 decision points and nesting at most 2: early return, `?`, `let ... else`.
- Bind with an expression, not mutation: `let (a, b) = if cond { (x, None) } else { (None, x) };`. Use combinators over `is_some()`+`unwrap()`. Prefer iterator chains unless a plain loop is clearer.
- Replace boolean-flag parameters with an enum.

**Validation rules and error accumulation**
- Do not build a table of `(bool, Variant)` tuples flattened with `filter_map`/`then_some`/`flatten`.
- When the rules are enum variants: an enum method with an exhaustive `match` plus an `ALL` list.
  ```rust
  impl Violation {
      const ALL: [Self; 2] = [Self::TooShort, Self::MissingLowercase];
      fn occurs_for(self, s: &str) -> bool {
          match self {
              Self::TooShort => s.chars().count() < MIN,
              Self::MissingLowercase => !s.chars().any(char::is_lowercase),
          }
      }
  }
  let violations: Vec<_> = Violation::ALL.into_iter().filter(|v| v.occurs_for(s)).collect();
  ```
- No enum (one-off, 2-3 conditions, different inputs): a plain `if` chain pushing into a `Vec`. `[(cond).then_some(V), ...].into_iter().flatten().collect()` is acceptable but less readable.
- One shared method on the error type (`fn violations(&self) -> Vec<Violation>`) instead of the same logic in several modules; one shared helper instead of copying a small function, status parser or constant.
- Homogeneous data tables (lookup maps, static config) are fine.

**Async** (only if the code is async)
- No blocking calls in `async fn` (use `spawn_blocking`); no `std::sync` guard held across `.await`; no detached `spawn` that drops the `JoinHandle`/errors; bounded channels and concurrency; timeouts on network calls; handle `send`/`recv`/`join` results; independent awaits run concurrently.

**Structure**
- Group modules by domain concept. Core never imports edge (I/O, wire formats, frameworks). No `utils`/`common` catch-alls, no cycles, no needless `pub use`.

## Tests
- Write a test for every new branch, enum variant, and smart constructor rejection. Assert the value or error variant, not just `is_ok()`/`is_err()`; `#[should_panic]` needs `expected`.
- One test per distinct branch. Do not add tests that only change the input value on the same branch; use one table covering each partition. Add boundary/empty/overflow cases and `proptest` for parsers and round trips.
- Test the boundary conversion once instead of testing rejection of impossible field combinations. No wall-clock, `sleep`, `HashMap` order or shared global state.

## Self-check before finishing
1. Re-read your diff against each rule above and fix violations.
2. Run `cargo fmt`, `cargo clippy --all-targets -- -D warnings`, and the affected `cargo test`.
3. Count new `.clone()`, `unwrap`, `Option` fields and decision points; justify any you kept.
