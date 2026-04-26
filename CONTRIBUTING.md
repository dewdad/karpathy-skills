# Contributing

## Adding a New Skill

1. Create a directory: `your-skill-name/SKILL.md`
2. Use this frontmatter template:

```yaml
---
name: your-skill-name
description: >-
  One sentence with specific trigger phrases. Use when [specific scenario].
  Do not use for [anti-scope].
license: MIT
metadata:
  author: your-name
  version: 1.0.0
---
```

3. Write the body following these rules.

### Skill body rules

- **Max ~60 lines.** If longer, you're including too much. Split into a separate skill.
- **Use tables and checklists**, not prose paragraphs. Agents parse structure better than paragraphs.
- **Include a "When to use" section.** One bullet list, 3–5 items.
- **Include a "DO NOT" section** (or anti-patterns). Agents need explicit boundaries.
- **No examples in operational skills.** Put examples in separate `*-examples` skills if needed.

### Description rules

The description is what agents see *before* deciding to load the skill. It must be:

- **Specific** — "Use when fixing a reported bug" not "Use for debugging tasks"
- **Trigger-rich** — include the words a user would say that should activate this skill
- **Bounded** — state what it's NOT for if the name is ambiguous
- **One sentence to three sentences max** — this goes into the agent's skill catalog

### Naming conventions

| Layer | Prefix | Example |
|-------|--------|---------|
| Core policy | `karpathy-` | `karpathy-core` |
| Phase skill | `karpathy-` | `karpathy-edit` |
| Project type | `project-` | `project-greenfield` |
| Task type | `task-` | `task-bugfix` |
| Examples | `*-examples` | `karpathy-examples-bugfix` |

## Modifying an Existing Skill

1. Keep changes surgical — match the existing style of the skill.
2. Don't inflate line count. If adding a rule, consider removing a less useful one.
3. Test locally:

```bash
skillshare install ./your-skill-name --force && skillshare sync
```

4. Bump `metadata.version` in the frontmatter.

## Testing

Validate that all skills parse correctly:

```bash
# Install all from local repo
for dir in */; do
  if [ -f "$dir/SKILL.md" ]; then
    skillshare install "./$dir" --force --json
  fi
done
skillshare sync

# Verify they appear
skillshare list --json
```

On Windows (PowerShell):

```powershell
Get-ChildItem -Directory | Where-Object { Test-Path "$($_.Name)/SKILL.md" } |
  ForEach-Object { skillshare install "./$($_.Name)" --force --json }
skillshare sync
skillshare list --json
```

## Design Philosophy

- **One skill = one concern.** Don't mix planning guidance with editing rules.
- **Agents, not humans, read these.** Optimize for parseability, not readability.
- **Less is more.** A 30-line skill that's always loaded beats a 200-line skill that's sometimes useful.
- **Token cost is real.** Every line in a skill costs tokens on every turn the skill is active. Justify each line.
