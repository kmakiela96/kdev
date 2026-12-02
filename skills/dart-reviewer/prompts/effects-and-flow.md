# Focus: errors, async, immutability, control flow and complexity (Dart)

Review only how the code is written. Ignore domain modelling, tests and layout; other reviewers cover them.

## Errors as values
- Expected failures (parse, validation, network, not-found) modelled with thrown exceptions across layer boundaries. Prefer a sealed `Result<T, E>` / `Either` (own or from `fpdart`/`multiple_result`) returned from repositories and use cases, with a sealed `E`; throw only for programmer errors. Flag `try/catch` that converts to a value in one place and rethrows in another.
- Catch clauses: `catch (e)` / `on Object` swallowing `Error`; catch without `rethrow`/stack trace (`Error.throwWithStackTrace` to preserve it); `on Exception catch` ordering that hides a more specific type; error mapping scattered instead of in one place.
- Logging: one failure logged at several layers, wrong level, lost context, PII.

## Async and streams
- Side effects at construction or in `build`; work recomputed each call or rebuild that should be done once (`Future` created in `build`, regex/`Uri` parsed per call, `DateTime.now()` hidden inside logic; inject a clock).
- Unawaited futures without `unawaited(...)` and a stated reason; `async` functions with no `await`; `Future<void>` callbacks passed where `void` is expected (errors lost); sequential `await`s that are independent (`Future.wait` / record `.wait`).
- Streams: prefer `async*`/transformers over manual controllers; every `StreamController`/subscription/`Timer`/`AnimationController` has a matching close/cancel/dispose.
- Cancellation and races: stale responses overwriting newer state; no debounce/`switchMap` where input is rapid.

## Immutability and functional style
- Mutable state: non-`final` fields, in-place mutation of collections (`add`, `remove`, `[]=`, `sort` on a shared list), mutation of parameters or of a state object. Prefer `final` + `copyWith`, spread collection literals (`[...xs, x]`), `List.unmodifiable`, `const` constructors.
- Imperative loops with accumulators and flags that are really `map`/`where`/`fold`/`expand`/collection-`for`/`if` expressions; a `fold` that keeps going after a stop condition; quadratic list copying in a loop.
- Statement-shaped code where an expression fits: `if`/`else` assigning a variable instead of `if` expression or `switch` expression; `switch` statements with `break` instead of switch expressions; `is` + cast chains instead of patterns and destructuring (`case Foo(:final x)`), records instead of ad-hoc tuples/`Map`s.
- Non-exhaustive control: `default`/`_` arms on sealed types (they disable exhaustiveness checking); `else` branches that silently ignore new variants.
- Validation written as sequential early-returns with manually built error lists: prefer a combinator that accumulates errors where all errors are wanted.
- Global or static mutable state, service locators called from deep inside logic instead of injected parameters; side effects inside pure-looking getters.

## Cyclomatic complexity
Aim for the lowest achievable. Each `if`, `else if`, `case`, `&&`/`||`, `?:`, `??`, `?.` chain, `catch` and loop is a branch. Flag functions above ~8 decision points and any chain that one combinator or one exhaustive `switch` expression would replace; Flutter `build` methods with nested ternaries (extract widgets, not helper methods returning widgets). When flagging, show the flattened version.
