> **Historical report notice (2026-12-19):** This report records the architect's Revision 2 delivery. Its open questions and paths are historical; consult the current Job System Overview and current staged task for active instructions.

# Revision Report: Job-System Architecture Proposal (Revision 2)

**Assignment:** `ai-handoffs/incoming/REVISE_JOB_SYSTEM.md`
**Branch:** `docs/revise-job-system-proposal`
**Role:** Systems Architect
**Status:** Submitted for project-manager and owner review. Not approved or canonical.

## 1. Files changed

| File | Change |
|---|---|
| `docs/JOB_SYSTEM_ARCHITECTURE_PROPOSAL.md` | Revised in place (Revision 2) |
| `ai-handoffs/reports/job-system-architecture-audit.md` | Added a revision note; marked G1 superseded. No other edits. |
| `ai-handoffs/reports/job-system-proposal-revision.md` | New (this report) |

Commit history on the branch: a baseline commit restores the Revision 1 files (applied from the earlier patch), then the revision commit. The diff against the baseline shows exactly what changed.

Not modified: `docs/decisions/JOB_CAPACITY_MODEL.md`, `docs/JOB_SYSTEM_INITIAL_SPEC.md`, `AGENTS.md`, any code, or any unrelated system.

## 2. Summary of corrections

1. Removed the single-active-job assumption and the single-active state machine (C1).
2. Replaced the four competing capacity models (A–D) with the owner's shared-pool, sequential, stored-allocation model (C2–C4).
3. Modeled `allocatedCapacity` as a stored field, with the reason for storing rather than recomputing (§4.4).
4. Made accessible levels depend on each job's allocation, and perks above it unavailable (C5).
5. Modeled the switch item as deactivation that releases allocated capacity (C6).
6. Specified that deactivation preserves stored level, acquisition sequence, and milestones, and makes job-specific perks inaccessible (C7).
7. Kept affinity keyed on category/type tags, never creator (C8).
8. Replaced the Revision 1 examples with worked examples A (acquisition, 5/10/5), B (deactivation and acquisition), and C (stored level above allocation).
9. Listed unresolved mechanics as explicit open questions with options, without choosing among them.

## 3. Decisions implemented from the owner document

- Multiple concurrent jobs (JCM §1).
- Shared realm capacity, 20 for Qi Condensation (JCM §2).
- Sequential allocation in acquisition order: `min(maxLevel, remaining)` (JCM §3).
- No automatic reduction of earlier allocations (JCM §3, §7).
- Perks above allocation unavailable (JCM §3).
- Deactivation releases allocated capacity (JCM §4).
- Deactivation preserves stored progression; job perks inaccessible while deactivated (JCM §5).
- Affinity by item category/type tags, not creator (JCM §6).
- Stored progression separate from active status; no single-active restriction (JCM §7).

## 4. Assumptions made

- **A-AFF-1:** Affinity is available only from active jobs. Derived from C7; not stated explicitly by the owner. Needs confirmation.
- **A-AFF-2:** Affinity magnitude is limited by accessible level. Not confirmed.
- **A-CAP-1:** The three non-creation jobs consume capacity like other jobs. Inferred from "all jobs" in JCM; needs confirmation.
- **A-CAP-2:** Worked-example job maxima and job-to-position order are illustrative. Not owner-confirmed.
- **Rejection of zero-allocation acquisition** is a Proposal, not an owner rule (§5.2).
- **Load validation behavior** (flag, don't auto-correct) is a Proposal (§12.3).

## 5. Unresolved questions (not decided here)

- **Q-R1:** Reactivation procedure and capacity calculation (options R1, R2, R3).
- **Q-P1:** Whether active jobs gain stored levels beyond allocation.
- **Q-P2:** Whether deactivated jobs can gain progression.
- **Q-C1:** Whether realm-capacity increases expand existing allocations, and how.
- **Q-C2:** Behavior if realm capacity falls below current allocations. Not discussed by owner.
- **Q-I1–Q-I4:** Switch item identity, cost, consumption, restrictions, and whether it is needed for reactivation or acquisition.
- **Q-A1:** Whether acquisition requires an item or cost.
- **Q-P3:** Milestone usability while inactive.
- **Q-AFF1–Q-AFF4:** Affinity timing, taxonomy, eligibility of non-creation jobs, bonus values.
- **Q-O1:** Leveling rules for Herbalist, Beast Tamer, and Formation Specialist.
- **Not yet defined:** maximum levels for each job (needed for acquisition calculations).

## 6. Contradictions and deviations discovered

1. **`docs/JOB_SYSTEM_INITIAL_SPEC.md` §4 conflicts with JCM.** It still says "only the currently equipped job is active," describes "switching away," and says capacity freed equals the previous job's **level**. JCM says multiple jobs coexist and the released amount is the **allocation**. JCM governs. The spec itself was not edited: the assignment forbids changing the owner document, and the spec is an owner-approved document. **PM or owner should update it.**
2. **Level versus allocation.** JIS §4 says release equals level; JCM §4 says release equals capacity consumed (allocation). These differ when stored level exceeds allocation. This proposal follows JCM.
3. **JIS §8 open questions.** Questions 1–3 and 6 are partly answered by JCM. The PM should record the remaining parts.
4. **Brief path deviation (carried from Revision 1).** The proposal lives under `docs/` as the earlier brief specified. AGENTS.md §8 says unapproved proposals belong in `ai-handoffs/proposals/`. The PM should confirm placement. The revision did not move the file, to avoid a second competing document.
5. **Revision 1 was never on `main`.** It existed only on an unpushed local branch. This revision restores it as a baseline commit so the change is reviewable. Owner should confirm that the baseline is acceptable history.
6. **Owner-document precedence.** `REVISE_JOB_SYSTEM.md` requires the owner document to take precedence over earlier assumptions. Followed.

## 7. Verification performed

- Fresh clone of `jerwin-carida/game` on this revision; read `AGENTS.md`, the incoming assignment, `JOB_CAPACITY_MODEL.md`, `JOB_SYSTEM_INITIAL_SPEC.md`, `ROLE_SYSTEMS_ARCHITECT.md`, `ROLE_CATALOG.md`, and `PROJECT_STATUS.md`.
- Checked the revised proposal against C1–C9 in its §2 rules register.
- Checked worked example A numerically: 5 + 10 + 5 = 20; free after = 0.
- Checked worked example B numerically: 20 − 15 = 5 free after deactivating the 5-level job; the 10- and 5-level allocations are unchanged.
- Corrected a worked example during self-review (§4.4). The first draft's claim was wrong for the example it used; the corrected example was checked by hand (Job 3 would silently expand from 5 to 15 under recomputation).
- Searched the revised proposal for "single active", "equipped job", and "switch" to confirm the old single-active assumptions are removed or explicitly marked superseded.
- No code was written and no tests were run. There is no code in the repository to test.

## 8. Decisions needed from the owner

Priority order:
1. Q-R1 (reactivation). Needed before any reactivation design.
2. Q-P1 and Q-P2 (progression above allocation; progression while deactivated).
3. Q-C1 and Q-C2 (realm capacity changes).
4. Q-I1–Q-I4 (switch item rules).
5. A-AFF-1 and A-CAP-1 (quick confirmations).
6. Q-AFF1–Q-AFF3 (affinity timing and taxonomy).

Game Designer follow-ups are listed in proposal §15.2.

## 9. Pull request

Not opened. This assistant cannot push or open PRs from this chat. The branch `docs/revise-job-system-proposal` contains the commits. The owner or PM should push, open the PR, and review. Do not merge without owner authorization.
