---
name: project-greenfield
description: >-
  Rules for building new modules, services, or apps from scratch. Covers
  project structure decisions, dependency selection, and avoiding premature
  abstraction. Use when creating something new rather than modifying existing code.
license: MIT
metadata:
  author: karpathy-skills
  version: 1.0.0
---

# Project Greenfield — New Code

## When to use

Starting a new project, module, service, or significant new subsystem. Not for adding features to existing code.

## Principles

### Start minimal

- Begin with the simplest structure that works. Add layers only when pain appears.
- One file is fine until it isn't. Don't pre-split into 10 files "for organization."
- No dependency you haven't justified. Each dep is a liability.

### Avoid premature decisions

- Don't pick an ORM before you know your query patterns.
- Don't pick a state management library before you know your data flow.
- Don't create interfaces/abstractions before you have 2+ implementations.

### Structure decisions

Ask before deciding:
- Monorepo vs multi-repo
- Framework vs library vs vanilla
- Build tool selection
- Directory layout conventions

If the user hasn't specified, propose the simplest viable option and ask.

## Checklist

Before writing code:

- [ ] Core requirement is clear (ask if not)
- [ ] Tech stack is decided (propose if not)
- [ ] Project structure is agreed upon
- [ ] Success criteria defined (what does "working" mean?)

## Anti-patterns to avoid

- Folder structures copied from "best practice" blog posts without justification.
- Abstract base classes with a single implementation.
- Configuration systems for things that won't change.
- Error handling for scenarios that can't happen yet.
- "Utils" or "helpers" directories — name things by what they do.
