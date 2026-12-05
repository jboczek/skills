---
name: implementation-definition
description: Define a repository-grounded implementation task and Excheck that a human can approve and a junior engineer or agent can execute. Capture outcomes, scope, prerequisites, and verification through the agreed delivery endpoint.
---

# Implementation definition

Write a self-contained task using senior engineering judgment. The implementer should be able to start from it, find the relevant code, and complete the agreed work without reconstructing the discussion or deciding product behavior. Investigate and draft. Use the requested or established destination when asked to save or revise the task.

## Define the work and its readiness

- Read the request, latest agreements, repository instructions, relevant implementations, direct consumers, and tests. Identify what changes together and what existing behavior needs regression coverage. Keep agreed requirements, verified facts, proposals, and unknowns distinguishable.
- Explain the current and intended behavior, scope, affected entry points, and constraints. Use a concrete scenario or decision table when outcomes differ by context. Put observable acceptance conditions beside the behavior. For non-coding work, define the question, deliverable, and evaluation criteria.
- Include the agreed technical constraints and entry points needed for handoff. Use `implementation-design` when available and a material architectural choice, cross-system contract, or risky refactor needs investigation. Link its recommendation when useful. Add implementation detail where it prevents a likely error and leave routine choices to the implementer.
- Ask the user directly about material unresolved choices that are ready to decide. Show the concrete scenario, options and their consequences, a recommendation when justified, and what the answer blocks. If missing evidence could change a contract, data model, or task boundary, define the check first and put dependent work behind it. Present independent work as ready only when its own prerequisites are known. Split tasks when the parts have independently reviewable outcomes and understood boundaries.
- Keep the task proportional. Include a brief outcome, expected behavior and scope, relevant design or evidence, unresolved prerequisites, and Excheck. For a Polish task, retain exact identifiers and English Excheck stage names. Write in Polish by default unless the user requests another language.

## Excheck

Use the exact heading **Excheck** and unchecked Markdown checkboxes. Label stages `A`, `B`, `C`, … in delivery order, with one optional level of subitems (`B1`, `B2`). Preserve agreed IDs where possible. Each stage or its subitems must give an action, target, and observable completion condition. Show significant dependencies.

- **Prep** captures prerequisites that affect readiness. For a feasibility check, state the evidence and the effect of each outcome on dependent work.
- **Work** can repeat for independently verifiable outcomes. Give substantial behavior-preserving refactors their own stage before dependent feature work, with explicit regression coverage. Where test-first is useful, use `RED` and `GREEN` as subitems with observable failure and pass conditions.
- **Docs** identifies the destination and what must be updated when documentation is in scope.
- **Verify** is a single stage before delivery. For executable changes, identify functional and regression checks and require evidence tied to the checked revision. Include independent code review where applicable, using `verify` if available and suitable. For non-coding work, check the evidence, reasoning, or deliverable. Leave unavailable required checks open.
- **Deliver** ends at the agreed handoff, PR, or release. Mark a required human action `[Human]` and state what it completes or blocks. Include only the stages that apply. Keep approval of the task itself outside Excheck.

Before handing off, check that every material outcome has a way to verify it, the implementer can locate the relevant entry points, and each blocked part has a named decision or missing piece of evidence.
