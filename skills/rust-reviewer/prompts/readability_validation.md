# Focus: readability of validation rules and error accumulation (Rust)

Review only how validation rules, validators, violation/error accumulators and their supporting helpers are written, and only in code the diff adds or changes. Other reviewers cover correctness, ownership, general control flow, types and tests; do not report outside your focus. Never report untouched legacy code.

## Over-engineered rule tables (medium severity: MAJOR, a must-fix when it is new code in the diff; never report untouched legacy code)
Smell: an array of `(bool, X)` tuples flattened with `filter_map`/`then_some`/`flatten` only to `collect` violations or errors into a `Vec`.
```rust
// before
let checks = [(n < MIN, Violation::TooShort), (n > MAX, Violation::TooLong),
              (!s.chars().any(char::is_lowercase), Violation::MissingLowercase)];
let violations: Vec<_> = checks.into_iter().filter_map(|(v, r)| v.then_some(r)).collect();
```
Preferred fix, when the rules are (or can sensibly be) enum variants: an enum method with an exhaustive `match` plus an `ALL` list. Adding a variant forces its rule to be defined, each rule sits next to its name, no parallel table to keep in sync.
```rust
impl Violation {
    const ALL: [Self; 3] = [Self::TooShort, Self::TooLong, Self::MissingLowercase];
    fn occurs_for(self, input: &str) -> bool {
        match self {
            Self::TooShort => input.chars().count() < MIN,
            Self::TooLong => input.chars().count() > MAX,
            Self::MissingLowercase => !input.chars().any(char::is_lowercase),
        }
    }
}
let violations: Vec<_> = Violation::ALL.into_iter().filter(|v| v.occurs_for(s)).collect();
```
Fallbacks, in order, when there is no enum to hang rules on (one-off checks, 2-3 conditions, rules over different inputs):
1. Plain `if` chain pushing into a `Vec`. Boring and direct; judged far more readable than the tuple table.
2. `[(cond).then_some(V), ...].into_iter().flatten().collect()`. Acceptable, still less readable than plain ifs.
Report it for validators, error accumulators and field-violation builders. If the same pattern is copied across modules, report once and suggest one shared method on the error type (e.g. `fn violations(&self) -> Vec<Violation>`).

Related checks around validation code (flag only when the diff adds them):
- Stringly-typed field names in violation structs (`field: &'static str`) where the set is closed: use an enum with `as_str` used only at the API edge.
- Hand-written redacting `impl fmt::Debug` when the crate already has a `Redacted<T>` wrapper: use wrapper fields plus `#[derive(Debug)]`.
- The same small helper copied across modules (response-header function, status parser, fallback constant): one shared helper.
- Mutable accumulation (`let mut a = None; let mut b = None; if c { a = x } else { b = x }`): use `let (a, b) = if cond { (x, None) } else { (None, x) };`.
- Needless `.clone()` that exists only because a type is not `Copy`: suggest deriving `Copy` if it is small and plain data.

Guardrails: do not flag tables of homogeneous data (lookup maps, static config); do not flag iterator chains clearly shorter than the alternative; do not report untouched code. A single occurrence with 2-3 entries gets a short note only.

Source: human PR review feedback. Rule of thumb: boring and direct beats clever; enum method when the rules are variants.
