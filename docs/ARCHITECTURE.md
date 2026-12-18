# Architecture

**Status:** Pending confirmation. This is a placeholder, not an approved technical design.

## Confirmed architectural constraints

- Character generation and world generation are defined as separate phases.
- Phase 2 produces deterministic Head Realm world data.
- Player-facing runtime behavior is outside Phase 2's stated scope.
- Later runtime work must consume earlier phase outputs without silently changing their rules.

## Not yet confirmed

- Game engine and version
- Primary implementation language
- Runtime targets and deployment platforms
- Save-file format and migration strategy
- Module boundaries and data serialization format
- Test framework and continuous-integration workflow

## Architecture change process

Record significant architectural decisions in `docs/decisions/`. Each decision should state context, options considered, decision, consequences, and status. Do not treat a proposal as approved until the project owner confirms it.
