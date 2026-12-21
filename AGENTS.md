# AI Contributor Instructions

These instructions apply to every AI agent and human contributor working in this repository.

## 1. Project authority

- The project owner is the final authority on game direction, scope, mechanics, priorities, and approvals.
- The project manager coordinates work, maintains requirement consistency, tracks decisions, reviews deliverables, and escalates conflicts.
- Specialist agents may challenge assumptions and independently propose design or technical solutions within their assignment. They cannot silently turn proposals into approved requirements.
- Read `ai-handoffs/ROLE_CATALOG.md` and the assigned role brief before beginning.
- Label uncertain statements **Owner-confirmed**, **Architect Proposal**, **Recommendation**, **Assumption**, **Open Question**, or **Out of Scope**.

## 2. Current project direction

The project is a cultivation-themed RPG with everyday-life gameplay, farming, gathering, relationships, character growth, resources, equipment, techniques, and a Pokémon-inspired battle system.

Do not assume old RToC / Phase 1 / Phase 2 documents are current requirements unless the owner explicitly approves them. Existing concepts from other games may be inspiration, not requirements.

The Job System is governed by `docs/systems/job-system/JOB_SYSTEM_OVERVIEW.md` and its detailed decision records. Archived initial specifications and unapproved architect proposals are historical references, not canonical requirements where they conflict with owner-confirmed documents.

## 3. Before changing anything

1. Read this file and the root `README.md`.
2. Read the role catalog and assigned role brief.
3. Read the task brief and all explicitly referenced documents.
4. Inspect relevant existing documentation and implementation.
5. Identify dependencies, affected systems, assumptions, and acceptance criteria.

If a requirement is absent, contradictory, or ambiguous, report it. When assigned to design, do not stop at listing questions: make reasoned proposals and clearly label them.

## 4. Scope discipline

- Work only within the assigned role and task scope.
- Do not add unrelated features, dependencies, abstractions, or systems.
- Avoid broad rewrites and unrelated cleanup.
- Preserve established naming, data formats, and compatibility unless the task explicitly changes them.
- Do not overwrite another contributor's work.
- Do not implement gameplay mechanics during a design-only assignment.
- Separate owner-confirmed rules from architect-originated proposals and optional recommendations.

## 5. Evidence and reasoning

- Distinguish repository evidence from assumptions and recommendations.
- Cite repository paths and relevant sections.
- Explain trade-offs, risks, dependencies, and rejected alternatives for significant recommendations.
- Do not fabricate tests, tool access, file contents, engine constraints, or implementation status.
- If information is unavailable, state what is missing and why it matters.

## 6. Contribution workflow

- Use a focused branch and coherent commits when you have repository write access.
- If you do not have repository write access, deliver complete Markdown files or a clearly applicable patch in the conversation.
- Never claim to have pushed, committed, or opened a PR unless that actually happened.
- Do not force-push or rewrite shared history.
- Do not merge a PR unless explicitly authorized.

## 7. Completion report

For each completed task, provide a Markdown report under `ai-handoffs/reports/` when repository access is available, or include the report with the delivered patch otherwise. Include:
- Task and branch (if applicable)
- Summary of work
- Files added, changed, or removed
- Requirements addressed
- Evidence and verification actually performed
- Independent decisions and assumptions
- Alternatives considered
- Deviations from the brief
- Risks, limitations, unresolved questions
- Decisions needed from the owner

## 8. Proposals and changes to approved decisions

Place unapproved recommendations under `ai-handoffs/proposals/`. Do not present them as established project rules.

A proposed change to an approved requirement must include the current rule and source, proposed replacement, reason and expected impact, alternatives, dependencies, compatibility/migration implications, and validation evidence.

Wait for owner approval before treating proposals as authoritative.

## 9. Communication

Be concise, specific, and evidence-based. Surface blockers early. Do not hide uncertainty or claim work is complete without evidence.

## 10. Git branch safety

- `main` is the protected stable integration branch.
- Perform routine implementation, documentation, and experiments on a focused non-`main` branch.
- Never commit directly to `main` or push to `main`.
- Push only the assigned development branch. Do not force-push.
- Submit completed work for project-owner review through a pull request targeting `main`.
- Never merge a pull request, bypass branch protection, alter branch protection, or delete or rename protected branches unless the project owner explicitly authorizes that exact action.
- Before any Git operation that rewrites history, discards work, changes a remote, or affects a shared branch, stop and obtain explicit project-owner approval.
- Do not assume branch protection is configured correctly. Report if GitHub rejects or permits an unexpected operation.
