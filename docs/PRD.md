# Product Requirements Document (PRD)

- Product: Agent Architect — `work-start` skill
- Status: Reconstructed from repository contents on 2026-12-18; no prior requirements document existed
- Evidence labels: VERIFIED (in repo files), ASSUMED (inferred), PROPOSED (recommendation)

## 1. Overview and vision

`work-start` is a portable Agent Skill that tells an AI agent how to begin or resume work in a workspace and, when the work recurs, how to shape it into a small, readable folder system based on the Interpretable Context Methodology (ICM). Vision (VERIFIED from README/SKILL.md): the filesystem and readable artifacts carry the method; any host agent can pick up the same work.

## 2. Problem statement

Agents start tasks without orienting to existing instructions, impose structure where none is needed, load too much context, and reorganize folders unsafely. Recurring work is often left in chat instead of reusable, inspectable files.

## 3. Users

| Persona | Need |
|---|---|
| Individual knowledge worker / developer | Turn a repeated process into a workspace an agent can run reliably |
| AI coding or general agent | Clear rules for which files to read, when to build, and when not to |
| Owner of an existing messy folder or vault | Safe, reviewable restructure with no surprise moves or deletions |

## 4. Requirements

| ID | Requirement | Priority | Status |
|---|---|---|---|
| FR-AA-01 | Choose a work mode: Execute/resume, Build, Restructure, Impact map | P0 | COMPLETED (instructions) |
| FR-AA-02 | Start or resume work by reading the smallest applicable entry files | P0 | COMPLETED (instructions) |
| FR-AA-03 | Build the smallest useful ICM workspace from the user's real process | P0 | COMPLETED (instructions) |
| FR-AA-04 | Restructure via inventory, classification, migration map, approval, verified copy | P0 | COMPLETED (instructions) |
| FR-AA-05 | Validate a workspace with the walk test | P1 | COMPLETED (instructions) |
| FR-AA-06 | Provide starter templates for catalog and stage contracts | P1 | COMPLETED |
| FR-AA-07 | Work across hosts (Claude Code, Codex, others) | P0 | NOT_STARTED (unverified) |
| NFR-AA-01 | Safety: no move/rename/delete without an approved concrete proposal | P0 | COMPLETED (policy) |
| NFR-AA-02 | Portability: plain Markdown and folders; no vendor-only state | P0 | COMPLETED (by design) |
| NFR-AA-03 | Context economy: load only the active step's contract and inputs | P1 | COMPLETED (instructions) |
| NFR-AA-04 | Attribution of upstream method and sources | P1 | COMPLETED |

Functional detail: [FRD.md](FRD.md).

## 5. User journeys

- **Resume:** user invokes `/work-start` in a project → agent reads `AGENTS.md`/`CONTEXT.md` → does the task → records status only if the work is resumable.
- **Build:** user describes a recurring process → agent asks a few focused questions → picks a form → scaffolds real stages with contracts and checks → runs the walk test.
- **Restructure:** user asks to reorganize a folder → agent inventories and classifies → presents a migration map → waits for approval → copies, verifies, updates referrers, then removes or archives.

## 6. Acceptance criteria (product)

- Each mode behaves as described in a recorded evaluation on at least Claude Code and Codex (PROPOSED; not yet done).
- No evaluation shows an unapproved move, rename, or delete.
- A workspace built by the skill passes the walk test when read by a fresh agent.

## 7. Success metrics (PROPOSED, no baseline)

- Restructure runs with zero unapproved file operations.
- Walk-test pass rate for built workspaces.
- Number of reads a fresh agent needs to find the active task (target: AGENTS.md + at most two).

## 8. Scope

In scope: the skill, references, templates, install guidance. Out of scope: scripts, generated indexes, runtime services, real-time multi-agent coordination (explicitly excluded in SKILL.md "Limits and escalation").

## 9. Assumptions and constraints

- ASSUMED: the target user is the repository owner and similar individual users; no external stakeholders are documented.
- Host skill paths and invocation syntax change; see KI-AA-002.
- REQUIRES CONFIRMATION: whether this skill is meant to ship together with `project-lifecycle-manager` (companion repo) as one suite.

## 10. Roadmap

See [ROADMAP.md](ROADMAP.md).
