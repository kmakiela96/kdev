# Focus: correctness (TypeScript)

TypeScript supports ADTs (discriminated unions, branded types, non-empty tuples) and fp-ts composition, but erases types at runtime and has escape hatches (`any`, `as`, `!`). Judge against what the language can express. Read `tsconfig.json` and the lint config first.
Review only correctness. Other reviewers cover the other areas; do not report outside your focus.

- Illegal states that can be expressed: optional fields that must co-occur, `status: string` plus nullable payloads instead of a discriminated union, empty arrays where impossible.
- Unvalidated external data: `JSON.parse`, `res.json()`, `process.env`, request bodies cast with `as T` or typed `any`. Types are erased, so require a runtime validator (zod, io-ts, valibot) at every boundary.
- Success that hides failure: broad status mapping (any 404 counted as done), `catch {}` that swallows, `.catch(() => default)`.
- Unhandled or floating promises (`no-floating-promises`), `async` in `forEach`, missing `await` in `try`, `Promise.all` where one failure drops the rest (should it be `allSettled`?), unbounded concurrency.
- Retry policy: allowlist vs denylist, 429 and timeouts, non-idempotent calls retried, missing `AbortSignal`/timeouts on `fetch`.
- Per-item failure with global effect in loops and batches.
- Unsound narrowing: `as`, `as unknown as`, non-null `!`, user-defined type guards that don't check what they claim, `any` leaking through generics.
- Equality and truthiness traps: `==`, `if (x)` on `0`/`""`, `||` where `??` is meant, `Object.keys` ordering assumptions, mutating inputs (`sort`, `reverse`, `splice`).
- Dates and numbers: `Date` mutation and timezone use, floats for money.
- PII or secrets in error messages and logs (echoed bodies, `JSON.stringify(obj)`, `error.message` from downstream).
