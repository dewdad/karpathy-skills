---
name: task-refactor
description: >-
  Refactoring workflow: ensure tests pass before and after, change structure
  without changing behavior, keep diffs focused. Use when restructuring,
  renaming, extracting, or simplifying existing code.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Task Refactor

## Prerequisites

Before refactoring:

- [ ] Tests exist and pass. If not, write them first (separate commit).
- [ ] Scope is defined — what exactly is being refactored and why.
- [ ] Behavior is preserved — refactoring changes structure, not behavior.

## Workflow

### 1. Baseline

- Run all tests. Record result.
- Note current behavior for anything not covered by tests.

### 2. Refactor

- One type of change at a time:
  - Rename → separate commit.
  - Extract function/module → separate commit.
  - Simplify logic → separate commit.
  - Move files → separate commit.
- After EACH change, run tests. If they break, fix immediately.

### 3. Verify

- All tests pass with the same results as baseline.
- No behavior change unless explicitly intended.
- Diff is reviewable — a human can follow every change.

## Rules

- Never mix refactoring with behavior changes.
- Never mix refactoring with bugfixes.
- If you discover a bug during refactoring, note it and fix separately.
- If the refactor scope grows, stop and re-scope with the user.

## When to stop

- The code is clearer than before.
- Tests still pass.
- You haven't touched anything outside the agreed scope.
