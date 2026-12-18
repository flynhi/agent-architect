# Architecture

## Components

| Component | Path | Responsibility |
|---|---|---|
| Entry point | `SKILL.md` | Mode selection, start/resume, build, restructure, walk test, limits, portability |
| Forms | `references/forms.md` | Five workspace forms and selection cues |
| Context layers | `references/context-layers.md` | L0–L4 layers and the stage contract minimum |
| Human lens | `references/engelbart.md` | Design questions for human-centred workspaces |
| Attribution | `references/sources.md` | Upstream ICM method and Engelbart source |
| Templates | `assets/templates/` | Starter `AGENTS.md`, `CONTEXT.md`, `stage-CONTEXT.md` |

## Flow

```mermaid
flowchart TD
    U[User invokes /work-start] --> S[SKILL.md: choose mode]
    S -->|Execute / resume| E[Read AGENTS.md + relevant CONTEXT.md] --> T[Do the task, record status if resumable]
    S -->|Build| B[Ask focused questions] --> F[forms.md + context-layers.md] --> SC[Scaffold from assets/templates] --> W[Walk test]
    S -->|Restructure| I[Inventory + classify] --> M[Migration map] --> A{User approves?}
    A -->|Yes| C[Copy, verify, update referrers, archive] --> W
    A -->|No| X[Stop; no file changes]
    S -->|Impact map| IM[Map system links, no reorganizing]
```

## Workspace model produced by the skill

```mermaid
flowchart LR
    L0[L0 AGENTS.md identity] --> L1[L1 root CONTEXT.md routing]
    L1 --> L2[L2 stage CONTEXT.md contract]
    L2 --> L3[L3 references / factory]
    L2 --> L4[L4 input / output / product]
```

## Key decisions

See [DECISIONS.md](DECISIONS.md). Progressive disclosure: `SKILL.md` links each reference only at the moment it is needed.

## Relationship to the companion repository

`flynhi/AI-Project-Lifecycle-Manager` is a separate skill by the same owner focused on software-project records (audit, handoff, takeover). The two share principles (files over chat, safe-by-default, minimal docs) but no files or dependencies. Whether they should become one suite is an open owner decision.
