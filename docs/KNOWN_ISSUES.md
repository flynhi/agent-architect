# Known Issues and Technical Debt

- Last audited: 2026-12-18 (fresh clone at `e1178f4`)
- No runtime code exists, so there are no runtime bugs. Issues below concern packaging, licensing, and verification.

| ID | Severity | Status | Issue | Evidence / impact | Recommended action |
|---|---|---|---|---|---|
| KI-AA-001 | Medium | OPEN | No `LICENSE` file in a public repository | `git ls-files` shows no license. `references/sources.md` credits MIT-licensed upstream `RinDig/icm-architect` | Owner chooses a license (MIT would match upstream and the companion repo). Licensing changes need owner approval |
| KI-AA-002 | Low | RESOLVED (handover branch) | README told Codex users to install in `~/.codex/skills/work-start/` | OpenAI's "Build skills" page (checked 2026-12-18) lists `.agents/skills/` (repo) and `~/.agents/skills/` (user); `~/.codex/skills` is not listed | README updated; re-check before each release |
| KI-AA-003 | Low | OPEN | README says to copy the whole repository into the skill folder | After this handover, that also copies `README.md`, `AGENTS.md`, `CHANGELOG.md`, `docs/` into the installed skill. Harmless (hosts load `SKILL.md`), but untidy, and the root `AGENTS.md` could be mistaken for workspace instructions | PROPOSED: move the skill into `skills/work-start/` (as the companion repo does) or document copying only `SKILL.md`, `references/`, `assets/` |
| KI-AA-004 | Low | OPEN | No automated validation or CI | No scripts or workflows | Reuse the approach of `flynhi/AI-Project-Lifecycle-Manager/scripts/validate_skill.py`, with placeholder links in `assets/templates/` excluded |
| KI-AA-005 | Low | OPEN | Placeholder link in template | `assets/templates/AGENTS.md` links `relative/path.md`; a strict link checker will flag it | Exclude `assets/templates/` from link checks or write the placeholder as code text |
| KI-AA-006 | Medium | OPEN | Behavior unverified in any host | No evaluation records | Write scenarios for Execute, Build, Restructure, Impact map and run them in Claude Code and Codex |
| KI-AA-007 | Low | OPEN | Upstream drift | `sources.md` summarizes upstream ideas but does not pin an upstream commit | Record the upstream commit or date reviewed |
| KI-AA-008 | Low | OPEN | Skill name differs from repository name | Skill is `work-start`, repository is `agent-architect`; users may look for `/agent-architect` | Keep as is (install folder must be `work-start`), but state it at the top of the README (done on handover branch) |
