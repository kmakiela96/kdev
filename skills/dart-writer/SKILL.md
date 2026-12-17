---
name: dart-writer
description: "Write or modify Dart/Flutter code (Dart 3+) in the strict functional, type-correct style that dart-reviewer enforces, in a single pass by one agent: sealed classes and exhaustive patterns, illegal states unrepresentable, no dynamic/unchecked casts/bang operators, immutability, Result-style errors over exceptions, low cyclomatic complexity, sound library structure, and non-redundant tests. Use only when the code being written is Dart or Flutter. Triggers: write Dart, implement in Dart, add a Flutter widget/feature, fix this Dart code, Dart refactor. For reviewing a diff use dart-reviewer instead."
license: MIT
metadata:
  category: workflow
---

# dart-writer: write Dart that passes dart-reviewer

You write the code yourself, one file at a time. Apply every rule while writing, then run the self-check. Rules mirror `~/.agents/skills/dart-reviewer/prompts/`; read the matching prompt there if a rule needs more detail.

## Before writing
- Read `pubspec.yaml` and `analysis_options.yaml` (strict-casts, strict-inference, strict-raw-types) and neighbouring code. Follow the repo's state management, codegen (`freezed`, `json_serializable`) and Result type. Do not add packages unless asked.

## Rules
**Correctness**
- No `!` on values that can really be null, no `late` read before init, no `as` on unvalidated data, no `.first/.last/.single`, unchecked `[]`, `firstWhere` without `orElse`; use `tryParse` plus handling.
- Never swallow: no `catch (_) {}`, no `on Object`/bare `catch` that eats `Error`s, no defaulting unknown enum/JSON values via `orElse`/`_ =>` in compliance or delete flows.
- `fromJson` is strict or lenient on purpose: handle missing keys, wrong types, `num` vs `int`/`double`, time zones, enum drift.
- Value types used as map keys, in `Set`s, or in state diffing have correct `==`/`hashCode`, no mutable fields, no identity-compared collections.
- Await every Future (or `unawaited(...)` with a reason); no `await` in `forEach`; check `mounted` after `await` before using `BuildContext`; cancel/close/dispose every subscription, controller, timer.
- Retries: allowlist, include timeouts and 429, never retry non-idempotent calls blindly. One item's failure must not abort unrelated items unless justified.
- No PII or secrets in exceptions, logs, `toString`.

**Types**
- No `dynamic` (explicit or inferred from raw generics): use concrete types or `Object?` plus a pattern match. `as`/`is` chains only at decoding boundaries. No `Map<String, dynamic>` past the decoding layer. Explicit types on public API.
- Stringly typed code becomes enhanced enums or sealed classes. Domain primitives become extension types or value classes with a validating factory/`tryParse` returning a result; no public bypass constructor.
- ADT fidelity: a field exists only in the variants where it has meaning. No `T?` whose presence depends on a sibling kind/bool, no `isLoading`/`error`/`data` triples that allow impossible combinations. Use a `sealed class` with one subtype per variant, consumed by an exhaustive `switch` expression with no default; convert from flat DTOs once at the edge.
- Expected failures are a sealed `Result<T, E>`/failure hierarchy, not thrown exceptions or string-matched messages. Throw only for programmer errors.
- Closed hierarchies use `sealed`/`final`/`base`/`interface` modifiers. No `extends` of concrete classes for reuse; dependencies are constructor parameters, not static service locators or top-level mutable state.
- Fields `final`, `const` constructors, unmodifiable collections exposed; `copyWith` must be able to set `null`. Prefer reshaping types plus codegen over hand-written `fromJson`/`==`/`copyWith`; codecs are total and round-trip. No money in `double`.

**Effects and flow**
- No side effects at construction or in `build`; inject a clock instead of `DateTime.now()` in logic; do once-only work once.
- Preserve stack traces (`Error.throwWithStackTrace`), map errors in one place, log a failure once.
- Prefer expressions: `if`/`switch` expressions, patterns and records over `is`+cast and `break` statements; `map`/`where`/`fold`/collection-`for` over flag-driven loops; spread instead of mutating shared collections. No `default`/`_` on sealed types.
- Independent awaits run concurrently (`Future.wait`); streams use `async*`/transformers; guard against stale responses; debounce rapid input.
- Keep functions under ~8 decision points. Flutter `build` has no nested ternaries: extract widgets, not helper methods returning widgets.
- Validation rules: do not build a list of `(bool, Violation)` records filtered into errors. When rules are enum/sealed variants, put one exhaustive `switch` method on the type evaluated for every value; otherwise a plain `if` chain adding to a list. Use an accumulating combinator when all errors are wanted.

**Structure**
- Group by feature/domain, not `models/`/`utils/`. Core never imports `package:flutter`, `dart:io` or edge code. Business rules stay out of widgets, controllers and DTOs. One narrow public entry file with internals in `lib/src/`; use `package:` imports across features; no catch-all `utils`/`common`; do not hand-edit generated files; keep `pubspec.yaml` sections correct.

## Tests
- One test per distinct branch; no loops over inputs that all hit one case; no asserts implied by earlier ones; do not test generated code (`copyWith`, `==`, `toJson`).
- Assert concrete values and exception types/messages, not `isNotNull`/`throwsException`; assert outcomes, not mock interactions.
- Cover null/empty/boundary/unknown inputs, every sealed variant and error variant, status classes, timeouts, cancellation and dispose during async, stale responses, malformed JSON, smart constructors rejecting bad values, `fromJson`/`toJson` round trips. Test the DTO-to-sealed conversion once instead of testing rejection of impossible combinations.
- Fake time and network; `await`/`expectLater`; `pump` after state changes; `addTearDown` for controllers and streams.

## Self-check before finishing
1. Re-read your diff against each rule and fix violations.
2. Run `dart format`, `dart analyze` (or `flutter analyze`) and the affected tests (`dart test`/`flutter test`).
3. List any rule you deliberately broke and why.
