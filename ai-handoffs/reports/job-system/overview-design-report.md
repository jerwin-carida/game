# Overview Design Report (Revision 2): Job System

**Assignment:** Revision 2, Job System Overview, from the project manager's review.
**Deliverable:** `ai-handoffs/proposals/job-system/JOB_SYSTEM_OVERVIEW_PROPOSAL.md` (Revision 2).
**Role:** Systems Architect.
**Status:** Architect proposal. Not owner-approved. Not committed or pushed; the architect has no repository write access.

## 1. Coverage of the revision brief

| Brief item | Where addressed |
|---|---|
| Re-evaluate capacity model; compare reserved and level-based | Proposal §4.2 (criteria table) |
| Recommend one model; handle the 20 and 40 examples | §4.3 recommendation; §4.4 worked examples |
| Preserve progression after realm advance, subject to tier maximums | §4.7 |
| Explain status of acquisition-order rule | §4.6 (table: preserved, replaced, tie-break) |
| Compare prestige/deactivation Options A and B | §5.2 (criteria table) |
| Recommend one option, labelled as architect proposal | §5.3 (Option A) |
| Sequential design; shared dependencies; contracts first | §12 (contracts SC-1 to SC-7; dependency table; Stage 3 order) |
| Classify decisions; investigate before asking | §14 register; §15 open questions (6 items, down from many) |
| Preserve confirmed decisions; explain any conflict | §4.1 list; §14 "touches owner-confirmed rule" column |
| Contradictions in project documents | §16 (C1 to C7) |

## 2. Decision register summary

Full rationale and alternatives are in proposal §14. Counts: 19 decisions in total. Architect-proposed: 9. Architect-implemented: 9. Owner-confirmed: 1.

| Class | IDs |
|---|---|
| Architect-proposed | D01, D03, D04, D08, D09, D12, D13, D14, D17 |
| Architect-implemented | D02, D05, D06, D07, D10, D11, D15, D16, D18 |
| Owner-confirmed | D19 |

The following touch an owner-confirmed rule and need owner approval: **D01** (replaces the reservation mechanism in DCR §3 and changes DCR §7 guidance), **D08** (prestige under deactivation; DCR §9 text), and **D07** (evolution releases capacity; confirm the balance intent). The following fill owner-open items and need acceptance or rejection: **D03** (reactivation), **D04** (realm-growth distribution), and **D09** (progress while deactivated).

## 3. What changed from Revision 1

- **Capacity model.** Reserved allocation (Revision 1 AD-03) replaced by level-based consumption (D01). Revision 1's expansion rule (AD-04) and the stored allocation field (§13) withdrawn.
- **Acquisition order.** Reservation retired. The consumption mechanics preserve DCR §3's intent that earlier jobs are not reduced and later jobs are limited by remaining capacity. Acquisition sequence survives only as a deterministic tie-break.
- **Reactivation.** Changed from re-entering an acquisition queue to all-or-nothing reactivation at stored level (D03).
- **Prestige under deactivation.** Revision 1 recommended suppression (AD-12). It is retained, now with a stronger basis: DCR §9's own sentence says deactivation suppresses prestige benefits.
- **Vocabulary.** "Allocation," "reserved capacity," and "accessible level" as a separate concept are retired. Consumed capacity is the sum of current levels.
- **Shared contracts.** Added SC-1 to SC-7 and a dependency table (PM brief §3).
- **Open questions.** Reduced from a long list to six items (OQ1 to OQ6). Items the architect can decide are decided.

## 4. What was retained

- Ecosystem model and ownership table (central framework vs. job modules vs. adjacent systems).
- Tier records, one current tier per line, and the separation of activity status from tier status.
- Affinity by tags, never creator (owner-confirmed), and the state-aware affinity rule.
- Prestige benefit kinds and category caps (D12), tier-count guide (D13), and the shared modifier channel (D14).
- Dependencies through items and events, with no job-to-job calls (D15).
- Stage order: overview, central system, Martial Artist, remaining jobs one at a time, integration.
- Persistence rules: append-only benefit identifiers and load-time validation.

## 5. Decisions made independently by the architect

These were decided without owner input because the owner text left them to the architect (DCR §9, OVR §4.3, OVR §8):

- Level-based consumption (D01), with explicit owner-approval marking.
- Progression claims free capacity; no distribution policy (D04).
- Acquisition at level 1, consuming 1 (D02).
- Reactivation rule (D03), deactivated jobs do not progress (D09).
- Progress holds at cap; no banking (D06).
- Evolution releases the completed tier's levels; new tier starts at 1 (D07).
- Affinity follows tier state; prestige affinity has fixed magnitude (D10).
- Final-tier completion leaves a completed line with zero consumption (D11).
- Realm regression flagged, not designed (D16).

## 6. Remaining unresolved questions

- **OQ1** Switch item identity, cost, eligibility, and restrictions. Owner.
- **OQ2** Progression sources per job. Stage 3, per job.
- **OQ3** Affinity timing (possession, equipped, or use) per tag family. Stage 3, starting with Martial Artist.
- **OQ4** Balance values: tier maxima, thresholds, category caps, affinity magnitudes. Designer and playtest.
- **OQ5** Whether freeing capacity on evolution is the intended balance. Owner or playtest.
- **OQ6** Character attribute model, needed before the modifier channel (SC-4) is final. Owner.

## 7. Requires owner approval

1. D01: level-based consumption, which changes DCR §3 mechanics and DCR §7 guidance.
2. D08: Option A, deactivation suppresses prestige benefits, and correction of the overview's framing.
3. D03: reactivation rule.
4. D04: no distribution policy for realm growth.
5. D09: progress while deactivated does not accrue.
6. D07 and OQ5: evolution frees capacity.
7. Whether the DCR §4 or DCR §9 job-to-capacity mapping is the reference for tests (C4).

## 8. Contradictions discovered in project documents

- **C1:** DCR §3 and §7 (reservation, "allocation/access limit") vs. DCR §9 and OVR §4.1 ("every active level consumes"). OVR §4.1 uses both in consecutive bullets.
- **C2:** DCR §9 says deactivation suppresses prestige benefits. OVR §4.2 states the two rules separately without covering the combined case, and OVR §8 does not list it. The Revision 1 proposal and the PM brief both treated it as unresolved. The word "permanently" in OVR §4.2 needs reading as "never lost."
- **C3:** OVR §4.2 prestiged-tier table is silent on what happens when the line is deactivated.
- **C4:** DCR §4 uses Martial 5, Spiritual 10, Body 5. DCR §9 and OVR §4.1 use Martial 10, Herbalist 5, Artificer 5. Not contradictory, but the reference mapping should be confirmed.
- **C5:** The Stage 1 proposal and report were committed to `ai-handoffs/reports/` root, not their target paths. Needs PM relocation.
- **C6:** Archived specification and R2 proposal describe the single-active model. Historical only.
- **C7:** Two `.patch` files sit in `ai-handoffs/reports/`. PM to decide whether to remove them.

Coverage of OVR §8 open items: "realm distribution" and "reactivation" are answered (D03, D04); "deactivated progression" is answered (D09); "multiple tiers while deactivated" is answered (§6.1); "active level, allocation, and maximum interaction" is answered by the level-based model (§4); "prestige stacking" and "passive/unlock nature" are answered (D12); "affinity vs. states" is answered (D10); "adjacent-system integration" is answered (§11, D15).

## 9. Verification performed

- Fresh clone of the repository at `main` (HEAD `d6f50dc`). Read DCR in full. Read OVR §4.2 and §8 directly and checked OVR §4.1 and §4.3 by targeted search. Did not re-read the full OVR or the Stage 1 files at their committed locations in this revision.
- Checked the owner's 20 example: 10 + 5 + 5 = 20, free 0.
- Checked the owner's 40 example: 10 + 10 + 10 = 30, free 10.
- Checked deactivation, acquisition, and reactivation: free 10 after deactivating a level-10 job; acquisition at level 1 leaves 9; reactivation needing 10 is rejected.
- Checked evolution: a completed level-10 tier releases 10; a new level-1 tier consumes 1; net free change +9.
- Searched the revised proposal for residual "reserved" and "allocation" wording. Every remaining match is a comparison, a withdrawal note, or a citation of historical text.
- Searched for "single active," "equipped job," and "switching away." Matches appear only in the retired-terms list and the historical-document note.
- No tests run; there is no code. No canonical documents modified.

## 10. Pull request

Not opened. The architect has no repository write access. The owner or PM should place the proposal at its target path, relocate the Stage 1 files (C5), and open the review.
