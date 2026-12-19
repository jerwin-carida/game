# Job Capacity and Deactivation Rules

**Status:** Owner-confirmed design decisions  
**Authority:** These rules supersede conflicting assumptions in earlier job-system proposals.  
**Scope:** Job capacity, allocation, deactivation, and preserved progression.

## 1. Multiple jobs can coexist

A cultivator may acquire and have multiple jobs at the same time. There is no single-active-job restriction.

## 2. Realm capacity is shared across jobs

Each cultivation realm provides a finite job-level capacity. The total capacity allocated to a cultivator's jobs cannot exceed that realm's capacity.

For example, Qi Condensation has 20 job-level capacity.

## 3. Capacity is allocated sequentially, in acquisition order

When a job is acquired, it receives capacity from what remains after previously acquired jobs.

The allocation for a newly acquired job is limited by both:
- that job's own maximum level; and
- the cultivator's remaining realm job capacity.

Example with 20 capacity:

| Acquisition order | Job's own maximum level | Capacity allocated | Accessible job levels |
|---|---:|---:|---|
| 1st | 5 | 5 | 1–5 |
| 2nd | 10 | 10 | 1–10 |
| 3rd | 20 | 5 | 1–5 |
| **Total** | | **20** | |

The third job does not gain access to levels 6–20 because no capacity remains. Perks tied to those inaccessible levels are unavailable.

Earlier allocations are not automatically reduced to make room for a newly acquired job.

## 4. Deactivating a job releases its allocated capacity

A special job-switching item can deactivate a selected job. Deactivation releases the capacity that job was consuming, making that capacity available for another job.

Example with 20 capacity:
- Martial Artist: 5 allocated levels
- Spiritual Cultivator: 10 allocated levels
- Body Cultivator: 5 allocated levels

Using the special item to deactivate Martial Artist releases 5 capacity. The cultivator can then acquire or develop Herbalist using the available capacity, subject to Herbalist's own maximum level.

The item therefore changes which jobs consume the cultivator's shared capacity; it is not a restriction to one active job.

## 5. Deactivated job progression is preserved

When a job is deactivated:
- its stored job level/progression is preserved;
- its capacity allocation is released;
- its job-specific perks and benefits are inaccessible while it is deactivated.

Deactivation does not permanently erase the job's progression.

## 6. Confirmed item-affinity rule

Creation-specialist affinity is determined by the item's category/type tags, not by the identity of the creator. A qualifying item grants the relevant affinity benefit regardless of who created it.

## 7. Implementation guidance

- Keep stored job progression separate from whether a job is currently active.
- Track the capacity allocation/access limit for each active job.
- Do not delete stored progression when a job is deactivated.
- Do not infer that a deactivated job continues to provide perks.
- Do not implement a single-active-job restriction.
- Do not silently redistribute earlier jobs' allocations when a new job is acquired.

## 8. Questions that remain open

The following are not decided by this document. Do not invent answers; identify them in the proposal and request owner decisions where necessary:
- The exact procedure and capacity calculation when a previously deactivated job is reactivated.
- Whether and how active jobs gain levels (activity-based progression, other methods, or both).
- Whether deactivated jobs can gain progression.
- Whether realm-capacity increases automatically expand existing job allocations, and how the additional capacity is assigned.
- Any detailed limits, costs, cooldowns, or restrictions on using the special job-switching item.


## 9. Additional owner-confirmed decisions: realm advancement and prestige

The following decisions were confirmed after this record's original revision. They extend the rules above.

### Realm capacity growth

- Advancing to a higher cultivation realm increases total job capacity.
- Existing active jobs can progress further when the higher realm provides additional capacity, subject to each job tier's own maximum level.
- Example: Qi Condensation capacity 20 with Martial Artist 10, Herbalist 5, and Artificer 5. At Foundation Establishment capacity 40, these jobs can progress to 10, 10, and 10 respectively, consuming 30/40.
- The exact policy for assigning newly available capacity across multiple eligible jobs remains an architect design question. Do not reduce earlier allocations merely because a new job is acquired.

### All job types consume capacity

Every active job level consumes shared job capacity regardless of whether the job is combat-oriented, creation-oriented, economic, or tactical.

### Deactivation item

The special job-switching item is consumable. Deactivation preserves the job's progression, releases the capacity it consumed, and makes its benefits unavailable.

### Prestige and tier evolution

- A job evolves into a new tier of the same job, with a separate progression track.
- Each tier has its own level/XP progression and maximum level.
- When a tier is completed and evolved, that tier becomes **Prestiged**.
- A prestiged tier preserves its unlocked benefits and consumes no job capacity.
- The new tier becomes active and consumes capacity as it progresses.
- Prestige can repeat across successive tiers. Every completed tier remains separately represented and retains its own unlocked benefits.
- A prestiged tier is not the same as a deactivated job: prestige retains benefits; deactivation suppresses them.

### Status distinctions

- **Active:** consumes capacity and provides benefits.
- **Deactivated:** consumes no capacity and provides no job benefits; progression is preserved.
- **Prestiged tier:** consumes no capacity and retains its unlocked benefits.

The exact evolution requirements, prestige bonus designs, and stacking/balance rules are delegated to the architect as proposals for owner review. They are not yet owner-approved mechanics.
