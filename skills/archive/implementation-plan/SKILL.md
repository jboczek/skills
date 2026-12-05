---
name: implementation-plan
description: Create or revise an evidence-based plan that bridges human understanding and agent execution. Explain intended outcomes, technical direction, decisions, and an outcome-based Excheck using short English stage names and a unified Verify stage for functional checks and independent review. Plan through the agreed delivery endpoint; do not implement it or orchestrate agents.
---

# Implementation plan

Write a plan a human can assess and an executing agent can use without reconstructing the discussion or making product decisions. Describe outcomes, dependencies, checks, and the agreed delivery endpoint. Leave coding mechanics, agent delegation, retries, and recovery to execution.

Limit work to read-only investigation and drafting. If asked to save or revise the plan, use the requested or established location and update the existing document where possible.

Keep the plan proportional to the task. Use 350–600 words as a rough guide for a medium change and omit sections that add no information.

## 1. Establish evidence and scope

- Read the request, latest clarifications, relevant repository instructions, contracts, implementations, call sites, and tests where accessible. Prefer recent explicit agreements over earlier drafts, while respecting binding repository constraints. Never infer existing behavior from names alone.
- Distinguish **verified current behavior**, **agreed target behavior**, **proposed solution**, **open decisions**, and **evidence gaps**. Never invent behaviors, approvals, paths, test tools, environments, or delivery arrangements.
- **Map the capability, not only the named file or interface.** Trace affected entry points, shared logic, and direct consumers. Check materially related sibling interfaces (e.g. TUI/CLI, API/jobs), identifying what should change together, stay unchanged with regression coverage, or remain outside scope for a stated reason. Avoid unrelated audits.
- Scale investigation to uncertainty, coupling, scope of impact, and cost of failure.
- Preserve the agreed scope and operating constraints. When changing one interface could leave related interfaces inconsistent, explain the consequence and recommend a treatment. Use the applicable repository rules and relevant domain decisions. State material differences from the request and ask only about choices that remain unresolved.
- Verify facts available in code, tests, or documentation before asking. Treat requirements and discovery notes as the source of agreed intent, then check the proposed change against actual system boundaries. If the investigation uncovers a new material choice about behavior, scope, or an integration constraint the user must approve, ask the user directly in dependency order. Continue planning independent parts.

### Trace divergent outcomes in shared flows

When one input should produce different outcomes across contexts, use one agreed scenario to inspect the current flow before drafting.

1. Start at the entry point that produces the result. Read the enclosing methods that choose, skip, publish, and update the result. Find every material condition that can reject the input before it reaches its intended consumer, including checks that still use a shared result after contextual data is available. Inspect downstream fallbacks and record keys that may merge results again.
2. Put the evidence beside the proposed design. For each material mismatch, give the current condition or key, the wrong outcome for the scenario, and where the decision or state should live. Link to the line that shows the condition. If an expected boundary is absent or cannot be verified, state that evidence gap explicitly.

## 2. Describe the expected outcome before the design

Start with a brief **before → after** explanation in language a technical reviewer can follow. For a nontrivial workflow, give one concrete input and expected outcome supported by evidence or explicitly labeled as a proposal. Verify that the example satisfies the current eligibility conditions that the target preserves. Explain important unchanged behavior and exclusions.

Place observable acceptance conditions beside the behavior they clarify. Explain unfamiliar domain terms. Use a small decision table for non-obvious cases, precedence, or conflicts; do not repeat the same requirements in the introduction, design, and Excheck.

For analysis-only or non-coding work, describe the question to resolve, expected deliverable, evaluation criteria, and relevant exclusions instead of forcing a software-feature narrative.

## 3. Propose the technical approach and identify decisions

Recommend the simplest sound system that meets the requirements. Judge simplicity by the resulting responsibilities and behavior, including any complexity moved to callers.

- **Design fit.** Check whether the existing boundaries support the change. Look for ownership gaps, scattered business rules, and hidden coupling in the affected paths. Explain where rules should live and why. Reuse existing capabilities where they fit, and prefer shared logic when supported by multiple consumers.
- **Design within the current contract first.** For a material integration limit, read both the application's implementation and the provider's documented contract where accessible. Cite the field, key, or invariant that limits each outcome. Distinguish transport from logical identity and routing from the ability to hold independent values. Test runtime behavior only where it can add evidence beyond the contract. Explain what a change to the boundary would enable and cost.
- **Design alternatives.** For nontrivial changes, consider direct implementation, focused preparatory refactoring, and changing responsibility boundaries where plausible. Compare correctness, maintainability, and implementation risk. Include a refactor when it materially simplifies the requested change or reduces its risk. Keep speculative abstractions and unrelated cleanup out of scope.
- **Consequences:** important effects on interfaces, dependent systems, data, errors, security, compatibility, migration, performance, or operations, only when relevant.
- **Affected consumers:** explain the intended treatment of each materially connected interface. Use a compact impact table when clearer than prose.
- **Decisions and evidence needed.** Ask the user to approve a material change to the operating model before selecting it as the design or planning a probe that presupposes it. Ask now if the answer changes what is worth testing. In each round, ask only the highest-impact decisions whose factual and decision prerequisites are settled. Record downstream decisions as conditional consequences, without asking them in this round or requiring their answers for independent work. Tie each `Q1`, `Q2`, … to a concrete scenario. Give viable uniquely numbered `D1`, `D2`, … options, the observable outcome and scope each accepts, a recommendation when justified, and what the answer blocks. For each technical unknown, identify the smallest useful check, an observable pass and fail, and what each result changes. Recommend routine engineering choices directly.

When the user clarifies a constraint, replay the affected scenario and update the plan. If the available evidence already establishes a conflict with an accepted outcome, ask a separate question about behavior or delivery scope now. Keep probes for other, uncertain outcomes separate from that decision. A constraint clarification alone leaves the agreed target in force.

Explain the rationale and trade-offs needed for approval. Name files when they clarify the design or scope. Use a Mermaid diagram when it makes a branching flow or dependency clearer than prose or a small table.

## 4. Organize the plan for reading and handoff

Prefer this flexible outline; combine, rename, or omit headings when they do not fit the task:

1. **W skrócie** — problem and intended result.
2. **Jak to ma działać** — before/after, example, key rules, unchanged behavior; for analysis tasks, expected output and evaluation criteria.
3. **Proponowane rozwiązanie** — technical direction, boundaries, rationale, and material effects.
4. **Do ustalenia** — unresolved decisions and consequences, if any.
5. **Excheck** — verifiable steps from relevant preparation through the agreed endpoint.
6. **Podstawa planu** — evidence, relevant references, and important gaps.

Use a separate acceptance-criteria section only when it makes the plan easier to understand.

Before splitting work or drafting Excheck, decide which parts are ready to implement. If missing evidence or a user decision can change a contract, data model, or task boundary, put that prerequisite before dependent design and describe the dependent work as conditional. Give each independent prerequisite its own entry or subitem in the main plan, with the work it blocks and what can go ahead. If the requested format allows separate files, use them when work has materially different contracts or acceptance evidence and can be reviewed independently. Keep decisions and dependencies in the main plan.

## 5. Design Excheck as a progress-oriented result checklist

Use the exact heading **Excheck** and unchecked Markdown checkboxes. Label stages `A`, `B`, `C`, … in delivery order, with one optional level of subitems such as `B1`, `B2`. Preserve IDs after agreement where possible. Each checkbox states an **action, target, and observable completion condition**, either on the stage line or through its subitems. Show significant dependencies.

Prefer **Prep**, **Work**, **Docs**, **Verify**, and **Deliver**, using only the stages the task needs. Stage names are short, bold, and English unless the user explicitly changes the naming convention. Add an English scope when useful, as in `- [ ] B. **Work — Flexible URL Handling** — Działanie i oczekiwany rezultat.` Choose another stage name only if the preferred vocabulary misrepresents the work.

- **Prep** covers evidence-based prerequisites such as a branch, worktree, environment, or planning artifact.
- **Work** can repeat for distinct, verifiable outcomes. Give substantial behavior-preserving refactoring its own stage before feature work and specify the existing scenarios that must still pass. A small preparatory change can be a subitem. Put checks for unverified critical assumptions before dependent work and state what evidence is needed.
- **Test-first checkpoints** belong in relevant `Work` subitems. Prefer `RED → implementation → GREEN` for business rules, bug fixes, and regressions when appropriate. State the scenario and observable failure and pass conditions. Use `RED` and `GREEN` only as subitem checkpoints. Follow stronger repository requirements and choose suitable checks for exploratory, UI, documentation, or refactoring work.
- **Docs** identifies the document or destination when known and specifies what to update. Put it before `Verify` when verification covers the docs.

Use one **Verify** stage after relevant work and before delivery. For executable changes, track two outcomes as subitems where applicable:

- **Functional Verification** names relevant functional and regression checks, including material failure cases. It is `GREEN` when they pass and evidence is tied to the verified revision.
- **Code Review** is `GREEN` when an independent review of the complete change finds no unresolved blocking issues with plan compliance, correctness, tests, maintainability, or other material risks.

If the `verify` skill is available and applicable, reference it once at the `Verify` stage. Its nested `verify-code-review` supplies the independent review for executable changes. Otherwise identify the available functional checks and, when applicable, the independent review method, such as standalone `verify-code-review`.

For non-coding work, verify evidence, reasoning, or deliverables and include independent review when it adds assurance. One item is enough when subitems add no value. Record missing required checks or unavailable review as limitations and leave the affected items open.

**Deliver** ends at the agreed handoff or release. Include `[Human]` in the relevant subitem for a required human action or approval such as PR approval. State what completes it and what it blocks when relevant. Technical review belongs in `Verify`. Agreement on the plan happens outside Excheck.

See [Excheck examples](references/excheck-examples.md) as needed for test-first work, analysis, open decisions, or preparatory refactoring.

## 6. Quality check before returning the plan

- For a shared flow, can the reviewer trace why the existing decision gives the wrong result in the chosen scenario, including where it acts before context is available? Does the proposed change address that cause at each material boundary?
- Have ready user decisions been asked directly and have unresolved prerequisites been placed before their dependent work?
- Does the proposed design give business rules a clear owner and contain complexity across callers? Would a focused refactor make the change materially simpler or safer?
- Does the plan say what evidence demonstrates completion at the agreed endpoint, and identify any evidence gaps that affect confidence?

## 7. Polish-language quality pass

Write in Polish by default unless another language is requested. Preserve exact identifiers, commands, paths, and links. For a Polish plan, use `miodkuj` in embedded technical-documentation mode if available, or edit the text directly. Preserve requirements, certainty, decisions, scope, and Excheck formatting. Return the plan without a separate editorial report.
