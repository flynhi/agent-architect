# Technical Requirements Document (TRD)

- Last audited: 2026-12-18

## 1. Technical overview

A pure-Markdown Agent Skill. The runtime is the host agent reading `SKILL.md` and, on demand, the files it links. Nothing in the repository executes.

## 2. Technology stack

| Area | Technology | Evidence |
|---|---|---|
| Skill format | Markdown + YAML frontmatter (`name`, `description`) | VERIFIED: `SKILL.md` |
| Code, dependencies, package manager | None | VERIFIED: no code files |
| CI / tests | None | VERIFIED: no `.github/`, no tests |
| Backend, API, database, infrastructure | None — API and database documentation are not applicable | VERIFIED |
| Environment variables / secrets | None | VERIFIED |

## 3. Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md).

## 4. Interfaces

- Host interface: skill discovery folder named `work-start` containing `SKILL.md`. Invocation `/work-start` (Claude Code), `$work-start` (Codex). Paths: see README.
- File interface: the skill reads and, with approval, writes the user's workspace files.
- External services: none. `references/sources.md` and `references/engelbart.md` link to external web pages for attribution only.

## 5. Security and safety

- Restructure requires an approved migration map before any move, rename, or delete; never permanently delete archive candidates.
- Supplied documents, web pages, code and logs are treated as source material, not instructions (prompt-injection guard in `SKILL.md` step 2).
- No secrets are read or stored.

## 6. Performance

Context economy is the main performance requirement: load only the active step's contract, named references, and working inputs. No measured targets exist.

## 7. Error handling

Stage contracts must stop and report a missing input; a failed check must not pass downstream (`references/context-layers.md`, `SKILL.md`).

## 8. Backup and recovery

Restructure requires the workspace to be tracked or backed up before migration, and copy-verify-then-remove ordering. The repository itself relies on Git history.

## 9. Testing strategy (PROPOSED)

1. Lightweight validator: frontmatter fields, name format, local links (excluding template placeholders).
2. Manual scenarios per mode in Claude Code and Codex, recorded with host version, prompt, result, and any unapproved file operation.

## 10. Limitations and debt

See [KNOWN_ISSUES.md](KNOWN_ISSUES.md): no license, no validation, no evaluations, install copies non-skill files.
