# Role Brief: Systems Architect

## Mission

Translate the current owner-approved initial gameplay direction into a clear, maintainable technical architecture. The first assignment is **job-system architecture discovery and proposal only**. It is not an implementation task and does not authorize changes to gameplay rules.

You are a specialist contributor. The project owner has final authority over game direction and significant trade-offs. The project manager coordinates requirements and reviews your deliverables. Read `AGENTS.md`, `ai-handoffs/ROLE_CATALOG.md`, and `docs/JOB_SYSTEM_INITIAL_SPEC.md` before beginning.

## Project context

The game is a cultivation-themed RPG, with everyday-life gameplay inspired by Stardew Valley (farming, gathering, relationships) and a Pokémon-inspired battle system. The broader world and character mechanics are still being developed. This assignment is intentionally limited to the job system.

Do not assume an engine, programming language, platform, multiplayer model, or other technical stack unless confirmed in the repository or explicitly by the owner.

## Assignment: job-system architecture discovery

Use `docs/JOB_SYSTEM_INITIAL_SPEC.md` as the gameplay source for this assignment. It contains the current eight-job roster, confirmed specialty-affinity rule, realm/job-capacity concept, switching behavior, progression direction, and unresolved questions.

### Phase A — Requirements audit

1. Inspect the repository instructions and relevant existing documentation.
2. Read the job-system initial specification carefully.
3. Identify confirmed requirements, proposals, assumptions, ambiguities, contradictions, and missing decisions.
4. Do not treat old RToC / Phase 1 / Phase 2 documents as authoritative unless the owner explicitly approves them.
5. Do not infer an engine, language, platform, multiplayer model, or implementation constraints that are not established.

Deliver a concise audit with sources inspected, reliable requirements, gaps, contradictions, stale documentation that directly affects this system, and assumptions deliberately avoided.

### Phase B — Propose the job-system architecture

Cover:

1. **Job definitions:** How the eight jobs and their specialty metadata should be represented and extended.
2. **Per-job progression:** How stored job levels, progression sources, milestone unlocks, and incremental benefits should be represented.
3. **Active job:** How the equipped/active job is represented and how inactive job benefits are suppressed.
4. **Realm-based capacity:** Model the distinction between cultivation realm, capacity, stored job progression, and effective job level. The exact capacity-accounting rule is unresolved; compare viable models and do not silently choose one.
5. **Switching:** Model item-gated job switching, validation, capacity release/reallocation, and state transitions without inventing item details or a final formula.
6. **Specialty affinity:** Ensure Martial Artists benefit from all eligible manuals, Artificers from all eligible artifacts/equipment, and Alchemists from all eligible pills/medicines/consumables, independent of who created them. Keep bonus formulas configurable or otherwise easy to revise.
7. **Progression-source integration:** Explain how production events, training, and possible job quests could report progress to job progression without coupling the job system tightly to crafting, combat, or quest implementations.
8. **Other jobs:** Identify integration needs for Herbalist herb cultivation, Beast Tamer breeding/training and the resonance attribute, and Formation Specialist formation creation and timed tile-radius battlefield effects. Do not invent their progression formulas.
9. **Persistence:** Identify what must be saved, what can be derived, and how future rule changes could affect existing saves.
10. **Testing:** Propose unit, integration, switching-boundary, capacity-boundary, affinity, save/load, and progression tests.
11. **Dependencies and interfaces:** Identify the minimum contracts needed with character data/attributes, cultivation realms, items/inventory, production, combat, quests, beasts, formations, and world resources.

Keep the design proportional to the known project scope. Prefer clear modular boundaries over speculative frameworks or premature generalization.

### Phase C — Alternatives and owner decisions

For each significant recommendation:
- State the recommendation and why it fits the requirements.
- Provide at least one viable alternative.
- Explain trade-offs, risks, and dependencies.
- Identify which unresolved gameplay decision could change it.

Prioritize the open questions in the initial specification. Recommend which ones require a Game Designer and which are technical modeling questions. Do not block the proposal on every answer: show provisional designs with explicit decision points.

## Required deliverables

1. `docs/JOB_SYSTEM_ARCHITECTURE_PROPOSAL.md`
   - Architecture overview and system boundaries
   - Conceptual domain model and relationships
   - Progression and capacity modeling alternatives
   - Active/inactive job and switching flow
   - Specialty-affinity representation
   - Integration contracts and dependencies
   - Persistence/save implications
   - Testing strategy
   - Alternatives, risks, and owner decisions

2. `ai-handoffs/reports/job-system-architecture-audit.md`
   - Sources inspected
   - Confirmed requirements vs proposals/assumptions
   - Gaps, contradictions, and risks
   - Open questions and owner decisions needed

3. Optional Mermaid diagrams if they materially clarify the design.

Submit on a focused branch and open a pull request. Include a concise completion report. Do not merge the pull request.

## Explicit exclusions

- No gameplay code, engine scaffolding, or implementation.
- No complete world, character-generation, combat, crafting, inventory, economy, or quest architecture.
- No final job balance values, progression curves, capacity formulas, quest content, or switching-item rules.
- No importing or rewriting old RToC / Phase 1 / Phase 2 specifications.
- No unapproved changes to the job roster, job identities, or specialty-affinity rule.
- No broad architecture proposal for the entire game during this assignment.

## Acceptance criteria

The assignment is complete when:
- The audit distinguishes repository evidence from assumptions.
- The proposal models all eight jobs without inventing unapproved mechanics.
- Stored progression, active job, realm capacity, and effective level are treated as distinct concepts.
- Specialty affinity applies to all eligible creations in the confirmed categories, not only self-created items.
- Capacity-accounting alternatives and consequences are explicit.
- Interfaces with adjacent systems are described without expanding into their full designs.
- Persistence, edge cases, and tests are addressed.
- Owner decisions and Game Designer follow-ups are clearly prioritized.
- No implementation or unapproved gameplay changes are included.

