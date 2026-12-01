---
name: scala-reviewer
description: "Strict functional-Scala code review of a PR or diff, plus a test-suite audit: missing scenarios and redundant tests (tests that only swap an input value but exercise the same branch). Orchestrates focused subagent reviewers and merges their findings. Read-only: reports findings, never edits code unless asked afterwards. Use only when the code under review is Scala and the request says so. Triggers: review this Scala PR, review this Scala code, strict Scala review, functional Scala review, review Scala tests for redundancy. Do not trigger on a generic 'review this PR' without a Scala mention."
license: MIT
compatibility: opencode
metadata:
  category: workflow
---

# scala-reviewer: orchestrator for strict functional Scala review

You do not review the code yourself. You gather the diff, dispatch one focused subagent per review area, then merge their reports into one review. Be concrete and cite `file:line`. No praise padding.

This skill lives in `~/.agents/skills/scala-reviewer/`. Reviewer prompts are in `prompts/` next to this file.

## 1. Gather (once)

- PR URL: `gh pr view <n> -R <owner/repo> --json title,body,files` and `gh pr diff <n> -R <owner/repo> > /tmp/prN.diff`. For github.twdcgrid.net, set `GH_HOST=github.twdcgrid.net`. For a local diff, write it to `/tmp/review.diff`.
- Write the PR title and body to `/tmp/prN.description.md`.
- Check for plan/notes files (e.g. `PLAN_*.md`) or contract docs and note their paths.
- Count diff lines. If under ~100 lines, skip dispatch: read `prompts/*.md` yourself and review in one pass using the same output format.

## 2. Dispatch (first wave, in parallel)

Call the `subagent` tool once with `tasks` for these four, agent `recon` (read-only), each with `cwd` set to the repo root:

| Prompt file | Area |
|---|---|
| `prompts/correctness.md` | correctness |
| `prompts/types.md` | type design |
| `prompts/effects-and-flow.md` | effects, control flow, complexity |
| `prompts/structure.md` | package structure (only if the diff adds files, or the user asked) |

Task text template (fill in paths; do not paste the diff or any rules into it):

```
Read your checklist at <abs path to prompt file>. Review the Scala change in <diff path>.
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
  2. **Functional design**: bullets (types, effects, structure).
  3. **Tests**: a *Redundant* table (spec | tests | why), a *Wrong/misleading* list, a *Missing scenarios* list.
  4. **Verdict**: request changes or approve, naming the blockers.

Don't change code during the review. If the user then asks for fixes, apply them; under CI flags (e.g. `GITHUB_ACTIONS=true`) compile with warnings as errors, and run the formatter and the affected tests.
