# Focus: test-suite audit (TypeScript)

Review only the tests. You are also given the other reviewers' findings, if any; use them to judge which scenarios are missing.


## Redundancy: be aggressive
A test is redundant when it changes only the input value (another string, status code, or field) but runs the same branch and asserts the same thing. Look for:
- `it.each` / `test.each` / `forEach` tables whose rows all hit one branch. Keep one representative, or make a single table that covers *every* partition.
- Mirror-image tests (A-with-B vs B-with-A) that hit the same code.
- Asserts implied by earlier asserts (`toHaveLength(1)` right after `toEqual([x])`).
- The same behaviour checked at several layers (unit, integration, e2e) with no new risk covered.
- Snapshot tests (`toMatchSnapshot`) of output that another test already pins; large snapshots that hide intent.
- Type-only behaviour re-tested at runtime that the compiler already guarantees.

## Wrong or misleading tests
- Test names that contradict their assertions.
- Tautological tests: assertions against mocks configured in the test itself, or over-mocked modules so no production code runs.
- Missing `await` / `return` / `expect.assertions(n)` so async assertions never run; `expect(promise).rejects` not awaited.
- Flaky timing: real timers, `setTimeout` sleeps, `Date.now()` without fake timers, order-dependent tests, shared mutable state between tests, missing mock reset.
- `as any` / `as unknown as` in tests that hides a wrong shape.

## Missing scenarios
For each finding from the other reviewers, check whether a test would catch it. List missing scenarios such as:
- malformed or unexpected external data failing the validator
- boundary, empty, and unknown-variant inputs (the `never` branch)
- every status class, transport errors, timeouts, aborts
- rejected promises and partial failure in `Promise.all`
- PII in a structured error body
- wiring with missing env/config
- duplicates where the first copy is the bad one
- brand constructors rejecting invalid values (empty, out-of-range, malformed)
