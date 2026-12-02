# Focus: ADT fidelity (make illegal states unrepresentable) (Dart)

Review only this one smell. Hunt for it deliberately; it is easy to read past. Other reviewers cover the other areas; do not report outside your focus.

Types must mirror the domain: a field exists only in the variants where it has meaning. Hunt in every added/changed class, state object, DTO, event and domain record (Flutter state classes with `isLoading` / `error` / `data` are the classic offender).

**Detect (any one is a finding):**
- A nullable field (`T?`) whose null/non-null is determined by a sibling enum/bool/kind field (`role`, `kind`, `status`, `type`, `is*`). Doc comments like "null for X", "only set when Y", "required if Z" confirm it.
- Several nullable fields that are all-set or all-null together; `bool` + `T?` pairs; `isLoading`+`error`+`data` triples that admit impossible combinations (loading with an error, error and data together).
- A class holding a discriminant next to nullable fields that are really per-variant payload.
- Validation that rejects a combination the type allows: `assert`, `throw ArgumentError/StateError`, `switch ((kind, opt))` with `_ =>` error, "X requires Y" / "X must not have Y" messages, `opt!` after a kind check, and tests named `*_without_*_throws`. Each is a runtime patch for a missing type.
- The same nullable re-checked in several places (`x.field != null`, `?.`, `??`, `!`), or a getter that flattens a sealed type back to a nullable.
- The same domain fact modelled twice with different shapes: a sealed hierarchy in one place, `kind + T?` in another. Reuse the sealed type.
- Wire/DB shape leaking into the domain: nullable JSON/column field mapped 1:1 into a domain class. Convert at the edge (`factory X.fromDto` / `static Result<X> tryFrom`) into the sealed type.

**Propose:** always show a concrete rewrite, not just the complaint.
- Use a `sealed class` with one subclass (or record) per variant, named after the domain; shared fields stay on the base, variant-specific ones move into the variant. Consumers use an exhaustive `switch` expression with no default case.
- Show which checks collapse: `!`/null checks, "requires"/"must not have" errors, and their tests disappear because the state cannot be built.
- Parse once at the boundary: the conversion from flat DTO to sealed type is the only place an inconsistent combination is detected and tested.
- If a DTO must stay flat for `json_serializable`, keep it flat at the edge only and convert before it enters the domain or state layer.
- Prefer an existing sealed type/enum over a new one. Do not over-apply: a nullable is fine when its absence is independent of any other field (e.g. `lastLoginAt`); state that independence when accepting one.
- Severity: if the combination is security-relevant (authz, tenancy, money), list it as must-fix.

**Example (illustration only; names are not rules):**

Wrong: the status decides which fields exist, so the type allows `loading` with an `error`, or `failure` with no error.
```dart
enum Status { loading, success, failure }

class ProfileState {
  const ProfileState({required this.status, this.profile, this.error});
  final Status status;
  final Profile? profile; // set only on success
  final AppError? error;  // set only on failure
}

Widget build(ProfileState s) =>
    s.status == Status.success ? ProfileView(s.profile!) : const Spinner(); // bang = runtime patch
// plus a test: failure_without_error_throws
```

Right: each variant carries exactly its data, and the switch is exhaustive.
```dart
sealed class ProfileState { const ProfileState(); }
final class ProfileLoading extends ProfileState { const ProfileLoading(); }
final class ProfileLoaded extends ProfileState {
  const ProfileLoaded(this.profile);
  final Profile profile;
}
final class ProfileFailed extends ProfileState {
  const ProfileFailed(this.error);
  final AppError error;
}

Widget build(ProfileState s) => switch (s) {
  ProfileLoading() => const Spinner(),
  ProfileLoaded(:final profile) => ProfileView(profile),
  ProfileFailed(:final error) => ErrorView(error),
};
```
Review note: the `!`, the status comparison and the `failure_without_error` test are gone; adding a variant becomes a compile error at every `switch`.
