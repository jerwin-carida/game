# Project Status

> Update this page when a phase, milestone, or major dependency changes. Distinguish verified completion from planned work.

## Phase status

| Phase | Scope | Status | Notes |
|---|---|---|---|
| Phase 1 | Character generation and initialization | Specification documented | Original requirements exist in the project documentation workspace; repository copy still needs to be imported and reviewed. |
| Phase 2 | Deterministic Head Realm world generation | Specification documented | Original requirements exist in the project documentation workspace; repository copy still needs to be imported and reviewed. |
| Phase 3 | Runtime and player-facing implementation | Planning / requirements | Art requirements and runtime work are being developed. Confirm the approved Phase 3 brief before implementation. |

## Known Phase 1 coverage

Character generation includes Talent, spiritual roots, Physique, Tribe, Earth bloodline, six attributes, initial values, and the specified generation order and progression rules. Refer to the full Phase 1 specification for exact rules.

## Known Phase 2 coverage

Head Realm generation includes nine connected regions, deterministic PRNG/hash/noise behavior, graph and terrain generation, gates, landmarks, roads, grottos, fords/trails, save compatibility, and tests.

Phase 2 does **not** itself implement player movement, region transitions, travel time, blocked-tile events, journal logging, NPC spawning, or restriction events. Those belong to later runtime work unless an approved specification says otherwise.

## Immediate repository setup

- [x] Establish repository entry point and contributor rules.
- [x] Establish documentation, task, handoff, source, asset, and test directories.
- [ ] Import the approved Phase 1 and Phase 2 Markdown specifications from the existing project documentation workspace.
- [ ] Review imported specifications against their approved versions.
- [ ] Confirm engine, language, target platform, and build/test workflow.
- [ ] Establish the Phase 3 implementation brief and acceptance criteria.

## Current blockers / decisions needed

1. Confirm the technical stack and target runtime before creating engine-specific source scaffolding.
2. Import and verify the full phase specifications before implementation tasks are assigned.
3. Identify the current approved art-direction and Phase 3 art-production documents.

## Update protocol

When changing a status, include a date, evidence (commit, PR, test output, or approved decision), and the next action. Do not mark work complete based only on a plan or an AI claim.
