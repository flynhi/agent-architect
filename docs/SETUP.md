# Setup

## Prerequisites
- Git. Nothing else: no runtime, dependencies, environment variables, database, build, or migrations.
- A host agent (Claude Code, Codex, or another Agent Skills host) only for behavioral testing.

## Get the code
```bash
git clone https://github.com/flynhi/agent-architect.git
cd agent-architect
```

## Install the skill for testing
The install folder must be named `work-start`. Copy only the skill files:

```bash
# Claude Code (personal)
mkdir -p ~/.claude/skills/work-start
cp -R SKILL.md references assets ~/.claude/skills/work-start/

# Codex (user; repo-level would be .agents/skills/work-start)
mkdir -p ~/.agents/skills/work-start
cp -R SKILL.md references assets ~/.agents/skills/work-start/
```

Invoke with `/work-start` (Claude Code) or `$work-start` (Codex). Restart the host if the skill does not appear.

## Checks
No automated checks exist yet. Manual checks used in the 2026-12-18 audit:
- `SKILL.md` frontmatter has `name: work-start` and a `description` under 1024 characters (212).
- Every relative Markdown link resolves, except the intentional placeholder in `assets/templates/AGENTS.md`.

## Build, deploy, test commands
None. Not applicable to a Markdown-only skill.

## Troubleshooting
- Skill not listed: confirm the folder name is `work-start` and `SKILL.md` is directly inside it; check the host's current docs for its skills path.
- Host loads the wrong instructions: make sure you did not copy the repository's `AGENTS.md` into the workspace you are testing in.
