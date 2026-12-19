# Revision 2 Summary: Job System Overview

**Proposal:** `ai-handoffs/proposals/job-system/JOB_SYSTEM_OVERVIEW_PROPOSAL.md`
**Report:** `ai-handoffs/reports/job-system/overview-design-report.md`
**Status:** Proposal only. Owner approval required before any item becomes project rule.

## What changed
- Capacity moved from reserved allocation to **level-based consumption**. Each active job consumes capacity equal to its level. This is the literal reading of the owner's "every active job level consumes shared job capacity." It removes the hoarding exploit and the realm-growth distribution problem.
- **Acquisition order** no longer reserves capacity. Its intent (earlier jobs not reduced, later jobs limited by what remains) holds automatically. It now serves only as a tie-break for simultaneous claims.
- **Reactivation** requires free capacity at least equal to the stored level, all-or-nothing.
- **Prestige under deactivation:** Option A. Deactivation suppresses all benefits, including prestige, which is paused and never lost. This matches DCR §9's own sentence.
- **Vocabulary** simplified; "allocation" and "reserved capacity" retired.
- **Shared contracts** (SC-1 to SC-7) and a dependency table added, so jobs are designed one at a time against common interfaces.
- **Open questions** reduced to six.

## What was retained
Ecosystem model, tier records, activity-versus-tier status separation, tag-based affinity, prestige kinds and category caps, the modifier channel, item- and event-mediated dependencies, the stage order, and persistence rules.

## Independent architect decisions
Level-based consumption; level-1 acquisition; progression-based claims with no distribution policy; reactivation rule; no progress while deactivated; progress holds at cap; evolution releases levels; affinity follows tier state; terminal-tier end state; realm regression flagged.

## Unresolved
Switch item rules; progression sources per job; affinity timing per tag family; balance values; whether evolution's capacity release is intended; the character attribute model.

## Requires owner approval
1. Level-based consumption (changes DCR §3 mechanics and DCR §7 guidance).
2. Prestige under deactivation: Option A, and correction of the overview's framing.
3. Reactivation rule.
4. No distribution policy for realm growth.
5. No progress while deactivated.
6. Evolution releasing capacity (balance intent).
7. Which job-to-capacity example is the test reference.

## Contradictions in project documents
- Reservation language in DCR §3 and §7 vs. "every level consumes" in DCR §9 and OVR §4.1.
- DCR §9 states deactivation suppresses prestige; OVR §4.2 and the Revision 1 framing treated it as open.
- OVR §4.2 "permanently retains" needs reading as "never lost."
- Two job-to-capacity example mappings (DCR §4 vs. DCR §9).
- Stage 1 files committed to the wrong paths under `ai-handoffs/reports/`.
- Historical single-active documents, and two stray `.patch` files in reports.

## Canonical documents
Not modified. Proposed changes appear in the proposal only.
