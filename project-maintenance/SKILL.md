---
name: project-maintenance
description: >-
  Rules for working in legacy repos, performing refactors, fixing bugs in
  mature codebases, and handling migrations. Use when modifying established
  code with existing patterns, tech debt, or migration constraints.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Project Maintenance — Existing Codebases

## When to use

Working in an established codebase: bugfixes, feature additions in legacy code, refactors, dependency upgrades, migrations.

## Codebase assessment (do first)

Before making changes, spend 2 minutes understanding:

1. **Patterns** — Read 2–3 similar files. Note naming, error handling, test style.
2. **Config** — Check for linter, formatter, type config. Follow them.
3. **Tests** — Do they exist? What framework? What coverage expectations?
4. **Health** — Are there pre-existing lint errors, broken tests, outdated deps?

### Classify the codebase

| State | Signal | Your approach |
|-------|--------|---------------|
| Disciplined | Consistent patterns, linter, tests | Follow existing style strictly |
| Transitional | Mixed patterns, some structure | Ask which pattern to follow |
| Legacy | No consistency, outdated | Propose approach, ask before acting |

## Working rules

### Respect existing patterns

Even if you'd do it differently, match what's there. Consistency within a codebase trumps your preference.

### Separate concerns

- Bugfix commit ≠ refactor commit. Never mix.
- Migration ≠ feature work. Separate PRs.
- Style changes ≠ logic changes. Separate diffs.

### Migration safety

- Keep old and new paths working simultaneously when possible.
- Add feature flags for large migrations.
- Test rollback before committing to the new path.

### Tech debt awareness

- Note tech debt you encounter. Don't fix it unless asked.
- If tech debt blocks your task, explain the issue and propose the minimum fix.
- Never leave the codebase worse than you found it.
