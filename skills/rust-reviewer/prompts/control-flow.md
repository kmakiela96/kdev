# Focus: control flow and cyclomatic complexity (Rust)

Review only control-flow shape and complexity. If clippy output is provided, use `cognitive_complexity` hits as evidence. Other reviewers cover the other areas; do not report outside your focus.

Goal: low complexity per function, flow expressed as data and expressions.
- Count decision points per function (`if`, `else if`, `match` arm, `&&`/`||`, `?` is fine, `while`, `for`, `loop`, guards). Flag functions above about 8; ask for a split. Mention clippy's `cognitive_complexity` if it fired.
- Flag nesting deeper than 2 levels. Ask for early returns via `?`, `let ... else`, `if let ... else`, or splitting into helpers.
- Imperative `for` loop with a mutable accumulator and `push`/`+=`/`if` inside: prefer iterator chains (`map`, `filter_map`, `flat_map`, `fold`, `try_fold`, `sum`, `any`, `all`, `find_map`, `partition`, `collect::<Result<_, _>>()`). Do not demand a chain when it hurts readability; say so.
- `let mut` that is assigned in branches: make the `if`/`match` an expression bound once.
- `loop` with `break`/`continue` flags, boolean control flags (`done`, `found`, `stopped`): use `try_fold`, `find`, `take_while`, `scan`, or recursion with a clear base case.
- `if x.is_some() { x.unwrap() }`, `if r.is_ok()`, `match opt { Some(x) => Some(f(x)), None => None }`: use combinators (`map`, `and_then`, `ok_or`, `unwrap_or_else`, `map_err`, `filter`, `zip`) or `if let`/`let else`.
- `match` with `_ =>` wildcard on your own enums: hides new variants; list them. Collapse duplicate arms with `|`. Replace long `if/else if` chains on one value with `match`; replace `match` that only maps value to value with a lookup table or a method on the enum.
- Many boolean parameters or flag combos driving branches: replace with an enum or separate functions (state in the type, not in `if`).
- Repeated `if` checks on the same condition across functions: lift into a type or a trait method.
- Early-return validation ladders: prefer parse-don't-validate into a type once.
