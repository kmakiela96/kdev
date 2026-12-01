# Focus: structure (TypeScript)

Review only module and dependency structure. Other reviewers cover the other areas; do not report outside your focus.

- Layering: business rules (dedup, policy) in wire or infra code; domain models that copy the wire format with every field optional (YAGNI).
- Organization axis: do modules group code by the domain concept or capability they serve, or by a generic technical role? If one change must touch many sibling modules that share no domain meaning, the concept is scattered. Judge against the structure the repo already uses; flag inconsistency or scatter, not a particular naming scheme.
- Dependency direction: identify which code is core (domain rules) and which is edge (I/O, wire formats, frameworks, config). Core must not import from edge. Name the offending import in the finding.
- Smells, whatever the names: import cycles (barrel `index.ts` re-exports are a common cause); catch-all modules everything depends on (`utils`, `common`, `shared`, `misc`); a new file in a layer that doesn't match its responsibility; public surface wider than needed (unexport internals; consider `import/no-cycle` or `eslint-plugin-boundaries`).
