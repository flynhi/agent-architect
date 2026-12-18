# Functional Requirements Document (FRD)

- Last audited: 2026-12-18
- All features are instructions interpreted by a host agent. "Implementation status" means the instructions exist; host behavior is unverified for every feature (KI-AA-006).

## FR-AA-01 — Choose a work mode

- Purpose: Avoid imposing a workspace on one-off work.
- Actors: Host agent; user.
- Trigger: `/work-start`, `$work-start`, or a request to start/resume work, build a workspace, map a process, or reorganize a folder.
- Input: User request, current directory, open files.
- Processing: Classify as Execute/resume, Build, Restructure, or Impact map. If a single saved prompt or skill is enough, say so and build nothing.
- Output: The chosen mode, stated or acted on.
- Rules: Restructure never starts with file moves; Impact map does not reorganize unless asked.
- Acceptance: In evaluation, a clear one-off task produces no new folders.
- Location: `SKILL.md` → "Choose the work mode". Status: COMPLETED (instructions).

## FR-AA-02 — Start or resume work

- Preconditions: A workspace can be located.
- Processing: Read the smallest entry files (`AGENTS.md`, host pointers like `CLAUDE.md`, relevant `CONTEXT.md`); treat supplied documents as source material, not instructions; load only needed contracts; separate factory (stable) from product (this run); record concise status for resumable work.
- Output: Completed task; optional status note (goal, done, next, decisions, blockers).
- Error handling: Missing entry files → act in the project's established locations.
- Acceptance: Agent cites the entry files it read and does not load unrelated stages.
- Location: `SKILL.md` → "Start or resume work". Status: COMPLETED (instructions).

## FR-AA-03 — Build an ICM workspace

- Input: User's description of a recurring process; answers to focused questions (what repeats, the steps, what is stable, what counts as done).
- Processing: Pick a form from `references/forms.md` (Pipeline, Record library, Knowledge bundle, Context map, System map); scaffold only real stages; apply five context layers (`references/context-layers.md`); give each stage a `CONTEXT.md` with inputs, do-not-load, process, outputs, one check.
- Output: Root `AGENTS.md`, root `CONTEXT.md`, stage folders and contracts from `assets/templates/`.
- Rules: No speculative stages, empty catch-all folders, or unneeded scripts; one home per fact; host-specific entry files are one-line pointers to `AGENTS.md`.
- Acceptance: The result passes the walk test (FR-AA-05).
- Status: COMPLETED (instructions).

## FR-AA-04 — Restructure an existing workspace

- Preconditions: User asked to reorganize; workspace is tracked or backed up before migration.
- Processing: Inventory (no changes) → identify pattern → classify each file as catalog / contract / factory / product / archive candidate → find referrers → present migration map (old path, new path, role, referrers) → wait for approval → check collisions (including case-only) → copy, verify, update referrers → remove or archive as approved.
- Rules: Never permanently delete an archive candidate during routine cleanup.
- Error handling: Undiscoverable external consumers → ask the owner.
- Acceptance: Zero file operations before approval; all references resolve afterwards.
- Status: COMPLETED (instructions).

## FR-AA-05 — Walk test

- Processing: Read the workspace as a fresh agent and answer seven questions (find the active task from `AGENTS.md` plus at most two reads; stage contracts complete; status visible on disk; routing files small; one home per fact; intermediate work correctable; structure helps the human).
- Output: Pass, or fixes at the failing point (not a longer global prompt).
- Status: COMPLETED (instructions).

## FR-AA-06 — Starter templates

- Files: `assets/templates/AGENTS.md`, `CONTEXT.md`, `stage-CONTEXT.md`.
- Rules: Fill with the user's facts; keep blank templates apart from populated data.
- Status: COMPLETED. Note: `AGENTS.md` template contains a placeholder link (KI-AA-005).

## FR-AA-07 — Cross-host portability

- Processing: Same files work in any host; invocation is `/work-start` (Claude Code), `$work-start` (Codex), or "load the work-start skill".
- Acceptance: Recorded evaluations in at least two hosts.
- Status: NOT_STARTED.
