# Roadmap

- Last reviewed: 2026-12-18. Items are intended work, not shipped functionality.

## Completed
- C-AA-1 (2026-12-11): README.
- C-AA-2 (2026-12-11): `work-start` skill, four references, three templates.
- C-AA-3 (2026-12-18): Handover documentation set (this branch, pending review).

## Now
| ID | Outcome | Priority | Dependencies | Acceptance |
|---|---|---|---|---|
| R-AA-01 | Add a license | P1 | Owner chooses license | `LICENSE` present; README states it |
| R-AA-02 | Evaluate all four modes in Claude Code | P0 | Claude Code access | Recorded scenarios; no unapproved file operations |
| R-AA-03 | Evaluate in Codex | P0 | Codex access | Same |

## Next
- R-AA-04 (P1): Lightweight validator + GitHub Actions (frontmatter, name format, links; exclude template placeholders).
- R-AA-05 (P2): Decide packaging layout: keep skill at repo root, or move to `skills/work-start/` so installs copy only the skill (KI-AA-003). Moving files needs owner approval.
- R-AA-06 (P2): Record reviewed upstream commit in `references/sources.md`.

## Later
- R-AA-07 (P3): Decide whether `work-start` and `project-lifecycle-manager` ship as one suite with shared conventions.
- R-AA-08 (P3): First tagged release with a version in frontmatter metadata.

## Recommended sequence
R-AA-01 → R-AA-02 → R-AA-03 → R-AA-04 → R-AA-05 → R-AA-06.
