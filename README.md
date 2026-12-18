# Agent Architect

A portable, ICM-inspired workspace method and agent skill for starting work, structuring recurring workflows, and safely reorganizing existing projects.

The skill in this repository is named **`work-start`**; install it in a folder with that name.

## What is included

- SKILL.md: cross-agent work-start skill instructions.
- references/: workspace forms, context layers, Engelbart's augmentation lens, and source attribution.
- assets/templates/: starter files for workspace catalogs and stage contracts.

## Install

### Claude Code

Copy `SKILL.md`, `references/` and `assets/` into Claude Code's personal skills directory, `~/.claude/skills/work-start/` (or `.claude/skills/work-start/` in a project). Then invoke `/work-start` in Claude Code.

### Codex

Copy `SKILL.md`, `references/` and `assets/` to `~/.agents/skills/work-start/` (user) or `.agents/skills/work-start/` (repository), then invoke it with `$work-start`. These are the paths in OpenAI's current [Build skills](https://learn.chatgpt.com/docs/build-skills) guide, checked 2026-12-18.

### Other agents

Place the skill folder in the agent's documented skills or commands directory. If the host does not support slash commands, ask the agent to read SKILL.md before starting the task. Keep the skill folder accessible to every agent that should share its guidance.

Host-specific discovery conventions vary; check the agent's current documentation before choosing its install path.

## Use

Invoke /work-start (or the host's equivalent) to orient to a workspace, begin or resume work, or design a reusable folder system. The skill distinguishes one-off execution from building or restructuring a persistent workspace, and requires a reviewable migration proposal before moving or deleting existing files.

## Maintainers

Agents and developers working on this repository should start with [AGENTS.md](AGENTS.md) and [docs/HANDOVER.md](docs/HANDOVER.md). The `docs/` folder and `AGENTS.md` are not part of the skill and do not need to be installed.

## Sources

This package draws on the Interpretable Context Methodology and Doug Engelbart's augmentation work. See references/sources.md for source links and attribution.
