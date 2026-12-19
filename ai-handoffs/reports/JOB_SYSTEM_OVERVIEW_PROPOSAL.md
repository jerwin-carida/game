# Job System Overview Proposal (Stage 1)

**Target path:** `ai-handoffs/proposals/job-system/JOB_SYSTEM_OVERVIEW_PROPOSAL.md`
**Status:** **Architect Proposal.** Not owner-approved and not canonical. Owner approval is required before any item here becomes a project rule.
**Lead role:** Systems Architect. **Supporting perspective:** Game Design (recommendations labelled accordingly).
**Assignment:** `ai-handoffs/incoming/job-system/DESIGN_JOB_SYSTEM_OVERVIEW.md`

## Authority and labels

Precedence, highest first:
1. `docs/systems/job-system/decisions/JOB_CAPACITY_MODEL.md` (owner-confirmed, including §9).
2. `docs/systems/job-system/JOB_SYSTEM_OVERVIEW.md` (owner-confirmed framework and staged direction).
3. `AGENTS.md` and the role brief.
4. Historical only: `docs/systems/job-system/archive/INITIAL_JOB_SYSTEM_SPEC.md` (single-active-job assumptions, superseded) and `ai-handoffs/proposals/job-system/JOB_SYSTEM_ARCHITECTURE_PROPOSAL_R2.md` (used only for audit points and ideas).

Labels used in this document:
- **Owner-Confirmed:** stated in an owner-confirmed source. Cited by file and section.
- **Architect Proposal:** new design or technical recommendation from this document. Owner decision required.
- **Recommendation:** a narrower architect suggestion inside an existing open question.
- **Assumption:** a reading of owner text that needs confirmation.
- **Open Question:** not decided by the owner; not answered here unless marked Architect Proposal.
- **Out of Scope:** deferred to a later stage or another system.

No numerical balance values are proposed. Numbers in examples are the owner's illustrative values unless labelled otherwise.

---

## 1. Purpose and stage boundary

This document is the Stage 1 overview. It establishes the ecosystem model, vocabulary, ownership boundaries, global lifecycle, cross-cutting rules, design risks, and the staged plan. It does not design the central Job System's technical architecture (Stage 2), any individual job (Stage 3), or integration review (Stage 4).

Architect Proposals in this document are designed to be accepted or rejected as a set. Where an owner-confirmed rule is ambiguous, the proposal says so and gives a recommended reading, rather than silently choosing one.

---

## 2. Ecosystem model

### 2.1 Three layers

**Owner-Confirmed (OVERVIEW §2):** the Job System has a central framework, individual job modules, and adjacent systems. Adjacent systems communicate through defined interfaces or events and are not absorbed into the Job System.

**Architect Proposal, AD-01 (ownership):** the central framework owns:
- job registration (the roster and each job's static identity);
- the per-character **job line** records and their tier histories;
- the realm capacity ledger (allocations, free capacity, acquisition sequence);
- status transitions (activate, deactivate, reactivate, evolve, prestige);
- the common progression lifecycle and the progress-event sink;
- the public benefit query interface;
- persistence of job-related character data.

Each individual job module owns:
- its identity, description, and specialty mapping (e.g., manuals, artifacts/equipment, pills/medicines/consumables);
- its tier list: each tier's maximum level, progression sources, milestones, abilities, and evolution condition;
- its tier-specific prestige benefits;
- its content tables (perk tables, affinity bonus tables, progression rules).

Adjacent systems own their own content and state, including inventory, crafting, combat, cultivation realms, quests, farming, beasts, formations, and world simulation. The job system may read them and may emit requests to them; it must not write their state directly.

### 2.2 Ownership table

| Concern | Owner | Job system relationship |
|---|---|---|
| Job roster and identities | Job system (central registry) | Registers modules |
| Job's unique content | Job module | Supplies content through a fixed contract |
| Job line records, tiers, status | Central framework | Stores authoritative state |
| Capacity ledger | Central framework | Reads realm capacity from cultivation |
| Realm capacity value and advancement | Cultivation realms | Consumes an "increased" signal |
| Switch item | Inventory/items | Consumes one unit through an inventory contract |
| Creation outputs and tags | Crafting and items | Emits progress events; provides tags for affinity |
| Combat effects | Combat | Queries benefits; never writes job state |
| Quest content and completion | Quests | Accepts progress targets; receives completion events |
| Herb cultivation and farming | Farming | Emits events; receives herbalist modifiers |
| Beast resonance and breeding | Beasts / character data | Reads resonance; emits events |
| Formation placement and expiry | Formations / battle | Receives capability and modifiers only |
| Qi availability | World resources | Read-only input to Herbalist modifiers |

---

## 3. Vocabulary (normative for later proposals)

These definitions are binding for later assignments unless the owner changes them. Terms are chosen so that a later job proposal cannot reinterpret them.

- **Job:** a profession identity from the roster, such as Martial Artist. A job is a *definition*, not a character's state.
- **Job line:** one character's ownership of one job. It holds the job's tier history, status, and allocation. A character has at most one job line per job. *Architect Proposal, AD-02.*
- **Tier:** one stage of a job line, such as Martial Artist T1 or T2. Each tier has its own level track and maximum level. Tiers are individually identified. *Owner-Confirmed, DCR §9.*
- **Level:** the current progression level of a tier, from 1 up to the tier's maximum.
- **Tier maximum:** the highest level the tier can reach. Defined by the job module.
- **Realm capacity:** the total job-level capacity a cultivation realm provides. Qi Condensation = 20 (illustrative in owner text).
- **Allocation (reserved capacity):** the capacity an active job line has reserved from realm capacity. Set on acquisition; can grow only through the expansion rule (§5). *Architect Proposal, AD-04 and §4.2 reading.*
- **Free capacity:** realm capacity minus the sum of allocations of active job lines. Always derived, never stored.
- **Acquisition sequence:** the position in which a job line was acquired (or re-acquired). Used to allocate capacity.
- **Accessible level:** the level whose perks are usable now. For an active tier it is `min(level, allocation)`; for a deactivated line it is 0.
- **Active:** a job line state in which its current tier holds an allocation and provides benefits up to its accessible level. *Owner-Confirmed, OVERVIEW §4.2.*
- **Deactivated:** a job line state in which the line holds no allocation, provides no job benefits, and keeps all stored progression. *Owner-Confirmed, DCR §5 and §9.*
- **Prestiged tier:** a completed tier that has been evolved past. It holds no allocation and retains its unlocked benefits, subject to the line-status rule in §6.3. *Owner-Confirmed, OVERVIEW §4.2–4.3.*
- **Evolution:** the act of completing a current tier and starting the next tier of the same job line. *Owner-Confirmed, OVERVIEW §4.3.*
- **Prestige benefit:** a benefit unlocked by a tier that persists after that tier is prestiged.
- **Deactivation:** an explicit player action that moves an active line to Deactivated using a switch item. Deactivation is not prestige. *Owner-Confirmed, DCR §9.*
- **Reactivation:** an action that moves a deactivated line back to Active. *Open Question; see §5.3.*
- **Switch item:** the consumable that performs deactivation. *Owner-Confirmed, OVERVIEW §4.2.*
- **Specialty affinity:** a bonus granted by items whose category/type tags match a creation-specialist mapping. Creator identity is never used. *Owner-Confirmed, DCR §6.*
- **Progress event:** a message from another system that may advance a line's current tier. Carries tags, quantity, and an event identifier.

**Terms not to be reused:** "equipped job" (superseded; replaced by "active"), "switching away" (replaced by "deactivate" and "reactivate"), "prestige count" (insufficient; tiers are individual, per owner text).

---

## 4. Tier and job-line model

### 4.1 Recommended data shape (conceptual, not Stage 2 schema)

A job line contains an ordered list of tier records. Each tier record has: tier identifier (from the module), status (`current` or `prestiged`), level, maximum, allocation (only while `current` and the line is active), unlocked benefit identifiers, progress state, and the line's acquisition sequence reference.

Invariant: each job line has at most one `current` tier. A line whose tiers are all prestiged cannot exist; evolution always starts a new current tier unless the job has no further tiers, in which case the line remains with its last tier `prestiged` and no current tier (**Architect Proposal, AD-05**; this terminal state needs owner review, OD-7).

### 4.2 Why per-tier records

Owner-Confirmed: each tier must be individually represented so the game can identify its unlocked benefits, and a prestige count is insufficient (DCR §9; OVERVIEW §4.3). Per-tier records also let a tier's benefit set be preserved even if a later module revision changes the tier's content.

### 4.3 Status mapping

| Overview state | Line status | Tier status | Allocation | Benefits |
|---|---|---|---|---|
| Active | Active | current | Yes | Yes, up to accessible level |
| Deactivated | Deactivated | current (paused) | No | No |
| Prestiged tier | Active or Deactivated | prestiged | No | Subject to §6.3 |

The three owner states map onto two orthogonal fields. This avoids a single enum that would need a new state for every combination.

---

## 5. Capacity, allocation, and realm growth

### 5.1 Confirmed rules

- Multiple active lines may coexist (DCR §1).
- Realm capacity is a finite shared pool (DCR §2).
- Acquisition allocates `min(tier maximum, free)` in acquisition order; earlier allocations are not reduced (DCR §3).
- Deactivation releases the line's allocation (DCR §4–5).
- Realm advance increases total capacity; active jobs may progress further within their tier maximums (DCR §9).
- Every job type consumes capacity, regardless of category (DCR §9).

### 5.2 Architect Proposal, AD-03: reserved allocation, with levels bounded by allocation

**Tension in owner text.** DCR §3 describes capacity being *allocated* on acquisition, and §2 says "total allocated cannot exceed realm capacity." DCR §9 says "every active job level consumes shared job capacity." Read together, the simplest consistent model is:

- Allocation is a **reserved ceiling** set on acquisition. Reserved allocation is what counts against realm capacity.
- A line's level can never exceed its allocation. Accessible level is `min(level, allocation)`, which in normal play equals the level.
- Free capacity = realm − Σ allocations.

Under this model, "each level consumes capacity" is true in the sense that a level can only exist inside capacity, and reserved allocation makes that consumption visible at acquisition.

**Alternative (level-based consumption):** free = realm − Σ levels. Acquisition would then allow a ceiling larger than free capacity, which breaks the owner's "total allocated cannot exceed" wording.

**Recommendation:** reserved allocation. **Owner should confirm the reading (OD-1).** This is the single largest interpretive decision in the overview.

**Player impact:** reserved allocation means a freshly acquired job immediately locks its ceiling, which makes acquisition a visible commitment. This supports the owner's intended trade-off of capacity competition.

**Balance risk:** a player who acquires many jobs early will lock capacity and cannot expand them. Mitigated by the deactivation item (§5.4) and realm growth.

### 5.3 Realm advancement: Architect Proposal, AD-04 progression-gated expansion

**Owner-Confirmed:** realm advance raises total capacity, and existing active jobs may progress further within their tier maximums. **Open Question:** how newly available capacity is distributed among multiple eligible jobs (DCR §9; OVERVIEW §4.1, §8).

**Recommendation:** no automatic distribution. Realm advance only raises the free pool. An active line's allocation expands only when that line's own progression needs it: when a line at level equal to its allocation receives progress, and it is below its tier maximum, and free capacity exists, the allocation rises by the amount needed to hold the new level, up to the tier maximum and free capacity.

**Worked example (owner numbers).** Qi Condensation capacity 20: Martial Artist 10, Herbalist 5, Artificer 5 (sum 20, free 0). Advance to capacity 40 (free 20).
- Herbalist progresses 5 → 6: allocation rises 5 → 6 (free 19). Repeats until 10 (free 15).
- Artificer progresses 5 → 10 the same way (free 10).
- Final: Martial 10, Herbalist 10, Artificer 10. Sum 30 of 40; 10 unused. This matches the owner example.

**Alternatives considered:**
- *Automatic sequential fill* (earlier acquisitions expand first). Deterministic, but it silently changes allocations on realm advance and favors the first-acquired job regardless of play. Rejected because it resembles the redistribution the owner ruled out (DCR §7).
- *Player-chosen distribution* on realm advance. Gives agency, but adds a mandatory decision and UI. Keep as a later option if playtesting shows first-progressed-wins feels arbitrary.
- *Pure proportional split.* Requires a formula the owner has not approved and is hard to explain.

**Trade-offs:** first-progressed-wins means a job with frequent progress sources can take capacity from others that are not progressing. Mitigation: allocations expand only up to tier maxima, so the total is bounded, and the player can see free capacity and choose which job to progress. **Dependency:** progression sources must be defined per job (Stage 3).

### 5.4 Deactivation and reactivation

**Deactivation (owner-consistent, Architect Proposal detail):** the switch item is consumed, the line becomes Deactivated, its allocation becomes 0, stored level and milestones are kept, and no other line's allocation changes. Owner text: DCR §4–5, OVERVIEW §4.2.

**Reactivation: Architect Recommendation, AD-06.** Reactivation re-enters the acquisition queue as a new acquisition: a new sequence number, allocation `min(current tier maximum, free)`, and accessible level `min(stored level, allocation)`. Progress resumes only once the expansion rule (§5.3) allows it.

- *Why:* it uses the one allocation rule the owner has already confirmed, and it never reduces a later line's allocation to restore an earlier one.
- *Alternative A, restore the old allocation:* requires reserving capacity during deactivation, which contradicts "deactivation releases capacity." Rejected.
- *Alternative B, keep the original sequence number:* lets a reactivated line jump ahead of later lines and take capacity they hold, contradicting DCR §3–4. Rejected.
- *Alternative C, reactivate at min(stored level, free):* couples allocation to level and can leave a line with allocation below its level indefinitely. Rejected as the default; could be reconsidered for a specific job.
- *Player impact:* reactivation can leave a line at a lower accessible level than before. This is a real cost of deactivation and should be visible in the UI.
- *Open:* whether reactivation requires a switch item or another cost (OD-3).

### 5.5 Capacity edge cases

- **Acquisition with zero free capacity:** rejected; no line is created or left in a half-state. (Architect Proposal, AD-07.)
- **Realm capacity falls below current allocations:** not discussed by the owner. Architect Proposal AD-08: no automatic reduction. The state is flagged, and a defined owner rule must resolve it before any realm regression is allowed. Realm regression is not expected in the current design direction; this is a defensive rule (Open Question OQ-C2).

---

## 6. Status, deactivation, and prestige interactions

### 6.1 Progression while deactivated: Architect Proposal, AD-09

**Recommendation:** a deactivated line does not progress. Progress events targeting it are rejected, and the event is not buffered.

- *Why:* deactivated lines provide no benefits and hold no capacity. If they could accrue progress, a player could build a hidden queue of levels and then reactivate to gain them instantly. Freezing progress keeps reactivation a clean cost.
- *Alternative A, accumulate progress without levels:* fine for players who expect deactivation to be a pause in a job's growth. Preserved as an option for owner decision (OD-5).
- *Alternative B, queue events and replay on reactivation:* rejected; complex, opaque, and hard to test.
- *Player impact:* players may feel a deactivated job is wasted. The UI should make "paused" explicit.

### 6.2 Tier evolution: Architect Proposal, AD-10

**Gate.** Evolution requires (a) the current tier has reached its maximum level, and (b) the job module's evolution condition is satisfied. The central framework checks a boolean from the module and does not define what the condition is.

**Recommendation for the condition:** each module chooses one of a small set of central condition types: (i) level-only, (ii) level plus a consumable evolution material from the item system, or (iii) level plus a module-defined trial. The central framework supports all three; the choice is made per job in Stage 3.

- *Why:* it keeps evolution rules in job modules and avoids a central economy decision.
- *Alternative:* a single global evolution item. Rejected because it removes per-job identity and makes evolution an economy tax.

**Capacity during evolution: Architect Proposal, AD-11.** Evolution is capacity-neutral at the moment it happens:
1. The completed tier becomes `prestiged` and its allocation is released.
2. The new tier becomes `current` on the same line and keeps the line's acquisition sequence.
3. The new tier's allocation is `min(new tier maximum, free)`, where free includes the released amount.

*Why keep the sequence:* evolution is progression on the same line, not a new acquisition. Resetting the sequence would push an evolved job behind lines acquired later, which penalizes players for advancing.

**Worked example (owner numbers).** Capacity 20, Martial Artist T1 at max 10 (allocation 10), Herbalist 5, Artificer 5. Martial T1 reaches 10 and evolves into T2 whose maximum is above 10.
- T1 prestiged, releases 10. Free becomes 10.
- T2 allocation = `min(T2 max, 10)` = 10. Herbalist and Artificer unchanged.
- Result: the evolved job reaches the same allocation, and nothing else changes.

### 6.3 Prestige benefits and deactivation: Open Question, with Architect Recommendation AD-12

**Owner text is ambiguous.** The overview says a prestiged tier "permanently retains its unlocked benefits," and says deactivation makes benefits "unavailable" (OVERVIEW §4.2; DCR §5, §9: "prestige retains benefits; deactivation suppresses them").

**Question:** does deactivating a line that has prestiged tiers suppress those prestiged benefits?

**Recommendation:** yes. A deactivated line suppresses all of its job benefits, including prestiged ones. A prestiged tier's benefits are available only while its line is Active.

- *Why:* one simple rule, "deactivated means no benefits," is easier to teach and test. It also matches the owner's sentence that deactivation suppresses benefits.
- *Alternative:* prestiged benefits survive deactivation. This makes prestige a permanent investment independent of the line's status. It would require a separate rule for prestiged benefits and is more generous.
- *Player impact:* suppression makes deactivation more costly for players with prestige history. This is a deliberate trade-off and should be communicated.
- *Balance risk:* suppression may discourage deactivation entirely, which weakens the capacity-competition system. The recommended balance is to accept this, because capacity competition is still driven by new acquisitions.

**Owner decision required (OD-2).**

### 6.4 Repeated prestige and lifecycle diagram

```mermaid
stateDiagram-v2
    [*] --> ActiveT1: acquire (allocation = min(max, free))
    ActiveT1 --> DeactivatedT1: deactivate (item; allocation -> 0)
    DeactivatedT1 --> ActiveT1: reactivate (new sequence; OD-3)
    ActiveT1 --> ActiveT2: evolve (T1 prestiged; T2 current, keeps sequence)
    ActiveT2 --> ActiveT3: evolve (T2 prestiged)
    ActiveT3 --> ActiveT4: evolve (T3 prestiged)
    ActiveT2 --> DeactivatedT2: deactivate
    DeactivatedT2 --> ActiveT2: reactivate
```

Prestiged tiers are not drawn as states of the line because they are historical. Each tier record keeps its prestiged status and benefits regardless of which current tier exists.

---

## 7. Progression within a tier

### 7.1 Progress cap behavior: Architect Proposal, AD-13

When a current tier is at its allocation, progress events still arrive. Recommendation: the tier accrues progress toward its next level up to the threshold for the next level and then holds. It does not overflow into a bank and does not drop progress.

- *Why:* it keeps capped progress visible and fair without an unbounded stockpile. It also prevents a time-based cap from becoming a hidden reward trap.
- *Alternative A, unlimited accrual:* a stockpile that is claimed on expansion. Rejected because it turns the cap into a delayed reward and invites grind exploits.
- *Alternative B, discard progress at the cap:* simple, but punishes players who progress while blocked. Rejected.
- *Owner decision:* confirm, since it affects how progress is communicated (OD-6).

### 7.2 Progression sources

Progress is defined per job module (Stage 3). The central framework provides only the sink and the rules that decide whether an event is accepted: correct tier, line active, below tier maximum, and within cap (§7.1). Adjacent systems emit events; they do not know which job they serve.

---

## 8. Specialty affinity and job states

### 8.1 Owner-Confirmed

Affinity is determined by item category/type tags, not creator identity (DCR §6). Mappings: Martial Artist → manuals; Artificer → artifacts and equipment; Alchemist → pills, medicines, consumables (OVERVIEW §4.4).

### 8.2 Architect Proposal, AD-14: state-aware affinity

An affinity rule belongs to a tier. It is available under the same rule as every other benefit of that tier (§6.3):
- Current tier of an active line: affinity applies, up to the accessible level.
- Deactivated line: affinity does not apply.
- Prestiged tier of an active line: affinity from that tier continues to apply, as a prestige benefit.

*Why:* affinity should be a job benefit like any other, and the same state rules should govern it. *Alternative:* affinity as a permanent item property independent of the line. Rejected because it would bypass the owner's deactivation rule.

**Open Question (OQ-AFF1):** timing of affinity: possession, equipped, or use. Owner or designer decision.

**Open Question (OQ-AFF2):** whether affinity scales with accessible level or is a fixed tier bonus. Recommendation: scale with accessible level, so affinity follows the capacity system rather than becoming a free bypass. Owner decision.

**Open Question (OQ-AFF3):** taxonomy of tags, especially whether equipment is a subset of artifact and which consumables qualify. Designer decision with the item system.

### 8.3 Non-creation jobs

Herbalist, Beast Tamer, and Formation Specialist have no specialty affinity in the owner text. This document does not assign one. If any of them receives one, it needs an owner-approved proposal (OVERVIEW §3 and the initial archive).

---

## 9. Prestige stacking and balance

### 9.1 Problem

Owner-Confirmed: prestige can repeat, and the stacking and balance rules are delegated to the architect (DCR §9). Without a rule, a job with four tiers could scale without bound through repeated same-type bonuses, and a single stat could dominate the game.

### 9.2 Architect Proposal, AD-15: two benefit kinds with bounded scaling

Every prestige benefit is one of two kinds:
1. **Unlock benefits.** Abilities, recipes, slots, or capabilities. They do not scale and do not stack; each exists once.
2. **Scaling modifiers.** Bonuses to a named stat or outcome. These stack, but each modifier belongs to a *category* (for example, "creation output quality" or "combat damage"). Each category has a total cap, so the sum of modifiers in a category cannot exceed the cap, however many tiers contribute.

Diminishing returns within a category are a possible refinement, but the category cap is the primary bound. Actual cap values are balance decisions and are not proposed here.

**Alternatives considered:**
- *Pure additive stacking:* simple, but scales without bound across repeated tiers. Rejected.
- *Replacement (each tier supersedes the last):* bounded, but contradicts "prestige retains benefits." Rejected.
- *Multiplicative stacking:* compounds quickly and is hard to reason about. Rejected.

**Player impact:** players learn that each tier adds new kinds of power, not only bigger numbers. Later tiers should favor unlocks over stacked numbers to keep the game readable.

**Balance risk:** category caps may make late tiers feel empty if they only add scaling. Stage 3 should design each tier's mix deliberately.

### 9.3 Tier count

**Architect Proposal, AD-16:** no hard cap in the framework. A design guide of three to four tiers per job, with a fourth tier reserved for capstone unlocks, to keep the roster digestible. The guide is a recommendation, not a rule. Alternative: a hard cap of two or three. Rejected because the owner's example runs to T4.

---

## 10. Interaction with shared character attributes

### 10.1 Problem

Job bonuses, character attributes, realm effects, and equipment can all change the same outcome. Stacking them without rules risks double-counting and makes it impossible for a designer to predict combat results.

### 10.2 Architect Proposal, AD-17: a single modifier channel

- Jobs never write character attributes directly. They emit modifiers through a shared channel owned by the character system.
- Each modifier declares an operator class: flat addition, percentage addition, or percentage multiplication. The character system applies classes in a fixed order and caps the combined effect per attribute.
- Beast resonance (character attribute, owned by character data) is read by the Beast Tamer module. The Beast Tamer module may emit modifiers to the resonance attribute through the channel, subject to the same caps.

**Alternative:** each job applies its own stacking. Rejected because it makes every job a separate stacking policy and duplicates the central rules, which the owner explicitly prohibited (OVERVIEW §2).

**Open Question (OQ-ATT1):** the current character attribute model is not confirmed in the repository. Phase 1 documents are not current requirements (AGENTS.md §2). This proposal cannot finalize the channel until the attribute model is confirmed.

---

## 11. Cross-job economic dependencies and dominance risks

### 11.1 Dependencies

Dependencies run through items, not direct calls between jobs:
- Artificer and Alchemist produce items that combat and farming consume.
- Herbalist produces herbs that Alchemist and others consume.
- Beast Tamer and Formation Specialist depend on combat and world systems.

**Architect Proposal, AD-18:** no job calls another job. Cross-job value passes through the item economy and through progress events, so each job can be changed without breaking another's logic. Dependency cycles (for example, Herbalist requiring Alchemist output which requires Herbalist) are forbidden at the design level. Stage 4 checks for them.

### 11.2 Dominance risks

- **Capacity-competition dominance.** If one job delivers disproportionate value per capacity unit, players will fill capacity with it. *Mitigation:* the owner's shared pool already creates competition; Stage 3 should give each job a distinct value per capacity unit, and Stage 4 should check value-per-capacity across the roster.
- **Affinity stacking.** A player who holds several creation jobs could receive affinity from many tags. *Mitigation:* affinity is tied to tier benefits (AD-14) and to accessible level (OQ-AFF2), so it competes for capacity.
- **Economic loops.** A job that converts a resource into a more valuable item the same job favors can create runaway loops. *Mitigation:* Stage 3 must check each job's outputs for loops; the framework does not handle economy balance itself.
- **Single-job specialization.** Players who acquire one high-maximum job early may skip others. *Mitigation:* acquisition-order allocation already limits this. Not sufficient on its own; Stage 4 review required.

---

## 12. Interactions with adjacent systems

| System | Job system uses | Job system provides | Notes |
|---|---|---|---|
| Cultivation realms | Realm capacity; realm-advance signal | Nothing | Realm regression rule is Open (OQ-C2) |
| Inventory | Tag query; consume one switch item | Switch result | Consumption and rollback must be atomic |
| Crafting | Output tags; completion events | Progress acceptance | No job-specific logic in crafting |
| Combat | Accessible benefits | Modifiers via channel | Combat never writes job state |
| Quests | Progress target; completion events | Target interface | Quest content owned by quests |
| Farming | Herb events | Herbalist modifiers | Qi consumption modifier only |
| Beasts | Resonance; breeding events | Modifiers via channel | Resonance is a character attribute |
| Formations | Capability; events | Modifiers only | Placement and expiry owned by formations |
| World resources | Qi availability | Nothing | Read-only |

---

## 13. Persistence at the conceptual level

**Architect Proposal, AD-19:**
- Store authoritative state only: job lines, tier records, levels, allocations, status, acquisition sequence, milestone and benefit identifiers, and tier history. Derive free capacity, accessible levels, and benefit totals.
- Benefit identifiers are append-only. Removing or renaming a benefit must not revoke a prestiged tier's retained benefit. The module declares a migration for any removal.
- Tier history is immutable once a tier is prestiged, apart from benefit identifier migration.
- Every stored record carries a schema version. Module content versions are recorded so that saves remain interpretable after content changes.
- Load-time validation checks the capacity invariant, allocation ceilings, and the one-current-tier invariant. Violations are flagged for review and are not silently corrected.

Stage 2 will specify the schema. Stage 1 only fixes these conceptual rules.

---

## 14. Design decision register

Each decision lists the section, rationale, alternatives, player impact, balance risk, dependencies, and open items. All are **Architect Proposal** unless noted.

| ID | Section | Decision | Rationale | Alternatives rejected | Player impact | Balance risk | Dependencies / open |
|---|---|---|---|---|---|---|---|
| AD-01 | 2.1 | Central framework owns lines, capacity, status, lifecycle; modules own content | Owner-Confirmed framework (OVERVIEW §2, §5) | Per-job lifecycle | Consistent behavior across jobs | Low | Stage 2 contracts |
| AD-02 | 3, 4 | One job line per job per character; line holds ordered tier records | Prevents duplicate capacity logic; supports tier history | Separate record per tier with no line | Clear job identity | Low | Stage 2 schema |
| AD-03 | 5.2 | Allocation is reserved; levels bounded by allocation | Only reading consistent with DCR §2–3 and §9 | Level-based consumption | Visible commitment on acquisition | Medium | **OD-1 (blocking)** |
| AD-04 | 5.3 | Realm advance raises free pool; expansion only through a line's own progression | Avoids silent redistribution (DCR §7) | Automatic sequential fill; player distribution; proportional split | First-progressed-wins | Medium | OD-4 (confirm); Stage 3 progression sources |
| AD-05 | 4.1 | A job with no further tiers keeps its last tier prestiged and no current tier | Terminal state needs a rule | Reject evolution at last tier; loop | Clear end state | Low | Owner review (OD-7) |
| AD-06 | 5.4 | Reactivation is a new acquisition at the back of the queue | Uses confirmed allocation rule; no reserved capacity | Restore old allocation; keep sequence; reactivate at min(level, free) | Reactivation may leave a line below its old level | Medium | **OD-3 (blocking)**: item and cost |
| AD-07 | 5.5 | Zero-free acquisition is rejected atomically | Avoids half-states | Create line with zero allocation | Clear feedback | Low | Stage 2 validation |
| AD-08 | 5.5 | Capacity regression is flagged, not auto-reduced | Defensive; owner silent | Auto-reduce; auto-deactivate | Unknown until owner rules | Low | OQ-C2 |
| AD-09 | 6.1 | Deactivated lines do not progress; events rejected, not buffered | Prevents hidden queues; keeps reactivation a cost | Accumulate progress; replay events | "Paused" must be shown | Medium | **OD-5** |
| AD-10 | 6.2 | Evolution gate: tier max plus module condition (level / level + material / level + trial) | Keeps identity per job; no central economy tax | Global evolution item | Per-job evolution feel | Medium | Stage 3 per job |
| AD-11 | 6.2 | Evolution is capacity-neutral; new tier keeps line sequence | Evolution should not penalize advancement | Reset sequence; release-then-requeue | Smooth advancement | Low | Stage 2 |
| AD-12 | 6.3 | Deactivation suppresses prestiged benefits too | One rule: deactivated = no benefits | Prestige survives deactivation | Deactivation costlier for veterans | Medium | **OD-2 (blocking for prestige design)** |
| AD-13 | 7.1 | Progress holds at the next-level threshold when capped; no bank, no loss | Fair and bounded | Unlimited accrual; discard | Clear "blocked" feedback | Low | OD-6 (confirm) |
| AD-14 | 8.2 | Affinity is tied to tier benefit state, scales with accessible level (recommended) | One state rule for all benefits; keeps affinity inside capacity | Permanent item property | Affinity lost on deactivation | Medium | OQ-AFF1–3 |
| AD-15 | 9.2 | Prestige benefits are unlocks (once) or scaling modifiers (per-category cap) | Bounds runaway scaling | Additive; replacement; multiplicative | Tiers feel like new powers | Medium | Stage 3 per tier; cap values later |
| AD-16 | 9.3 | No hard tier cap; design guide of three to four tiers | Keeps roster digestible | Hard cap of two–three | Readable progression | Low | Stage 3 |
| AD-17 | 10.2 | Single modifier channel with operator classes and per-attribute caps | Prevents double-counting; one policy | Per-job stacking | Predictable combat | High if wrong | OQ-ATT1 (attribute model) |
| AD-18 | 11.1 | No direct job-to-job calls; dependencies via items and events; no cycles | Modularity; prevents loops | Direct calls | Clear supply chains | Medium | Stage 4 check |
| AD-19 | 13 | Authoritative-only storage, append-only benefit IDs, schema and content versions | Safe saves across content changes | Store derived values | Saves survive balance changes | Low | Stage 2 schema |

---

## 15. Staged design plan

These are a recommended sequence, not a schedule. The owner authorizes each stage (OVERVIEW §6).

### 15.1 Stage 2: Central Job System (next assignment, after authorization)

**Scope:** job registry; job line and tier records; capacity ledger (allocation, free, expansion rule); status transitions (acquire, deactivate, reactivate, evolve, prestige); progression sink and cap rule; benefit query interface and modifier channel contract; persistence and validation; tests.

**Prerequisites (blocking):**
- OD-1 (reserved versus level-based capacity).
- OD-2 (prestige benefits under deactivation).
- OD-3 (reactivation procedure and item).
- OD-4 (expansion policy).
- OD-5 (progression while deactivated).
- OQ-ATT1 (confirmed attribute model, for the modifier channel).

**Not in Stage 2:** individual job content, evolution conditions per job, specific benefit values.

### 15.2 Stage 3: individual jobs, one at a time

Recommended order, by dependency maturity rather than by importance:

1. **Martial Artist (manuals).** Fewest adjacent dependencies; one creation output (manuals) and a clear combat benefit. Makes the framework's affinity and evolution paths concrete first.
2. **Artificer (artifacts and equipment).** Depends on the item tag taxonomy (OQ-AFF3) that Martial Artist will already have exercised.
3. **Alchemist (pills, medicines, consumables).** Depends on the consumables taxonomy and on Artificer's tags.
4. **Herbalist.** Depends on farming and world qi, which are less settled. Needs Alchemist's item inputs to be defined.
5. **Body Cultivator.** Depends on combat-attack rules.
6. **Spiritual Cultivator.** Depends on the same combat-attack rules as Body Cultivator; design them together against one combat contract.
7. **Beast Tamer.** Depends on beasts, resonance, and breeding, which are not yet specified.
8. **Formation Specialist.** Depends on battle formations and tile-level effects, which are the most cross-system and least settled.

Reasoning: each job's position is set by which adjacent contracts are already defined. Martial Artist and Artificer exercise the framework with the fewest unknowns. The two cultivators should not be designed in isolation because their combat rules overlap.

### 15.3 Stage 4: integration review

Check value per capacity unit across the roster, economic loops, dependency cycles, prestige stacking against category caps, and conformance of each job module to the central contracts.

### 15.4 Assignment size

Each stage is one assignment. No assignment should design more than one job. The architect should flag when a Stage 3 job needs a central change, and submit it as a change proposal rather than editing the framework inside the job assignment.

---

## 16. Design risks

1. **Capacity growth after realm advance** (§5.3). Risk: first-progressed-wins may feel arbitrary. Mitigation: visible free capacity; playtest before Stage 2 locks the rule.
2. **Deactivation and reactivation** (§5.4, §6.1). Risk: deactivation may feel punitive or be avoided entirely. Mitigation: explicit "paused" presentation; reactivation at back of queue is a visible cost.
3. **Multiple tiers and prestige history** (§4, §6). Risk: save complexity and confusion about which tier is current. Mitigation: one-current-tier invariant; per-tier records.
4. **Stacking prestige benefits** (§9). Risk: runaway scaling if category caps are not enforced. Mitigation: category caps; unlock-heavy later tiers.
5. **Job-specific bonuses and shared attributes** (§10). Risk: double-counting and unpredictable combat. Mitigation: single modifier channel.
6. **Cross-job economic dependencies** (§11). Risk: dominant strategies or loops. Mitigation: item-mediated dependencies; capacity competition; Stage 4 review.
7. **Persistence** (§13). Risk: saves break when content changes. Mitigation: append-only benefit IDs; versions; migrations declared by modules.
8. **Interpretive risk in owner text** (§5.2, §6.3). Risk: building on the wrong reading. Mitigation: OD-1 and OD-2 before Stage 2.

---

## 17. Owner decisions

### 17.1 Blocking for Stage 2

- **OD-1:** confirm reserved allocation (AD-03), or choose level-based consumption.
- **OD-2:** confirm whether deactivation suppresses prestiged benefits (AD-12).
- **OD-3:** reactivation procedure (AD-06 recommended) and whether it needs the switch item or a cost.
- **OD-4:** confirm progression-gated expansion (AD-04), or choose another distribution policy.
- **OD-5:** confirm that deactivated lines do not progress (AD-09), or choose accumulation.

### 17.2 Needed before Stage 3 jobs

- **OD-6:** confirm progress holds at cap (AD-13).
- **OD-7:** terminal state for a line whose last tier is prestiged (AD-05).
- **OD-8:** the switch item's identity, cost, eligibility, and restrictions (OVERVIEW §8; DCR §8).
- **OQ-AFF1:** affinity timing (possession, equipped, use).
- **OQ-AFF2:** affinity scaling with accessible level (recommended yes).
- **OQ-AFF3:** item tag taxonomy and consumable eligibility.
- **OQ-ATT1:** confirmed character attribute model.
- **OQ-C2:** capacity regression rule (defensive; low priority).

### 17.3 Game Design follow-ups

- Category cap values and which categories exist for prestige modifiers (AD-15).
- Per-job evolution conditions (AD-10).
- Affinity magnitudes (OQ-AFF2 follow-up).
- Whether any non-creation job should receive an affinity.
- Maximum level per job tier (needed for acquisition calculations).

---

## 18. Assumptions and contradictions discovered

1. **Assumption (reserved versus consumed):** the owner's "every level consumes capacity" is read as reserved allocation (AD-03). Requires OD-1.
2. **Assumption (affinity state):** affinity follows the same state rules as other tier benefits (AD-14). Not stated by the owner.
3. **Contradiction (prestige under deactivation):** OVERVIEW §4.2 says prestiged tiers "retain" benefits; the same section and DCR §9 say deactivation makes benefits unavailable. Resolved by recommendation AD-12; requires OD-2.
4. **Tension (evolution and capacity):** the owner says a prestiged tier consumes zero capacity; the owner does not say whether the new tier starts from released capacity. AD-11 resolves it as capacity-neutral; owner should confirm.
5. **Gap (terminal tier):** the owner does not define what happens after the last tier. AD-05 and OD-7.
6. **Gap (progress at cap):** the owner does not define what happens to progress when a tier is at its allocation. AD-13 and OD-6.
7. **Contradiction (historical documents):** `docs/systems/job-system/archive/INITIAL_JOB_SYSTEM_SPEC.md` and the R2 proposal still describe a single equipped job and level-based release. Both are marked historical and are not used as authority here.
8. **Repository cleanup (not architecture):** `ai-handoffs/reports/` contains two patch files, `0001-...restore-job-system...patch` and `0002-...revise-job-system...patch`, that were exported from earlier revisions and committed there. They are not reports. The project manager should decide whether to keep or remove them. This assistant has not touched them.
9. **No direct disagreement found on capacity or deactivation** between the overview and the decision record. Both use the same worked example. Where wording differs, the decision record governs, as the overview's own precedence statement requires.

---

## 19. Out of scope

- Central technical architecture (Stage 2).
- Individual job designs (Stage 3).
- Numerical balance values, category cap values, progression curves.
- Any code, engine scaffolding, or implementation.
- Changes to owner-confirmed rules. Proposed changes are presented as Architect Proposals for owner approval and do not alter the confirmed text.
