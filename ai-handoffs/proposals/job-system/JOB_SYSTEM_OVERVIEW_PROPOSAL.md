# Job System Overview Proposal (Revision 2)

**Target path:** `ai-handoffs/proposals/job-system/JOB_SYSTEM_OVERVIEW_PROPOSAL.md`
**Status:** Architect proposal. Not owner-approved and not canonical. Owner review required before any item becomes project rule.
**Supersedes:** Revision 1 of this proposal (reserved-allocation model; see §4.3 and the revision summary).
**Assignment:** Revision 2 (PM review), "Job System Overview (Revision 2)".
**Sources:** `docs/systems/job-system/decisions/JOB_CAPACITY_MODEL.md` (DCR), `docs/systems/job-system/JOB_SYSTEM_OVERVIEW.md` (OVR), `AGENTS.md`, `ai-handoffs/ROLE_SYSTEMS_ARCHITECT.md`.

## Labels

Every decision in this document carries one of four classes:

- **Owner-confirmed:** stated in DCR or OVR. Cited by section. Not reopened unless this document says so explicitly.
- **Architect-proposed:** a recommendation awaiting owner review. Used where a decision touches an owner-confirmed rule, changes an owner-open item, or reinterprets owner text.
- **Architect-implemented:** an architectural choice made inside the design. It does not alter an owner-confirmed rule and is not yet owner-approved.
- **Open question:** needs information, testing, or owner or designer judgment that the architect cannot supply.

Owner-approval status is tracked separately in §14 and §15.

---

## 1. Purpose and stage boundary

This is the Stage 1 overview. It fixes the ecosystem model, vocabulary, capacity model, status and lifecycle rules, affinity rules, shared-contract list, and staged plan. It does not design the central technical architecture (Stage 2) or any individual job (Stage 3).

Work proceeds one job at a time (OVR §6). This document defines the shared contracts that every job design must use. It designs none of the individual jobs.

---

## 2. Ecosystem and ownership

**Owner-confirmed (OVR §2):** the Job System is a shared central framework plus independent job modules. Adjacent systems keep their own state.

**Owner-confirmed (OVR §2, last bullet of the design principles):** individual jobs own their unique mechanics; the central Job System owns shared infrastructure.

| Concern | Owner | Relationship |
|---|---|---|
| Job roster and identity | Central registry | Registers modules |
| Job-unique mechanics, progression sources, milestones, abilities, evolution condition, tier prestige benefits | Job module | Supplies content through the module contract |
| Job line records, tier history, status, level consumption | Central framework | Authoritative state |
| Realm capacity value and advancement | Cultivation realms | Read-only input |
| Switch item | Items and inventory | Consumes one unit through an inventory contract |
| Creation outputs and their tags | Crafting and items | Emits progress events; provides tags for affinity |
| Combat effects | Combat | Queries benefits; never writes job state |
| Quest content | Quests | Receives progress targets; emits completion |
| Herb cultivation | Farming | Emits events; receives herbalist modifiers |
| Beast resonance and breeding | Beasts and character data | Reads resonance; emits events |
| Formation placement and expiry | Formations and battle | Receives capability and modifiers only |
| Qi availability | World resources | Read-only input |

---

## 3. Vocabulary

Terms are binding for later assignments unless the owner changes them.

- **Job:** a profession identity from the roster. A definition, not a character's state.
- **Job line:** one character's ownership of one job. Holds the job's tier history and status. At most one job line per job per character.
- **Tier:** one stage of a job line, with its own level track and maximum level (DCR §9; OVR §4.3).
- **Current tier:** the tier of a job line that is progressing. A line has at most one current tier.
- **Level:** the progression level of a tier, from 1 to the tier's maximum.
- **Tier maximum:** the highest level the tier can reach. Defined by the job module.
- **Realm capacity:** the total job-level capacity a cultivation realm provides. Qi Condensation = 20 (DCR §2).
- **Consumed capacity:** the sum of the levels of all current tiers of active job lines. Derived, never stored. *(Architect-proposed; see §4.)*
- **Free capacity:** realm capacity minus consumed capacity. Derived.
- **Active:** a job line whose current tier consumes capacity and provides benefits up to its level. (OVR §4.2; DCR §9.)
- **Deactivated:** a job line that consumes no capacity, provides no job benefits, and keeps all stored progression (DCR §5, §9).
- **Prestiged tier:** a completed tier that has been evolved past. Consumes no capacity and retains its unlocked benefits (DCR §9). Benefit availability while its line is deactivated is set in §5.
- **Evolution:** completing the current tier and starting the next tier of the same job line (DCR §9).
- **Switch item:** the consumable that deactivates a job line (DCR §4, §9).
- **Specialty affinity:** a bonus granted by items whose category or type tags match a creation-specialist mapping. Creator identity is never used (DCR §6).
- **Progress event:** a message from another system that may advance a current tier. Carries a unique identifier, tags, quantity, and optional quality.
- **Acquisition sequence:** the order in which job lines were acquired. Used only as a deterministic tie-break (§4.6).

Retired terms: "equipped job" and "switching away" (single-active wording), "allocation" and "reserved capacity" (Revision 1 model), "accessible level" as a separate concept (for an active tier it equals level under §4).

---

## 4. Capacity model

### 4.1 Owner-confirmed constraints

- Multiple job lines may be active at the same time (DCR §1).
- All job types consume shared realm capacity (DCR §9).
- Every active job level consumes shared job capacity (DCR §9; OVR §4.1).
- Each tier has an individual maximum level (DCR §9).
- Advancing realm increases total capacity; active jobs may progress further within their tier maximums (DCR §9).
- Deactivation releases the capacity the job was consuming (DCR §4).
- Prestiged tiers consume zero capacity; a new tier consumes capacity as it progresses (DCR §9).
- Earlier jobs' levels or allocations are not reduced because a later job is acquired (DCR §3, §7).
- Acquisition-order allocation: a newly acquired job receives capacity from what remains, bounded by its own maximum (DCR §3; OVR §4.1). **This is the rule Revision 1 implemented, and the rule this revision re-examines (§4.6).**

### 4.2 The two candidate models

**Reserved capacity (Revision 1):** on acquisition, a job receives `min(its maximum, free)` as a fixed allocation that counts against realm capacity until deactivation or evolution. Actual level may be lower than the allocation.

**Level-based consumption:** each active tier consumes capacity equal to its current level. Acquisition creates a job at level 1, consuming 1 unit. Free capacity is realm capacity minus the sum of current levels. Progression past the free boundary is blocked until capacity is released or realm grows.

| Criterion | Reserved | Level-based |
|---|---|---|
| Matches "every active job level consumes" | Only by reading "level" as "ceiling"; literal wording favours level-based | Literal match |
| Gameplay consequence | Acquisition is a large commitment; a job acquired at level 1 with a high maximum locks that capacity immediately | Acquisition costs one unit; capacity is spent as the job grows |
| Hoarding exploit | Yes: a player can lock most of the pool in an unleveled high-maximum job | No: unused capacity is unlocked and available |
| Progression flexibility | Low: a job's ceiling is fixed at acquisition | High: any active job grows whenever free capacity exists |
| Realm advancement | Requires an explicit expansion rule for existing allocations (Revision 1 AD-04) | Needs no distribution policy: free capacity is claimed by progression as it arrives |
| Acquisition behaviour | Requires `min(max, free)`; rejects when free is 0 | Requires free ≥ 1; rejects when free is 0 |
| Reactivation behaviour | Re-enters an acquisition queue at a new position | Requires free ≥ stored level; all-or-nothing |
| Deactivation behaviour | Releases the allocation, which may exceed the level | Releases exactly the level |
| Technical complexity | Stores allocation, acquisition sequence, expansion rule, and invariants | Stores levels and status; consumption is derived |
| Priority among jobs | Acquisition order, fixed at acquisition | Progression timing, with acquisition sequence as tie-break |
| Balance risk | Dead capacity in unused allocations; pressure to acquire early | Capacity race by progression timing; evolution releases capacity (§4.7) |

### 4.3 Recommendation (Architect-proposed): level-based consumption

**Recommendation:** adopt level-based consumption.

**Why:**
1. It is the literal reading of the owner's confirmed sentence "every active job level consumes shared job capacity." Reserved allocation requires treating "level" as "ceiling," which the owner did not say.
2. It removes the hoarding exploit. Under reserved allocation, a high-maximum job acquired early locks capacity regardless of play, which would make the 20-unit pool a function of acquisition order.
3. It removes the need for a realm-advancement distribution policy, which the owner left to the architect (DCR §9) and which Revision 1 answered with a rule that adds state and complexity.
4. It is simpler to store, derive, and test: consumed capacity is one sum, and no allocation field must be kept consistent.

**What this changes from Revision 1:** Revision 1 recommended reserved allocation (AD-03) and an expansion rule (AD-04). Both are withdrawn. Revision 1's reasoning that reserved allocation was "the only reading consistent with" the owner's text was wrong: the owner's text on levels supports level-based consumption directly.

**Owner approval required:** this changes the mechanism described in DCR §3 and the implementation guidance in DCR §7 ("track the capacity allocation/access limit for each active job"). The intent of those sections is preserved (§4.6); the mechanics are not. See §16.

### 4.4 Worked examples (owner-confirmed numbers, level-based)

**Qi Condensation, capacity 20** (DCR §9):

| Job line | Current level | Consumed |
|---|---:|---:|
| Martial Artist | 10 | 10 |
| Herbalist | 5 | 5 |
| Artificer | 5 | 5 |
| **Total** | | **20** |

Free: 0. Any further progress by any job is blocked until capacity is released or realm grows.

**Foundation Establishment, capacity 40** (DCR §9):

- Herbalist progresses from 5 to 10, consuming 5 more units (free 15).
- Artificer progresses from 5 to 10, consuming 5 more units (free 10).
- Martial Artist is already at 10.

| Job line | Level | Consumed |
|---|---:|---:|
| Martial Artist | 10 | 10 |
| Herbalist | 10 | 10 |
| Artificer | 10 | 10 |
| **Total** | | **30 of 40** |

Free: 10, unused until some job progresses. This matches DCR §9 and OVR §4.1.

**Acquisition and deactivation at capacity 20** (state from the first example):

1. Attempt to acquire Alchemist: free is 0, so the request is rejected.
2. Deactivate Martial Artist using the switch item. It releases its 10 units. Free: 10.
3. Acquire Alchemist. It enters at level 1, consuming 1. Free: 9.
4. Attempt to reactivate Martial Artist. It needs 10 free (its stored level), and only 9 is free. The request is rejected. Martial Artist keeps its level 10 and its progression.
5. Once Alchemist or another job releases a unit, free reaches 10 and reactivation succeeds.

Step 4 shows a real cost of deactivation: reactivating a high-level job requires that capacity be free. This is intended (§4.5).

### 4.5 Reactivation (Architect-proposed)

**Rule:** reactivation requires free capacity at least equal to the job line's stored current level. It consumes that amount. It is all-or-nothing.

**Why:**
- Restoring at the stored level keeps progression meaningful. Reactivating at a lower level would silently lose levels or require a "suspended level" state.
- Partial reactivation (for example, at free capacity) creates a second state for the same line, invites churn, and complicates every query.
- The rule uses only the confirmed consumption model.

**Alternatives rejected:**
- *Reactivate at a level clamped to free capacity:* loses levels or adds suspended-state complexity.
- *Reserve the stored level during deactivation:* contradicts "deactivation releases the capacity."
- *Re-enter an acquisition queue:* only meaningful under reserved allocation.

**Risk:** a player who deactivates a high-level job may be unable to reactivate it while others fill capacity. This is the cost of the deactivation option and should be presented in the UI as a waiting state, not a failure.

**Owner decision:** DCR §8 leaves reactivation procedure open. This is an architect proposal to decide it, and the owner may accept or reject it.

### 4.6 Acquisition order (what survives, what changes)

DCR §3 contains four ideas. Under level-based consumption, each one is handled differently:

| DCR §3 idea | Status under level-based | Mechanism |
|---|---|---|
| Earlier allocations are not reduced by later acquisitions | **Preserved** | Levels are never lowered by acquiring another job. |
| A later job cannot take capacity an earlier job already holds | **Preserved** | Consumption is by level; capacity held by one job is not available to another. |
| A new job is limited by remaining capacity | **Preserved** | A new job cannot progress without free capacity. |
| Acquisition order fixes who gets capacity first | **Replaced** | Priority is progression timing. |

**Architect-implemented tie-break:** when more than one progress event would consume the last free unit in the same processing step, the earlier acquisition sequence wins. This is deterministic and cheap. It does not reintroduce reservation, and it is needed only for simultaneous claims.

**Is the rule still necessary?** Its purposes are kept by the consumption mechanics. Its reservation mechanism is not necessary and is retired. The acquisition sequence survives only as a tie-break. Owner approval is required for the replacement of "acquisition order fixes priority" with "progression timing fixes priority."

**Risk:** a job that progresses frequently can claim capacity before a job that was acquired earlier. This is the trade-off of progression-based priority. It is accepted because it makes capacity a play-driven resource, not a configuration artifact.

### 4.7 Realm advancement and progression claims (Architect-proposed)

**Owner-confirmed:** realm advancement raises total capacity, and active jobs may progress further within their maximums (DCR §9).

**Recommendation:** no distribution policy. Realm advancement only raises free capacity. Any active job below its maximum can claim free capacity by progressing. The architect design question in DCR §9 is answered this way.

**Why:** a distribution policy would either reassign capacity (forbidden by DCR §7 in spirit) or add a player decision that the owner has not requested. Progression-based claiming needs no new rule.

**Risk:** the first job to progress after an advance tends to take the new capacity. Mitigated because the player sees free capacity, and progression sources are chosen by play.

### 4.8 Mechanics that follow from level-based consumption (Architect-implemented unless noted)

- **Acquisition** creates a job line at level 1 and consumes 1 unit. Requires free ≥ 1. The starting level is an implementation choice; a zero-level start would make job acquisition free and unlimited in count.
- **Progress when blocked:** a current tier at the boundary of free capacity accrues progress up to the threshold of its next level, then holds. Progress is not banked beyond that threshold and not discarded. (Balance-sensitive; see OQ4.)
- **Evolution** prestiges the completed tier, which releases its level units, and starts the new tier at level 1, consuming 1 unit. Evolution therefore frees capacity equal to the completed tier's level minus 1. This is a design consequence, not an accident: each tier is an independent progression track (DCR §9). Its balance effect is tracked in OQ5.
- **Deactivation** releases the job line's current level units in full. The switch item is consumed.
- **Realm regression** is not designed by the owner. The architecture flags a state where consumed capacity exceeds realm capacity and does not auto-correct it (§13).

---

## 5. Prestige and deactivation

### 5.1 The question

DCR §9 states: "A prestiged tier is not the same as a deactivated job: prestige retains benefits; deactivation suppresses them." OVR §4.2 states two rules separately: a deactivated job "loses access to its benefits until reactivated," and a prestiged tier "permanently retains its unlocked benefits." Neither rule says what happens to a prestiged tier when its job line is deactivated. OVR §8 does not name this case, though it asks how specialty affinity interacts with active, deactivated, and prestiged states. DCR §9 is therefore the primary evidence, and it answers the case in one direction. §16 records the wording issue.

### 5.2 Options

**Option A (deactivation suppresses all benefits, including prestige):** a deactivated line provides no benefits from any of its tiers, current or prestiged. Prestiged benefits are retained (never lost) and are restored when the line is reactivated.

**Option B (prestige persists through deactivation):** prestiged tiers keep providing benefits even when the job line is deactivated. Only the current tier is suspended.

| Criterion | Option A | Option B |
|---|---|---|
| Consistency with DCR §9 literal text | Matches the sentence "deactivation suppresses them" | Contradicts that sentence |
| Consistency with "prestige retains benefits" | Retained (not lost), paused with the line | Fully retained |
| Consistency with "deactivated jobs provide no benefits" (DCR §5, §9) | Full match | Needs a reading in which prestige is tier-owned and separate from job benefits |
| Strategic value of deactivation | Real cost: a deactivated line loses its prestige benefits until reactivated, so deactivation is a deliberate trade | Little cost beyond the current tier: deactivation is a clean capacity swap |
| Prestige's long-term value | Prestige is an investment tied to keeping the line active | Prestige is a permanent investment, independent of capacity |
| Capacity management | Players keep prestiged lines active unless the trade is worth it; prestiged lines consume zero capacity, so keeping them active costs nothing at the margin | Deactivation becomes a pure capacity tool |
| Player incentives | Discourages churn of veteran jobs; rewards keeping lines active | Encourages free deactivation of any job whose current tier is unwanted |
| Exploit risk | Low: no capacity is gained from suppressing prestige | Low, but Option B makes prestige a benefit that can be kept while holding zero capacity permanently, which must be checked against category caps |

### 5.3 Recommendation (Architect-proposed): Option A

**Recommendation:** adopt Option A. Deactivating a job line suppresses the benefits of all its tiers, current and prestiged. Prestige is never lost; it is paused with the line and restored on reactivation.

**Why:**
1. It is the literal text of DCR §9. Option B would contradict an owner-confirmed sentence.
2. It keeps one simple rule: a deactivated line provides no benefits. This matches DCR §5 and §9 without a second category of tier-owned benefits.
3. It keeps deactivation meaningful. The switch item becomes a real trade (free level units against the line's whole benefit set), not a free swap.
4. It keeps "prestige retains benefits" true in the only sense that matters for progress: nothing is lost or reset.

**Consequences and mitigations:**
- Veteran jobs become sticky. Mitigation: prestiged lines consume zero capacity beyond their current tier, so keeping them active is cheap; the UI must show what a deactivation would suspend.
- Players may avoid deactivation entirely. Mitigation: the capacity race (§4.6) and the cost of reactivation (§4.5) already make deactivation a deliberate choice; Option A does not add a new reason to avoid it, only a clear one.

**Owner approval required:** Option A is the owner's own sentence in DCR §9. The owner should confirm that reading and correct the open-question entry in OVR §8.

### 5.4 Prestige, affinity, and deactivation

Under Option A, affinity from any tier of a deactivated line is suspended. Affinity follows the same status rules as every other tier benefit (§8).

### 5.5 Repeated prestige

Prestige repeats across successive tiers (DCR §9). Each completed tier remains a separate record with its own benefits (OVR §4.3). Benefit stacking is governed by §9.

### 5.6 Terminal tier (Architect-implemented)

If a job defines no further tier after the last one, completing the last tier prestiges it and leaves the line with no current tier. The line then consumes zero capacity, retains all its prestige benefits, and cannot progress further. Deactivation is not applicable to such a line; reactivation is not applicable either. This gives a defined end state without a special-case rule.

---

## 6. Tier and status model

### 6.1 Representation (Architect-implemented)

A job line holds an ordered list of tier records. Each tier record has: tier identifier (from the module), status (current or prestiged), level and maximum (current tier), unlocked benefit identifiers, and progress toward the next level.

A line has at most one current tier. A line's activity status (active or deactivated) is separate from tier status. The three owner-confirmed states map as:

| Owner-confirmed state | Line activity | Tier status | Consumes capacity | Benefits |
|---|---|---|---|---|
| Active | Active | current | Yes, equal to level | Yes, up to level |
| Deactivated | Deactivated | current (paused) | No | No |
| Prestiged tier | Active or deactivated | prestiged | No | Yes while line is active; suspended while deactivated (§5.3) |

### 6.2 Lifecycle

```mermaid
stateDiagram-v2
    [*] --> ActiveT1: acquire (level 1, consumes 1)
    ActiveT1 --> DeactivatedT1: deactivate (switch item; releases level)
    DeactivatedT1 --> ActiveT1: reactivate (needs free >= stored level)
    ActiveT1 --> ActiveT2: evolve (T1 prestiged; T2 starts level 1)
    ActiveT2 --> ActiveT3: evolve (T2 prestiged)
    ActiveT2 --> DeactivatedT2: deactivate
    DeactivatedT2 --> ActiveT2: reactivate
    ActiveT3 --> Completed: final tier complete (no further tier)
```

Prestiged tiers are historical and do not appear as line states.

---

## 7. Specialty affinity

### 7.1 Owner-confirmed

- Affinity is determined by item category or type tags, not creator identity (DCR §6).
- Martial Artist → manuals. Artificer → artifacts and equipment. Alchemist → pills, medicines, and consumables (DCR §6; OVR §4.4).

### 7.2 Architect-implemented: affinity follows tier state

Affinity is a benefit of the tier that defines it and follows §5 and §6:
- **Current tier of an active line:** affinity applies. Its magnitude scales with the tier's current level.
- **Current tier of a deactivated line:** suspended.
- **Prestiged tier of an active line:** the affinity from that tier applies with a fixed magnitude, set when the tier is prestiged. It does not scale because the tier has no current level.
- **Prestiged tier of a deactivated line:** suspended (Option A).

**Why:** affinity should not be the one benefit that bypasses the status rules. Fixing prestige magnitude keeps prestige predictable and avoids a second scaling dimension.

### 7.3 Non-creation jobs

Herbalist, Beast Tamer, and Formation Specialist have no affinity in owner text. This document assigns none.

### 7.4 Open question: timing

**OQ3:** when a qualifying item's affinity applies: possession, equipped, or use. This is decided per tag family during Stage 3, starting with Martial Artist, because it depends on how each creation output is consumed in play.

---

## 8. Prestige benefits and stacking (Architect-proposed)

Owner-confirmed: prestige bonuses and stacking are delegated to the architect as proposals (DCR §9).

**Recommendation:** each prestige benefit is one of two kinds.
1. **Unlock benefits:** abilities, recipes, slots, or capabilities. Granted once; they do not scale and do not stack.
2. **Scaling modifiers:** bonuses to a named stat or outcome. Each belongs to a category (for example, creation output quality, or combat damage). Each category has a total cap, so the sum of modifiers in a category cannot exceed the cap regardless of how many tiers contribute.

**Why:** unbounded same-type stacking would scale without limit across repeated prestige. Category caps bound power while still letting each tier add new kinds of value. Replacement (each tier supersedes the last) was rejected because it contradicts "prestige retains benefits." Multiplicative stacking was rejected because it compounds faster than designers can reason about.

**Risk:** later tiers that add only scaling may feel thin once a category is capped. Stage 3 designs each tier's mix deliberately.

**Tier count (Architect-proposed, non-binding):** no hard cap in the framework. A design guide of three to four tiers per job, with the last tier reserved for capstone unlocks. The owner example runs to T4 (OVR §4.3).

**Open question (OQ4):** cap values and the category list. Designer and testing decision.

---

## 9. Shared attributes and the modifier channel (Architect-proposed)

Job bonuses, character attributes, realm effects, and equipment can change the same outcome. Without a shared policy, they double-count.

**Recommendation:**
- Jobs never write character attributes directly. They emit modifiers through a channel owned by the character system.
- Each modifier declares an operator class: flat addition, percentage addition, or percentage multiplication. Classes apply in a fixed order, and the combined effect per attribute is capped.
- Beast resonance is a character attribute owned by character data. The Beast Tamer module may emit modifiers to it through the same channel and caps.

**Why:** one policy prevents each job from inventing its own stacking, which OVR §2 forbids.

**Dependency:** the character attribute model is not confirmed in this repository. Phase 1 documents are not current requirements (AGENTS.md). The channel cannot be finalized until the attribute model is confirmed (OQ6, Stage 2 prerequisite).

---

## 10. Cross-job dependencies and dominance (Architect-implemented)

**Dependencies run through items and events, not direct job calls.** Artificer and Alchemist produce items that combat and farming consume. Herbalist produces herbs that Alchemist consumes. Beast Tamer and Formation Specialist depend on combat and world systems. No job calls another job. Dependency cycles are forbidden at the design level and are checked in Stage 4.

**Dominance risks and controls:**
- **Capacity dominance:** if one job gives disproportionate value per capacity unit, players will fill capacity with it. Control: capacity is now consumed by level, so a job's value per unit is directly comparable. Stage 3 must give each job a distinct value per unit; Stage 4 checks the roster.
- **Affinity stacking:** multiple creation jobs can accumulate affinity. Control: affinity scales with level (current tier), so it competes for capacity.
- **Economic loops:** a job that converts a resource into a more valuable item the same job favours can loop. Control: Stage 3 checks each job's outputs; the framework does not balance the economy.
- **Single-job specialization:** players may concentrate capacity in one job. Control: the capacity race and the cost of reactivation; Stage 4 review.

---

## 11. Adjacent-system interfaces

| System | Job system uses | Job system provides |
|---|---|---|
| Cultivation realms | Realm capacity; realm-advance signal | Nothing |
| Inventory | Tag query; consume one switch item | Switch result |
| Crafting | Output tags; completion events | Progress acceptance |
| Combat | Accessible benefits per current level | Modifiers through the channel |
| Quests | Progress target | Completion events from quests |
| Farming | Herb events | Herbalist modifiers |
| Beasts | Resonance; breeding events | Modifiers through the channel |
| Formations | Capability; events | Modifiers only |
| World resources | Qi availability | Nothing |

---

## 12. Stage sequence and shared contracts

### 12.1 Sequence (owner-confirmed, OVR §6)

1. Overview (this document, after owner review).
2. Central Job System (Stage 2).
3. Martial Artist.
4. Remaining individual jobs, one at a time.
5. Integration and consistency reviews.

Jobs are not merged into one assignment. Each job's design is a separate proposal, and it must use the shared contracts below rather than define its own.

### 12.2 Shared contracts that Stage 2 must establish

- **SC-1 Capacity ledger:** consumed capacity, free capacity, level claims, release, and the tie-break (§4).
- **SC-2 Progression claim:** how a progress event is accepted, capped, and held (§4.8).
- **SC-3 Status and evolution lifecycle:** acquire, deactivate, reactivate, evolve, complete (§5, §6).
- **SC-4 Benefit query and modifier channel:** the only route by which other systems read job benefits or receive modifiers (§9).
- **SC-5 Item tag taxonomy and switch token:** tag families used by affinity and the switch item contract (§7; OQ3).
- **SC-6 Evolution condition types:** the module chooses one of: level only, level plus a material, or level plus a trial. The framework checks a boolean from the module.
- **SC-7 Combat interface:** the shared combat-benefit contract that Body Cultivator and Spiritual Cultivator both use (§12.3).

### 12.3 Shared dependencies between jobs

| Dependency | Jobs | Handling |
|---|---|---|
| Combat-attack contract | Body Cultivator, Spiritual Cultivator | Defined once as SC-7 before either job is designed; each job designs its own benefits against it |
| Item tag taxonomy | Artificer, Alchemist, Martial Artist | Defined once as SC-5; Martial Artist exercises it first |
| Herb and pill supply chain | Herbalist, Alchemist | Herbalist's outputs are defined as items before Alchemist's recipes depend on them |
| Battle formation hooks | Formation Specialist, combat | Formation Specialist depends on SC-7 and the battle system's formation contract |
| Resonance and breeding | Beast Tamer, character data | Resonance contract confirmed before Beast Tamer design |

### 12.4 Recommended Stage 3 order (dependency maturity, not importance)

1. **Martial Artist:** fewest adjacent dependencies; exercises the tag taxonomy and the evolution path first.
2. **Artificer:** depends on the tag taxonomy Martial Artist will have exercised.
3. **Alchemist:** depends on consumables and Artificer's tags.
4. **Herbalist:** depends on farming and qi, which are less settled, and on Alchemist's item inputs.
5. **Body Cultivator** and 6. **Spiritual Cultivator:** designed against one combat contract (SC-7) in sequence, not merged.
7. **Beast Tamer:** depends on beasts and resonance, not yet specified.
8. **Formation Specialist:** most cross-system; depends on battle formations.

This is a sequence, not a schedule. Each job is authorized separately.

---

## 13. Persistence (Architect-implemented)

**Store:** job lines; tier records (identifier, status, level, maximum, benefit identifiers, progress); line activity status; acquisition sequence; schema and content versions.

**Derive, never store:** consumed capacity, free capacity, active benefits, affinity totals, progression claims.

**Benefit identifiers are append-only.** Removing a benefit requires a module migration so that prestiged benefits are not revoked silently.

**Validation on load:**
- Consumed capacity must not exceed realm capacity. A violation is flagged for review, not silently corrected. This covers realm regression, which the owner has not designed (§4.8).
- A line has at most one current tier.
- A deactivated line has no current benefits (derivation enforces this; the check confirms it).
- Unknown job identifiers are preserved and marked inactive.

Dropping an allocation field simplifies saves compared with Revision 1: no allocation needs migration when balance changes.

---

## 14. Decision register

Each entry states its class, whether it touches an owner-confirmed rule, the decision, alternatives considered, rationale, and risks. Owner-approval needs are marked.

| ID | Class | Touches owner-confirmed rule? | Decision | Alternatives considered | Rationale | Risks | Owner approval |
|---|---|---|---|---|---|---|---|
| D01 | Architect-proposed | Yes: DCR §3 mechanics, DCR §7 guidance | Level-based consumption replaces reservation (§4.3) | Reserved allocation (Revision 1) | Literal match to "every active level consumes"; removes hoarding; no distribution policy | Progression-timing priority; capacity race | **Required** |
| D02 | Architect-implemented | Follows D01 | Acquisition creates level-1 line consuming 1 | Zero-level start | Makes acquisition cost something | Trivial | No |
| D03 | Architect-proposed | Fills DCR §8 open item | Reactivation needs free ≥ stored level; all-or-nothing (§4.5) | Clamp; reserve; queue | Keeps levels meaningful; one state | Stranded deactivated lines | **Required** (accept or reject) |
| D04 | Architect-proposed | Fills DCR §9 delegated item | No distribution policy; progression claims free capacity (§4.7) | Automatic fill; player choice; proportional | Needs no new rule | First-claim advantage | **Required** |
| D05 | Architect-implemented | Preserves DCR §3 intent | Simultaneous claims break ties by acquisition sequence (§4.6) | Random; first-processed | Deterministic | None significant | No |
| D06 | Architect-implemented | None | Progress holds at next-level threshold when capped; no bank; no loss (§4.8) | Bank; discard | Fair; bounded | Balance-sensitive (OQ4) | No |
| D07 | Architect-implemented | Consistent with DCR §9 ("independent progression track") | Evolution releases the completed tier's levels; new tier starts at 1 (§4.8) | New tier inherits level (contradicts independent track) | Matches owner text | Evolution frees capacity (OQ5) | Confirm balance intent |
| D08 | Architect-proposed | Yes: OVR §4.2/§8 framing vs DCR §9 text | Option A: deactivation suppresses prestiged benefits (§5.3) | Option B (contradicts DCR §9 text) | Literal owner text; simple rule | Veteran lines sticky | **Required** (confirm reading; fix OVR §8) |
| D09 | Architect-proposed | Fills DCR §8 open item | Deactivated lines do not progress; events rejected, not buffered | Accumulate; replay | Prevents hidden queue | Players may feel progress is wasted | **Required** (accept or reject) |
| D10 | Architect-implemented | Follows D08 | Affinity follows tier state; prestige affinity fixed magnitude (§7.2) | Permanent item property | Single status rule | Fixed prestige magnitude may feel flat | No |
| D11 | Architect-implemented | None | Final tier completion leaves line completed with zero consumption (§5.6) | Reject; loop | Defined end state | Players may want more; design via tiers | No |
| D12 | Architect-proposed | Delegated (DCR §9) | Unlock benefits and category-capped scaling modifiers (§8) | Additive; replacement; multiplicative | Bounded; keeps prestige meaningful | Thin late tiers | Approval of structure |
| D13 | Architect-proposed | Delegated | Tier count guide of 3–4, non-binding (§8) | Hard cap | Readability | Low | Approval of guide |
| D14 | Architect-proposed | Consistent with OVR §2 | Single modifier channel with operator classes and caps (§9) | Per-job stacking | One policy | Blocked on attribute model (OQ6) | Approval after attribute model |
| D15 | Architect-implemented | Consistent with OVR §2 | No job-to-job calls; dependencies through items and events; no cycles (§10) | Direct calls | Modularity | None | No |
| D16 | Architect-implemented | Silent in owner text | Realm regression flagged, not auto-corrected (§4.8, §13) | Auto-reduce | Defensive | Unresolved until owner rules | Note only |
| D17 | Architect-proposed | Consistent with OVR §6 | Shared-contract list SC-1 to SC-7 before any job (§12) | Design jobs first | Prevents duplicated mechanics | Contracts must be stable first | Approval of list |
| D18 | Architect-implemented | Follows D01 | Persistence stores level, not allocation (§13) | Store allocation | Fewer invariants | None | No |
| D19 | Owner-confirmed | Is owner text | Individual jobs own unique mechanics; central owns shared infrastructure (OVR §2) | n/a | n/a | n/a | n/a |

---

## 15. Open questions

Only items that need information, testing, or owner or designer judgment are listed. Items the architect could decide are decided above.

- **OQ1 Switch item:** identity, cost, eligibility, and restrictions (DCR §8). Owner.
- **OQ2 Progression sources per job:** whether a job gains levels through activity, other methods, or both (DCR §8). Per job, in Stage 3. The framework supports any source.
- **OQ3 Affinity timing:** possession, equipped, or use, per tag family. Stage 3, starting with Martial Artist. Designer.
- **OQ4 Balance values:** tier maxima, progression thresholds, category caps, affinity magnitudes. Designer and playtest.
- **OQ5 Evolution capacity release:** whether freeing capacity on evolution is the intended balance (D07). Owner or playtest.
- **OQ6 Character attribute model:** confirmed attributes for the modifier channel. Owner, before Stage 2 finalizes SC-4.

Also noted, not blocking: the owner documents use two job-to-capacity mappings in different examples (§16, C4). The DCR §9 mapping is used here because it is the most recent confirmed example.

---

## 16. Contradictions in existing project documents

- **C1 (capacity mechanics).** DCR §3 and DCR §7 describe reserved allocation and tracking "the capacity allocation/access limit." DCR §9 and OVR §4.1 say every active level consumes capacity. OVR §4.1 uses both models in consecutive bullets. Resolution proposed: D01, owner approval required.
- **C2 (prestige under deactivation).** DCR §9 states "deactivation suppresses" prestige benefits. OVR §4.2 states the two rules separately ("loses access" while deactivated; "permanently retains" for prestige) without addressing the combined case, and OVR §8 does not list it. The Stage 1 proposal and the PM's Revision 2 brief both treated the case as unresolved. It is partly answered by DCR §9. Resolution proposed: D08 (Option A), owner confirmation required. The word "permanently" in OVR §4.2 should be read as "never lost," since Option A pauses those benefits while the line is deactivated.
- **C3 (prestiged-tier table).** OVR §4.2 marks prestiged tiers as "provides job benefits: Yes" without saying what happens when their line is deactivated. The table is silent on the case that matters. Resolved by §5.3.
- **C4 (example mappings).** DCR §4 uses Martial Artist 5, Spiritual Cultivator 10, Body Cultivator 5. DCR §9 and OVR §4.1 use Martial Artist 10, Herbalist 5, Artificer 5. The examples are not contradictory, but they use different jobs. Owner should confirm which mapping is the reference for test cases.
- **C5 (Stage 1 file locations).** The Stage 1 proposal and report were committed to `ai-handoffs/reports/` root (`JOB_SYSTEM_OVERVIEW_PROPOSAL.md`, `overview-design-report.md`), not to their target paths under `proposals/job-system/` and `reports/job-system/`. PM should relocate them and remove the root copies once this revision is accepted.
- **C6 (historical documents).** The archived initial specification and the R2 proposal describe a single equipped job and a switch that releases the previous job's level. Both are historical; neither is used as authority here.
- **C7 (stray patches).** `ai-handoffs/reports/` contains two `.patch` files from earlier revisions. They are not reports. PM should decide whether to remove them.

---

## 17. Out of scope

- Central technical architecture (Stage 2) and any code.
- Individual job designs (Stage 3).
- Balance values and cap numbers.
- Changes to owner-confirmed documents. Proposed changes appear here as proposals only.
