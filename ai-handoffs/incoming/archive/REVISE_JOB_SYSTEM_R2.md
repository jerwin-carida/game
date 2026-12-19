> **Archived task notice (2026-12-19):** Superseded by [DESIGN_JOB_SYSTEM_OVERVIEW.md](../job-system/DESIGN_JOB_SYSTEM_OVERVIEW.md). Kept for history; do not execute this task again.

# Task: Revise the Job-System Proposal

**Assigned role:** Systems Architect  
**Status:** Incoming  
**Priority:** High  
**Repository:** `jerwin-carida/game`

## Objective

Revise the existing job-system proposal so that it accurately reflects the owner's confirmed job-capacity, job-deactivation, progression-preservation, and item-affinity rules.

## Mandatory first step

Read the complete owner decision document before revising anything:

- [Job Capacity and Deactivation Rules](../../docs/decisions/JOB_CAPACITY_MODEL.md)

These are confirmed owner decisions. They override any conflicting assumptions in the earlier proposal or inferences made during previous analysis.

## Required corrections

1. Remove the assumption that only one job can be active at a time.
2. Model realm job capacity as shared across multiple simultaneously active jobs.
3. Allocate capacity sequentially in job-acquisition order.
4. Limit each newly acquired job by both its own maximum level and the remaining realm capacity.
5. Do not reduce earlier jobs' allocations automatically when a later job is acquired.
6. Make perks above a job's allocated/access limit unavailable.
7. Model the special switching item as deactivating a selected job and releasing the capacity that job consumed.
8. Preserve a deactivated job's stored progression, while making its job-specific perks inaccessible during deactivation.
9. Match creation-specialist affinity using item category/type tags, never creator identity.

## Deliverables

- Update the existing job-system proposal in place. Do not create a competing second proposal.
- Keep confirmed rules separate from assumptions and recommendations.
- Include worked examples, including the 20-capacity / 5 + 10 + 5 allocation example.
- Identify unresolved mechanics explicitly. Do not invent owner decisions.
- Provide a concise revision report in the proposal or as a separate handoff report.

## Unresolved questions to surface

At minimum, identify:
- How reactivation of a previously deactivated job works and how its capacity is allocated.
- How active jobs gain levels.
- Whether deactivated jobs can gain progression.
- How new realm capacity affects existing job allocations.
- Any remaining rules needed for the special switching item.

Do not resolve these questions without owner approval.

## Scope restrictions

- Do not implement code.
- Do not change unrelated game systems.
- Do not treat old project specifications as automatically binding if they conflict with the current project direction.
- Do not modify the owner decision document.
- Do not mark the proposal as approved or canonical; this is a revision for project-manager and owner review.

## Acceptance criteria

- Every confirmed rule above is represented accurately.
- The proposal contains no single-active-job assumption.
- Capacity allocation is sequential and illustrated correctly.
- Deactivation releases capacity without deleting stored progression.
- Unresolved questions are clearly labelled.
- The architect reports any remaining contradictions, assumptions, or deviations.

## Completion report format

When finished, report:
1. Files changed.
2. Summary of corrections.
3. Decisions implemented from the owner document.
4. Assumptions made (if any).
5. Unresolved questions.
6. Verification performed.
