---
name: prep-req
description: Draft or refine reviewable product requirements from business requests or discovery notes before technical planning.
---

# Prepare requirements

Produce requirements stakeholders can validate and engineers can use for technical planning. Make the document understandable to someone who did not follow the discussion. Leave architecture, API contracts, data schemas, and task breakdowns to technical planning.

## Understand the request

- Read the request and relevant discussion, discovery notes, product documentation, business rules, and designs. Inspect code when it helps verify current behavior or a material constraint.
- Identify who is affected, what problem exists today, what should change, and why it matters. Look for the need behind a proposed feature while preserving agreed product choices.
- Distinguish verified facts, agreed requirements, proposals, and assumptions. Include claims about benefits or metrics only when supported by evidence.

## Shape the requirement

- Describe the expected behavior from the perspective of affected users or business processes. Call out exclusions and existing behavior to preserve when they clarify scope. Include material constraints such as timing, compliance, user experience, or known limits that affect feasibility.
- When behavior depends on several roles, lifecycle states, or downstream consumers, use a concrete scenario, decision table, or user flow to expose conflicts and clarify precedence, permissions, exceptions, and state transitions.

## Clarify material decisions

Draft what the evidence supports. Ask focused questions when an answer would materially change the outcome, behavior, or scope. For a meaningful choice, label the question `Q1`, `Q2`, and so on, and offer viable options labeled `D1`, `D2`, and so on, with unique option codes across the current set of questions. Recommend an option when justified and explain its consequence. Mark affected requirements as pending until the user decides.

If several unresolved decisions depend on one another and need a dedicated discovery conversation, use the `interview` skill when available. Use the resulting notes to continue drafting. If the skill is unavailable, ask the highest-impact prerequisite question first.

## Write and deliver the requirement

Adapt this outline to the business complexity of the change.

1. **Problem and outcome** — who is affected, what happens today, and why the desired change matters.
2. **Requirements** — expected behavior and business rules as checkable outcomes, with links to relevant designs when available.
3. **Scope and constraints** — boundaries, exclusions, and material restrictions or dependencies.
4. **Open decisions** — unresolved product decisions and what each one affects.

Merge or omit sections that add no information. For simple changes, a single set of checkable requirements is enough. Add separate acceptance criteria when they make the expected outcome easier to verify. Include user stories or success metrics only when they help the reader assess the requirement.

Write in Polish by default unless requested otherwise. Use plain language and preserve exact domain terms and identifiers.

Deliver when stakeholders can assess the agreed behavior and scope from the document alone. If a material decision is still open, deliver the reviewable parts as a draft and identify what depends on that decision. If the open decision prevents a coherent draft, ask the prerequisite question first.
