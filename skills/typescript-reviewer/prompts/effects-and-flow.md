# Focus: effects, mutation and composition (TypeScript)

TypeScript supports ADTs (discriminated unions, branded types, non-empty tuples) and fp-ts composition, but erases types at runtime and has escape hatches (`any`, `as`, `!`). Judge against what the language can express. Read `tsconfig.json` and the lint config first.
Review only how the code is written: purity, mutation, composition, logging, lint escapes. Other reviewers cover the other areas; do not report outside your focus.

- Mutation: `let`, `push`, in-place `sort`, mutated parameters, missing `readonly` / `ReadonlyArray` / `Readonly<T>` on inputs and models; `for` loops with accumulators where `map`/`filter`/`reduce` or a fold reads better.
- Validation written as manual flag/array bookkeeping: prefer a schema, or an applicative/accumulating validation.
- Side effects belong at the edges of the application (entry points, handlers, adapters); core logic should be pure. Flag I/O, mutation, time, randomness, or logging inside domain functions, in expressions, at module top level, or in class constructors; work recomputed per call that belongs at construction. Dependencies imported directly instead of passed in (hard to fake).
- Composition: deeply nested calls or temp variables where fp-ts `pipe`/`flow` would help; recommend adopting fp-ts (`pipe`, `Option`, `Either`, `TaskEither`) when the repo has none, but follow the repo's existing library if it uses another; point-free tricks that hurt readability are not wins.
- Logging: one failure logged several times, wrong level, lost context.
- Lint escapes: `// @ts-ignore` (should be `@ts-expect-error` with reason), `eslint-disable` without justification.
