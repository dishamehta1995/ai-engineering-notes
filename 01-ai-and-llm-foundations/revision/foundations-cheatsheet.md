# AI and LLM Foundations — Cheat Sheet

## Agents
- **LLM:** generates responses from supplied context.
- **Agent:** an application system that uses an LLM, tools, state, and orchestration to work toward a goal.
- Core loop: Receive goal → Think → Act → Observe → Repeat → Finish.
- Choose the simplest architecture that meets the need: prompt → retrieval/function call → agent loop.

## LLM mechanics
- **Token:** unit processed by the model; may be a word, word fragment, or punctuation.
- **Context window:** finite working context for a request.
- **Attention:** transformer mechanism for relating information in context.
- **Embedding:** learned vector representation associated with token IDs.
- **Sampling:** selects the next token from a probability distribution.

## Reasoning and control
- **CoT:** sequential reasoning approach.
- **ToT:** explore candidate paths.
- **Decomposition:** split a complex task into smaller tasks.
- **Model routing:** choose models based on task complexity, quality, latency, and cost.
- **System instructions:** role, goal, capabilities, constraints, output, error handling.
- **Temperature / Top-K / Top-P:** sampling controls; not guarantees of correctness.

## Production reminders
- Ground important claims in evidence.
- Validate tool arguments and structured outputs.
- Enforce permissions in application code.
- Track latency, token usage, cost, and failure rates.
- Keep human approval for consequential actions.
