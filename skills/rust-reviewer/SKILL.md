---
name: rust-reviewer
description: "Strict idiomatic/functional Rust code review of a PR or diff, plus a test-suite audit: missing scenarios and redundant tests. Emphasizes no unnecessary .clone(), no borrow-checker-appeasement architecture (clone-before-loop, mem::take checkouts, god-object impl blocks), no hot-path allocation, traits/type-driven design, expression-oriented code over imperative control flow, and low cyclomatic complexity. Orchestrates focused subagent reviewers and merges their findings. Read-only: reports findings, never edits code unless asked afterwards. Use only when the code under review is Rust and the request says so. Triggers: review this Rust PR, review this Rust code, strict Rust review, Rust clone review, Rust cyclomatic complexity. Do not trigger on a generic 'review this PR' without a Rust mention."
license: MIT
metadata:
  category: workflow
---

# rust-reviewer: orchestrator for strict idiomatic Rust review

You do not review the code yourself. You gather the diff, dispatch one focused subagent per review area, then merge their reports into one review. Be concrete and cite `file:line`. No praise padding.

This skill lives in `~/.agents/skills/rust-reviewer/`. Reviewer prompts are in `prompts/` next to this file.

## 1. Gather (once)

- PR URL: `gh pr view <n> -R <owner/repo> --json title,body,files` and `gh pr diff <n> -R <owner/repo> > /tmp/prN.diff`. For github.twdcgrid.net, set `GH_HOST=github.twdcgrid.net`. For a local diff, write it to `/tmp/review.diff`.
- Write the PR title and body to `/tmp/prN.description.md`.
- Check for plan/notes files (e.g. `PLAN_*.md`) or contract docs and note their paths.
- Read `Cargo.toml` changes (new deps, features, edition).
- If available, run and save to `/tmp/prN.clippy.txt` (subagents cannot run commands): `cargo clippy --all-targets -- -W clippy::redundant_clone -W clippy::clone_on_ref_ptr -W clippy::cognitive_complexity -W clippy::unwrap_used -W clippy::expect_used -W clippy::indexing_slicing`, and `cargo fmt --check`. Give that path as extra context to the correctness, ownership and control-flow reviewers. Clippy output is evidence, not the whole review. Do not edit files to run it.
- Count diff lines. If under ~100 lines, skip dispatch: read `prompts/*.md` yourself and review in one pass using the same output format.

## 2. Dispatch (first wave, in parallel)

Call the `subagent` tool once with `tasks`, one per row, agent `recon` (read-only), each with `cwd` set to the repo root:

| Prompt file | Area |
|---|---|
| `prompts/correctness.md` | correctness |
| `prompts/ownership.md` | clones, borrow-checker appeasement, hot-path allocation |
| `prompts/control-flow.md` | control flow and cyclomatic complexity |
| `prompts/readability_validation.md` | validation rules and error accumulation: rule tables, stringly-typed fields, duplicated helpers |
| `prompts/types.md` | types and traits |
| `prompts/adt-fidelity.md` | ADT fidelity: Option/flag fields driven by a discriminant |
| `prompts/async.md` | async and concurrency (only if the diff has async code) |
| `prompts/structure.md` | module structure (only if the diff adds files, or the user asked) |

Task text template (fill in paths; do not paste the diff or any rules into it):

```
Read your checklist at <abs path to prompt file>. Review the Rust change in <diff path>.
PR description: <description path>. Extra context files: <paths or none>.
Read the whole diff (use offset/limit, never skip parts), plus the files and helpers it relies on.
Review only the focus in your checklist. Report each finding as one line:
<SEVERITY> | <file:line> | <what is wrong and its impact> | <suggested fix>
SEVERITY is BLOCKER, MAJOR or MINOR. If you find nothing, say so. Do not edit any file.
```

## 3. Dispatch (second wave)

After the first wave returns, run one `recon` task with `prompts/tests.md`, same template, plus the first wave's findings saved to `/tmp/prN.findings.md` and its path given as extra context.

## 4. Merge

- Dedupe findings that point at the same line or root cause; keep the highest severity and note which areas raised it.
- Drop findings that contradict the code once you spot-check them. Re-read the cited lines for every BLOCKER.
- Look across areas for combined issues no single reviewer could see.
- Output:
  1. **Correctness risks (must fix)**: numbered, impact and suggested fix each.
  2. **Clones**: table (location | what is cloned | why unnecessary | replacement), plus accepted clones with the reason.
  3. **Control flow / complexity**: table (function | approx. decision points | problem | suggested restructure).
  4. **Validation readability**: bullets (rule tables with proposed enum or `if` rewrite, duplicated helpers with the shared home, stringly-typed fields).
  5. **Types, traits, design**: bullets. Include **Borrow-checker appeasement** (clone-before-loop count, `mem::take` checkouts and what runs in between, god-object size and `impl` block count, proposed disjoint sub-structs), **Hot-path allocation**, and a dedicated **ADT fidelity** sub-list: each discriminant-driven `Option`/flag, the proposed enum with per-variant fields, and which runtime checks/tests it deletes.
  6. **Async** (only if present): bullets, marked "verify" when unsure.
  7. **Tests**: *Redundant* table (test | why), *Wrong/misleading* list, *Missing scenarios* list.
  8. **Verdict**: request changes or approve, naming the blockers.
Don't change code during the review. If the user then asks for fixes, apply them, then run `cargo fmt`, `cargo clippy --all-targets -- -D warnings`, and the affected tests (`cargo test`).
