# Decisions

Dates are the commit date (2026-12-11) unless noted. Reasoning is reconstructed from repository text; no separate decision record existed.

## AA-ADR-001 — Adapt ICM, do not vendor it
- Context: Upstream `RinDig/icm-architect` (MIT) provides the method, scripts and templates.
- Decision: Adapt operating ideas only; write original concise templates; vendor no scripts.
- Alternatives: Fork upstream; depend on it.
- Consequences: No upstream license text needs to ship, but upstream updates are not tracked automatically (KI-AA-007).
- Validity: Valid. Evidence: `references/sources.md`.

## AA-ADR-002 — Filesystem is the carrier of the method
- Decision: Plain Markdown and folders; no vendor tool or hidden chat state as the only source of truth.
- Consequences: Any host that reads files can continue the work. Evidence: `SKILL.md` "Portability".
- Validity: Valid.

## AA-ADR-003 — Smallest useful structure
- Decision: One-off tasks get no workspace; build only real stages; no speculative folders or scripts.
- Evidence: `SKILL.md` "Choose the work mode", "Build an ICM workspace".
- Validity: Valid.

## AA-ADR-004 — Restructure is an approved migration
- Decision: Inventory and propose before any move, rename or delete; copy-verify-then-remove; never permanently delete archive candidates.
- Validity: Valid. Must not be weakened without owner approval.

## AA-ADR-005 — Skill name `work-start`, repository name `agent-architect`
- Context: Hosts require the install folder to match the skill name.
- Decision (observed): Skill is `work-start`; repository is the broader "Agent Architect" package.
- Validity: Valid; README now states the mapping (KI-AA-008).

## AA-ADR-006 — Use `AGENTS.md` as the identity file; host files are one-line pointers
- Evidence: `SKILL.md` "Build an ICM workspace" step 3; `references/context-layers.md`.
- Validity: Valid.

## AA-ADR-007 — Codex install path follows current OpenAI docs (2026-12-18, handover)
- Context: README used `~/.codex/skills/`; OpenAI's current page lists `.agents/skills/` and `~/.agents/skills/`.
- Decision: README updated to the documented paths.
- Validity: Re-check each release.
