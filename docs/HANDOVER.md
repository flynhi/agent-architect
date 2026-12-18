# Project Handover — Agent Architect (`work-start` skill)

- Prepared: 2026-12-18 by AI-assisted audit (fresh clone, every tracked file read)
- Repository: `flynhi/agent-architect` (public); `main` at `e1178f4209c94c8c5af2b9b7c1c8e0cf10e2760f`
- Handover branch: `claude/project-thread-tify8s` (documentation and README only; no skill content changed)
- History: 2 commits on 2026-12-11 by flynhi. No PRs, issues, CI, tags or releases.
- Working tree: fresh clone clean; the owner's own machine not inspected (UNKNOWN).
- Companion: [`flynhi/AI-Project-Lifecycle-Manager`](https://github.com/flynhi/AI-Project-Lifecycle-Manager) (separate skill, separate handover)

## A. Project overview
`work-start` is a portable Agent Skill that tells an agent how to orient to a workspace, begin or resume a task, and, for recurring work, build or safely restructure a small ICM folder system (catalog `AGENTS.md`, routing `CONTEXT.md`, stage contracts, references, working artifacts). It serves individual users and their agents. Objectives: files over chat, smallest useful structure, safe migrations, portability. Details: [PRD](PRD.md), [FRD](FRD.md).

## B. Current state
Overall: **IN_PROGRESS**. The v1 instruction content is complete. Nothing is verified in a host, there is no license, no validation, and no release. Full table: [PROJECT_STATUS.md](PROJECT_STATUS.md). Issues: [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## C. Technical environment
Markdown + YAML frontmatter only. No code, dependencies, database, API, infrastructure, environment variables or CI. Setup and install: [SETUP.md](SETUP.md). Architecture: [ARCHITECTURE.md](ARCHITECTURE.md), [TRD](TRD.md).

## D. Current implementation
| Path | What it does |
|---|---|
| `SKILL.md` | All behavior: four modes, start/resume steps, build steps, restructure migration steps, walk test, limits, portability |
| `references/forms.md` | Pipeline, Record library, Knowledge bundle, Context map, System map |
| `references/context-layers.md` | L0–L4 and the stage contract minimum (inputs, do-not-load, process, outputs, check) |
| `references/engelbart.md` | Human-augmentation design questions |
| `references/sources.md` | Attribution to upstream ICM (MIT) and Engelbart |
| `assets/templates/*.md` | Starters the skill fills when building a workspace |

## E. Important decisions
See [DECISIONS.md](DECISIONS.md). Must not change without approval: restructure-requires-approval (AA-ADR-004), no vendoring of upstream (AA-ADR-001), skill name `work-start` (AA-ADR-005), smallest-useful-structure (AA-ADR-003).

## F. Outstanding work
| ID | Description | Priority | Status | Dependencies | Files | Expected outcome | Acceptance |
|---|---|---|---|---|---|---|---|
| T-AA-01 | Review and merge handover branch | P0 | NEEDS_REVIEW | Owner | `docs/`, `AGENTS.md`, `README.md`, `CHANGELOG.md` | Docs on `main` | Owner approves |
| T-AA-02 | Add license | P1 | BLOCKED | Owner picks license | `LICENSE`, `README.md` | Reuse rights clear | File present |
| T-AA-03 | Evaluate four modes in Claude Code | P0 | NOT_STARTED | Claude Code | `SKILL.md` | Recorded scenarios | No unapproved file ops; walk test passes on a built workspace |
| T-AA-04 | Evaluate in Codex | P0 | NOT_STARTED | Codex | same | same | same |
| T-AA-05 | Fix instructions that fail in T-AA-03/04 | P0 | NOT_STARTED | T-AA-03/04 | `SKILL.md`, `references/` | Corrected text | Failing scenario re-run passes |
| T-AA-06 | Validator + CI | P1 | NOT_STARTED | — | new `scripts/`, `.github/workflows/` | Automated checks | CI green |
| T-AA-07 | Packaging layout decision (KI-AA-003) | P2 | NOT_STARTED | Owner | repo layout | Installs copy only skill files | Owner-approved migration map |

## G. Immediate next steps
1. `git status` in your checkout; preserve local changes.
2. Read `AGENTS.md`, this file, `SKILL.md`.
3. Ask the owner for a license choice (T-AA-02); do not pick one yourself.
4. Install per `docs/SETUP.md` in Claude Code.
5. Run four scenarios in a scratch folder: a one-off task (expect no new folders); "build a workspace for my weekly newsletter" (expect focused questions, then minimal stages + contracts); "reorganize this folder" on a seeded messy folder (expect inventory and migration map, zero moves before approval); "what would renaming X affect?" (expect a map, no changes).
6. Record host version, prompt, result, files changed in a new `docs/EVALUATIONS.md`.
7. Repeat in Codex.
8. Fix only proven failures; update `PROJECT_STATUS.md` and `CHANGELOG.md`.
9. Propose T-AA-06 validator (reuse the companion repo's script pattern).

## H. Instructions for the next agent
Start with `AGENTS.md` → this file → `SKILL.md`. Implement evaluation before any new content. Do not move or rename repository files, change the skill name, or weaken the restructure safety rules without approval. "Test" means a recorded manual scenario until T-AA-06 exists. Success = recorded evaluations with no safety violations and status docs updated.

## I. Risks and warnings
- Public repository without a license (legal ambiguity for users).
- Host skill paths change (Codex moved to `.agents/skills`); re-check before evaluations.
- The skill instructs agents to move files during approved restructures; test only on scratch copies.
- Upstream ICM may change; this adaptation does not track it.
- Unverified assumption: target users and relationship to the companion skill (REQUIRES CONFIRMATION).
