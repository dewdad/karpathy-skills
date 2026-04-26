# Karpathy Skills Pack

A layered, load-on-demand skill architecture for AI coding agents. Based on [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls, split into 9 modular skills so agents only load what's relevant to the current task.

> "The models make wrong assumptions on your behalf and just run along with them without checking. They don't manage their confusion, don't seek clarifications, don't surface inconsistencies, don't present tradeoffs, don't push back when they should."
>
> — Andrej Karpathy

## Quick Start

```bash
# Install all 9 skills globally
skillshare install YOUR_USERNAME/karpathy-skills --all && skillshare sync

# Install only the core + editing skills
skillshare install YOUR_USERNAME/karpathy-skills -s "karpathy-*" && skillshare sync

# Install to a project
skillshare install YOUR_USERNAME/karpathy-skills --all -p && skillshare sync

# Organize under a subdirectory
skillshare install YOUR_USERNAME/karpathy-skills --all --into karpathy && skillshare sync
```

After install, skills are available in any AI CLI that skillshare syncs to (OpenCode, Claude Code, Cursor, Windsurf, etc.).

## Architecture

Three layers. Load only the layers you need.

```
Layer 1 — Core Policy          (always relevant)
  └── karpathy-core

Layer 2 — Phase Skills         (one per work phase)
  ├── karpathy-plan            planning
  ├── karpathy-edit            coding
  └── karpathy-verify          verification

Layer 3 — Context Overlays     (one per project type + one per task type)
  ├── project-greenfield       new code
  ├── project-maintenance      existing code
  ├── task-bugfix              fixing bugs
  ├── task-feature             adding features
  └── task-refactor            restructuring
```

### What each skill does

| Skill | Lines | Purpose |
|-------|------:|---------|
| **karpathy-core** | ~30 | Universal 4-rule policy: clarify → simplify → scope → verify |
| **karpathy-plan** | ~50 | Interpretation matrix, assumption surfacing, pushback triggers |
| **karpathy-edit** | ~50 | Scope discipline, orphan cleanup rules, style matching |
| **karpathy-verify** | ~50 | Task→goal transformation, verification loop, reporting format |
| **project-greenfield** | ~50 | Anti-premature-abstraction, minimal-start rules, tech stack checklist |
| **project-maintenance** | ~50 | Codebase assessment, pattern matching, migration safety |
| **task-bugfix** | ~35 | Reproduce → diagnose → fix minimally → verify |
| **task-feature** | ~40 | Scope → plan incrementally → implement → verify |
| **task-refactor** | ~40 | Baseline → restructure one thing at a time → verify preservation |

**Typical loaded set: 100–150 lines** (core + 1 phase + 1 overlay). Never the full ~400.

## Loading Strategy

Don't load everything. Pick 2–3 skills that match the job.

| Agent / Role | Recommended Skills |
|---|---|
| **Planner** | `karpathy-core` + `karpathy-plan` + one `project-*` |
| **Coder** | `karpathy-core` + `karpathy-edit` + one `task-*` |
| **Verifier** | `karpathy-core` + `karpathy-verify` |
| **Reviewer** | `karpathy-core` + `karpathy-edit` + `karpathy-verify` |
| **Full solo agent** | `karpathy-core` + `karpathy-plan` + `karpathy-edit` + one `task-*` |

### OpenCode / OpenClaw examples

```python
# Bugfix in a legacy codebase
load_skills=["karpathy-core", "karpathy-edit", "task-bugfix", "project-maintenance"]

# New feature in a greenfield project
load_skills=["karpathy-core", "karpathy-plan", "task-feature", "project-greenfield"]

# Code review
load_skills=["karpathy-core", "karpathy-edit", "karpathy-verify"]

# Quick refactor
load_skills=["karpathy-core", "karpathy-edit", "task-refactor"]
```

### Selective install by role

```bash
# Only need planning + verification (reviewer setup)
skillshare install YOUR_USERNAME/karpathy-skills -s karpathy-core,karpathy-edit,karpathy-verify && skillshare sync

# Only need task overlays (already have core installed)
skillshare install YOUR_USERNAME/karpathy-skills -s "task-*" && skillshare sync
```

## Usage Examples & Expected Outcomes

### Example 1: Ambiguous feature request

**User prompt:**
> "Add validation to the signup form"

**Without skills** — agent silently picks an interpretation, adds email regex, password strength meter, CAPTCHA, phone validation, and a custom toast notification system. 200+ lines changed across 8 files.

**With `karpathy-core` + `karpathy-plan`** — agent responds:

```
What I understood: Add input validation to the existing signup form.

What I'm assuming:
- The signup form is in src/components/SignupForm.tsx (found via search)
- "Validation" means client-side field validation before submit
- Existing form has email and password fields

What I'd ask:
1. Which fields need validation? (email format? password strength? both?)
2. Should validation be client-side only, or also server-side?
3. Are there existing validation patterns in the codebase I should follow?

I see a Zod schema in src/lib/validators.ts used elsewhere. I'd follow
that pattern. Should I proceed with email + password validation using Zod?
```

**Result:** 15 lines changed in 2 files. Matches existing codebase patterns.

---

### Example 2: Bugfix with side effects

**User prompt:**
> "The date picker shows the wrong month when you click next"

**Without skills** — agent reads the date picker code, fixes the month offset, then also renames `handleClick` to `handleMonthNavigation`, adds TypeScript generics to the component, reformats the imports, and "improves" the CSS class names. Diff: 45 lines across 3 files.

**With `karpathy-core` + `karpathy-edit` + `task-bugfix`** — agent:

1. Writes a test that reproduces the off-by-one month bug
2. Traces to root cause: `setMonth(month + 1)` should be `setMonth(month)`
3. Fixes the single line
4. Runs the reproducer — passes
5. Runs existing tests — all pass
6. Notes: "FYI, `handleClick` on line 42 is a vague name. Didn't rename it — not part of this fix."

**Result:** 1 line changed, 1 test added. Clean diff a reviewer can understand instantly.

---

### Example 3: New project scaffolding

**User prompt:**
> "Create a REST API for user management"

**Without skills** — agent creates 15 files: abstract base controller, generic repository pattern, dependency injection container, custom ORM wrapper, middleware pipeline framework, config loader with 4 environment support, and a user endpoint buried somewhere inside. 800+ lines before the first endpoint works.

**With `karpathy-core` + `karpathy-plan` + `project-greenfield`** — agent:

```
Before I scaffold, a few questions:

1. Tech stack: Express? Fastify? Hono? (I'd suggest Express for simplicity unless you need performance)
2. Database: Postgres? SQLite? In-memory for now?
3. Auth: Needed now, or add later?
4. Scope: CRUD for users, or something more specific?

My suggestion: start with Express + SQLite + 3 files (server.ts, routes/users.ts,
db.ts). Add layers when pain appears. Sound good?
```

**Result:** 3 files, ~80 lines, working endpoint in minutes. No premature abstraction.

---

### Example 4: Refactoring with safety

**User prompt:**
> "Extract the payment logic from OrderService into its own PaymentService"

**Without skills** — agent extracts the class, but also renames variables, reorders methods, changes the error handling pattern, updates comments, and modifies two unrelated test files. The test suite has 3 new failures.

**With `karpathy-core` + `karpathy-edit` + `task-refactor`** — agent:

1. Runs all tests — baseline: 142 passing, 0 failing
2. Extracts `PaymentService` class with methods moved verbatim (no renames)
3. Updates `OrderService` to delegate to `PaymentService`
4. Runs all tests — 142 passing, 0 failing
5. Reports: "Extracted 4 methods into PaymentService. All 142 tests still pass. No behavior changes."

**Result:** Clean extraction. Same test results before and after. Reviewable diff.

## How to Know It's Working

These skills are working when you observe:

| Signal | What changed |
|--------|-------------|
| **Smaller diffs** | Only requested changes appear in PRs |
| **Questions first** | Agent asks before implementing when ambiguous |
| **No drive-by changes** | Adjacent code left untouched |
| **Simpler code** | Less abstraction, fewer files, fewer lines |
| **Verification included** | Agent states what it tested and how |
| **Pushback on scope** | Agent flags overengineering, proposes simpler alternatives |

## Skill Compatibility

Works with any AI CLI target supported by [skillshare](https://github.com/runkids/skillshare):

- **OpenCode** — skills loaded via `load_skills=[]` in task delegation
- **Claude Code** — skills synced to `~/.claude/skills/`
- **Cursor** — skills synced to `~/.cursor/skills/`
- **Windsurf** — skills synced to `~/.windsurf/skills/`
- **50+ more** — any target configured in skillshare

## Managing Skills

```bash
# Check for updates
skillshare check

# Update all
skillshare update --all && skillshare sync

# Disable a skill temporarily
skillshare disable task-refactor && skillshare sync

# Re-enable
skillshare enable task-refactor && skillshare sync

# Uninstall one skill
skillshare uninstall task-refactor && skillshare sync

# Uninstall all karpathy skills
skillshare uninstall -G karpathy && skillshare sync   # if installed with --into karpathy
```

## Design Principles

1. **One skill, one concern** — Planning, editing, and verifying are separate behaviors that occur in different phases.
2. **Short descriptions** — Each description fits the agent's skill-selection prompt with specific trigger phrases.
3. **Terse bodies** — Rules, tables, and checklists. No prose paragraphs or lengthy explanations.
4. **Token-efficient** — Core is ~30 lines. Overlays are ~40–60 lines. A typical 3-skill load is ~130 lines.
5. **Cross-framework** — Standard skillshare SKILL.md format. Works everywhere skillshare syncs.
6. **Composable** — Mix one phase skill + one context overlay per task. No conflicts between skills.

## Credits

Based on [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) about LLM coding pitfalls. Original monolithic skill by [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills). This repo splits the principles into a modular, token-efficient skill pack.

## License

[MIT](LICENSE)
