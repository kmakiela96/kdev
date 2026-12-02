# Focus: correctness (Dart)

Review only correctness. Ignore style, naming, test quality and layout; other reviewers cover them.

- Null-safety escape hatches that can throw at runtime: `!` on values that can really be null, `late` fields read before init (`LateInitializationError`), `as` casts on unvalidated data, `List.first/last/single`, `[]` on `Map`/`List` without a check, `firstWhere` without `orElse`, `int.parse`/`DateTime.parse`/`Uri.parse` where `tryParse` plus handling is needed.
- Success that hides failure: `catch (_) {}`, `catch (e)` that returns a default, `on Object`/bare `catch` swallowing `Error`s (`StateError`, `TypeError`) that signal bugs, broad status mapping (any 404 as "already done").
- Unknown or unrecognised inputs (enum values, JSON keys, status strings) defaulted silently via `orElse`/`_ =>`. In compliance or delete flows that is a data gap.
- `fromJson` that claims leniency or strictness it does not deliver: missing keys, wrong types, `num` vs `int`/`double` (JSON numbers), `DateTime` time zones, enum name drift.
- Equality and hashing: classes used as map keys, in `Set`s, or in state diffing (Bloc/Riverpod/`setState`) without `==`/`hashCode`; `==` and `hashCode` that disagree; mutable fields inside value objects; `List`/`Map` fields compared by identity.
- Async bugs: missing `await` (unawaited Future whose error is lost), `await` in `forEach`, using `BuildContext` after an `await` without a `mounted` check, `Future` created eagerly when it should be deferred, `Stream` subscriptions, controllers, timers and listeners never cancelled/disposed, broadcast vs single-subscription misuse.
- Retry policy: allowlist vs denylist, whether timeouts and 429 are retried, whether non-idempotent calls are retried.
- Per-item failure with global effect: does one item's error abort unrelated items, and is that justified?
- PII or secrets in exception messages, logs, `toString` of data classes.
- Mismatches between the PR description and the code. Every mismatch is a finding.
- Read the helpers the diff relies on (HTTP clients, repositories, serialization, retry utilities); many bugs hide there.
