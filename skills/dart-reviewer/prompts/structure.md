# Focus: structure (Dart)

Review only library and package structure. Ignore everything else; other reviewers cover it.

- Organization axis: do directories group code by the feature or domain concept it serves, or by a generic technical role (`models/`, `utils/`, `widgets/`)? If one change must touch many sibling folders that share no domain meaning, the concept is scattered. Judge against the structure the repo already uses; flag inconsistency or scatter, not a particular naming scheme.
- Dependency direction: identify core (domain rules, entities, use cases) and edge (HTTP, storage, platform channels, Flutter widgets, DTOs, config). Core must not import from edge, and in particular must not import `package:flutter` or `dart:io` unless the package is Flutter/IO by design. Name the offending import.
- Business rules (dedup, policy, validation) placed in widgets, controllers, or wire/DTO code.
- Public surface: everything in `lib/src/` exposed through a barrel; leading-underscore privacy used where a smaller library boundary is wanted; `export` of internals. Prefer one narrow public entry file and `src/` internals.
- Smells: import cycles; catch-all `utils`/`common`/`shared`/`helpers` files everything depends on; relative `../../` imports crossing feature boundaries (use `package:` imports consistently); a new file in a layer that does not match its responsibility; generated files (`*.g.dart`, `*.freezed.dart`) edited by hand or missing from the diff's build step; god-widgets and god-controllers.
- `pubspec.yaml`: dependency in the wrong section (`dev_dependencies` vs `dependencies`), overly loose constraints, unused or duplicate packages.
- List the directory tree around the changed files and read the imports of changed files.
