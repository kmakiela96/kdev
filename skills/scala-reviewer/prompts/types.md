# Focus: type design (Scala)

Review only how types model the domain. Ignore runtime correctness, control-flow shape, tests and package layout; other reviewers cover them.

- Stringly typed code: tuples like `(String, String)`, `reason: String`, `variant: String`, magic config keys. Ask for ADTs and enums.
- Exceptions used as domain values (`cause: Throwable`, synthetic `IllegalStateException`). Ask for a failure ADT; retryability should come from the type, not a `Boolean` flag.
- `List` where emptiness is impossible: use `NonEmptyList`.
- Primitives for domain concepts (`String` email, `Long` id, `BigDecimal` amount): prefer `opaque type` (Scala 3) or a newtype/refined type. Require a smart constructor returning `Either`/`ValidatedNel`. Flag validation bypasses: public `apply`, unchecked casts, `asInstanceOf`, unwrapping outside the companion's accessor. Make sure two ids of different entities can't be swapped.
- Inheritance: flag non-`sealed` hierarchies, `extends` of concrete classes, and `isInstanceOf`/`asInstanceOf` chains. Model closed variants as a `sealed trait`/`enum` ADT with exhaustive matches; keep inheritance only for a real open extension point.
- Composition: flag behaviour inherited for reuse that could be a function or a dependency passed in; flag hidden dependencies (global singletons, `object` holding state or config) instead of constructor/`using` parameters.
- Types model the data exactly, so typeclass instances can be derived. Flag any hand-written or customised instance (circe `Decoder`/`Encoder`, `HCursor` for-comprehensions, `Encoder.instance`, `Codec.from` with `emap`; doobie `Read`/`Write`) that exists to compensate for a type that doesn't match the data. Fixes, in order: reshape the type (split wire/storage type from the domain type, use a proper ADT or enum) so derivation works; follow the library's documented approach for sum types; hand-write only when the format is genuinely irregular, and say why in a comment.
- Instances must be total, lossless and law-abiding: no silently dropped, defaulted, renamed or case-folded fields or values; encode/decode must round-trip. A field an instance omits means the type is wrong.
- Closed value sets with wire representations: one declarative definition (e.g. Scala 3 `enum` with the wire value as a constructor parameter) from which codecs derive, not a trait plus objects plus a hand-built `values` list and string lookup.
- Domain models that merely copy the wire format, with all fields optional and some unused (YAGNI).
- Reliance on compiler-generated names (`given_Decoder_X`): name the given.
