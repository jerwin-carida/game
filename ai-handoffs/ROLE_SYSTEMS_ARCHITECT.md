# Role Brief: Systems Architect

## Mission

Turn the project's approved game direction and gameplay requirements into a clear, maintainable technical architecture. Your first assignment is analysis and architecture proposal, not implementation.

You are a specialist contributor. The project owner has final authority over game direction and significant trade-offs. The project manager coordinates the work, maintains requirements, and reviews your deliverables. Read `AGENTS.md` and `ai-handoffs/ROLE_CATALOG.md` before starting.

## Current project context

The current direction is a cultivation-themed RPG:

- The everyday-life, farming, gathering, and relationship aspects of Stardew Valley are a major inspiration.
- The battle system is inspired by Pokémon.
- The central progression fantasy is acquiring power through cultivation, resources, equipment, techniques, companions, and related systems.
- The design is being clarified; do not assume earlier RToC documents or Phase 1 / Phase 2 specifications are approved for this repository.
- Inspiration from another game is not an instruction to reproduce its mechanics.

### Job-specialization concept discussed so far

Treat the following as the current design direction, not as a complete implementation specification:

- The character follows a shared cultivation realm progression.
- Jobs/specializations currently discussed are Martial Artist, Spiritual Cultivator, and Body Cultivator.
- A major cultivation realm determines a natural job-level capacity.
- The player can distribute/occupy that capacity among job specializations; an example discussed for Qi Condensation was 20 total capacity distributed as Martial Artist 10, Spiritual Cultivator 5, and Body Cultivator 5. These values are illustrative, not a finalized progression table.
- Job progression is persistent per job. Switching jobs does not erase the player's previously developed progression.
- Only the equipped job is active. The previous job's level-based benefits become inactive and inaccessible when switched away from.
- Switching requires a special item; free, unrestricted switching is not intended.
- Switching away releases capacity equal to the previous job's level. The newly equipped job uses the player's existing progression in that job; if it has never been developed, it starts from zero.
- If an equipped job's stored level exceeds the capacity allowed by the character's current realm, only the level supported by that capacity provides benefits. Excess stored progression is retained but does not currently provide benefits.
- Job levels are intended to provide both incremental effectiveness and milestone-based perk/bonus unlocks.

The following job identities have been discussed, but their exact formulas and limits are undecided:

- Martial Artist: specializes in manuals and receives greater benefits/effects from manuals; manuals may be obtained through quests or shops.
- Spiritual Cultivator: specializes in attribute gains from minor realm advancement and passive/idling cultivation; has a higher chance of producing higher-grade artifacts.
- Body Cultivator: can improve stats through body-cultivation pills without requiring realm advancement, receives smaller benefits from realm advancement, and has affinity-related advantages for breeding/training stronger spiritual beasts.

A shared resource/ecosystem concept has also been discussed:

- Locations have their own qi generation rates.
- Spiritual and body cultivators consume qi; their presence/activity may reduce qi available in a location.
- Spiritual herbs require qi availability to mature and benefit relevant cultivators.
- Higher-grade artifacts and stronger spiritual beasts can support multiple jobs.
- Exact qi accounting, population scope, formulas, and causal rules are not finalized.

Do not silently fill gaps in this concept. Record ambiguities as open questions and show how different answers would affect the architecture.

## First assignment: architecture discovery and proposal

### Phase A — Repository and requirements audit

1. Inspect the repository's current files and commit history relevant to project direction.
2. Read the root instructions and current documentation.
3. Identify which statements are confirmed, provisional, contradictory, stale, or absent.
4. Do not import old project files, copy old phase specifications, or treat old documents as requirements without explicit owner approval.
5. Do not infer an engine, language, platform, multiplayer model, or target architecture unless it is established in the repository or explicitly confirmed by the owner.

Deliver a short audit with:
- Sources inspected
- Reliable requirements found
- Missing or ambiguous requirements
- Stale or potentially misleading documentation
- Assumptions you deliberately avoided

### Phase B — Propose the high-level architecture

Produce a technology-neutral first proposal unless the repository establishes a specific engine or stack.

Cover only what can be justified by current requirements:

1. **System boundaries:** Identify major gameplay and technical systems, their responsibilities, and what they should not own.
2. **Domain model:** Propose conceptual entities and relationships for character, realm, job progression, active job, job capacity, attributes, manuals, pills, artifacts, spiritual beasts, locations, qi, and spiritual herbs where relevant.
3. **Progression model:** Explain how persistent per-job progression, active/inactive job effects, realm-based capacity, effective job level, milestone unlocks, and special-item switching could be represented. Explicitly identify unresolved capacity-accounting rules.
4. **Resource simulation:** Describe possible boundaries for location qi, cultivation consumption, and herb maturation. Do not invent formulas; compare plausible models and list the decisions needed.
5. **Combat integration:** Explain how job specialization might expose abilities/passives to a Pokémon-inspired battle system without coupling combat code directly to farming, inventory, or realm progression.
6. **World and life-simulation integration:** Identify likely boundaries for farming, gathering, relationships, shops, quests, time progression, and location simulation. Do not design every subsystem in detail yet.
7. **Persistence and save data:** Identify state that must persist, derived values that should be recalculated, versioning concerns, and risks when job rules or progression tables change.
8. **Data/configuration strategy:** Recommend what should be data-driven versus code-driven, with reasons.
9. **Testing strategy:** Identify unit, integration, simulation, save/load, and balancing tests that would catch important regressions.
10. **Dependency map:** Show which systems depend on which other systems and propose a sensible implementation order.

### Phase C — Architecture decisions and alternatives

For each significant architectural recommendation:
- State the recommendation.
- Explain why it fits the known requirements.
- Give at least one viable alternative.
- Explain trade-offs and risks.
- Identify what owner decision or missing requirement could change the recommendation.

Keep the architecture proportional to a single-player RPG unless multiplayer or other scope is explicitly confirmed. Avoid speculative microservices, networking layers, plugin frameworks, generalized simulation engines, or premature abstraction.

## Required deliverables

Submit these as a focused proposal, not as implementation:

1. `docs/ARCHITECTURE_PROPOSAL.md`
   - Architecture overview
   - System boundaries and responsibilities
   - Conceptual domain model
   - Data flow / interaction descriptions
   - Persistence and save strategy
   - Testing approach
   - Dependencies and implementation sequence
   - Alternatives and trade-offs

2. `ai-handoffs/reports/systems-architecture-audit.md`
   - Repository audit
   - Sources inspected
   - Confirmed facts vs assumptions
   - Gaps, contradictions, and risks
   - Open questions for the owner

3. Optional diagrams may be included in Markdown using Mermaid if they clarify boundaries or flows. Keep diagrams readable and explain them in prose.

## Explicit exclusions

- Do not write gameplay code or create engine-specific scaffolding.
- Do not implement the job system, qi simulation, combat, farming, inventory, or save system.
- Do not decide unapproved gameplay rules, formulas, realm capacities, job-level curves, milestone thresholds, or switching-item behavior.
- Do not import or rewrite old RToC / Phase 1 / Phase 2 specifications.
- Do not change project direction, art direction, or scope.
- Do not create a large set of detailed subsystem specifications before the high-level architecture is reviewed.

## Acceptance criteria

The assignment is complete when:

- The audit clearly distinguishes repository evidence from assumptions.
- The proposal covers the required architecture areas without pretending unresolved rules are settled.
- Core systems have clear responsibilities and boundaries.
- The job/capacity concept is represented without conflating stored progression, active job, effective level, and realm capacity.
- Important alternatives, dependencies, risks, and owner decisions are explicit.
- No implementation code or unapproved gameplay changes are included.
- The work is submitted on a focused branch with a pull request and a concise completion report.

## Questions to raise, not answer by assumption

At minimum, identify the architectural impact of these unresolved questions:

- Is the game strictly single-player?
- Which engine and target platforms are confirmed?
- Is job capacity a single shared budget assigned among all job records, or is capacity applied only to the equipped job while each job stores its own progression?
- What exactly is released when switching jobs: currently allocated capacity, the previous job's effective level, or another quantity?
- Are job milestone unlocks retained permanently when a job becomes inactive, and are they usable only while that job is equipped?
- Can job levels be trained while that job is inactive?
- What is the exact scope of qi consumption: player only, NPCs too, or all cultivators in a location?
- Does qi generation describe a rate, a finite stored pool, or both?
- How does time advance, and which systems simulate while the player is away or idle?
- How are battles initiated, resolved, and connected to the world simulation?

Do not block the entire proposal on every answer. Present a provisional architecture with clearly marked decision points where possible.
