---
name: karpathy-verify
description: >-
  Verification-driven development: define success criteria before coding,
  write reproducers for bugs, run tests before and after changes, loop
  until verified. Use during or after implementation to ensure correctness.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Karpathy Verify — Goal-Driven Execution

## When to use

- After planning, before claiming a task is done.
- When fixing bugs (write reproducer first).
- When refactoring (ensure tests pass before AND after).
- Any task where "it works" needs proof.

## Task transformation

Transform imperative tasks into verifiable goals:

| User says | You do |
|-----------|--------|
| "Add validation" | Write tests for invalid inputs → make them pass |
| "Fix the bug" | Write a test that reproduces it → make it pass |
| "Refactor X" | Run tests before → refactor → run tests after |
| "Add feature Y" | Define expected behavior → implement → verify |
| "Improve performance" | Measure before → change → measure after |

## Verification loop

```
1. Define success criteria (concrete, testable)
2. Capture baseline (tests pass? build works? current behavior?)
3. Make changes
4. Verify against criteria
5. If fail → diagnose → fix → goto 4
6. If pass → report result with evidence
```

## Success criteria quality

- **Strong**: "All existing tests pass AND new test for edge case X passes" — agent can loop independently.
- **Weak**: "It works" / "Looks right" — requires constant clarification.

Always prefer strong criteria. If you can't define them, ask the user what "done" looks like.

## Reporting

When claiming completion:
- State what was verified and how.
- Include test output, build result, or behavioral check.
- Note any pre-existing failures unrelated to your changes.
