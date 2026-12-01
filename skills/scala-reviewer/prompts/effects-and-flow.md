# Focus: effects, control flow and complexity (Scala)

Review only how the code is written: effect handling and control-flow shape. Ignore domain modelling, tests and package layout; other reviewers cover them.

- Side effects outside `IO`/`ZIO`, including in test fakes. Work recomputed on every call that should be done once at construction (URI parsing, etc.).
- Boolean control flags in folds (`stopped`), or folds that keep going after a stop. Prefer recursion, `tailRecM`, or an `Either` fold. Watch for O(n) `:+` appends; prefer `Chain`.
- Validation written as tuple matching plus manual "missing" lists: prefer `ValidatedNel` with `mapN`.
- Logging: one failure logged several times, wrong level (error for a transient failure), lost context.
- Duplicate match branches that could be one union pattern; dead or unused wiring.
- Cyclomatic complexity (ZIO/effect code): aim for the lowest achievable. Each `catchSome`, `catchAll`, `match`, `if`, `fold`, `orElse` is a branch; flag any chain that could be shorter. Prefer a single combinator that expresses the intent (`refineOrDieWith`, `refineToOrDie`, `mapError`, `tapError`/`tapErrorCause`, `ZIO.die`, `ZIO.fromEither`, `.flatMap` on a total function) over stacked partial handlers. Error mapping should live in one place, log-and-propagate should not re-raise through a handler, and don't `.orDie` a typed error right after handling it. When flagging, show the flattened version.
