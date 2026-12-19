# Job System Overview

**Status:** Owner-confirmed framework and staged design direction. Individual mechanics not explicitly marked Confirmed remain proposals.
**Authority:** The project owner has final approval. The architect may independently design and recommend mechanics, but cannot make them canonical without owner approval.

## 1. Purpose

The Job System represents a character's professional and cultivation specializations. It consists of a shared central framework plus independent job-specific modules. It is not one monolithic implementation, and an individual job is not a completely separate system with its own duplicate capacity, prestige, or save logic.

## 2. System structure

- **Central Job System:** owns job registration, character job records, shared capacity rules, activation/deactivation, common progression lifecycle, tier/prestige lifecycle, and the public interface for job benefits.
- **Individual Job Modules:** define the unique identity, progression sources, abilities, milestones, evolution requirements, and tier-specific prestige benefits of one job.
- **Adjacent systems:** crafting, inventory, combat, cultivation realms, quests, farming, beasts, formations, and world simulation remain separate systems. They communicate through defined interfaces/events rather than being absorbed into the Job System.

The central system must provide shared rules and reusable services. Individual jobs must not independently reimplement capacity, status transitions, persistence, or prestige bookkeeping.

## 3. Current job roster

1. Martial Artist — manual creation.
2. Body Cultivator — body cultivation and physical attacks.
3. Spiritual Cultivator — spiritual cultivation and spiritual attacks.
4. Herbalist — cultivation of spiritual herbs.
5. Artificer — artifacts and equipment.
6. Alchemist — pills, medicines, and consumables.
7. Beast Tamer — breeding and training spiritual beasts.
8. Formation Specialist — battlefield formations with spatial/tile effects.

These are current identities, not complete mechanics specifications. The architect may recommend changes, but must identify them as proposals.

## 4. Owner-confirmed shared rules

### 4.1 Shared realm capacity

- Multiple jobs may be active simultaneously.
- Every active job level consumes the shared job capacity, regardless of job type.
- Each job tier has its own maximum level.
- When a job is acquired, capacity is allocated sequentially in acquisition order, bounded by the tier's maximum level and the remaining realm capacity.
- Acquiring a later job does not automatically reduce earlier jobs' allocations.
- Perks beyond a job's accessible capacity/level limit are unavailable.
- Realm advancement increases total job capacity. Existing active jobs can progress further within their own tier maximums when the higher realm provides additional capacity.
- Illustrative example: Qi Condensation capacity 20 supports Martial Artist 10, Herbalist 5, Artificer 5. At Foundation Establishment capacity 40, they may progress to 10, 10, 10, using 30/40 and leaving 10 unused.
- The exact policy for distributing newly available capacity among multiple eligible active jobs is an architectural/design proposal, not yet specified.

### 4.2 Job statuses

The architecture must distinguish these states:

| Status | Consumes capacity? | Provides job benefits? | Progression |
|---|---:|---:|---|
| Active | Yes | Yes, subject to accessible level and tier rules | Can progress under its progression rules |
| Deactivated | No | No | Stored progression is preserved; whether it can progress while deactivated is unresolved |
| Prestiged tier | No | Yes, retains its unlocked prestige-tier benefits | Tier is complete; progression does not continue on that tier |

Deactivation is not prestige. A deactivated job loses access to its benefits until reactivated. A prestiged tier permanently retains its unlocked benefits without consuming job capacity.

The special job-switching item is consumable. Deactivation preserves the job's progression and releases the capacity it was consuming. Reactivation allocation and procedure remain open for design.

### 4.3 Tier evolution and repeated prestige

- Each job can evolve into a new tier of the same job.
- Every tier has a separate progression track, including its own level/XP state and maximum level.
- Completing a tier and evolving it makes the completed tier **Prestiged**.
- A prestiged tier preserves its unlocked benefits and consumes zero job capacity.
- The new tier becomes the active progression tier and consumes capacity as it progresses.
- Prestige can repeat across successive tiers (for example, Martial Artist T1 → T2 → T3 → T4).
- Each tier must be represented individually so the game can identify its unlocked benefits; a prestige count alone is insufficient.
- Exact evolution requirements, prestige bonuses, tier naming, and balance are not yet owner-defined. The architect is explicitly invited to design and recommend these, with rationale and alternatives.

### 4.4 Specialty affinity

Creation-specialist affinity is determined by item category/type tags, not creator identity. A qualifying item can provide the relevant benefit regardless of who created it. Confirmed mappings:
- Martial Artist → manuals.
- Artificer → artifacts and equipment.
- Alchemist → pills, medicines, and consumables.

Exact numerical effects, eligible subcategories, and timing remain design questions.

## 5. Architecture principles

- Shared infrastructure, independent job-specific mechanics.
- A job module owns its unique content; the central system owns common lifecycle and capacity rules.
- Other game systems integrate through clear contracts or events.
- Store authoritative progression; derive effective benefits where practical.
- Avoid speculative abstractions and avoid duplicating shared rules inside each job.
- Preserve tier history and prestige benefits in saved character data.
- Do not assume an engine, language, database, or save format until confirmed elsewhere.

## 6. Staged design workflow

Do not design the entire Job System and all eight jobs in one assignment.

1. **Stage 1 — Job System Overview:** establish the shared concepts, global rules, boundaries, vocabulary, dependencies, and staged design plan. This is the current architect assignment.
2. **Stage 2 — Central Job System:** after the overview is reviewed, design the shared framework, data contracts, lifecycle, capacity, tier/prestige services, persistence, and integration interfaces. Do not fully specify individual jobs here.
3. **Stage 3 — Individual Job Modules:** design one job at a time. Each job proposal should define its own gameplay loop, progression sources, milestones, evolution requirements, tier progression, prestige bonuses, and dependencies while using the central framework.
4. **Stage 4 — Integration and consistency review:** check cross-job interactions, shared-system contracts, balance, exploit paths, and progression dependencies.

The project manager and owner will explicitly authorize movement between stages. Do not start the next stage automatically.

## 7. Design authority and decision status

The architect is expected to contribute original design work, not merely transcribe owner instructions. In assigned job-design tasks, the architect may independently propose:
- Evolution requirements and advancement conditions.
- Prestige bonuses and tier-specific benefits.
- Progression loops, XP models, milestones, and rewards.
- Job-specific mechanics and cross-job synergies.
- Alternatives that challenge existing proposals or expose weaknesses.

Every independent design choice must be labelled **Architect Proposal** or **Architect Recommendation**, never **Owner-confirmed**. For each significant choice, report:
1. What was chosen and where it was implemented in the proposal.
2. Why it was chosen.
3. Alternatives considered and why they were rejected.
4. Player-experience and balance implications.
5. Dependencies, risks, and unresolved questions.

A proposal may be internally coherent and complete without being canonical. Only the owner can approve it. If the architect believes an owner-confirmed rule is harmful, it should present a clearly separated change proposal and preserve the current rule until approval.

## 8. Open design questions

At minimum, preserve and investigate:
- How newly added realm capacity is distributed among existing active jobs.
- How a deactivated job is reactivated and how capacity is allocated.
- Whether deactivated jobs can gain progression.
- Whether a job can be deactivated while it has multiple tiers, and how tier status is represented.
- How active-tier level, capacity allocation, and tier maximum interact.
- How prestige benefits stack across repeated tiers without runaway scaling.
- Whether prestige benefits are passive, conditional, unlock-based, or a mixture.
- How specialty affinity interacts with active/deactivated/prestiged states.
- How each job integrates with adjacent systems without owning those systems.

Do not force the owner to design every missing detail. The architect should propose well-reasoned options and a recommended direction.

## 9. Source of truth

This overview is the current cross-cutting job framework. The owner decision record in this directory contains detailed capacity/deactivation decisions. The archived initial specification and Revision 2 architecture proposal are historical references only where they conflict with this overview. New individual job specifications will be added only as each stage is authorized.
