# Focus: structure (Scala)

Review only package and dependency structure. Ignore everything else; other reviewers cover it.

- Organization axis: do packages group code by the domain concept or capability they serve, or by a generic technical role? If one change must touch many sibling packages that share no domain meaning, the concept is scattered. Judge against the structure the repo already uses; flag inconsistency or scatter, not a particular naming scheme.
- Dependency direction: identify which code is core (domain rules) and which is edge (I/O, wire formats, frameworks, config). Core must not import from edge. Name the offending import.
- Business rules (dedup, policy) placed in wire or infra code.
- Smells, whatever the names: import cycles; catch-all packages everything depends on (`util`, `common`, `shared`, `misc`); a new file in a layer that doesn't match its responsibility; public surface wider than needed (use `private[pkg]`).
- List the directory tree around the changed files and read the imports of changed files.
