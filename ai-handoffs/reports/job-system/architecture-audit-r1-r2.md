> **Historical report notice (2026-12-19):** This audit documents the earlier discovery stage and is retained for traceability. Several findings and assumptions have since been superseded by the current Job System Overview and later owner decisions.

# Job System Architecture Audit

**Task:** Job-system architecture discovery (Phase A audit, Phase B/C inputs)
**Branch:** `docs/job-system-architecture-discovery`
**Role:** Systems Architect
**Status:** Analysis only. No gameplay or engine code was created. Owner decisions are pending.

> **Revision note (Revision 2):** The owner has since confirmed capacity, deactivation, and affinity rules in `docs/decisions/JOB_CAPACITY_MODEL.md`. Findings G1, G3 (capacity/active-job portion), and G5 are superseded by those decisions. See `ai-handoffs/reports/job-system-proposal-revision.md`. The remaining gaps still apply. This audit is kept as the historical record of the Revision 1 analysis.

## 1. Sources inspected

Repository state read from `main` (HEAD `b90d234`). The `docs/ai-roles-and-architect-handoff` branch has the same tree as `main`, so no separate approved handoff exists beyond what `main` contains.

| Path | Used for |
|---|---|
| `AGENTS.md` | Authority model, labeling rules, git workflow, report format |
| `README.md` | Entry point, working rules, documentation ownership |
| `ai-handoffs/ROLE_CATALOG.md` | Architect responsibilities and decision boundaries |
| `ai-handoffs/ROLE_SYSTEMS_ARCHITECT.md` | Assignment scope, deliverables, exclusions, acceptance criteria |
| `ai-handoffs/README.md`, `tasks/README.md` | Handoff and task workflow conventions |
| `docs/JOB_SYSTEM_INITIAL_SPEC.md` | Gameplay source for this assignment |
| `docs/PROJECT_STATUS.md` | Phase status and blockers |
| `docs/ARCHITECTURE.md` | Confirmed and unconfirmed architectural constraints |
| `docs/decisions/README.md`, `docs/phases/README.md` | Decision record and phase-spec rules |

Not present in the repository: `docs/PROJECT_OVERVIEW.md` and `docs/ART_DIRECTION.md` are listed in the tree but were not reviewed for this audit. The phase specification files (`phase-01`, `phase-02`, `phase-03`) are not imported yet (`PROJECT_STATUS.md`). `src/`, `tests/`, and `assets/` contain only `.gitkeep` files.

## 2. Confirmed requirements (owner-approved direction in JOB_SYSTEM_INITIAL_SPEC)

- Eight jobs: Martial Artist, Body Cultivator, Spiritual Cultivator, Herbalist, Artificer, Alchemist, Beast Tamer, Formation Specialist (§2).
- Specialty affinity: Martial Artist benefits from manuals, Artificer from artifacts and equipment, Alchemist from pills, medicines, and consumables. The benefit applies to creations regardless of creator (§3).
- Job progression and cultivation realm progression are distinct. Characters share one realm progression (§4).
- Progression is stored per job. Developing one job does not erase another (§4).
- Only the equipped job is active. Switching away makes its level-based benefits inactive (§4).
- Switching requires a special item. Free switching is not intended (§4).
- Switching away frees capacity equal to the previous job's level. The new job resumes its stored level, or starts at 0 if never developed (§4).
- If stored level exceeds realm capacity, only the supported portion provides benefits; the excess remains stored and inactive (§4).
- Job levels give incremental effectiveness and milestone-based unlocks (§4).
- Beast resonance is a character attribute, not only a job perk (§2).
- Formation effects are semi-permanent, placed over a tile radius, and expire over time (§2).

## 3. Proposals, assumptions, and open questions (not confirmed)

**Proposals (need owner or designer confirmation):**
- Spiritual Cultivator and Body Cultivator job quests (hybrid of milestone, repeatable, and situational quests) (§5). Labeled "proposal" in the spec.
- The job-system creation-affinity pattern is a recommendation of this document, not an approved rule.

**Assumptions this audit deliberately did not make:**
- Engine, language, platform, multiplayer model, and save format. `ARCHITECTURE.md` lists all of these as unconfirmed.
- Exact capacity formula, affinity magnitudes, switching item, and progression curves.
- That Herbalist, Beast Tamer, or Formation Specialist receive the creation-affinity mechanic. The spec says this requires a design proposal and owner approval (§3).
- That the Phase 1 character attribute model is final. Phase 1 is not imported.

**Out of scope and not used:** Old RToC / Phase 1 / Phase 2 material was not used as authority. `PROJECT_STATUS.md` mentions Phase 1 and Phase 2 specs that still need import. This audit does not depend on them except where noted in section 5.

## 4. Gaps and contradictions

**G1. [SUPERSEDED by JCM] Capacity model is internally inconsistent.**
- §4 gives an example where capacity is split across three jobs at the same time: Martial Artist 10, Spiritual Cultivator 5, Body Cultivator 5, total 20.
- The same section says only one job is equipped and switching away releases capacity equal to the previous job's level.
- These can only both hold if inactive jobs still hold allocated capacity, which conflicts with "inactive job benefits are suppressed," or if the example is illustrative and not a real allocation. The spec says the example is illustrative only.
- Effect: the data model cannot be finalized until the owner chooses a capacity accounting model (see Phase B item 4 of the proposal).

**G2. Effective level when stored exceeds capacity is undefined.** The spec says "only the portion supported by capacity provides benefits" but does not say whether incremental effects scale to the cap, whether milestones above the cap are suppressed or deferred, or how the cap interacts with "portion." (Open Question 3.)

**G3. Affinity timing and scope are undefined.** The spec says affinity should not be assumed to apply only while crafting, and that inactive job benefits are suppressed. It does not say whether affinity is an active-job benefit. It also does not say whether it applies on possession, equip, use, or consumption. (Open Question 11.)

**G4. Affinity categories are not defined.** "Artifacts and equipment" and "pills, medicines, and consumables" are category labels, not an item taxonomy. Whether equipment is a subset of artifacts, and which consumables qualify, is unresolved.

**G5. Switching item is undefined.** Its name, acquisition, consumption, cost, and restrictions are open (Open Question 6). Architecture only needs a generic "consumable switch token" contract.

**G6. Progress storage is unspecified.** The spec describes stored job levels and qualifying creations, but not the progress counter that would fill a level. Whether levels are XP-based, count-based, or quality-weighted is open (Open Questions 7 and 8). This affects what must be persisted.

**G7. Inactive job progression and inactive milestones are undefined.** Open Questions 4 and 5.

**G8. Herbalist, Beast Tamer, and Formation Specialist progression is undefined** (Open Question 10). Herbalist's qi consumption benefit depends on the qi ecosystem, which is not specified.

**G9. Realm table is not defined.** The spec mentions "Qi Condensation" and an illustrative capacity of 20. No realm list or capacity table exists in the repository.

**G10. Character attribute model is not available.** Beast resonance is described as an attribute, but where attributes are defined is not confirmed. `PROJECT_STATUS.md` says Phase 1 is not imported. Phase 1 summary items (Talent, spiritual roots, Physique, Tribe, Earth bloodline, six attributes) are noted in `PROJECT_STATUS.md` but not verified against a specification.

**G11. Engine and language are unconfirmed.** This blocks source scaffolding, not architecture. The proposal is written to be engine-agnostic. (`PROJECT_STATUS.md` blocker 1.)

**G12. Stale documentation risk.** `README.md` and `PROJECT_STATUS.md` refer to phase specifications that have not been imported. Per `AGENTS.md` §2, they are not authoritative for the job system. No conflicts with the job spec were found in those files.

**G13. Repository-process note.** `ROLE_SYSTEMS_ARCHITECT.md` asks for the proposal at `docs/JOB_SYSTEM_ARCHITECTURE_PROPOSAL.md`. `AGENTS.md` §8 says unapproved recommendations belong under `ai-handoffs/proposals/`. This task follows the brief's explicit path, since it is a named deliverable. The project manager should confirm this placement.

## 5. Dependencies and risks

- **Risk:** Building persistence before the capacity model is decided could force a save migration. Mitigation: store raw inputs only, as described in the proposal.
- **Risk:** Hard-coding affinity to crafted items would break the confirmed "regardless of creator" rule. Mitigation: affinity reads category tags only.
- **Risk:** Coupling job progression to crafting or combat code would make the three creation jobs hard to change independently. Mitigation: progress events through a sink.
- **Dependency:** Item taxonomy and inventory contracts (for G4 and G5).
- **Dependency:** Realm table from the cultivation system (G9).
- **Dependency:** Phase 1 attribute model (G10) for beast resonance.

## 6. Open questions and owner decisions

See the proposal, section 10, for the prioritized list and designer/technical split.

## 7. Completion report (AGENTS.md §7)

- **Task and branch:** Job-system architecture discovery, `docs/job-system-architecture-discovery`.
- **Summary:** Audited the job spec and governing docs. Wrote a proposal with capacity alternatives and an owner decision list. No implementation.
- **Files added:** `docs/JOB_SYSTEM_ARCHITECTURE_PROPOSAL.md`, `ai-handoffs/reports/job-system-architecture-audit.md`.
- **Files changed or removed:** None.
- **Requirements addressed:** Brief Phase A (audit) and Phase B/C (proposal and alternatives). Deliverables 1 and 2 of the brief.
- **Evidence and verification:** Repository files were read directly with `git clone` and `cat` from `main`. No tests were run because no code exists. No claims are made about engine behavior.
- **Decisions or assumptions made:** None approved. Provisional designs are labeled.
- **Deviations from the brief:** Proposal placed under `docs/` as the brief specifies (see G13). Mermaid diagram included in the proposal.
- **Risks and unresolved questions:** Section 4 gaps G1 through G13.
- **Decisions needed from the project owner:** Proposal section 10, items O1 through O4 first.
- **Pull request:** Not opened. Repository write access is not available to this assistant. The owner or project manager will push the branch and open the PR. Do not merge without owner authorization.
