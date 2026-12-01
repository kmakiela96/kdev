# Focus: ownership, cloning, borrow-checker appeasement and hot-path allocation (Rust)

Review only ownership and allocation. If clippy output is provided in the extra context files, use it as evidence. Count first, then report counts. Other reviewers cover the other areas; do not report outside your focus.

## Cloning
Every added `.clone()`, `.to_owned()`, `.to_string()`, `.to_vec()`, `String::from`, `.cloned()`, `.collect::<Vec<_>>()` copy is a finding unless it is justified. Ask for each: who really needs ownership?
- Function takes `String`/`Vec<T>`/`T` but only reads: change to `&str`/`&[T]`/`&T`. Prefer `impl AsRef<str>`, `impl Into<String>` only at real ownership boundaries.
- Clone to satisfy the borrow checker: this is the most common agent-written pattern, see "Borrow-checker appeasement" below and judge it at architecture level. Restructure instead (split borrows, narrower scopes, `std::mem::take`/`replace`/`swap`, `Option::take`, consume by value and return, `drain`, `into_iter` instead of `iter().cloned()`).
- Clone inside loops or iterator closures (`.iter().map(|x| x.clone())`, `.cloned()` followed by a consuming step): usually `into_iter()` or borrowing works.
- Cloning large structs for a field: borrow the field or pass the field.
- `Arc`/`Rc` clone is cheap but still flag `.clone()` on it: write `Arc::clone(&x)` so intent is visible; flag Arc used where a reference with a lifetime would do.
- Returning owned data where an iterator or `impl Iterator<Item = &T> + '_` would avoid allocation.
- Collecting to `Vec` only to iterate again; intermediate `String` built by `format!` then borrowed.
- `Cow` is a deferred clone (`to_mut`/`into_owned` clone on demand), so the same rule applies: flag it unless ownership is truly needed on some path and borrowing alone can't work. Don't propose `Cow` as a default fix for clones.
- Accepted clones: `Copy`-like small values (derive `Copy` instead of calling clone), data that crosses a thread/task boundary (`'static` requirement), and when a comment or the context shows ownership is truly needed. State why in the review when you accept one.
- `#[derive(Clone)]` on types that don't need it: it invites clone-driven design.

## Borrow-checker appeasement
Code that compiles and passes parity/tests can still be a line-by-line dodge of `rustc` instead of a design for ownership. Typical in ports of OOP code (classes holding a back-pointer to a god object) and in agent-written Rust. Judge the shape of the whole diff, not only single lines. Count first, then report counts in the review.
- **Clone-before-loop to end a borrow**: `.iter().cloned().collect::<Vec<_>>()`, `.to_vec()`, `.clone()` placed right before a `for`/`while` over `self.field` so the `&self` borrow ends at `{` while the body calls `&mut self`. Report the count per file and whether it sits in a hot path (tick/frame/request loop, per-item handler). Many of these in one file means a structural problem, not 175 small ones. Fix: split the struct into disjoint sub-structs so the borrows are on different fields (`self.map` vs `self.world`), pass fields instead of `&mut self`, or iterate by index/arena id and re-borrow each step.
- **God object**: one `struct` with many `impl` blocks (count them) or a single file above about 2-3k lines whose methods all take `&mut self`. Signals dissolved classes or modules. Ask for disjoint state structs (`Map`, `World`, `Nav`, `Scratch`), a crate/module split by concern, and methods that take only the sub-state they need.
- **`std::mem::take`/`replace` check-out/check-in**: `let mut items = mem::take(&mut self.field); ... self.helper(); ... self.field = items;`. `self.field` is silently empty (or default) for the whole middle section. Flag every one: list which callees run in between and whether any can read the field, and any early return, `?`, or panic that skips the check-in and loses state. It is only acceptable when the callees are provably independent of the field and the restore is unconditional; prefer splitting the struct so no checkout is needed. A hash/parity test passing is not proof, it only covers the paths the test exercises.
- **Rc<RefCell<..>> or index handles as the alternative**: if the code avoided `RefCell` by cloning or taking, check whether arena indices (`Vec<T>` + typed `Id`) or ECS-style flat storage would remove both.
- **Verdict rule**: appeasement debt is a must-fix design finding when it is in a hot path or the count is large; otherwise a should-fix. Do not accept "it compiles / output matches" as justification; ask for a measurement (see performance below).

## Performance and allocation (hot paths)
Only for code that runs per tick/frame/request/item. Identify the hot loop first and say so.
- Heap allocation per iteration: `Vec`/`String`/`HashMap` created and dropped each pass, `format!`, `collect` into a throwaway `Vec`, `Arc::new(buf.to_vec())` per frame. Fix: reuse buffers (`clear()` + refill), recycled buffer pool with a return channel, `SmallVec`, scratch fields on the owning struct, iterators.
- Per-frame/per-item thread or task spawn (`thread::scope`, `spawn`, `rayon` pools built inside a loop): use a long-lived worker pool or `par_chunks` on an existing pool. Check thread count against core count (oversubscription starves the main thread).
- Cross-thread data copies: send ownership of a pooled buffer instead of cloning pixels/bytes; bound the channel so memory cannot grow with the pipeline depth.
- Default `SipHash` `HashMap`/`HashSet` in hot paths keyed by small ints or ids: use dense slot-indexed `Vec`/arrays, or a fast hasher (`FxHash`/`ahash`) when determinism and DoS risk allow. For deterministic simulations also flag any iteration over a hash map whose order affects state.
- Do not demand micro-optimisation outside hot paths. Ask for evidence on any performance claim: a `criterion`/`cargo bench` or timing before/after, allocation counts (`dhat`, `heaptrack`), and for refactors of deterministic code the parity/golden test still passing.
