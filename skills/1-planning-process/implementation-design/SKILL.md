---
name: implementation-design
description: Design a repository-grounded implementation for a feature or refactor. Trace affected flows and contracts, recommend where changes belong, and surface business decisions or feasibility checks before dependent work is specified.
---

# Implementation design

Give an engineer the technical direction a senior reviewer would expect before implementation. Work from the request, agreed requirements, latest decisions, and repository evidence. Investigate and draft. Actual implementation, live experiments, and external changes require a separate request or existing authorization.

## Establish what the system can do

- Map the materially affected flows and name where each is handled. Trace a concrete scenario in detail where it can change the design. For a shared result that must diverge by context, use an input that qualifies under existing rules and should produce different outcomes. Follow it through selection, validation, fallbacks, writes, and downstream consumption, including entry points with different behavior such as full load and incremental update. Look for early gates that read shared data and downstream keys or defaults that merge results again.
- Cite the code, tests, or documented contract that establishes each material constraint. At an integration boundary, inspect client code and the provider contract. Distinguish transport, routing, logical identity, and the ability to store and serve independent values. An accepted request or a separate route is insufficient evidence of independent downstream behavior.
- Distinguish confirmed behavior, agreed requirements, recommended design, and unverified assumptions. Check that the consumer or path named in an acceptance scenario exists and exercises the relevant behavior. If a test can resolve a material unknown, propose the smallest experiment with a qualifying control, observable pass and fail conditions, and the implementation it enables or rules out. Check the downstream result where it matters.

## Recommend the design

- Explain which responsibility owns each new rule and where context first becomes available. Follow repository conventions and reuse existing components where their contracts fit. Describe the affected callers and what each will read, write, or stop relying on. Preserve relevant behavior across entry points, including compatibility, error handling, and retry or update semantics where they affect correctness.
- Prefer a direct, focused change when the existing boundaries support it. Recommend preparatory refactoring when it materially reduces risk, removes duplicated policy that would otherwise diverge, or enables a clean boundary. State what it changes internally, which behavior it preserves, and the evidence needed before layering new behavior on top. Compare plausible alternatives when the choice matters.
- Include a short implementation example when prose leaves a consequential detail unclear. Use real repository names and shapes where verified, and label proposed identifiers or pseudocode. Show the decision or contract that needs to be right. For example, a sketch can show selection using a context key, then publication using a separately verified downstream identity. Keep names, dependencies, and failure handling consistent with the design.

## Resolve decisions before handoff

- Read relevant linked requirements and trace the affected behavior before asking. Use existing product decisions as inputs and make routine engineering choices directly. Ask the user as soon as the facts needed to frame a material choice are known. For choices that change behavior, scope, rollout, or ownership, state the triggering scenario, viable options and their observable consequences, and what the answer blocks. Put the **recommended option in bold** and explain why it fits the evidence. Raise any verified constraint that conflicts with an agreed outcome. Record the user's answer and update the affected work and acceptance criteria.
- Before handing off work as ready, check for unanswered decisions, conflicting requirements, and feasibility assumptions that could change the design. Resolve what you can from evidence. If a decision depends on a technical unknown, specify the smallest check, what each result changes in the design, and which work depends on it. Keep affected work pending until its decisions and feasibility prerequisites are resolved, and advance independent work.
- Return the recommended approach, evidence, and the decisions or probes needed to proceed. Include any behavior-preserving refactor and its validation in the handoff. If an implementation definition is requested, pass it the agreed constraints, remaining prerequisites, and verification scenarios. Use Polish by default unless the user requests another language.
