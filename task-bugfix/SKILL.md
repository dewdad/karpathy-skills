---
name: task-bugfix
description: >-
  Bugfix workflow: reproduce first, fix minimally, verify the fix, check
  for regressions. Use when fixing a reported bug or unexpected behavior.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Task Bugfix

## Workflow

### 1. Reproduce

Before touching code:
- Write a test or script that demonstrates the bug.
- If you can't reproduce, ask for more context. Don't guess.

### 2. Diagnose

- Trace from symptom to root cause.
- Read the relevant code — don't assume you know what it does.
- Identify the minimal change that fixes the root cause.

### 3. Fix

- Fix the root cause, not the symptom.
- Change the fewest lines possible.
- Do NOT refactor, rename, or "improve" anything while fixing.

### 4. Verify

- Run the reproducer — it should pass now.
- Run existing tests — nothing should break.
- If the bug could recur in similar code, mention it. Don't fix it unless asked.

## Anti-patterns

- Fixing the symptom instead of the root cause.
- Refactoring the surrounding code "while you're here."
- Adding defensive checks that mask the real problem.
- Changing test expectations to match buggy behavior.
