# AI Contributor Instructions

These instructions apply to every AI agent and human contributor working in this repository.

## 1. Project authority

- The project owner is the final authority on game direction, scope, mechanics, priorities, and approvals.
- The project manager coordinates work, maintains requirement consistency, tracks decisions, reviews deliverables, and escalates conflicts.
- Specialist agents are responsible for their assigned disciplines. They may challenge assumptions and propose alternatives, but cannot silently turn proposals into approved requirements.
- Read `ai-handoffs/ROLE_CATALOG.md` to understand the role boundaries. Read the role-specific brief assigned to you before beginning work.
- When a statement's status could be confused, label it **Confirmed**, **Proposal**, **Assumption**, **Open Question**, or **Out of Scope**.

## 2. Current project direction

The project is a cultivation-themed RPG, primarily inspired by the everyday-life, farming, gathering, and relationship aspects of Stardew Valley, with a Pokémon-inspired battle system. The game focuses on character growth and acquiring power through cultivation, resources, equipment, techniques, and related systems.

The design is being clarified. Do not assume old phase documents or earlier game specifications are current requirements. In particular:

- Do not import, implement, or treat earlier RToC / Phase 1 / Phase 2 documents as authoritative unless the project owner explicitly approves them for this repository.
- Existing concepts from other games may be used as inspiration, not copied as requirements.
- The currently discussed job-specialization model is a design direction whose details still need formal specification. Consult the project manager's latest approved handoff before relying on it.

## 3. Before changing anything

1. Read this file and the root `README.md`.
2. Read the role catalog and your assigned role brief.
3. Read the task brief and all references it explicitly identifies.
4. Inspect the relevant existing documentation and implementation before proposing changes.
5. Identify dependencies, affected systems, assumptions, and acceptance criteria.

If a required specification is absent, contradictory, or ambiguous, report the issue rather than implementing a guess.

## 4. Scope discipline

- Work only within the assigned role and task scope.
- Do not add features, dependencies, abstractions, or systems merely because they might be useful later.
- Avoid broad rewrites and unrelated cleanup.
- Preserve established naming, data formats, and compatibility unless the task explicitly changes them.
- Do not overwrite another contributor's work.
- Do not implement gameplay mechanics while performing a design or architecture-only assignment.
- Separate required design decisions from optional recommendations.

## 5. Evidence and reasoning

- Distinguish facts found in repository files from assumptions and recommendations.
- Cite repository paths and relevant sections when explaining conclusions.
- Explain trade-offs, risks, dependencies, and rejected alternatives for significant recommendations.
- Do not fabricate tests, tool access, file contents, engine constraints, or implementation status.
- If information is unavailable, state what is missing and why it matters.

## 6. Git workflow

- Use a focused branch named `task/<short-description>`, `docs/<short-description>`, or another task-specific name.
- Do not commit directly to the default branch.
- Keep commits coherent and messages descriptive.
- Open a pull request for review when repository write access is available.
- Do not merge your own pull request unless explicitly authorized.
- Do not force-push or rewrite shared history.

## 7. Completion report

For each completed task, add a Markdown report under `ai-handoffs/reports/` containing:

- Task and branch
- Summary of work
- Files added, changed, or removed
- Requirements addressed
- Evidence and verification actually performed
- Decisions or assumptions made
- Deviations from the brief
- Risks, limitations, and unresolved questions
- Decisions needed from the project owner

For an analysis-only task, a report or proposal is the deliverable; do not create code just to appear productive.

## 8. Proposals and changes to approved decisions

Place unapproved recommendations under `ai-handoffs/proposals/`. Do not present them as established project rules.

A proposed change to an approved requirement must include:
- The current rule and its source
- The proposed replacement
- The reason and expected player/technical impact
- Alternatives considered
- Dependencies, compatibility, and migration implications
- Evidence or tests that would validate the proposal

Wait for project-owner approval before treating the proposal as authoritative.

## 9. Communication

Be concise, specific, and evidence-based. Surface blockers early. Ask only questions that materially affect the task. Do not hide uncertainty or claim work is complete without evidence.
