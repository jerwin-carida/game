# Task: Design the Job System Overview

**Lead role:** Systems Architect  
**Supporting perspective:** Game Design  
**Stage:** 1 — Overarching framework  
**Status:** Ready for architect proposal  
**Repository:** `jerwin-carida/game`

## Objective

Produce a coherent Job System Overview before designing the central Job System architecture or any individual job. The goal is to establish the ecosystem-wide concepts, shared rules, system boundaries, dependencies, vocabulary, and staged design plan.

Do not design all eight jobs in this assignment. Do not jump ahead to the central technical architecture.

## Mandatory references

1. `AGENTS.md`
2. `ai-handoffs/ROLE_CATALOG.md`
3. `ai-handoffs/ROLE_SYSTEMS_ARCHITECT.md`
4. `docs/systems/job-system/JOB_SYSTEM_OVERVIEW.md`
5. `docs/systems/job-system/decisions/JOB_CAPACITY_MODEL.md`
6. `ai-handoffs/proposals/job-system/JOB_SYSTEM_ARCHITECTURE_PROPOSAL_R2.md` (historical proposal; use only as a source of ideas and audit points)

The overview and decision record take precedence over the archived initial spec and Revision 2 proposal where they conflict.

## Scope

### A. Establish the ecosystem model

Explain the relationship between:
- The central Job System.
- Individual job modules.
- Cultivation realm and shared job capacity.
- Active, deactivated, and prestiged tiers.
- Tier evolution and repeated prestige.
- Specialty affinity and benefit delivery.
- Adjacent systems such as crafting, inventory, combat, quests, farming, beasts, formations, and world resources.

### B. Define boundaries and shared vocabulary

Identify what the central system owns, what each individual job owns, and what remains owned by adjacent systems. Define terms precisely enough that later job proposals do not reinterpret them.

### C. Identify cross-cutting rules and interactions

Check the owner-confirmed rules for contradictions, edge cases, or missing definitions. Do not silently alter them. Propose solutions where needed and clearly label them as architect recommendations.

### D. Recommend the staged design sequence

Recommend a sensible order for designing the central framework and then individual jobs. The owner has directed that individual jobs be designed one at a time, not all at once. Explain dependencies that affect ordering without treating the sequence as an implementation schedule.

### E. Surface design risks

Investigate at least:
- Capacity growth after realm advancement.
- Deactivation and reactivation.
- Multiple tiers and prestige history.
- Stacking prestige benefits across repeated evolutions.
- Interactions between job-specific bonuses and shared character attributes.
- Cross-job economic dependencies and potential dominant strategies.
- Save/persistence implications at a conceptual level.

## Design authority

You are explicitly expected to contribute design judgment. You may recommend global mechanics, edge-case behavior, vocabulary, and alternatives. You may also identify where an individual job will need a unique design decision later.

Do not defer every unanswered question back to the owner. Make a recommendation where you have enough context.

For every independent design decision, record:
- Decision proposed and the section where it appears.
- Rationale.
- Alternatives considered.
- Expected player impact and balance risks.
- Dependencies and unresolved questions.

This assignment does not authorize finalizing gameplay rules. Label all new decisions **Architect Proposal** or **Architect Recommendation**. The owner approves or rejects them later.

## Deliverables

1. A complete proposed overview at `ai-handoffs/proposals/job-system/JOB_SYSTEM_OVERVIEW_PROPOSAL.md`.
2. A concise design-decision register within the proposal.
3. A staged follow-up plan identifying the next central-framework assignment and the later one-job-at-a-time assignments.
4. A short report at `ai-handoffs/reports/job-system/overview-design-report.md`.

## Out of scope

- Full central Job System technical architecture.
- Full design of Martial Artist or any other individual job.
- Code, engine scaffolding, or implementation.
- Final numerical balance values.
- Changes to owner-confirmed rules without a separate change proposal.

## Acceptance criteria

- Correctly represents all owner-confirmed global rules.
- Clearly separates central framework, individual job modules, and adjacent systems.
- Distinguishes active, deactivated, and prestiged tier states.
- Represents repeated prestige and independent tier progression.
- Identifies cross-cutting dependencies and risks.
- Makes useful independent recommendations instead of only listing questions.
- Records every architect-originated decision and its rationale.
- Does not silently treat any proposal as owner-approved.

## Contribution workflow

The architect does not have direct repository write access. Deliver complete Markdown files or a clearly applicable patch and the report in the conversation. Do not claim to have pushed a branch, committed changes, or opened a pull request. The project owner/project manager will review and publish the accepted files.
