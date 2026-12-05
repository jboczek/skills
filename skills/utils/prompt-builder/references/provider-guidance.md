# Provider guidance

Use the target model's official prompting guide when tuning for a specific model or migrating. When asked for current guidance, verify the current model and its docs. Apply techniques that address the task or an observed failure.

## OpenAI

- For reasoning models, describe the result, applicable evidence, and completion criteria. Leave the approach open unless a specific procedure is required. Calibrate reasoning effort and verbosity separately from prompt wording. For long interactive work, distinguish progress updates from the final deliverable. During migration, revisit older verbosity rules and remove redundant instructions a group at a time. [Latest model guide](https://developers.openai.com/api/docs/guides/latest-model#prompting-best-practices) · [Reasoning best practices](https://developers.openai.com/api/docs/guides/reasoning-best-practices) · [GPT-5.6 prompt simplification](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.6#prompting-best-practices)
- In API integrations, use the appropriate message roles for durable guidance and task inputs. Use Markdown or XML to mark boundaries. Put stable material before variable inputs when optimizing for prompt caching. Use Structured Outputs if an API consumer requires schema adherence. [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering) · [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) · [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)

## Anthropic

- For complex prompts, use descriptive XML tags to distinguish documents, instructions, and examples. With long documents, place the documents above the query within the task input and ask for relevant source passages when grounding matters. A short role can help when it conveys a specific responsibility or tone. [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- For the latest Claude models, check the model-specific guidance on thinking, effort, progress updates, verification, and autonomy. Review inherited rules that trigger redundant checks, delegation, or approvals. Put enforceable tool permissions in the host where supported. [Claude model overview](https://platform.claude.com/docs/en/models/overview) · [Claude Fable 5.2 prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)

## Skills and evaluation

- Keep the trigger in the skill description and the core workflow in `SKILL.md`. Link to specialized material at the point where the agent needs it. Use a script when it makes a genuinely deterministic or fragile operation more reliable. [OpenAI skill authoring](https://developers.openai.com/plugins/build/skills) · [Anthropic skill authoring](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- Compare prompt revisions using the same realistic inputs, model, settings, and observable criteria before changing another variable. Include material ambiguities and failure cases. Check actual activation for skills and measure quality as well as latency or cost when they matter. [OpenAI evaluation guidance](https://developers.openai.com/api/docs/guides/evaluation-best-practices) · [Anthropic evaluation guidance](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
