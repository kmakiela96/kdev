# Focus: correctness (Scala)

Review only correctness. Ignore style, naming, test quality and package layout; other reviewers cover them.

- Can illegal states be expressed? Two parameters that must agree (`identifier` plus a separate `accountId`), or an "aggregate" error type whose list can be empty.
- Success that hides failure: broad status mapping (e.g. any 404 counted as "already done"). That turns misrouted URLs or bad config into silent success.
- Unknown or unrecognised inputs only warned about while the flow continues. In compliance or delete flows this is a data gap.
- Claims of leniency that the decoders don't deliver. Check what really fails, e.g. `Map[String, X]` decoders on open unions.
- Retry policy: denylist vs allowlist, whether 429 and timeouts are retried, whether "retryable" errors are actually retried, whether non-idempotent calls get retried.
- Per-item failure with global effect: does one item's error stop unrelated items, and is that justified?
- PII or secrets in error messages and logs (downstream `description` fields, echoed bodies, `toString` of case classes).
- Partial functions that can throw: `.head`, `.get`, `Map.apply`, `unsafe*`, `fromListUnsafe`.
- Mismatches between the PR description and the code. Every mismatch is a finding.
- Read the helpers the diff relies on (retry utilities, HTTP clients, error ADTs); many bugs hide there, e.g. which exceptions count as transient, or whether a timeout surfaces as an IOException.
