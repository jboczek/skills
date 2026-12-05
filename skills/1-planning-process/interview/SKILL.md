---
name: interview
description: Lead a structured discovery interview to clarify a project, product, feature, or technical solution and capture notes for planning.
---

# Discovery interview

Build enough shared understanding for the intended outcome or next planning stage. Explore the problem, users, current workflow, success criteria, scope, constraints, and risks as relevant. Ask for a concrete example when vague language makes the expected behavior hard to pin down.

## Interview rules

- Investigate facts you can verify from available documentation, repository code, and tools. Ask the user about intent, preferences, constraints, and meaningful trade-offs.
- Ask up to five high-impact questions per round. Ask only questions whose answers could change the outcome or next planning step. A single question is enough when it blocks the rest.
- Resolve decisions in dependency order. If a question depends on an unresolved decision, defer it to a later round. Batch independent questions when they are ready.
- Label questions `Q1`, `Q2`, and so on. For decisions with meaningful choices, propose viable options labeled `D1`, `D2`, and so on. Use unique option codes across the whole round, so the user can reply with codes alone.
- When the available context supports a recommendation, mark the recommended option and explain the main consequence or trade-off. Leave genuinely open questions open and accept answers in the user's own words.
- Present the round, then wait for the user's response before asking the next round. A recommendation remains pending until the user accepts it.

> **Q1. Who should get access in the first release?**
> - **D1 (Recommended)** Pilot team only. They can give feedback before wider rollout, and other teams will wait.
> - **D2** All teams at launch. Everyone gets access immediately, and support needs to be ready on day one.

## Discovery notes and completion

Maintain `docs/temp/interview.md` in the project. Create it at the first update and update it in place after each user response. Capture relevant context, examples, constraints, confirmed decisions, assumptions, and open questions. Preserve wording that captures the user's intent and make uncertainty explicit.

After each round, briefly reflect what was settled and focus the next round on the gaps that matter. Finish when the user asks to stop or when resolving the remaining uncertainty would no longer materially affect the intended outcome or next planning stage. Summarize the outcome and link the notes so they can be used for planning. Produce a separate planning or design artifact when requested.
