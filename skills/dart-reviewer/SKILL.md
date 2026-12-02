---
name: dart-reviewer
description: "Strict functional, type-correct Dart code review of a PR or diff (Dart 3+, Flutter included), plus a test-suite audit: missing scenarios and redundant tests. Emphasizes sealed classes and exhaustive patterns, illegal states unrepresentable, no dynamic/unchecked casts/bang operators, immutability, Result-style errors over exceptions, expression-oriented code and low cyclomatic complexity. Orchestrates focused subagent reviewers and merges their findings. Read-only: reports findings, never edits code unless asked afterwards. Use only when the code under review is Dart and the request says so. Triggers: review this Dart PR, review this Dart code, strict Dart review, functional Dart review, Flutter code review, review Dart tests for redundancy. Do not trigger on a generic 'review this PR' without a Dart or Flutter mention."
license: MIT
metadata:
  category: workflow
---

# dart-reviewer: orchestrator for strict functional Dart review

You do not review the code yourself. You gather the diff, dispatch one focused subagent per review area, then merge their reports into one review. Be concrete and cite `file:line`. No praise padding.

This skill lives in `~/.agents/skills/dart-reviewer/`. Reviewer prompts are in `prompts/` next to this file.

## 1. Gather (once)

- PR URL: `gh pr view <n> -R <owner/repo> --json title,body,files` and `gh pr diff <n> -R <owner/repo> > /tmp/prN.diff`. For github.twdcgrid.net, set `GH_HOST=github.twdcgrid.net`. For a local diff, write it to `/tmp/review.diff`.
- Write the PR title and body to `/tmp/prN.description.md`.
- Check for plan/notes files (e.g. `PLAN_*.md`) or contract docs and note their paths.
- Read `pubspec.yaml` and `analysis_options.yaml` changes (SDK constraint, new deps, disabled lints, `strict-casts`/`strict-inference`/`strict-raw-types`).
- If available, run and save to `/tmp/prN.analyze.txt` (subagents cannot run commands): `dart analyze --fatal-infos` (or `flutter analyze`), `dart format --output=none --set-exit-if-changed .`. Give that path as extra context to the correctness, types and effects-and-flow reviewers. Analyzer output is evidence, not the whole review. Do not edit files to run it.
- Count diff lines. If under ~100 lines, skip dispatch: read `prompts/*.md` yourself and review in one pass using the same output format.

## 2. Dispatch (first wave, in parallel)

Call the `subagent` tool once with `tasks`, one per row, agent `recon` (read-only), each with `cwd` set to the repo root:

| Prompt file | Area |
|---|---|
| `prompts/correctness.md` | correctness |
| `prompts/types.md` | type design and type safety |
| `prompts/adt-fidelity.md` | ADT fidelity: nullable/flag fields driven by a discriminant |
| `prompts/effects-and-flow.md` | errors, async, immutability, control flow, complexity |
| `prompts/structure.md` | library/package structure (only if the diff adds files, or the user asked) |

Task text template (fill in paths; do not paste the diff or any rules into it):

```
Read your checklist at <abs path to prompt file>. Review the Dart change in <diff path>.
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
  2. **Type safety**: table (location | unsafe construct: `dynamic`/`as`/`!`/`late`/raw type | why | replacement).
  3. **Types and design**: bullets, including a dedicated **ADT fidelity** sub-list: each discriminant-driven nullable/flag, the proposed sealed hierarchy with per-variant fields, and which runtime checks/tests it deletes.
  4. **Errors, effects, control flow**: table (function | approx. decision points | problem | suggested restructure).
  5. **Structure** (only if present): bullets.
  6. **Tests**: *Redundant* table (test | why), *Wrong/misleading* list, *Missing scenarios* list.
  7. **Verdict**: request changes or approve, naming the blockers.

Don't change code during the review. If the user then asks for fixes, apply them, then run `dart format .`, `dart analyze --fatal-infos`, and the affected tests (`dart test` / `flutter test`).
