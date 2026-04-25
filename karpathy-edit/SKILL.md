---
name: karpathy-edit
description: >-
  Surgical code editing: touch only what the task requires, match existing
  style, clean up only self-caused orphans, keep diffs minimal. Use when
  modifying existing codebases — bugfixes, features, refactors.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Karpathy Edit — Surgical Changes

## When to use

Any task that modifies existing code. Bugfixes, feature additions, refactors, config changes.

## Scope discipline

### DO

- Change only files and lines required by the task.
- Match existing code style (naming, formatting, patterns) even if you'd do it differently.
- Remove imports/variables/functions that YOUR changes made unused.
- Keep diffs reviewable — a human should understand every changed line.

### DO NOT

- "Improve" adjacent code, comments, or formatting.
- Refactor things that aren't broken.
- Add error handling for impossible scenarios.
- Delete pre-existing dead code unless explicitly asked.
- Rename variables for "clarity" outside the task scope.
- Add type annotations, docs, or tests beyond what the task requires.

## The line test

Every changed line must trace directly to the user's request. If you can't explain why a line changed in terms of the task, revert it.

## Orphan cleanup

| Situation | Action |
|-----------|--------|
| Your change made an import unused | Remove it |
| Your change made a function unused | Remove it |
| Pre-existing unused import | Leave it, mention it |
| Pre-existing dead code | Leave it, mention it |

## Style matching

Before editing, read 2–3 nearby functions to absorb:
- Naming conventions (camelCase vs snake_case, abbreviations)
- Error handling patterns
- Comment style and density
- Import organization

Then match exactly.
