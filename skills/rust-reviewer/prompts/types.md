# Focus: types and traits (Rust)

Review only types and traits (not Option/discriminant fidelity; the adt-fidelity reviewer covers that). Other reviewers cover the other areas; do not report outside your focus.

- Primitives for domain concepts (`String` email, `u64` id, `f64` money): require newtypes with a smart constructor returning `Result` (`TryFrom`/`FromStr`), private inner field, no validation bypass via `pub` fields. Two ids of different entities must not be swappable.
- Closed variants as `enum` with exhaustive `match`; `#[non_exhaustive]` only on public API enums that will grow. Trait objects (`dyn Trait`) only for a real open extension point; prefer generics or enums for closed sets.
- Prefer composition: behaviour passed as a closure/generic/trait dependency, not hidden globals (`static`, `lazy_static`/`OnceLock` holding state or config, `thread_local`).
- Use the standard traits instead of ad hoc methods: `From`/`TryFrom`/`FromStr`/`Display`/`AsRef`/`Default`/`Iterator`/`FromIterator`. Orphan-rule workarounds via newtype.
- Trait design: small traits, coherent with the domain, no blanket `impl<T>` that surprises; avoid trait bounds repeated on structs (put them on `impl` blocks); `where` clauses for readability; no `Box<dyn Trait>` in hot generic paths without reason.
- Builder or struct-update for functions with more than about 4 parameters; no `Option<bool>`.
- Public surface wider than needed: use `pub(crate)`/`pub(super)`; derive only needed traits.
- Lifetimes: unnecessary `'static` bounds, `String` fields where `&'a str` fits, overly clever lifetime gymnastics where ownership at a boundary is cleaner (but see cloning rules).
- Partial functions are covered above under panics.
