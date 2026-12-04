## Search tools

- `fff` (`find`, `grep` tools): fuzzy file-path lookup and quick literal content search.
- `ck` (`ck` skill, `ck_semantic`/`ck_hybrid`/`ck_index` tools): search by concept or intent, or combined semantic + lexical search.
- `cqs` (`cqs` skill): call-graph questions only — callers, impact analysis, dead code.

## Subagents

Never pass these rules to subagents; they have their own system prompts.

If a subagent is not allowed to do something (tool, path or permission restriction), do not do it yourself instead. Abort the task and report why the subagent could not do it.
