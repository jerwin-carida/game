> **Historical proposal notice (2026-12-19):** Revision 2 is retained as an unapproved architect proposal and historical design record. It predates the owner's realm-capacity growth, repeated prestige, and staged-design decisions. It is not canonical. Use [Job System Overview](../../../docs/systems/job-system/JOB_SYSTEM_OVERVIEW.md) and the current incoming task as authority.

# Job System Architecture Proposal (Revision 2)

**Status:** Technical proposal for project-manager and owner review. **Not approved or canonical.** Engine-agnostic. No code.
**Sources:**
- `docs/decisions/JOB_CAPACITY_MODEL.md` (owner-confirmed; **takes precedence** over earlier assumptions)
- `docs/JOB_SYSTEM_INITIAL_SPEC.md` (owner-approved direction; parts superseded, see §16)
- `ai-handoffs/incoming/REVISE_JOB_SYSTEM.md` (assignment)
- Audit: `ai-handoffs/reports/job-system-architecture-audit.md`

**Labels:** **Confirmed** (owner decision or approved spec), **Proposal** (architect recommendation), **Assumption** (architect inference needing confirmation), **Open Question** (owner or designer decision required), **Out of Scope**.

---

## 1. Summary of this revision

The Revision 1 draft assumed one equipped job at a time and offered four competing capacity models. Owner decisions have now fixed the capacity rules. This revision:

- Removes the single-active-job assumption. Multiple jobs can be active at once.
- Replaces the capacity-policy alternatives with the confirmed model: a shared realm pool, allocated sequentially in acquisition order, with stored allocations.
- Models the switching item as deactivation that releases the job's allocated capacity, while preserving stored progression.
- Makes accessible levels and perks depend on each job's allocation, not on realm level alone.
- Lists the remaining unresolved mechanics explicitly instead of resolving them.

---

## 2. Confirmed rules register

Each rule is traceable to `JOB_CAPACITY_MODEL.md` (JCM) or the initial spec (JIS).

| ID | Rule | Source |
|---|---|---|
| C1 | A cultivator may have multiple jobs at the same time. No single-active-job restriction. | JCM §1 |
| C2 | Each realm provides a finite job-level capacity (Qi Condensation = 20). Total capacity allocated to a cultivator's jobs cannot exceed it. | JCM §2 |
| C3 | Capacity is allocated sequentially in acquisition order. A new job receives `min(its own maximum level, remaining realm capacity)`. | JCM §3 |
| C4 | Earlier allocations are not automatically reduced when a later job is acquired. | JCM §3, §7 |
| C5 | Perks tied to levels above a job's allocated access limit are unavailable. | JCM §3 |
| C6 | The special job-switching item deactivates a selected job and releases the capacity that job was consuming. | JCM §4 |
| C7 | Deactivation preserves stored job level/progression, releases capacity, and makes the job's job-specific perks inaccessible. Deactivation does not erase progression. | JCM §5 |
| C8 | Creation-specialist affinity is determined by item category/type tags, not creator identity. A qualifying item grants the benefit regardless of who made it. | JCM §6 |
| C9 | Stored progression is kept separate from active status. Allocation is tracked per active job. Progression is not deleted on deactivation. Deactivated jobs do not provide perks. No single-active restriction. | JCM §7 |
| C10 | The eight-job roster and job identities. | JIS §2 |
| C11 | Specialty mappings: Martial Artist → manuals; Artificer → artifacts and equipment; Alchemist → pills, medicines, consumables. | JIS §3 |
| C12 | Job progression and realm progression are distinct. | JIS §4 |

**Note on C6 vs. the initial spec:** JIS §4 said switching frees capacity "corresponding to the previous job's level." JCM §4 says the released amount is the capacity the job was consuming, which is its **allocation**. Those can differ when stored level exceeds allocation. JCM governs, so this proposal uses allocation. See §16.

---

## 3. Domain model

### 3.1 Entities

| Entity | Owner | Stored / derived | Contents |
|---|---|---|---|
| `JobDefinition` | Job system (static data) | Static | Stable id, name, category, `maxLevel` (job's own maximum), perk table refs, progression rule refs |
| `AffinityRule` | Job system (static data) | Static | jobId, item category/type tag, bonus table reference |
| `CharacterJobRecord` | Job system | **Stored**, one per (character, job) acquired | See §3.2 |
| `RealmCapacity` | Cultivation system | External, read-only | Capacity value per realm (Qi Condensation = 20) |
| `ProgressEvent` | Emitting system | Transient | eventId, characterId, source, tags, quantity, quality, optional job hint |
| `SwitchItem` | Item system | External | Item instance consumed by deactivation (rules open, §11) |
| `CapacityView` | Job system | **Derived** | Realm capacity, sum of active allocations, free capacity |
| `EffectiveJobView` | Job system | **Derived**, never persisted | Accessible level, available perks, affinity totals per job |

### 3.2 `CharacterJobRecord` fields (stored)

| Field | Purpose | Notes |
|---|---|---|
| `jobId` | Which job | Stable string id |
| `storedLevel` | Progression level, preserved always | Not clamped on write |
| `status` | `active` or `deactivated` | Stored |
| `allocatedCapacity` | Capacity this job currently consumes; 0 when deactivated | **Stored, not recomputed** (see §4.4) |
| `acquisitionSeq` | Order of acquisition | Stored; needed for audit and any future reactivation rule (§5.3) |
| `unlockedMilestoneIds` | Milestones unlocked | Stored; activation rule open (§6) |
| `progressPoints` | Progress toward next level, if the progression method needs it | Open (Q7/Q8) |

### 3.3 Concept separation (required)

| Concept | What it is | Where it lives |
|---|---|---|
| **Realm capacity** | Total job-level capacity provided by the realm | Cultivation system (external) |
| **Allocated capacity** | Portion of realm capacity a job consumes while active | `allocatedCapacity` on the record |
| **Stored progression** | Level earned, always retained | `storedLevel` |
| **Accessible level** | Levels whose perks may be used now | Derived: `min(storedLevel, allocatedCapacity)` for active jobs; 0 for deactivated |
| **Active status** | Whether the job currently consumes capacity and provides perks | `status` |

Stored progression, allocation, and active status must not be merged into one value. Merging them would either delete retained progression on deactivation or cause allocation to shift when stored levels change.

---

## 4. Capacity model (confirmed)

### 4.1 Rules

- Free capacity: `free = realmCapacity − Σ allocatedCapacity` over active records.
- Invariant: `Σ allocatedCapacity (active) ≤ realmCapacity` at all times.
- Acquisition of a new job `J` at sequence `n`:
  `allocatedCapacity(J) = min(J.maxLevel, free)`.
- A job whose `min` result is 0 cannot be acquired with an allocation (rejection behavior: Open Q, §11).
- Accessible levels for an active job: `1 … allocatedCapacity`, further limited by `storedLevel`.
- Perks above the accessible level are unavailable (C5).

### 4.2 Worked example A: acquisition with 20 capacity (JCM §3)

| Order | Job | Job max | Free before | Allocated | Accessible levels | Free after |
|---|---|---:|---:|---:|---|---:|
| 1 | Job 1 | 5 | 20 | **5** | 1–5 | 15 |
| 2 | Job 2 | 10 | 15 | **10** | 1–10 | 5 |
| 3 | Job 3 | 20 | 5 | **5** | 1–5 | 0 |

Total allocated: 20. Job 3's levels 6–20 are inaccessible, and so are perks tied to them. Job 1 and Job 2 are not reduced.

JCM's table uses generic positions and does not name jobs. **Assumption A-CAP-2:** the job-name mapping and maximum levels used in §4.3 onward (Martial Artist 5, Spiritual Cultivator 10, Body Cultivator 5 as allocations) are taken from JCM §4 as illustration; the owner has not confirmed a job-to-position order or the jobs' own maximum levels.

### 4.3 Worked example B: deactivation releases capacity (JCM §4)

Starting state (from example A, with Martial Artist, Spiritual Cultivator, Body Cultivator):

| Job | Status | Allocated | Accessible |
|---|---|---:|---|
| Martial Artist | active | 5 | 1–5 |
| Spiritual Cultivator | active | 10 | 1–10 |
| Body Cultivator | active | 5 | 1–5 |

Free: 0.

**Deactivate Martial Artist** (switch item consumed; rules open §11):
- Martial Artist: status `deactivated`, allocated 0, stored level kept, perks inaccessible.
- Free capacity: 5.
- Spiritual Cultivator and Body Cultivator keep their allocations. **No redistribution** (C4).

**Acquire Herbalist** (Herbalist's own maximum is not defined in the repository; the value 10 below is a hypothetical for illustration only):
- `allocated = min(10, 5) = 5`. Herbalist receives sequence number 4.
- Free: 0.
- Herbalist accessible levels 1–5, hypothetical.

### 4.4 Why allocation is stored, not recomputed (Proposal)

If allocation were recomputed from the current set of active jobs in order on every read, deactivating one job could silently change another job's allocation. Using Example A's jobs (Job 1 max 5, Job 2 max 10, Job 3 max 20):

- Deactivate Job 2 (releases 10). Free becomes 10.
- Recomputed in order: Job 1 = 5; Job 3 = `min(20, 15)` = **15**.
- Stored: Job 3 keeps 5, and 10 units are free.

The recomputed result silently expands Job 3 without any acquisition or owner rule. That conflicts with C3 (a job's allocation is set when it is acquired), C4, and the no-silent-redistribution guidance (JCM §7). Storing `allocatedCapacity` keeps each allocation fixed until an explicit rule changes it. Whether freed capacity should ever flow to existing jobs is an owner question (Q-C1, Q-R1).

### 4.5 Worked example C: stored progression above allocation (Proposal, illustrating an open question)

Spiritual Cultivator: `allocatedCapacity = 10`, `storedLevel = 12`.
- Accessible levels: 1–10. Perks for levels 11–12 are unavailable (C5).
- Stored level 12 is preserved (C7).
- Whether this job can gain beyond level 10 while allocated 10 is **Open Q-P1** (§11). The architecture stores the level either way.

---

## 5. Deactivation and reactivation

### 5.1 Deactivation (confirmed behavior, Proposal implementation)

Command: `DeactivateJob(characterId, jobId, switchItemInstanceId)`

Validation:
1. Character and job record exist.
2. Record status is `active`.
3. Switch item instance exists and is eligible (eligibility rules open, Q-I1–Q-I3).

Transaction (atomic):
1. Consume the switch item (inventory contract).
2. Set `status = deactivated`.
3. Set `allocatedCapacity = 0` (release).
4. Leave `storedLevel`, `acquisitionSeq`, and `unlockedMilestoneIds` untouched.
5. Emit `JobDeactivated`.

No other record is modified.

### 5.2 Acquisition of a new job (confirmed allocation rule)

Command: `AcquireJob(characterId, jobId)`

- Compute `free`. Compute `allocated = min(maxLevel, free)`. Reject if `allocated = 0` (behavior open, but reject is the safe default and is a Proposal).
- Create or set the record: `status = active`, `allocatedCapacity = allocated`, next `acquisitionSeq`.

**Open Q-A1:** Whether acquisition itself requires an item or other cost. Not specified.

### 5.3 Reactivation of a previously deactivated job (unresolved)

Reactivation is not decided. The architecture **must not** pick a rule. The following options must be decided by the owner (Open Q-R1):

| Option | Description | Consequence |
|---|---|---|
| R1 | Restore the job's original `allocatedCapacity` if free capacity allows; reject otherwise | Requires storing original allocation through deactivation; may leave a job unreactivatable |
| R2 | Reallocate as a new acquisition: `min(maxLevel, free)`, with a new sequence number | Simple; may give less than before; changes acquisition order |
| R3 | Reactivate at `min(storedLevel, free)` or similar | Couples allocation to stored level; not yet tied to any owner rule |

The data model supports R1 and R2 without schema changes if `acquisitionSeq` is reset or kept. R1 needs one extra stored field (`lastAllocatedCapacity`). R3 changes the meaning of `allocatedCapacity`. **Do not implement reactivation until the owner selects an option.**

### 5.4 State transitions

```mermaid
stateDiagram-v2
    [*] --> Acquired: AcquireJob (allocated = min(max, free))
    Acquired --> Deactivated: DeactivateJob (switch item; allocated → 0)
    Deactivated --> Reactivated: ??? (Open Q-R1)
    Reactivated --> Deactivated: DeactivateJob
    Acquired --> [*]: (none defined)
```

The `Reactivated` transition is intentionally unspecified. Its target allocation is Open Q-R1.

---

## 6. Progression

### 6.1 Active jobs gaining levels (Open)

**Open Q-P1:** How active jobs gain levels. JCM §8 lists activity-based progression, other methods, or both. Architecture supports any source that emits `ProgressEvent` (§9), but whether events can raise `storedLevel` above `allocatedCapacity` is undecided.

**Options for owner consideration (not recommended until decided):**
- P1a: Stored level may exceed allocation. Accessible level stays capped. Progress past the cap is retained for later access.
- P1b: Progress is capped at allocation. Progress beyond it is lost or deferred.

The architecture handles both by changing the progress-accept rule, not the schema.

### 6.2 Deactivated jobs gaining progression (Open)

**Open Q-P2:** Whether deactivated jobs gain progression. Architecture options:
- Reject `ProgressEvent`s for deactivated jobs.
- Accept and store progress, with perks still inaccessible.
- Queue progress until reactivation.

Owner decision required. The architecture does not choose.

### 6.3 Milestone unlocks (Open)

Milestone unlock state is stored per job (§3.2). Whether an inactive job's unlocked milestones remain usable only when active is an open question (Q-P3; JIS Open Q4 carried forward).

---

## 7. Realm capacity changes (Open)

**Open Q-C1:** Whether increases in realm capacity automatically expand existing allocations, and how additional capacity is assigned.

**Open Q-C2:** What happens if realm capacity ever falls below `Σ allocatedCapacity`. Not discussed by owner. This must be an explicit rule, not an accidental state.

Architecture implications:
- Free capacity is always derived (`realmCapacity − Σ allocated`). It is never stored, so a realm increase does not require migrating records.
- Allocations are never automatically changed (C4). Any expansion rule must be a separate, explicit operation.
- On load, the invariant `Σ allocated ≤ realmCapacity` should be checked. A violation should raise an error or flag, not silently fix the record. The fix depends on Q-C2.

---

## 8. Specialty affinity

### 8.1 Confirmed rules

- Affinity is determined by item category/type tags, not creator (C8).
- Mappings (C11): Martial Artist → manuals; Artificer → artifacts and equipment; Alchemist → pills, medicines, consumables.

### 8.2 Representation (Proposal)

- Item definitions carry category/type tags owned by the item system (for example `manual`, `artifact`, `equipment`, `pill`, `medicine`, `consumable`).
- `AffinityRule` maps (jobId, tag) → bonus table reference.
- Affinity logic reads tags only. It never reads creator identity.
- Creator identity may remain on item instances for other purposes.

### 8.3 Affinity and job state (Assumption, needs confirmation)

**Assumption A-AFF-1:** Affinity is a job-specific benefit, so it is available only from **active** jobs and not from deactivated jobs. This follows from C7 ("job-specific perks and benefits are inaccessible while deactivated"). The owner decision does not state this for affinity explicitly. **Needs owner confirmation.**

**Assumption A-AFF-2:** Affinity magnitude is limited by the job's accessible level, the same as perks. Not confirmed; the magnitude formula is not defined.

### 8.4 Open affinity questions

- **Q-AFF1:** Timing: possession, equipped, or use (JIS Open Q11).
- **Q-AFF2:** Category taxonomy: whether equipment is a subset of artifact; which consumables qualify (JIS Open Q11).
- **Q-AFF3:** Whether Herbalist, Beast Tamer, or Formation Specialist receive any affinity. JIS §3 says this requires a design proposal and owner approval. This proposal does not assign any.
- **Q-AFF4:** Exact bonus values per job, tag, and level band. Designer decision.

---

## 9. Progression-source integration (Proposal)

- Producing and playing systems emit `ProgressEvent`s without knowing job rules.
- The job system maps events to progress through static `JobProgressionRules`.
- `eventId` makes delivery idempotent.
- Non-matching events are ignored.
- Whether a matching event is accepted depends on job status (Q-P2) and the level-cap rule (Q-P1). The sink must read both, so the rules can be changed without touching producers.
- Job quests are owned by the quest system. The job system exposes a progression target and receives completion events. Quest content and repeatability are out of scope (JIS Open Q9).

---

## 10. Other jobs: integration only

| Job | Integration | Stance |
|---|---|---|
| Herbalist | Read qi availability (read-only); herb-cultivation events; qi-consumption modifier | Job system exposes modifier; qi system applies. Leveling rule open (Q-O1). |
| Beast Tamer | Beast resonance is a character attribute owned by character data; breeding and training events | Job system reads resonance; does not own it. Leveling rule open (Q-O1). |
| Formation Specialist | Formation creation events; battlefield effects owned by battle/formation system | Job system grants capability and modifiers. Expiry handled elsewhere. Leveling rule open (Q-O1). |

The three non-creation jobs also consume capacity like any other job, because C2 and C3 apply to all jobs. That is an inference from "all jobs" in JCM, marked **Assumption A-CAP-1** for confirmation.

---

## 11. Special switching item and remaining rules

### 11.1 Confirmed

- The special item deactivates a selected job and releases its allocated capacity (C6).
- The item is not a restriction to one active job (C1).

### 11.2 Open (owner decisions)

- **Q-I1:** Item identity, acquisition, cost, and whether it is consumed on deactivation.
- **Q-I2:** Whether using the item is needed for reactivation, acquisition, or both. JCM describes only deactivation.
- **Q-I3:** Restrictions: cooldowns, per-period limits, minimum stored level, or restrictions by job.
- **Q-I4:** Whether deactivation can be undone without an item.

### 11.3 Architecture stance

The architecture treats the item as an external token consumed in the same transaction as deactivation (§5.1). Its rules are configuration. No numbers, costs, or cooldowns are assumed.

---

## 12. Persistence and save implications

### 12.1 Stored (raw)

- `schemaVersion` for the job block.
- Per record: `jobId`, `storedLevel`, `status`, `allocatedCapacity`, `acquisitionSeq`, `unlockedMilestoneIds`, `progressPoints` (if needed).
- Reserved fields for pending reactivation rules, added only when the owner decides (for example `lastAllocatedCapacity` under R1).

### 12.2 Derived (never saved)

- Free capacity, accessible levels, available perks, affinity totals, capacity view.

### 12.3 Load validation

- Unknown `jobId`: keep the record, mark inactive for runtime, log. Do not delete progress.
- `Σ allocated (active) ≤ realmCapacity`: if violated, flag for review (Q-C2). Do not auto-correct.
- `allocatedCapacity > 0` on a deactivated record: invalid. Flag.
- `allocatedCapacity > maxLevel` of the job: invalid. Flag.

### 12.4 Compatibility

- Stable string ids, never array indices.
- Changing `maxLevel`, perk tables, or affinity bonus data changes derived values only, unless `allocatedCapacity` itself must be recalculated under a future owner rule.
- Adding reactivation fields later requires a schema version bump and defaults.

---

## 13. Testing strategy

Tests are proposed now; numeric expectations for unresolved mechanics wait for owner decisions.

**Capacity (confirmed)**
- Example A reproduced exactly: allocations 5 / 10 / 5, total 20, free 0.
- Acquisition with `free = 0` is rejected.
- Acquisition with `free < maxLevel` gives `allocated = free`.
- Acquisition never reduces an earlier record's `allocatedCapacity`.

**Deactivation (confirmed)**
- Example B reproduced: free becomes 5; Spiritual and Body allocations unchanged.
- `storedLevel`, `acquisitionSeq`, and milestones unchanged after deactivation.
- Deactivated record contributes 0 to allocation sums and grants no perks.
- Deactivation with no eligible switch item is rejected and leaves all state unchanged.
- Atomicity: if the item is consumed but status update fails, the transaction rolls back.

**Accessibility (confirmed)**
- Perks above `allocatedCapacity` unavailable.
- Stored level above allocation retained (Example C) without perks.

**Affinity (confirmed rules, Assumptions flagged)**
- Self-made and other-made items with the same tag give identical results.
- Deactivated job grants no affinity (A-AFF-1; test only after confirmation).
- Item with multiple tags.

**Open-question tests (blocked)**
- Reactivation under R1/R2/R3: written only after Q-R1.
- Progress when deactivated: after Q-P2.
- Progress above allocation: after Q-P1.
- Realm capacity increase and decrease: after Q-C1 and Q-C2.

**Save/load**
- Round trip preserves all stored fields.
- Invariant violation is flagged, not corrected.
- Unknown job id preserved.

**Test seams:** pure functions for free capacity, allocation, accessibility, and transition validation, with inventory and event side effects behind interfaces.

---

## 14. Interfaces (minimum contracts)

| System | Job system needs | Job system provides |
|---|---|---|
| Character data | Character id, realm id, resonance attribute (Beast Tamer) | Job modifiers via attribute interface |
| Cultivation realm | Realm capacity value | Nothing |
| Items / inventory | Category/type tags; token consume for switch item | Switch result |
| Production / crafting | `ProgressEvent` on completion | Accept or reject |
| Combat | Read accessible perks and benefits | No writes |
| Quests | Progress target; completion events | Progress target |
| Beasts | Resonance; breeding events | Modifiers |
| Formations | Capability and modifiers | Modifiers only |
| World resources | Qi availability (Herbalist) | Qi-consumption modifier |

---

## 15. Owner decisions and designer follow-ups

### 15.1 Owner decisions (blocking for the named work)

| ID | Decision | Blocks |
|---|---|---|
| Q-R1 | Reactivation procedure and capacity calculation (R1, R2, R3, or other) | Reactivation implementation |
| Q-P1 | Whether active jobs gain stored levels beyond allocation (P1a or P1b) | Progression implementation |
| Q-P2 | Whether deactivated jobs gain progression | Progress sink |
| Q-C1 | Whether realm increases expand allocations, and how new capacity is assigned | Realm integration |
| Q-C2 | What happens if realm capacity falls below current allocations | Load validation |
| Q-I1–Q-I4 | Switch item identity, cost, consumption, restrictions, and whether it is needed for reactivation or acquisition | Item integration |
| Q-A1 | Whether acquisition requires an item or cost | Acquisition |
| A-AFF-1 | Confirm affinity applies only from active jobs | Affinity implementation |
| A-CAP-1 | Confirm non-creation jobs consume capacity like other jobs | Capacity tests |
| A-CAP-2 | Confirm job maximum levels and acquisition order used in worked examples are illustrative only | Example values |
| Q-AFF1–Q-AFF3 | Affinity timing, taxonomy, and eligibility of the three non-creation jobs | Affinity implementation |

### 15.2 Game Designer follow-ups

- Q-AFF4: affinity bonus values.
- Q-O1: leveling rules for Herbalist, Beast Tamer, Formation Specialist.
- Q-P3: milestone usability when inactive.
- Perk types (passive, active, unlock, modifier) and their interaction with attributes and combat (JIS Open Q12–13).
- Qualifying creation, quality, failure, and repeated crafting (JIS Open Q7–8).
- Job quest structure (JIS Open Q9).
- Whether Herbalist's maximum level and the other jobs' maximum levels are defined (needed for acquisition calculations).

### 15.3 Technical follow-ups (architect, after owner confirms stack)

- Engine, language, and save format (`docs/ARCHITECTURE.md` still lists these as unconfirmed).
- Event delivery mechanism.
- Formula and tuning data format.

---

## 16. Superseded content from Revision 1

The following Revision 1 content is **withdrawn**:

- The assumption of a single equipped job, and the state machine built on it.
- Capacity Models A, B, C, and D. The owner's model is a sequential, stored-allocation pool. It is closest to Model B but is not the same. Model A and C conflict with C1 and C2. Model D conflicts with C4 and C6.
- Recommendation to use Model A as a placeholder. Removed.
- Equating released capacity with the previous job's **level**. The owner's rule uses **allocation** (see §2 note).
- Consequence that "switching changes which job's effective level is read."

**Contradictions noted for PM follow-up (not edited here, since the assignment forbids modifying the owner document, and the spec is owner-approved):**
- `docs/JOB_SYSTEM_INITIAL_SPEC.md` §4 still states "only the currently equipped job is active," "switching away," and "frees capacity corresponding to the previous job's level." These conflict with JCM and should be updated by the project manager or owner.
- `docs/JOB_SYSTEM_INITIAL_SPEC.md` §8 Open Q1–Q3 and Q6 are now partly answered by JCM. The PM should record which questions remain open.

---

## 17. Out of scope

- Complete character, world, combat, crafting, inventory, economy, quest, farming, beast, or formation architecture.
- Final balance values, progression formulas, job maximum levels, switch item rules, cost structures.
- Import or rewrite of RToC / Phase 1 / Phase 2 documents.
- Changes to the owner decision document.
