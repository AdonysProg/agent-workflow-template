# Agent Workflow Template - Setup Guide

## What This Is

A reusable template for setting up multi-persona AI agent workflows (Consultation, Architect, Builder, Reviewer) in any repository. Provides structured change management, protocol selection, code review, and project-specific skills.

## Quick Start

1. **Copy the template files** into your target repository:
   ```bash
   cp AGENTS.md CLAUDE.md TODO.md /path/to/your/repo/
   mkdir -p /path/to/your/repo/skills
   cp -r skills/ /path/to/your/repo/skills/
   ```

2. **Customize AGENTS.md** -- search for `<!-- TEMPLATE:` comments and replace with project-specific content:
   - Project skills list
   - Reviewer triggers
   - Example change workflow
   - Repo shape and main areas
   - Generated code rules
   - Change expectations
   - Testing commands
   - Local environment setup

3. **Customize CLAUDE.md** -- update the skills list to match your AGENTS.md.

4. **Customize skills** -- adapt each `SKILL.md` under `skills/`:
   - `repo-navigator/SKILL.md` -- routing rules, directory map, commands
   - `reviewer/SKILL.md` -- checklist items, project-specific checks
   - `proto-codegen/SKILL.md` -- remove if no proto/codegen; adapt paths if yes

5. **Add project-specific skills** as needed:
   - `skills/mock-generation/` -- if using mockery, gomock, etc.
   - `skills/schema-migration/` -- if using database migrations
   - `skills/deployment/` -- if deployment needs special handling
   - Create a `SKILL.md` in each new skill directory.

6. **Remove TODO.md** if you use Jira or another external tracker. Keep it if you want lightweight local tracking.

7. **Commit** all files to the repository.

## File Inventory

| File | Purpose | Required? |
|---|---|---|
| `AGENTS.md` | Canonical workflow policy for all agents | Yes |
| `CLAUDE.md` | Claude Code entry point, points to AGENTS.md | Yes |
| `TODO.md` | Local task tracking (replaces Jira) | Optional |
| `skills/repo-navigator/SKILL.md` | Map requests to files and commands | Recommended |
| `skills/proto-codegen/SKILL.md` | Proto/codegen safety | If applicable |
| `skills/reviewer/SKILL.md` | Structured code review | Recommended |

## Adding a New Skill

1. Create `skills/<skill-name>/SKILL.md`.
2. Include these sections:
   - **Purpose** -- what this skill does.
   - **When to Use** -- triggers for invoking it.
   - **Workflow** -- step-by-step process.
   - **Guardrails** -- what to never do.
   - **Quick Reference** -- common commands.
3. Register it in both `AGENTS.md` and `CLAUDE.md` under Project Skills.

## Template Markers

All customization points are marked with `<!-- TEMPLATE: ... -->` HTML comments. Search for these to find every spot that needs adaptation:

```bash
grep -r "TEMPLATE:" .
```

## Protocols at a Glance

| Protocol | Use Case | Ceremony Level |
|---|---|---|
| **SPIR** | New features, architecture changes | Full workflow with change records |
| **AIR** | Small features (<300 LOC) | Compressed workflow |
| **BUGFIX** | Bug fixes | Investigation + fix |
| **TICK** | Amendments to recent features | Plan update + implementation |
| **SPIKE** | Research questions | Consultation only |

## Change Records

For SPIR and TICK protocols, create `docs/change-records/<name>.md`:
- Named after ticket ID (e.g., `EDP-13361.md`) or short slug (e.g., `add-caching.md`)
- Each persona appends their section in order
- Serves as resume point if sessions are interrupted

## FAQ

**Q: Do I need all the skills?**
A: No. `repo-navigator` and `reviewer` are recommended for any project. Add others only if relevant (proto-codegen for protobuf projects, mock-generation for mockery projects, etc.).

**Q: Can I add custom protocols beyond SPIR/AIR/BUGFIX/TICK/SPIKE?**
A: Yes, add them to the Protocol Selection table in AGENTS.md with clear criteria.

**Q: What if my project doesn't use Go?**
A: The workflow and personas are language-agnostic. Adapt the testing, build commands, and repo shape sections to your stack.

**Q: How do AGENTS.md and CLAUDE.md relate?**
A: AGENTS.md is the source of truth (works with any AI agent). CLAUDE.md is Claude Code's entry point and defers to AGENTS.md. If they drift, AGENTS.md wins.
