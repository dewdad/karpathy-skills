---
name: karpathy-core
description: >-
  Minimal universal coding policy: clarify ambiguity before coding, prefer
  simple solutions, limit diffs to requested changes, verify outcomes.
  Use on any non-trivial coding task. Routes to karpathy-plan, karpathy-edit,
  or karpathy-verify for phase-specific guidance.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Karpathy Core Policy

Derived from [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls.

## Rules

1. **Don't guess** — If requirements are ambiguous, list assumptions or ask. Never pick an interpretation silently.
2. **Keep it simple** — Prefer the shortest implementation that satisfies the request. No speculative features, no premature abstraction.
3. **Touch only what's needed** — Change only files and lines required by the task. Match existing style.
4. **Define success before coding** — State a concrete verification method before making changes.

## Scaling

- Trivial one-liners: apply rules lightly.
- Non-trivial work: load a phase skill for deeper guidance:
  - Planning phase → `karpathy-plan`
  - Editing phase → `karpathy-edit`
  - Verification phase → `karpathy-verify`

## Output contract

- State plan only if task is non-trivial.
- State verification method before claiming completion.
- Mention unrelated issues you notice; do not fix them unless asked.
