> **Historical archive notice (2026-12-19):** This is the original initial specification and is retained for context only. It contains superseded single-active-job and switching assumptions. The current owner-confirmed framework is [JOB_SYSTEM_OVERVIEW.md](../JOB_SYSTEM_OVERVIEW.md), with detailed capacity decisions in [JOB_CAPACITY_MODEL.md](../decisions/JOB_CAPACITY_MODEL.md). Do not use this archived document as current authority where it conflicts with those documents.

# Initial Gameplay Specification: Job System

**Status:** Initial owner-approved design direction for architecture discovery. This is not a final balance specification or implementation contract.

## 1. Purpose and design intent

The job system gives characters professional specializations within a shared cultivation progression. Jobs should create distinct gameplay identities and economic interdependence. Some jobs primarily create or cultivate useful outputs; others primarily develop combat capability.

The Systems Architect must preserve the gameplay distinctions below while identifying technical implications, missing rules, and alternatives. Do not silently resolve open questions.

## 2. Current job roster

There are eight jobs in the current roster.

| Job | Confirmed specialization / identity | Confirmed or intended interaction |
|---|---|---|
| Martial Artist | Creates manuals. | Receives enhanced benefits from manuals. |
| Body Cultivator | Specializes in body cultivation and physical attacks. Has relatively little direct economic contribution and relies on creation specialists. | Job progression is expected to reflect physical training and mastery; see the job-quest proposal below. |
| Spiritual Cultivator | Specializes in spiritual cultivation and spiritual attacks / SP Attack. Has relatively little direct economic contribution and relies on creation specialists. | Job progression is expected to reflect spiritual training and mastery; see the job-quest proposal below. |
| Herbalist | Specializes in planting and cultivating spiritual herbs. Has a much lower qi consumption rate. | Interacts with the qi environment and herb cultivation. |
| Artificer | Specializes in creating artifacts and equipment. | Receives enhanced benefits from artifacts and equipment. |
| Alchemist | Specializes in creating pills, medicines, and consumables. | Receives enhanced benefits from pills, medicines, and consumables. |
| Beast Tamer | Specializes in breeding and training spiritual beasts. Beast resonance is an actual character attribute, not merely a job perk. | Interacts with spiritual-beast breeding and training. |
| Formation Specialist | Creates semi-permanent battlefield effects that can be placed over a specific tile radius. Effects expire over time. | Provides a tactical battlefield role through temporary spatial effects. |

The roster and identities above are the current design direction. Exact formulas, values, recipes, limits, and progression curves are not defined.

## 3. Specialty affinity rule

**Confirmed rule:** A character receives the enhanced benefits associated with a creation specialty from all creations in that specialty, regardless of who created them. The benefit is not restricted to items personally produced by that character.

Confirmed mappings:
- Martial Artist → manuals.
- Artificer → artifacts and equipment.
- Alchemist → pills, medicines, and consumables.

Do not assume the exact numerical magnitude or formula. Also do not assume the affinity only applies while crafting: the intended principle is that the specialist benefits from creations in their specialty. The precise effects and eligible item subcategories require later game-design decisions.

This rule should be represented in a way that does not hard-code item ownership or creator identity as a prerequisite.

The Herbalist, Beast Tamer, and Formation Specialist have distinct specialty interactions described in the roster. Do not automatically extend the three confirmed creation-affinity mappings to them without a design proposal and owner approval.

## 4. Cultivation realm and job capacity

Characters share one cultivation realm progression. Job progression and cultivation realm progression are distinct.

A major cultivation realm provides a natural job-level capacity. An example discussed for Qi Condensation was a total capacity of 20, illustrated as:
- Martial Artist: 10
- Spiritual Cultivator: 5
- Body Cultivator: 5

These values are illustrative only and are not a finalized capacity table.

Current intended behavior:
- Job progression is stored per job; developing one job does not erase the character's progression in another job.
- Only the currently equipped job is active.
- When switching away, the previous job's level-based benefits become inactive.
- Switching requires a special item; unrestricted free switching is not intended.
- Switching away frees capacity corresponding to the previous job's level.
- The newly equipped job resumes its existing stored progression. If it has never been developed, it begins at level 0.
- If the equipped job's stored level exceeds the capacity supported by the character's current cultivation realm, only the portion supported by capacity provides benefits. Excess stored progression remains retained but inactive.
- Job levels are intended to provide incremental effectiveness as well as milestone-based perk/bonus unlocks.

**Important unresolved architecture issue:** The exact capacity accounting model is not fully specified. In particular, the example of capacity distributed across multiple jobs must be reconciled with the rule that only one job is equipped, switching releases capacity equal to the previous job's level, and stored progression can exceed current capacity. Do not invent a formula. Present candidate models and explain their consequences for data, switching, and effective job level.

## 5. Job progression methods

The current design distinguishes creation-oriented jobs from combat-oriented cultivators.

### Creation-oriented jobs

The intended progression direction is that a specialist demonstrates professional development by creating or producing things within their specialty. Examples include:
- Martial Artist: creating manuals.
- Artificer: creating artifacts or equipment.
- Alchemist: creating pills, medicines, or consumables.

The exact definition of a qualifying creation, quality thresholds, crafting success, experience awards, and milestone conditions are undecided.

For Herbalist, Beast Tamer, and Formation Specialist, progression should respect their specific activities (herb cultivation, beast breeding/training, and formation creation/application respectively), but the exact leveling rules are not yet established.

### Spiritual Cultivator and Body Cultivator: job quests (proposal)

The owner raised a dedicated job-quest list as a possible progression method for Spiritual Cultivators and Body Cultivators. This is a promising direction, but the precise quest structure has not yet been approved.

Potential examples discussed:
- Spiritual Cultivator: cultivation practice, spiritual-energy control, spiritual technique mastery, and combat using spiritual attacks.
- Body Cultivator: physical conditioning, endurance, strength, defense, and combat using physical attacks.

A proposed hybrid model was:
- Predefined milestone/advancement quests.
- Repeatable training quests.
- Situational challenge quests.

Treat this as a **proposal requiring owner/game-design confirmation**, not a confirmed rule. The architect should identify whether job quests introduce any architectural needs (quest definitions, progress tracking, completion conditions, rewards, repeatability) and avoid designing the full quest system as part of this handoff.

## 6. Economic and system relationships

The jobs are intended to create interdependence:
- Body and Spiritual Cultivators focus on combat and cultivation rather than being major producers.
- They rely on creation specialists for useful goods and progression support.
- Herbalists cultivate spiritual herbs that can support alchemy and the broader economy.
- Alchemists turn suitable inputs into pills, medicines, and consumables.
- Artificers produce artifacts and equipment.
- Martial Artists create manuals.
- Beast Tamers develop spiritual beasts through breeding and training.
- Formation Specialists create temporary tactical effects for battles.

A location-based qi ecosystem has also been discussed: locations have qi generation, cultivators consume qi, and spiritual herbs depend on qi availability to mature. The exact model is not part of this job-system specification, but the architect should identify the job-system integration points and avoid designing the full world simulation here.

## 7. Out of scope for this handoff

Do not design or implement the entire:
- World-generation or world-simulation system.
- Character-generation system or complete attribute model.
- Combat system.
- Quest system.
- Crafting, inventory, economy, farming, beast simulation, or formation battle implementation.

These may be identified as dependencies and integration boundaries only.

## 8. Open questions to preserve

At minimum, record these as unresolved:
1. What is the exact job-capacity accounting formula, especially across stored levels, active job, and realm limits?
2. Does capacity represent allocation across every job, a limit on the active job, or another model?
3. What precisely is the effective job level when stored level exceeds realm capacity?
4. Which milestone unlocks remain stored when a job is inactive, and which are usable only while it is active?
5. Can inactive jobs gain progression?
6. What item enables job switching, how is it consumed, and what restrictions apply?
7. What counts as a qualifying creation for each creation-oriented job?
8. How are quality, failure, repeated crafting, and production volume reflected in job progression?
9. Will Spiritual Cultivator and Body Cultivator use dedicated job quests? If so, are advancement quests fixed, repeatable, generated, or a hybrid?
10. How should Herbalist, Beast Tamer, and Formation Specialist level up?
11. What exactly does each specialty-affinity bonus do, and which item/effect subcategories qualify?
12. Are job perks passive, active abilities, unlocks, modifiers, or a mixture?
13. How do job levels and perks interact with character attributes, cultivation realms, equipment, manuals, consumables, beasts, formations, and combat?

## 9. Handoff expectations

The Systems Architect should:
- Audit this specification and relevant repository files.
- Separate confirmed requirements, proposals, assumptions, and open questions.
- Propose a technology-appropriate but scope-proportional job-system architecture. Do not assume an engine or language unless confirmed elsewhere.
- Define conceptual entities, data ownership, boundaries, and interactions for job definitions, per-job progression, equipped job, realm-based capacity, effective job level, specialty affinities, switching, and progression sources.
- Explain how specialty affinity can apply to all eligible creations independent of creator identity.
- Identify interfaces with character attributes, inventory/items, crafting/production, combat, quests, and world resources without designing those whole systems.
- Compare plausible capacity-accounting models rather than choosing one by assumption.
- Identify persistence, save compatibility, and test implications.
- List decisions needed from the owner and recommend which require a Game Designer.
- Produce an architecture proposal and concise audit only. No gameplay implementation.

The architect may recommend changes, but must not rewrite the gameplay rules or treat proposals as approved without the owner's decision.
