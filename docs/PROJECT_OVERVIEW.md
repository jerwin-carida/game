# Project Overview

## Purpose

A phased game project with character generation, deterministic world generation, and a player-facing runtime. This document is a high-level orientation page; detailed rules belong in the phase specifications.

## Current phase map

| Phase | Focus | Known boundary |
|---|---|---|
| Phase 1 | Character generation and initialization | Defines generated character data and initial values. |
| Phase 2 | Deterministic Head Realm world generation | Generates world data; does not implement player travel or runtime events. |
| Phase 3 | Runtime and player-facing implementation | Consumes earlier phase outputs and implements the playable experience. |

## Project principles

- Preserve deterministic and reproducible generation where specified.
- Keep data generation separate from runtime presentation and interaction where the architecture requires it.
- Treat approved phase specifications as binding.
- Prefer incremental implementation with verifiable acceptance criteria.
- Keep art-generation instructions separate from technical production instructions when their requirements differ.

## Related documentation

- [Project Status](PROJECT_STATUS.md)
- [Architecture](ARCHITECTURE.md)
- [Art Direction](ART_DIRECTION.md)
- [Phase specifications](phases/README.md)
- [Decision records](decisions/README.md)

## Open items

This overview intentionally does not guess the engine, language, target platforms, final title, or release plan. Record those once confirmed in the appropriate project documentation.
