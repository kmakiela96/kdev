# Focus: structure (Rust)

Review only module and dependency structure. Other reviewers cover the other areas; do not report outside your focus.

- Module organization by domain concept, not by generic role; flag scatter and inconsistency with the existing layout.
- Dependency direction: core (domain) must not import from edge (I/O, wire formats, frameworks, config). Name the offending `use`.
- Smells: cyclic module/crate dependencies, catch-all `utils`/`common`/`helpers` modules, new files in the wrong layer, `pub use` re-exports that widen the API, unneeded new dependencies or features in `Cargo.toml`.
