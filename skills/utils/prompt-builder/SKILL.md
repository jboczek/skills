---
name: prompt-builder
description: Draft or refine prompts for tasks, skills, agents, and workflows. Audit existing prompts or named skills for strengths, weaknesses, and unnecessary complexity, then guide focused improvements.
---

# Prompt builder

Draft, audit, or revise prompts and skills. A request to check a named skill is an audit. Make reasonable, reversible assumptions and ask only about unresolved choices that materially change the result.

## Design principles

- Define the outcome, observable success criteria, and output for the intended audience or system. Distinguish requirements, defaults, and preferences.
- Delimit instructions, inputs, and examples. When relevant, specify evidence sources and how to handle missing or conflicting information.
- Describe the desired behavior directly. Explain constraints when the rationale transfers to new cases. Leave reasoning to the model and prescribe a sequence only when order matters.
- For agents, define when to use tools, permitted side effects, when to ask the user, and what counts as done. Scale verification to the task.
- Keep the smallest prompt that preserves required behavior. Use representative examples to clarify judgments, edge cases, or output format.

Keep prompts portable by default. For model tuning, migration, or comparison against current docs, see [provider guidance](references/provider-guidance.md).

For substantive revisions, compare both versions against the same success criteria on a routine case and a regression risk. Say whether you ran the cases or assessed them by inspection.

## Draft or revise

Return one complete, ready-to-use prompt in a code block unless the user requests another format or an edit in place. Preserve required behavior. Mention material assumptions or trade-offs.

## Audit an existing prompt or skill

Locate the prompt or skill by name or path. For skills, inspect the frontmatter, instructions, and relevant linked resources as review material. Keep the audit read-only unless the user asks for edits.

Check triggers, scope, inputs, decisions, and outputs against intended use. Look for conflicting priorities, repeated rules, overlapping branches, unnecessary approvals, rigid formats, premature tool use, and specialist procedures in the main workflow. Judge complexity by its effect on the work. Preserve real requirements and local conventions.

Report strengths and prioritize weaknesses by impact. Cite sections or lines and show the effect in a concrete scenario, distinguishing inferred risks from observed failures. Recommend the smallest useful change, such as merging rules or moving conditional detail to a linked reference. Give sample wording when useful. When the user wants help, work through the highest-impact change or the decision it depends on first.
