# Karpathy Skills Pack

A layered, load-on-demand skill architecture for AI coding agents. Based on [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls, split into modular skills so agents only load what's relevant to the current task.

## Install via Skillshare

```bash
# Install all skills
skillshare install <user>/karpathy-skills --all && skillshare sync

# Install selectively
skillshare install <user>/karpathy-skills -s karpathy-core,karpathy-edit && skillshare sync

# Install to a subdirectory
skillshare install <user>/karpathy-skills --all --into karpathy && skillshare sync

# Install to project
skillshare install <user>/karpathy-skills --all -p && skillshare sync
```

## Architecture

Three layers, loaded on demand:

### Layer 1 — Core Policy (always relevant)

| Skill | Purpose | Lines |
|-------|---------|-------|
| `karpathy-core` | Universal coding policy: clarify → simplify → scope → verify | ~30 |

### Layer 2 — Phase Skills (load per work phase)

| Skill | Purpose | When to load |
|-------|---------|-------------|
| `karpathy-plan` | Ambiguity handling, assumption surfacing, tradeoffs | Before coding |
| `karpathy-edit` | Surgical change discipline, diff minimization | While editing code |
| `karpathy-verify` | Tests-first, success criteria, verification loops | Before claiming done |

### Layer 3 — Context Overlays (load per project type or task type)

| Skill | Purpose | When to load |
|-------|---------|-------------|
| `project-greenfield` | New project/module rules, anti-premature-abstraction | Starting fresh |
| `project-maintenance` | Legacy codebase rules, pattern matching, migration safety | Existing codebases |
| `task-bugfix` | Reproduce → diagnose → fix minimally → verify | Fixing bugs |
| `task-feature` | Scope → plan incrementally → implement → verify | Adding features |
| `task-refactor` | Baseline tests → restructure → verify preservation | Refactoring |

## Loading Strategy

Don't load everything. Load what fits the job:

| Agent / Role | Recommended Skills |
|---|---|
| Planner | `karpathy-core` + `karpathy-plan` + one `project-*` |
| Coder | `karpathy-core` + `karpathy-edit` + one `task-*` |
| Verifier | `karpathy-core` + `karpathy-verify` |
| Reviewer | `karpathy-core` + `karpathy-edit` + `karpathy-verify` |

### OpenCode example

```bash
# In load_skills for a coding task:
load_skills=["karpathy-core", "karpathy-edit", "task-feature"]

# For a planning/architecture task:
load_skills=["karpathy-core", "karpathy-plan", "project-greenfield"]
```

## Design Principles

1. **One skill, one concern** — Plan, edit, and verify are separate behaviors in separate phases.
2. **Short descriptions** — Each description fits the agent's skill-selection context window.
3. **Terse bodies** — Rules, tables, and checklists. No prose paragraphs.
4. **Token-efficient** — Core is ~30 lines. Overlays are ~40–60 lines. Total loaded set: 100–150 lines.
5. **Cross-framework** — Works with any AI CLI that supports skillshare (OpenCode, Claude, Cursor, etc.).

## License

MIT
