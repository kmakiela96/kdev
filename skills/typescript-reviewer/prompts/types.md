# Focus: type design (TypeScript)

TypeScript supports ADTs (discriminated unions, branded types, non-empty tuples) and fp-ts composition, but erases types at runtime and has escape hatches (`any`, `as`, `!`). Judge against what the language can express. Read `tsconfig.json` and the lint config first.
Review only how types model the domain. Other reviewers cover the other areas; do not report outside your focus.

- Stringly typed code: `string` where a literal union, enum-like `as const` object, or branded type belongs (`type UserId = string & { readonly __brand: "UserId" }`); magic config keys.
- Unions without a discriminant, or `switch` over a union without an exhaustiveness check (`const _: never = x`; `assertNever`).
- Exceptions used as domain values: `throw` for expected failures, `catch (e)` treated as `Error` (it is `unknown`). Recommend fp-ts `Either` (or `TaskEither` for async) or a tagged error union; retryability should come from the type, not a boolean flag.
- Arrays where emptiness is impossible: `[T, ...T[]]` or a `NonEmptyArray`; `arr[0]` without `noUncheckedIndexedAccess` handling.
- Optional-chaining pyramids or `null`/`undefined` mixed: pick one absence representation, recommending fp-ts `Option` or a single `| undefined`.
- Classes with mutable state and inheritance where plain functions plus data would do; `enum` (prefer literal unions / `as const`); `interface` vs `type` inconsistency; barrel files causing cycles.
- Type-level overreach: conditional types nobody can read, `Partial<>` used to dodge modelling, wide `Record<string, X>` where a union of keys fits.
- Domain primitives: `string`/`number` for ids, emails, money and similar should be branded types (`string & { readonly __brand: "UserId" }`, or zod `.brand()`). Require one validating constructor returning `Either`/`Result`; flag `as UserId` anywhere outside it, and brands built from unvalidated external data. Make sure ids of different entities can't be swapped.
- Inheritance: flag `extends` of concrete classes and `instanceof` chains. Model closed variants as discriminated unions with exhaustive `switch`; keep inheritance only for a real open extension point.
- Composition: flag behaviour inherited for reuse that could be a function or a dependency passed in; flag hidden dependencies (module-level singletons, imported clients, `process.env` read inside logic) instead of parameters.
