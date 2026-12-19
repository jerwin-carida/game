# Overview Design Report: Job System (Stage 1)

**Assignment:** `ai-handoffs/incoming/job-system/DESIGN_JOB_SYSTEM_OVERVIEW.md`
**Deliverable path:** `ai-handoffs/proposals/job-system/JOB_SYSTEM_OVERVIEW_PROPOSAL.md`
**Report path:** `ai-handoffs/reports/job-system/overview-design-report.md`
**Role:** Systems Architect (lead), Game Design (supporting perspective)
**Status:** Delivered as Markdown in the conversation. Not committed, pushed, or opened as a PR. The architect has no repository write access. The project owner or PM should publish the accepted files.

## 1. Files delivered

| File | Target path | Status |
|---|---|---|
| `JOB_SYSTEM_OVERVIEW_PROPOSAL.md` | `ai-handoffs/proposals/job-system/` | New; Architect Proposal, not canonical |
| `overview-design-report.md` | `ai-handoffs/reports/job-system/` | New (this file) |

No other repository files were changed. No owner-confirmed documents were edited.

## 2. Summary

The proposal establishes a stage-1 ecosystem model for the Job System. It separates the central framework, individual job modules, and adjacent systems. It defines a vocabulary that later job proposals must use. It defines per-tier records, separates the three owner states (Active, Deactivated, Prestiged) into two orthogonal fields, and recommends a staged plan of central framework followed by one job at a time.

The most important architectural finding is an interpretive tension in the owner's capacity text. The owner says both that capacity is "allocated" on acquisition and that "every active level consumes capacity." The proposal recommends reading this as reserved allocation (AD-03). This needs owner confirmation before Stage 2.

## 3. Architect decisions and rationale

Each decision below is labelled Architect Proposal or Architect Recommendation. Full detail is in the proposal's §14 decision register.

- **AD-03 (reserved allocation).** Chosen because it is the only reading consistent with the owner's "total allocated cannot exceed realm capacity" and its acquisition table. Alternative rejected: level-based consumption, which permits ceilings larger than free capacity. Impact: makes acquisition a visible commitment. Risk: medium. Needs OD-1.
- **AD-04 (progression-gated expansion).** Realm advance raises the free pool; allocations grow only when a line's own progression needs them. Reproduces the owner's 20→40 example exactly (10/10/10, 30 of 40 used). Alternatives rejected: automatic sequential fill (resembles redistribution the owner ruled out) and proportional split (unapproved formula). Risk: first-progressed-wins may feel arbitrary; mitigated by visible free capacity.
- **AD-06 (reactivation at back of queue).** Chosen because it reuses the confirmed allocation rule and never reduces a later line to restore an earlier one. Alternatives rejected: restoring the old allocation (contradicts release), keeping the old sequence number (would reduce later lines), reactivating at min(level, free) (leaves lines stranded). Needs OD-3.
- **AD-09 (no progress while deactivated).** Prevents a hidden queue of levels that would be claimed on reactivation. Alternative (accumulate without levels) kept as owner option OD-5.
- **AD-11 (capacity-neutral evolution, sequence kept).** Evolution should not penalize advancement. Alternative rejected: resetting the sequence, which pushes an evolved job behind later lines.
- **AD-12 (deactivation suppresses prestiged benefits).** Chosen for one simple rule. Alternative: prestige survives deactivation; kept as OD-2 because the owner text is ambiguous. Balance risk: deactivation becomes costlier for veterans.
- **AD-13 (progress holds at cap).** No overflow bank and no loss. Rejected: unlimited accrual (hidden stockpile) and discard (punishes blocked progress).
- **AD-14 (state-aware affinity, scaled by accessible level).** Keeps affinity inside the capacity system. Alternative rejected: permanent item property, which would bypass the deactivation rule.
- **AD-15 (two prestige benefit kinds with category caps).** Bounds runaway scaling. Alternatives rejected: additive, replacement (contradicts "retains"), multiplicative.
- **AD-17 (single modifier channel).** Prevents double counting across jobs, attributes, and equipment. Alternative (per-job stacking) rejected as duplicating central rules. Depends on an attribute model not confirmed in the repository.
- **AD-18 (no direct job-to-job calls).** Cross-job value passes through items and events; dependency cycles forbidden. Alternative (direct calls) rejected for coupling.

Also recorded: AD-01, AD-02, AD-05, AD-07, AD-08, AD-10, AD-16, AD-19. Full rationale in the proposal.

## 4. Assumptions

- **A1:** "Every active level consumes capacity" is read as reserved allocation (AD-03). Needs OD-1.
- **A2:** Affinity follows tier benefit state (AD-14). The owner did not say this.
- **A3:** A line's allocation is the same quantity as its accessible ceiling. Derived from the owner's accessible-levels column.

## 5. Contradictions and gaps

1. **Prestige under deactivation.** The overview says prestiged tiers retain benefits; it and the decision record also say deactivation suppresses benefits. Recommendation AD-12, owner decision OD-2 (blocking for prestige design).
2. **Evolution capacity.** The owner says prestiged tiers consume no capacity but does not say where the new tier's capacity comes from. Resolved by AD-11; owner should confirm.
3. **Terminal tier.** Undefined. AD-05 and OD-7.
4. **Progress at cap.** Undefined. AD-13 and OD-6.
5. **Historical documents.** The archived initial spec and the R2 proposal still describe a single equipped job and level-based release. Marked historical; not used as authority.
6. **Repository artifact.** `ai-handoffs/reports/` contains two `.patch` files that were exported from earlier revisions and are not reports. The PM should decide whether to keep or remove them. Not touched.

## 6. Decisions needed from the owner

**Blocking for Stage 2:** OD-1 (reserved allocation), OD-2 (prestige under deactivation), OD-3 (reactivation procedure and item), OD-4 (expansion policy), OD-5 (progress while deactivated).

**Needed before Stage 3 jobs:** OD-6 (progress at cap), OD-7 (terminal tier), OD-8 (switch item rules), affinity timing, affinity scaling, tag taxonomy, attribute model, and capacity regression.

## 7. Stage plan (summary)

- **Stage 2 (next, after authorization):** central framework: registry, line and tier records, capacity ledger and expansion rule, status transitions, progress sink, modifier channel contract, persistence, tests. Requires OD-1 through OD-5 first.
- **Stage 3 (one at a time):** Martial Artist, Artificer, Alchemist, Herbalist, Body Cultivator, Spiritual Cultivator, Beast Tamer, Formation Specialist. Order is by how many adjacent contracts are already defined, not by importance. Body and Spiritual Cultivator should be designed together against one combat contract.
- **Stage 4:** integration review covering value per capacity unit, economic loops, dependency cycles, prestige category caps, and module conformance.

## 8. Verification performed

- Fresh clone of `jerwin-carida/game` at `main` (HEAD `d55a9af`). Read the assignment, `AGENTS.md`, `ROLE_CATALOG.md` (job-relevant sections), `ROLE_SYSTEMS_ARCHITECT.md`, `docs/systems/job-system/README.md`, `JOB_SYSTEM_OVERVIEW.md`, `decisions/JOB_CAPACITY_MODEL.md` (including §9), the R2 proposal header and section list, and the archive spec header.
- Checked the realm-growth worked example by hand: Martial 10 + Herbalist 10 + Artificer 10 = 30 of 40; 10 unused, matching the owner text.
- Checked the evolution example by hand: T1 releases 10; free becomes 10; T2 takes min(T2 max, 10) = 10.
- Checked the expansion example step by step: free capacity 20 falls to 15 after Herbalist's five increments (5 → 10) and to 10 after Artificer's five increments (5 → 10). Sum 30 of 40, 10 unused, matching the owner text.
- Checked the evolution example: T1 releases 10, so free rises from 0 to 10; T2 takes min(T2 max, 10) = 10.
- Searched the proposal for stale wording ("equipped", "switching away", "single active"). Every match is a citation of historical text, a superseded term listed as such, or the affinity timing option "equipped". None presents single-active as current.
- Did not run tests; there is no code.
- Did not verify the character attribute model, because the repository has no confirmed version. Marked OQ-ATT1.

## 9. Limitations

- All numerical values are owner examples or absent. No balance values are proposed.
- Architect recommendations depend on OD-1 and OD-2. If the owner chooses the alternative, §5.2 and §6.3 need revision.
- The stage-3 order is a dependency heuristic and not a schedule.
- The repository was read at `main`. The PM may have newer local changes not yet pushed.

## 10. Pull request

Not opened. The architect has no repository write access and has not committed or pushed anything for this assignment. The project owner or PM should copy the two files to the target paths, review, and publish.
