# Game Project

This repository is the canonical home for the game's implementation, versioned specifications, assets, tests, and AI contribution history.

## Project status

The project is being developed in phases. Phase 1 covers character generation; Phase 2 covers deterministic Head Realm world generation; Phase 3 covers runtime and player-facing implementation. See [Project Status](docs/PROJECT_STATUS.md) for the current handoff and unresolved work.

> This README is an entry point, not a replacement for detailed phase specifications. Do not silently change approved game rules while implementing them.

## Repository map

```text
.
├── AGENTS.md
├── docs/
│   ├── PROJECT_OVERVIEW.md
│   ├── PROJECT_STATUS.md
│   ├── ARCHITECTURE.md
│   ├── ART_DIRECTION.md
│   ├── decisions/
│   └── phases/
├── tasks/
│   ├── pending/
│   ├── ongoing/
│   ├── review/
│   └── complete/
├── ai-handoffs/
│   ├── incoming/
│   ├── reports/
│   └── proposals/
├── src/
├── assets/
└── tests/
```

## Working rules

1. Read `AGENTS.md` and the relevant phase specification before working.
2. Treat approved specifications and recorded decisions as constraints.
3. If requirements conflict or are missing, stop and report ambiguity instead of inventing a rule.
4. Keep changes focused. Do not refactor unrelated systems.
5. Work on a task branch and open a pull request for review; do not push directly to the default branch unless explicitly instructed.
6. Include verification evidence and known limitations in every completion report.
7. The project owner has final authority over scope, design, and gameplay decisions.

## Documentation ownership

GitHub is the version-controlled source of truth for project specifications and implementation. Notion is used for coordination, task tracking, and discussion. Avoid maintaining two independently edited copies of the same specification.

## Contributing

Before starting, create or receive a task brief under `tasks/` or `ai-handoffs/incoming/`. On completion, submit a report under `ai-handoffs/reports/` and open a pull request with a concise summary, tests performed, and unresolved issues.
