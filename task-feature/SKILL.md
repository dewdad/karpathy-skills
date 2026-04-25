---
name: task-feature
description: >-
  Feature implementation workflow: clarify scope, implement incrementally,
  verify each step, avoid scope creep. Use when adding new functionality
  to an existing codebase.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Task Feature

## Workflow

### 1. Clarify scope

- What exactly should this feature do? (Ask if unclear.)
- What should it NOT do? (Define boundaries.)
- What existing code does it interact with?

### 2. Plan incrementally

Break the feature into the smallest shippable steps:

```
1. [Data/model layer] → verify: unit test
2. [Logic/service layer] → verify: integration test
3. [Interface/API layer] → verify: end-to-end check
```

Each step should independently leave the codebase in a working state.

### 3. Implement

- Follow existing patterns in the codebase.
- No speculative features ("while we're here, let's also...").
- No premature optimization.
- Each step: implement → test → confirm working → next step.

### 4. Verify

- All new code has tests (matches codebase test coverage norms).
- All existing tests still pass.
- Feature works as specified — no more, no less.

## Scope creep triggers

Push back when:
- "We should also handle..." — unless it's in the original request.
- "It would be nice to..." — log it, don't build it.
- "Let's refactor X first..." — only if X genuinely blocks the feature.
