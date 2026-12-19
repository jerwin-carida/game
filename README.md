# Game Project

This repository is the canonical home for the game's implementation, versioned specifications, assets, tests, and AI contribution history.

## Project direction

A cultivation-themed RPG with everyday-life gameplay, farming, gathering, relationships, character growth, and a Pokémon-inspired battle system. The project direction is evolving; old RToC / Phase 1 / Phase 2 material is not automatically authoritative.

## Repository map

```text
.
├── AGENTS.md
├── docs/
│   ├── systems/
│   │   └── job-system/
│   │       ├── JOB_SYSTEM_OVERVIEW.md
│   │       ├── decisions/
│   │       └── archive/
│   ├── decisions/
│   ├── phases/
│   └── ARCHITECTURE.md
├── tasks/
│   ├── pending/
│   ├── ongoing/
│   ├── review/
│   └── complete/
├── ai-handoffs/
│   ├── incoming/
│   │   └── job-system/
│   ├── proposals/
│   │   └── job-system/
│   ├── reports/
│   │   └── job-system/
│   ├── ROLE_CATALOG.md
│   └── ROLE_SYSTEMS_ARCHITECT.md
├── src/
├── assets/
└── tests/
```

## Job System

Start at [Job System Overview](docs/systems/job-system/JOB_SYSTEM_OVERVIEW.md). It defines the owner-confirmed global rules and the staged design workflow. Detailed owner decisions live beside the system. Unapproved architect proposals and historical reports live under `ai-handoffs/`, not beside canonical specifications.

The design sequence is: overarching overview → central framework → one individual job at a time → integration review. Do not design all jobs in one assignment.

## Working rules

1. Read `AGENTS.md`, the role brief, and the relevant system overview before working.
2. Treat owner-confirmed specifications and accepted decision records as constraints.
3. Specialists may propose new mechanics and challenge assumptions, but proposals remain unapproved until the owner accepts them.
4. If requirements conflict, identify the conflict and recommend a resolution rather than silently choosing.
5. Keep changes focused and report actual verification.
6. Use a task branch and PR when repository access permits; otherwise deliver complete Markdown files or a patch for the owner to publish.
7. The project owner has final authority.

## Documentation ownership

GitHub is the version-controlled source of truth for specifications and implementation. Notion is used for coordination, task tracking, and discussion. Avoid maintaining two independently edited copies of the same specification.
