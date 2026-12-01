# Focus: test-suite audit (Rust)

Review only the tests. You are also given the other reviewers' findings, if any; use them to judge which scenarios are missing.

## Redundancy: be aggressive
A test is redundant when it only changes the input value but runs the same branch and asserts the same thing.
- Repeated `#[test]` functions or `#[rstest]` cases whose members hit one `match` arm. Keep one, or one table covering every partition.
- Mirror-image tests that hit the same code.
- Asserts that follow from earlier asserts (`len() == 1` after `== vec![x]`).
- Same behaviour checked at unit, integration, and e2e levels with no new risk.
- `Debug`/`Display` snapshot tests already covered elsewhere.

## Wrong or misleading tests
- Names that contradict assertions; tests asserting only `is_ok()`/`is_err()` without checking the value or error variant.
- Tautological tests that test a harness written inside the test.
- `#[should_panic]` without `expected = "..."`.
- Flaky: time, ordering of `HashMap` iteration, shared global state, real network, `sleep`-based sync, tests that depend on running order.
- `unwrap()` in tests hiding which step failed (acceptable in tests, but flag when it obscures a failure).

## Missing scenarios
For each finding in section 2 and each new branch, check whether a test would catch it. Tests that assert rejection of an inconsistent field combination are not coverage to keep, they are evidence for the ADT-fidelity finding: after the type fix, replace them with one test of the boundary conversion. List missing ones: boundary and empty inputs, every enum variant and error variant, overflow/conversion limits, malformed input for each smart constructor, timeouts and cancellation, partial failure in batches, property tests (`proptest`) for parsers and round trips.
