# Focus: test-suite audit (Scala)

Review only the tests. You are also given the other reviewers' findings, if any; use them to judge which scenarios are missing.

## Redundancy: be aggressive
A test is redundant when it changes only the input value (another string, status code, or field) but runs the same branch and asserts the same thing. Look for:
- Parametrised lists (`List(403, 422).foreach`) whose members all hit one `case`. Keep one representative, or make one table covering every partition.
- Mirror-image tests (A-with-B vs B-with-A) that hit the same code.
- Asserts that follow from earlier asserts (`size mustBe 1` right after `mustBe List(x)`).
- The same behaviour checked at several layers (wire spec, client spec, ftest) with no new risk covered.
- Snapshot tests of `render` or `toString` that another test already covers.

## Wrong or misleading
- Test names that contradict their assertions.
- Tautological tests that only check a harness written inside the test.
- Flaky ordering, e.g. sorting by millisecond timestamps, or WireMock returning events newest first.
- Impure fakes, shared mutable state.

## Missing scenarios
For each finding from the other reviewers, check whether a test would catch it. List missing scenarios such as: boundary and unknown inputs, every status class, transport errors and timeouts, PII in a structured error body, wiring with missing config, duplicates where the first copy is the bad one, smart constructors rejecting invalid values (empty, out-of-range, malformed), codec round-trips.
