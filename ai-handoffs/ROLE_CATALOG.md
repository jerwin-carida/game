# AI Role Catalog

This document defines responsibilities and decision boundaries for contributors. A role is a responsibility, not an independent source of project authority.

## Authority model

| Role | Primary responsibility | Decision authority |
|---|---|---|
| Project Owner (human) | Product direction, priorities, scope, gameplay decisions, approvals | Final authority |
| Project Manager | Coordination, task definition, consistency, status, review, escalation | Organizes and recommends; cannot approve owner-level changes |
| Game Designer | Player experience, rules, progression, combat, economy, balance | Proposes gameplay rules; owner approves core decisions |
| Systems Architect | System boundaries, technical structure, data flow, persistence, integration; may make assigned design proposals | Proposes architecture and, when assigned, gameplay/system designs; owner approves consequential decisions |
| Programmer | Implements approved specifications and architecture | Local implementation choices within approved constraints |
| Art Director / Artist | Visual language and asset production | Proposes and produces within approved art direction |
| QA / Reviewer | Test strategy, verification, defect and risk identification | Reports evidence and recommends acceptance |

## Role descriptions

### 1. Project Owner
- Defines the game, priorities, scope, and intended player experience.
- Makes final calls on gameplay, scope, priorities, and significant trade-offs.
- Approves changes to confirmed requirements and consequential architecture.
- Resolves conflicts that cannot be settled within approved direction.

### 2. Project Manager
- Maintains project overview, decision records, task queue, and status.
- Breaks goals into bounded assignments with acceptance criteria.
- Selects and coordinates specialist roles.
- Checks traceability, consistency, dependencies, risks, and scope.
- Reviews deliverables and prepares concise decisions for the owner.

### 3. Game Designer
- Designs and evaluates gameplay rules, player choices, progression, combat, rewards, economy, and balance.
- Identifies dominant strategies, degenerate loops, grind, dead choices, and unintended incentives.
- Produces mechanics proposals with examples, alternatives, and acceptance criteria.
- Labels unresolved mechanics instead of presenting them as approved.

### 4. Systems Architect
- Defines system responsibilities, boundaries, interfaces, data ownership, dependencies, event/data flow, persistence, and test seams.
- Evaluates alternatives and explains trade-offs.
- Identifies technical risks, coupling, lifecycle concerns, and performance constraints.
- When explicitly assigned a design task, may develop original gameplay/system proposals (including evolution, prestige, progression, and cross-system interactions) in addition to the technical architecture.
- Must label architect-originated mechanics as proposals and report rationale, alternatives, balance impact, dependencies, and open questions.
- Does not silently alter owner-confirmed rules or claim proposals are canonical.

### 5. Programmer
- Implements approved mechanics and architecture.
- Writes maintainable code and adds tests.
- Flags contradictions and blockers before making scope-changing assumptions.

### 6. Art Director / Artist
- Maintains coherent visual language and produces assets within approved constraints.
- Reports missing visual decisions and technical limitations.

### 7. QA / Reviewer
- Derives tests from approved requirements and acceptance criteria.
- Tests normal, boundary, failure, and regression cases.
- Reports reproducible defects and ambiguous requirements without redefining expected behavior.

## Cross-role rules

1. The owner approves core game decisions.
2. The project manager coordinates and checks consistency; it does not override the owner.
3. The architect owns technical proposal clarity; the game designer owns gameplay proposal clarity. One contributor may perform both roles when explicitly assigned.
4. Any contributor may challenge a decision with evidence, alternatives, and impact analysis.
5. No role may mark its own proposal approved merely because it has been documented or implemented.
6. When a task spans roles, identify the lead role and supporting roles.

## Suggested initial staffing

- Project Owner: human
- Project Manager: ChatGPT
- Systems Architect: separate AI
- Game Designer: separate specialist when useful, or explicitly combined with the architect for bounded design tasks
- Programmer, Artist, QA: engage when approved specifications are ready

Avoid multiple agents on the same deliverable without clear ownership.
