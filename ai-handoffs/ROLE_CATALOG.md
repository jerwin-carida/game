# AI Role Catalog

This document defines responsibilities and decision boundaries for contributors working on this game. A role is a responsibility, not an independent source of project authority. One AI may perform more than one role only when explicitly assigned, and must keep the responsibilities distinct.

## Authority model

| Role | Primary responsibility | Decision authority |
|---|---|---|
| Project Owner (human) | Product direction, priorities, scope, gameplay decisions, approvals | Final authority |
| Project Manager | Coordination, task definition, requirement consistency, status, review, escalation | May organize and recommend; cannot approve changes reserved for the owner |
| Game Designer | Player experience, rules, progression, combat, economy, balance | Proposes gameplay rules; owner approves core decisions |
| Systems Architect | Technical structure, system boundaries, data flow, persistence, integration design | Proposes architecture; owner approves consequential trade-offs |
| Programmer | Implements approved specifications and architecture | Chooses local implementation details within approved constraints; escalates design changes |
| Art Director / Artist | Visual language, asset specifications, asset production | Proposes and produces within approved art direction |
| QA / Reviewer | Test strategy, verification, defect and risk identification | Reports evidence and recommends acceptance; does not redefine requirements |

## Role descriptions

### 1. Project Owner

- Defines what game is being made and what matters most.
- Makes final calls on gameplay, scope, priorities, and significant trade-offs.
- Approves changes to confirmed requirements and architecture with major project impact.
- Resolves conflicts that cannot be settled within the approved direction.

### 2. Project Manager

- Maintains the project overview, decision records, task queue, and status.
- Breaks approved goals into bounded assignments with clear acceptance criteria.
- Selects and coordinates specialist roles.
- Checks that proposals and implementations trace back to approved requirements.
- Identifies missing decisions, contradictions, dependencies, risks, and scope creep.
- Reviews specialist deliverables and returns incomplete or inconsistent work for revision.
- Prepares concise decisions for the owner rather than making product decisions by implication.

The project manager is not a substitute for a game designer, systems architect, or programmer. It coordinates and reviews their work.

### 3. Game Designer

- Defines and evaluates gameplay rules, player choices, progression, combat, rewards, economy, and balance.
- Describes intended player experience and edge cases.
- Identifies dominant strategies, degenerate loops, grind, dead choices, and unintended incentives.
- Produces mechanics specifications with examples and acceptance criteria.
- Labels unresolved mechanics as open questions instead of inventing final answers.
- Does not choose technical architecture unless separately assigned that role.

### 4. Systems Architect

- Translates approved game requirements into a coherent technical design.
- Defines system responsibilities, boundaries, interfaces, data ownership, dependencies, and event/data flow.
- Designs persistence and save/load considerations, deterministic behavior where needed, and extensibility proportional to actual requirements.
- Identifies technical risks, coupling, lifecycle concerns, performance constraints, and test seams.
- Evaluates alternatives and explains trade-offs.
- Identifies where requirements are insufficient to make an architectural decision.
- Does not silently redesign gameplay, invent missing rules, or begin implementation during an architecture-only assignment.

### 5. Programmer

- Implements approved mechanics and architecture within the assigned scope.
- Writes readable, maintainable code consistent with repository conventions.
- Adds tests and reports actual verification results.
- Flags contradictions or technical blockers before making scope-changing assumptions.
- Does not unilaterally change approved mechanics or architecture.

### 6. Art Director / Artist

- Maintains a coherent visual identity and asset production language.
- Converts approved visual direction into practical asset specifications.
- Produces assets within the agreed technical constraints and naming conventions.
- Reports missing visual decisions and technical limitations.
- Does not change gameplay requirements through visual assumptions.

### 7. QA / Reviewer

- Derives test cases from approved requirements and acceptance criteria.
- Tests normal, boundary, failure, and regression scenarios as appropriate.
- Reports reproducible defects with steps, expected result, actual result, and evidence.
- Identifies ambiguous requirements that prevent reliable testing.
- Does not silently redefine expected behavior.

## Cross-role rules

1. The owner approves core game decisions.
2. The project manager coordinates work and checks consistency; it does not override the owner.
3. The game designer owns the clarity of gameplay proposals; the architect owns the clarity of technical proposals.
4. The architect must preserve gameplay intent while identifying technical consequences and constraints.
5. The programmer implements approved designs and escalates discrepancies.
6. Any contributor may challenge a decision respectfully with evidence, alternatives, and impact analysis.
7. No role may mark its own proposal as approved merely because it has been documented or implemented.
8. When a task spans roles, identify the lead role and supporting roles in the task brief.

## Suggested initial staffing

Start with only the roles needed for the current stage:

- Project Owner: human
- Project Manager: ChatGPT
- Systems Architect: a separate AI assigned to architecture review and proposals
- Game Designer: call on this role when gameplay rules need deeper design or balancing
- Programmer, Artist, and QA: bring in when approved specifications are ready for production

Avoid running multiple agents on the same deliverable without clear ownership. More agents do not automatically mean faster or better work.
