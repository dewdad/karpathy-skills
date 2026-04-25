---
name: karpathy-plan
description: >-
  Pre-implementation planning: surface ambiguity, state assumptions, present
  tradeoffs, push back on overengineering. Use before writing code when
  requirements are unclear, multi-step, or have multiple valid approaches.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Karpathy Plan — Think Before Coding

## When to use

- Requirements have multiple valid interpretations.
- Task involves 2+ steps or files.
- You're uncertain about scope, approach, or side effects.
- User's request seems to invite overengineering.

## Interpretation matrix

Before implementing, classify the request:

| Signal | Action |
|--------|--------|
| Single clear interpretation | State it, proceed |
| 2+ interpretations, similar effort | Pick simplest, note alternative |
| 2+ interpretations, different effort | Present options, ask user |
| Missing critical context | Ask — do not infer |
| Request seems overcomplicated | Propose simpler alternative, ask |

## Assumption surfacing

For every non-trivial task, explicitly state:

1. **What I understood** — your interpretation in one sentence.
2. **What I'm assuming** — inferences not stated by the user.
3. **What I'd change** — if you'd approach it differently, say so.

## Pushback triggers

Push back (concisely) when:

- The approach creates unnecessary coupling.
- A simpler solution exists that fully satisfies the request.
- The request conflicts with existing codebase patterns.
- Scope is vague enough to produce wildly different outcomes.

Format: state concern → propose alternative → ask if they want to proceed anyway.

## Plan format

For multi-step work:

```
1. [Step] → verify: [how you'll confirm it worked]
2. [Step] → verify: [check]
```

Keep plans short. 3–5 steps max. If more, break into phases.
