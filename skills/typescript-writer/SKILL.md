---
name: typescript-writer
description: "Write or modify TypeScript code in the strict functional style that typescript-reviewer enforces, in a single pass by one agent: discriminated unions and branded types, runtime validation at boundaries, no any/as/! escapes, pure core with effects at the edges, immutability, fp-ts-style composition where the repo uses it, sound module structure, and non-redundant tests. Use only when the code being written is TypeScript. Triggers: write TypeScript, implement in TS, add a TS function/module/feature, fix this TypeScript code, TS refactor. For reviewing a diff use typescript-reviewer instead."
license: MIT
metadata:
  category: workflow
---

# typescript-writer: write TypeScript that passes typescript-reviewer

You write the code yourself, one file at a time. Apply every rule while writing, then run the self-check. Rules mirror `~/.agents/skills/typescript-reviewer/prompts/`; read the matching prompt there if a rule needs more detail.

## Before writing
- Read `tsconfig.json` (strictness, `noUncheckedIndexedAccess`), the lint config, and neighbouring modules. Follow the repo's libraries (fp-ts, zod, io-ts, ...); do not add dependencies unless asked.

## Rules
**Correctness**
- Every external input (`JSON.parse`, `res.json()`, `process.env`, request bodies) goes through a runtime validator (zod/io-ts/valibot). Never `as T` or `any` on it.
- No `catch {}` or `.catch(() => default)` that swallows; do not turn failure into success (any 404 as done).
- Await every promise (`no-floating-promises`); no `async` in `forEach`; choose `Promise.all` vs `allSettled` deliberately; bound concurrency; `fetch` gets a timeout/`AbortSignal`.
- Retries: allowlist, include 429 and timeouts, never retry non-idempotent calls blindly. One item's failure must not abort unrelated items unless justified.
- No `as`, `as unknown as`, `!`, or lying type guards. Use `===`, `??` (not `||`), explicit checks instead of `if (x)` on `0`/`""`; do not mutate inputs (`sort`, `reverse`, `splice` on copies). No float money; careful with `Date` and time zones.
- No PII or secrets in errors and logs.

**Types**
- Discriminated unions with an exhaustive `switch` (`assertNever`), never `status: string` plus nullable payloads. Fields exist only in the variants where they have meaning; optional fields that must co-occur are a union.
- Literal unions or `as const` objects instead of `string` and `enum`. Branded types for ids, emails, money, built only by one validating constructor returning `Either`/`Result`; no `as UserId` elsewhere.
- Expected failures are values (`Either`/`TaskEither` or a tagged error union), not `throw`; `catch (e)` is `unknown`. Retryability comes from the type.
- `[T, ...T[]]`/`NonEmptyArray` where empty is impossible. One absence representation (`Option` or `| undefined`), not mixed `null`/`undefined`.
- Plain functions plus data over classes with mutable state and inheritance; no `extends` of concrete classes or `instanceof` chains. Dependencies are parameters, not module singletons or `process.env` reads inside logic.
- No unreadable conditional types, no `Partial<>` to dodge modelling. Do not copy the wire format into the domain with every field optional.

**Effects and flow**
- Pure core, effects (I/O, time, randomness, logging) at the edges and passed in. Do per-construction work at construction.
- `readonly`/`ReadonlyArray`/`Readonly<T>` on inputs and models; no `let` accumulators where `map`/`filter`/`reduce` reads better.
- Use `pipe`/`flow` when the repo uses fp-ts; do not use point-free tricks that hurt readability.
- Log a failure once, at the right level. Use `@ts-expect-error` with a reason, never `@ts-ignore`; justify any `eslint-disable`.
- Validation rules: no array of `[boolean, Violation]` tuples flattened with `filter`/`flatMap`. When rules are union members, write one function with an exhaustive `switch` over the closed list of members; otherwise a plain `if` chain pushing into an array, or a schema/accumulating validation.

**Structure**
- Group modules by domain concept. Core never imports edge. No `utils`/`common` catch-alls; avoid barrel-induced cycles; do not export internals; business rules stay out of wire/infra code.

## Tests
- One test per distinct branch; no `it.each` rows that all hit one branch; no asserts implied by earlier ones; no large snapshots; do not re-test what the compiler guarantees.
- Cover malformed external data failing the validator, boundary/empty/unknown-variant inputs (the `never` branch), every status class, timeouts/aborts, rejected promises, partial failure, brand constructors rejecting invalid values.
- Always `await`/`return` async assertions; use fake timers, reset mocks, no shared mutable state, no `as any` hiding a wrong shape; do not assert against mocks you configured yourself.

## Self-check before finishing
1. Re-read your diff against each rule and fix violations.
2. Run the type check, lint and the affected tests (`tsc --noEmit`, `eslint`, the repo's test command).
3. List any rule you deliberately broke and why.
