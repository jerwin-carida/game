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
