# AI Contributor Instructions

These instructions apply to every AI agent and human contributor working in this repository.

## 1. Authority and decision-making

- The project owner is the final decision-maker.
- The project manager coordinates work, checks consistency, identifies risks, and reviews deliverables.
- Contributors may recommend improvements, but recommendations are not approved requirements.
- Do not make unilateral changes to core mechanics, world-generation rules, art direction, architecture, or project scope.
- Mark statements clearly as **Fact**, **Assumption**, **Proposal**, or **Open Question** when their status could be confused.

## 2. Before changing anything

1. Read this file and the root `README.md`.
2. Read `docs/PROJECT_STATUS.md`.
3. Read the relevant phase specification and linked decision records.
4. Inspect the existing implementation before proposing or changing its structure.
5. Identify dependencies, affected systems, and acceptance criteria.

If a required specification is absent, contradictory, or ambiguous, report the issue before implementing a guess.

## 3. Scope discipline

- Implement only the assigned task.
- Do not add features, dependencies, abstractions, or systems merely because they might be useful later.
- Avoid broad rewrites and unrelated cleanup.
- Preserve established naming, data formats, and compatibility unless the task explicitly changes them.
- Do not overwrite another contributor's work.
- Keep generated files and temporary artifacts out of commits unless explicitly required.

## 4. Code quality and verification

- Follow conventions already present in the project.
- Prefer simple, readable solutions over speculative frameworks.
- Add or update tests for changed behavior where practical.
- Run relevant tests, checks, and build steps available in the environment.
- Never claim a test passed unless it was actually run.
- If the environment prevents verification, state exactly what was not verified and why.

## 5. Git workflow

- Use a focused branch named `task/<short-description>` or another task-specific name.
- Do not commit directly to the default branch.
- Keep commits coherent and messages descriptive.
- Open a pull request for review.
- Do not merge your own pull request unless explicitly authorized.
- Do not force-push or rewrite shared history.

## 6. Completion report

For each completed task, add a Markdown report under `ai-handoffs/reports/` containing:

- Task and branch
- Summary of changes
- Files added, changed, or removed
- Requirements addressed
- Tests/checks actually run and their results
- Deviations from the brief
- Known limitations and unresolved issues
- Decisions needed from the project owner

## 7. Proposals and specification changes

Place unapproved recommendations under `ai-handoffs/proposals/`. Do not present them as established project rules.

Changes to approved requirements must include:
- The existing rule
- The proposed replacement
- The reason and expected impact
- Compatibility or migration implications
- Tests or evidence supporting the change

Wait for project-owner approval before treating the proposal as authoritative.

## 8. Communication

Be concise and evidence-based. Surface blockers early. Do not hide uncertainty, fabricate implementation details, or claim access to files/tools that were not actually available.
