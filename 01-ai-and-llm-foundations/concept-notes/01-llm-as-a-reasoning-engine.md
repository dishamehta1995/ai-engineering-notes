# Concept Note 01 — LLM as a Reasoning Engine

> Consolidated concept note connecting LLM mechanics to the role of a model inside an AI agent. This is a newly organized note based on the verified Lesson 02 material and the earlier study outline; it is not claimed to be a verbatim recovery of the earlier standalone draft.

## 1. Mental model

An LLM processes the context supplied to it and generates output one token at a time. Inside an agent system, it acts as the reasoning engine: interpreting a goal, proposing a next step or tool call, interpreting observations, and generating a response. The surrounding application provides tools, state, orchestration, permissions, and validation.

```mermaid
flowchart TD
  A[Prompt and available context] --> B[LLM processes context]
  B --> C[Predict next token]
  C --> D[Append token]
  D --> E{Finished?}
  E -->|No| B
  E -->|Yes| F[Generated response or tool call]
  F --> G[Application validates and orchestrates]
```

## 2. From text to tokens

Text is tokenized into units that may be whole words, word fragments, punctuation, or other text pieces. Exact segmentation depends on the tokenizer. Tokens are the units processed by the model and are commonly used to measure input and output usage.

- Token count affects context consumption and often API cost.
- Long prompts, histories, and tool outputs compete for finite context capacity.
- Tokenization maps text to token IDs; embedding layers map those IDs to learned vector representations.

## 3. Context window: the working space

The context window is the finite amount of tokenized information a model can process in a request. Depending on the application, it may include system instructions, tool definitions, conversation history, retrieved documents, tool results, and the current user request.

```mermaid
flowchart TB
  subgraph C[Available context]
    S[System instructions]
    T[Tool definitions]
    H[Conversation history]
    R[Retrieved documents and tool results]
    P[Current prompt]
  end
  C --> M[LLM]
```

Think of it as a limited working desk. Keep the most relevant information and avoid flooding it with unrelated history or oversized tool results. Context is not persistent memory; information that must survive across sessions requires an explicit persistence mechanism in the application.

## 4. Attention: relating information

Transformer attention mechanisms let the model weigh relationships between tokens in the supplied sequence. For example, in “I deposited money in the bank near the river,” surrounding words help resolve which meaning of “bank” is relevant.

For context design:
- Make constraints explicit.
- Organize long inputs with headings and clear boundaries.
- Include relevant evidence, not unrelated data.
- Separate instructions from quoted or retrieved reference material.

## 5. Reasoning strategies

| Approach | Mental model | Useful when |
|---|---|---|
| Chain-of-Thought (CoT) | A sequence of intermediate reasoning steps | A task has dependent steps |
| Tree-of-Thoughts (ToT) | Explore and compare candidate paths | Alternatives need evaluation |
| Decomposition | Split a large task into smaller tasks | A task is too broad to solve reliably at once |

Decomposition structures the work; CoT and ToT describe approaches to reasoning through it. In production, design around verifiable decisions and outputs rather than depending on private internal reasoning traces.

## 6. Model selection and routing

Not every stage needs the same model. A smaller, faster model may suit classification or extraction; a more capable model may be justified for complex analysis or nuanced code review. Route based on measured task quality, latency, cost, context needs, and evaluation results—not model size alone.

```mermaid
flowchart TD
  A[Incoming request] --> B[Classify task]
  B --> C{Complexity and risk}
  C -->|Simple, constrained| D[Smaller / faster model]
  C -->|Complex, nuanced| E[More capable model]
  D --> F[Validate output]
  E --> F
  F --> G[Return or continue]
```

Example for a frontend AI PR reviewer:
- Classify changed file types: smaller model or deterministic code.
- Categorize changes: smaller model with constrained output.
- Analyze architectural risk: more capable model with relevant repository context.
- Format findings: smaller model or deterministic formatter.

## 7. System instructions

System instructions define the agent's role and expected behavior. A useful structure:

1. **Role** — what the agent is.
2. **Goal** — what it must accomplish.
3. **Capabilities** — tools and information it may use.
4. **Constraints** — what it must not do.
5. **Output format** — required structure.
6. **Error handling** — what to do when context or tool results are missing.

For a frontend PR reviewer, constraints might include: do not invent bugs, distinguish confirmed findings from suspicions, do not report pre-existing issues as newly introduced, and never claim tests passed without test results.

**Security boundary:** prompts are not authorization controls. Enforce permissions, validation, and high-impact action policies in application code.

## 8. Sampling: temperature, Top-K, and Top-P

Temperature changes how concentrated or varied token sampling is. Lower values generally favor higher-probability candidates; higher values generally allow more variation. It does not guarantee correctness or determinism.

- Low variation is often useful for classification and structured extraction.
- More variation can help brainstorming.
- **Top-K** limits sampling to the K most likely candidates.
- **Top-P** limits sampling to candidates within a cumulative probability threshold.

Availability and interactions vary by model/API. Treat these as generation controls, not factuality controls.

## 9. Hallucination and grounding

A fluent answer can still be wrong. For important claims:
- Retrieve authoritative information.
- Ground responses in supplied documents or tool results.
- Validate structured output against a schema.
- Use deterministic code for calculations and checks.
- Ask for missing context rather than inventing it.
- Require human approval for consequential actions.

```mermaid
flowchart TD
  A[Model proposes claim] --> B{Needs verification?}
  B -->|No / low impact| C[Respond with suitable caveats]
  B -->|Yes| D[Retrieve evidence]
  D --> E[Validate against evidence]
  E --> F{Supported?}
  F -->|Yes| G[Grounded response]
  F -->|No| H[Qualify, ask, or say unknown]
```

## 10. Putting it together: PR review workflow

1. Orchestrator receives the review request and establishes run state.
2. Model interprets the goal and proposes the next operation.
3. Repository tools retrieve the diff and relevant files.
4. Tool results are added to the working context.
5. Model analyzes the changes and proposes findings.
6. Tests or deterministic checks provide additional evidence.
7. Application validates output shape and policy.
8. Reviewer receives findings with file/line references and evidence; write actions require authorization.

## Quick revision

- LLMs generate output by predicting tokens from preceding context.
- Tokenization, embeddings, attention, and context windows are related but distinct.
- Context is a finite working space, not persistent memory.
- CoT, ToT, and decomposition are different problem-solving approaches.
- Model routing balances quality, latency, and cost.
- System instructions guide behavior but do not replace application security.
- Temperature and sampling affect variation, not correctness.
- Ground important claims in evidence and validate outputs.

## Knowledge check

1. What is the difference between tokenization and embedding?
2. Why is a context window not the same as persistent memory?
3. How does attention help with ambiguous language?
4. When would you route a task to a smaller model?
5. Why is temperature not a reliability control?
6. Which controls must live in application code rather than only in a prompt?
7. How would you ground an AI PR review finding?

## References

- [Addy Osmani — How Agents Think](https://addyosmani.com/agents/02-how-agents-think/)
- [Addy Osmani — Agent Engineer](https://addyosmani.com/agents/)
