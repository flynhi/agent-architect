# Agent Instructions — agent-architect repository

> This file is for agents **maintaining this repository**. It is not part of the `work-start` skill and is not a template. The skill's template is `assets/templates/AGENTS.md`.

## Project
A Markdown-only Agent Skill named `work-start` (ICM-inspired workspace method). No code, dependencies, or CI.

## Read first
1. `docs/HANDOVER.md`
2. `SKILL.md`
3. `docs/PROJECT_STATUS.md`, `docs/KNOWN_ISSUES.md`

## Structure
- `SKILL.md` — the skill (frontmatter `name: work-start`).
- `references/` — loaded on demand from `SKILL.md`.
- `assets/templates/` — blank starters; keep placeholders.
- `docs/` — maintainer documentation (PRD, FRD, TRD, architecture, status, roadmap, decisions, issues, setup, handover).

## Conventions
- Keep `SKILL.md` concise; move detail into a reference and link it at the point of use.
- Every relative link must resolve (except placeholders in `assets/templates/`).
- Keep `description` under 1024 characters and the name lowercase-hyphenated.
- Keep templates original; do not copy upstream ICM files (see `references/sources.md`).
- Update `CHANGELOG.md` and `docs/PROJECT_STATUS.md` with every user-facing change.

## Testing
No automated tests. Verify changes by recorded manual scenarios (see `docs/HANDOVER.md` section G). Never claim a host works without a record.

## Git
Feature branch → PR to `main`. Do not commit, push, merge, rewrite history, or release without explicit approval.

## Do not change without owner approval
- Skill name/folder `work-start`; restructure safety rules; license; repository layout (moving `SKILL.md` breaks installs).
