# Focus: type design and type safety (Dart)

Review only how types model the domain and whether the type system is actually enforced. Ignore runtime correctness, control-flow shape, tests and layout; other reviewers cover them. ADT-fidelity (discriminant-driven nullables) has its own reviewer; skip it.

## Type-system escape hatches
- `dynamic` (explicit, or inferred from missing annotations / raw generics like `List`, `Map`, `Future`): require a concrete type or `Object?` plus a pattern match. `Object?` forces a check; `dynamic` silently skips it.
- `as` casts and `is` chains outside a decoding boundary; `!` used to silence the analyzer rather than prove a fact; `late` used to dodge a constructor parameter (make it `final` and pass it in, or `late final` only for genuine lazy init).
- Missing `analysis_options.yaml` strictness: `strict-casts`, `strict-inference`, `strict-raw-types`; disabled lints (`// ignore:` without reason, `avoid_dynamic_calls`, `unnecessary_null_checks`).
- Unconstrained generics (`T` with no bound where a bound is needed), `Function` type instead of a typedef'd signature, `Map<String, dynamic>` leaking past the decoding layer.
- Public API without explicit return/param types.

## Domain modelling
- Stringly typed code: `String` status/kind/reason, magic map keys, `(String, String)` records. Ask for enums (enhanced enums carry the wire value) or sealed classes.
- Primitives for domain concepts (`String` email, `int` id, `double` amount): prefer extension types (`extension type const UserId(int _)`) or small value classes with a validating factory/`tryParse` returning a result. Flag validation bypasses: public generative constructor beside the smart one, `as` unwrapping, `.toString()` round trips. Ensure ids of different entities cannot be swapped.
- Money or exactness in `double`.
- Exceptions as domain values (`throw Exception('...')`, string-matched messages). Ask for a sealed failure hierarchy; retryability comes from the type, not a `bool`.
- Collections where emptiness or cardinality is a rule (non-empty list, exactly two): flag; wrap or use a record/first+rest shape.
- Inheritance: flag non-`sealed` hierarchies for closed variants, `extends` of concrete classes for reuse, `is` chains instead of exhaustive `switch`. Use `sealed`/`final`/`base`/`interface` class modifiers to state intent; keep open inheritance only for a real extension point.
- Composition: flag behaviour inherited for reuse that could be a function or an injected dependency; hidden dependencies (top-level mutable state, singletons, static service locators) instead of constructor parameters.
- Immutability in the type: fields `final`, collections exposed as unmodifiable (`List` returned from a getter is mutable by callers), `const` constructors where possible. Flag copy-by-hand `copyWith` that cannot set a field back to `null`.
- Hand-written `fromJson`/`toJson`/`==`/`hashCode`/`copyWith` that exist to compensate for a type that does not match the data: prefer reshaping (separate DTO from domain type) and codegen (`freezed`, `json_serializable`, `dart_mappable`, `equatable`) or records; hand-write only for genuinely irregular formats, and say why. Codecs must be total and lossless: no silently dropped, defaulted or renamed fields; encode/decode round-trips.
- Domain models that merely copy the wire format, all fields nullable and some unused (YAGNI).
