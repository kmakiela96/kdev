# Focus: test-suite audit (Dart)

Review only the tests. You are also given the other reviewers' findings, if any; use them to judge which scenarios are missing.

## Redundancy: be aggressive
A test is redundant when it changes only the input value (another string, status code, or field) but runs the same branch and asserts the same thing. Look for:
- Parametrised loops (`for (final c in [403, 422]) test(...)`) whose members all hit one `case`. Keep one representative, or one table covering every partition.
- Mirror-image tests (A-with-B vs B-with-A) that hit the same code.
- Asserts that follow from earlier asserts (`expect(xs.length, 1)` right after `expect(xs, [x])`).
- The same behaviour checked at unit, widget and integration level with no new risk covered.
- Golden or `toString` snapshot tests already covered elsewhere; widget tests that only re-test a library.
- Tests of generated code (`copyWith`, `==`, `toJson` from freezed/json_serializable) that the generator already guarantees.

## Wrong or misleading
- Test names that contradict their assertions.
- Weak assertions: `isNotNull`, `isA<Exception>()`, `throwsException`/`throwsA(anything)` without the concrete type and message; `expect(result.isSuccess, true)` without checking the value.
- Tautological tests that only check a mock written inside the test; `verify` of interactions instead of outcomes; over-stubbed mocks (`mocktail`/`mockito`) that mirror the implementation.
- Flaky: real time (`DateTime.now`, `Future.delayed`, `pumpAndSettle` hiding races), real network, `Map`/`Set` ordering assumptions, shared mutable state between tests, missing `tearDown`/`addTearDown` for controllers and streams, test order dependence.
- Async tests missing `await`/`expectLater` (pass vacuously); `expect(stream, emitsInOrder(...))` without a terminating expectation; widget tests missing `pump` after state change.
- Impure fakes.

## Missing scenarios
For each finding from the other reviewers, check whether a test would catch it. List missing scenarios such as: null/empty/boundary and unknown inputs, every variant of each sealed type and every error variant (one test per `switch` arm that has distinct behaviour), every status class, transport errors and timeouts, cancellation and dispose-during-async, stale/out-of-order responses, malformed JSON (missing key, wrong type, `int` vs `double`), PII in structured errors, smart constructors/`tryParse` rejecting invalid values, partial failure in batches, `fromJson`/`toJson` round trips. Tests that assert rejection of an inconsistent field combination are evidence for an ADT-fidelity finding: after the type fix, replace them with one test of the boundary conversion. Consider property-based tests (`glados`/`kiri_check`) for parsers and round trips.
