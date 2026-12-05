# skills
AI skills for practical engineering work.

## Install on macOS

You can use [Skills Manager](https://github.com/jboczek/skills-manager) to discover,
install, and manage these skills for Codex, Claude, and Copilot on macOS.

## Skills

### 1-planning-process

Skills for understanding product context, clarifying requirements, and preparing work before implementation.

- [big-picture](skills/1-planning-process/big-picture/SKILL.md) — Builds a concise, product-minded overview of an IT product, feature, or technical solution.
- [challenger](skills/1-planning-process/challenger/SKILL.md) — Challenges plans and project documents to surface assumptions, gaps, risks, contradictions, and missing evidence.
- [implementation-definition](skills/1-planning-process/implementation-definition/SKILL.md) — Define a repository-grounded implementation task and Excheck that a human can approve and a junior engineer or agent can execute. Capture outcomes, scope, prerequisites, and verification through the agreed delivery endpoint.
- [implementation-design](skills/1-planning-process/implementation-design/SKILL.md) — Design a repository-grounded implementation for a feature or refactor. Trace affected flows and contracts, recommend where changes belong, and surface business decisions or feasibility checks before dependent work is specified.
- [interview](skills/1-planning-process/interview/SKILL.md) — Lead a structured discovery interview to clarify a project, product, feature, or technical solution and capture notes for planning.
- [junior-delegate](skills/1-planning-process/junior-delegate/SKILL.md) — Prepares implementation-ready handoffs for well-understood tasks.
- [prep-req](skills/1-planning-process/prep-req/SKILL.md) — Draft or refine reviewable product requirements from business requests or discovery notes before technical planning.

### 2-delivery-process

Skills for carrying engineering work through implementation, review, handoff, and verification.

- [checkpoint](skills/2-delivery-process/checkpoint/SKILL.md) — Creates or restores an evidence-grounded handoff for interrupted work.
- [code](skills/2-delivery-process/code/SKILL.md) — Implements or refactors repository code with proportionate verification.
- [commit](skills/2-delivery-process/commit/SKILL.md) — Creates a well-formed Git commit using session context for rationale and summary.
- [verify](skills/2-delivery-process/verify/SKILL.md) — Verifies deliverables against requirements and posts an evidence-based task verdict.
- [verify-code-review](skills/2-delivery-process/verify-code-review/SKILL.md) — Reviews committed implementation changes for semantic gaps and technical risks.

### utils

Supporting skills for managing task breakdowns and building reusable prompts.

- [agents-add-task](skills/utils/agents-add-task/SKILL.md) — Plans Symphony tasks and creates their validated Todoist dependency graph.
- [prompt-builder](skills/utils/prompt-builder/SKILL.md) — Draft or refine prompts for tasks, skills, agents, and workflows. Audit existing prompts or named skills for strengths, weaknesses, and unnecessary complexity, then guide focused improvements.

### archive

Skills retained for reference that are no longer in use.

- [implementation-plan](skills/archive/implementation-plan/SKILL.md) — Create or revise an evidence-based plan that bridges human understanding and agent execution. Explain intended outcomes, technical direction, decisions, and an outcome-based Excheck using short English stage names and a unified Verify stage for functional checks and independent review. Plan through the agreed delivery endpoint; do not implement it or orchestrate agents.
