---
name: scala-writer
description: "Write or modify Scala code in the strict functional style that scala-reviewer enforces, in a single pass by one agent: ADTs and opaque/refined types, effects confined to IO/ZIO, total functions, low cyclomatic complexity, derived codecs, sound package structure, and non-redundant tests. Use only when the code being written is Scala. Triggers: write Scala, implement in Scala, add a Scala class/service/feature, fix this Scala code, Scala refactor. For reviewing a diff use scala-reviewer instead."
license: MIT
metadata:
  category: workflow
---

# scala-writer: write Scala that passes scala-reviewer

You write the code yourself, one file at a time. Apply every rule while writing, then run the self-check. Rules mirror `~/.agents/skills/scala-reviewer/prompts/`; read the matching prompt there if a rule needs more detail.

## Before writing
- Read the build file (Scala version, effect library, JSON/DB libs, lint flags) and neighbouring code. Follow the repo's effect system, package layout and naming. Do not add dependencies unless asked.
- Read the helpers you will call (retry utilities, HTTP clients, error ADTs).

## Rules
**Correctness**
- Make illegal states unrepresentable: no two parameters that must agree, no possibly-empty "aggregate" error list.
- No partial functions that throw: `.head`, `.get`, `Map.apply`, `unsafe*`, `fromListUnsafe`.
- Never turn failure into success (any 404 as "already done"); do not only warn on unknown inputs in compliance/delete flows.
- Retries: allowlist transient errors, retry 429 and timeouts deliberately, never retry non-idempotent calls blindly. One item's failure must not stop unrelated items unless justified.
- No PII or secrets in errors and logs (downstream bodies, `toString` of case classes).

**Types**
- No stringly-typed code (`(String, String)`, `reason: String`, magic keys): use ADTs and enums.
- Failures are a failure ADT, not `Throwable` or synthetic exceptions; retryability comes from the type. Use `NonEmptyList` where empty is impossible.
- Domain primitives (email, id, amount) are `opaque type`/newtype with a smart constructor returning `Either`/`ValidatedNel`; no public `apply` bypass, no `asInstanceOf`.
- Closed variants are `sealed trait`/`enum` with exhaustive matches; no `isInstanceOf` chains; no inheritance for reuse. Dependencies are constructor/`using` parameters, not global `object`s.
- Types match the data exactly so codecs derive. A hand-written circe/doobie instance means the type is wrong: reshape (separate wire type from domain type) first, hand-write only for truly irregular formats and say why. Instances are total and lossless (round-trip). Closed wire value sets: one Scala 3 `enum` with the wire value as a parameter. Name your givens. Do not copy the wire format into the domain with all fields optional.

**Effects and flow**
- Side effects only inside `IO`/`ZIO`. Do once-at-construction work (URI parsing) at construction.
- No boolean control flags in folds; use recursion, `tailRecM`, or an `Either` fold; prefer `Chain` over `:+`.
- Validation uses `ValidatedNel` with `mapN`, not tuple matching with manual "missing" lists.
- Log a failure once, at the right level, with context.
- Merge duplicate match branches. Keep cyclomatic complexity low: one combinator (`refineOrDieWith`, `mapError`, `tapError`, `ZIO.fromEither`) instead of stacked `catchSome`/`catchAll`/`orElse`; map errors in one place; do not `.orDie` a typed error you just handled.
- Validation rules: do not build a table of `(Boolean, Violation)` tuples flattened with `collect`/`flatMap`. When rules are ADT cases, define the rule per case with an exhaustive match over the closed list of cases; otherwise a plain sequence of `if`s or `Option`s.

**Structure**
- Group packages by domain concept. Core never imports edge (I/O, wire, frameworks, config). No `util`/`common` catch-alls, no cycles; business rules are not in wire/infra code; narrow visibility with `private[pkg]`.

## Tests
- One test per distinct branch; no tests that only swap an input value on the same branch (use one table covering every partition). Drop asserts implied by earlier asserts.
- Cover boundary and unknown inputs, every status class, transport errors/timeouts, PII in error bodies, missing config, smart constructors rejecting invalid values, codec round-trips.
- Pure fakes, no shared mutable state, no timestamp-order flakiness. Test names must match assertions.

## Self-check before finishing
1. Re-read your diff against each rule and fix violations.
2. Compile and run the affected tests (`sbt compile`, `sbt "testOnly ..."` or the repo's equivalent) and the formatter/linter.
3. List any rule you deliberately broke and why.
