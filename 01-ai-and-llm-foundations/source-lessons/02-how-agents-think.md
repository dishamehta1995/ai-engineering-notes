> Source lesson notes — paraphrased for personal study.
> Primary source: https://addyosmani.com/agents/02-how-agents-think/

# Lesson 02 — How Agents Think

**Source:** [Addy Osmani — How Agents Think: LLMs as the Reasoning Engine](https://addyosmani.com/agents/02-how-agents-think/)

## 1. The mental model: the LLM is the brain

Lesson 01 introduced the agent's three parts. Lesson 02 zooms in on the **model**.

The LLM is the reasoning engine that:

- Reads and interprets the user's goal.
- Reasons about possible next steps.
- Chooses tools and prepares tool arguments.
- Interprets tool results.
- Generates the final response.

A language model is a neural network trained on large amounts of data. At its core, it predicts the next token given the tokens that came before it.

```mermaid
flowchart TD
    A[Prompt + available context] --> B[LLM processes context]
    B --> C[Predict next token]
    C --> D[Append token to sequence]
    D --> E{End of response?}
    E -->|No| B
    E -->|Yes| F[Generated output]
```

The next-token objective sounds simple, but training at scale leads to useful capabilities such as language understanding, summarization, reasoning-like behavior, planning, code generation, and tool selection.

## 2. What LLMs can and cannot do

| Can help with | Limitation without additional system support |
|---|---|
| Understand natural-language requests | No automatic access to live data |
| Plan a sequence of steps | No guarantee that the plan is correct |
| Select a tool and propose arguments | Cannot execute external actions by itself |
| Interpret tool errors | May misinterpret or hallucinate |
| Summarize context | Limited by the context window |
| Generate code | Does not guarantee code correctness |
| Respond using supplied information | No persistent memory unless the application builds it |

**Engineering takeaway:** tools compensate for missing external access and action. Orchestration manages state, execution, errors, and stopping conditions. Validation and grounding help reduce hallucinations.

## 3. Three foundational concepts

### A. Tokens — the units the model processes

Text is tokenized into smaller units. A token can be a whole word, part of a word, punctuation, or another text unit.

Example (illustrative only):

```text
"unbelievable!"
      |
      v
["un", "believ", "able", "!"]
```

The exact split depends on the tokenizer.

Why tokens matter:

- API input and output usage is commonly measured in tokens.
- Token count influences cost.
- More tokens can increase processing time.
- Long conversations and tool outputs consume context capacity.

### B. Context window — the model's working space

The context window is the maximum amount of tokenized information the model can process in one request.

Think of it as a desk: the model can work with the information placed on the desk, but the desk has limited space.

```mermaid
flowchart TB
    subgraph C[Context window — available working context]
      S[System instructions]
      T[Tool definitions]
      H[Conversation history]
      R[Retrieved documents / tool results]
      P[Current user prompt]
    end
    C --> M[LLM processes the combined context]
```

The exact contents depend on the application. The boxes above are conceptual, not a fixed allocation.

Engineering implications:

- Large histories and verbose tool results can crowd out useful information.
- Summarize or discard irrelevant history where appropriate.
- Retrieve only relevant documents instead of placing everything in context.
- Track token usage and leave room for the model's output.
- Context-window capacity is not the same as persistent memory.

### C. Attention — relating information in context

In a transformer, attention mechanisms let the model weigh relationships between tokens when processing a sequence.

Example:

> “I deposited money in the bank near the river.”

The surrounding words help interpret which meaning of “bank” is relevant.

Engineering implications:

- Give clear, well-structured context.
- Avoid flooding the prompt with unrelated information.
- Make important constraints explicit.
- Use headings, structured data, and clear separation between instructions and reference material.

## 4. Reasoning and problem-solving strategies

Three useful ideas:

| Strategy | Mental model | Useful for |
|---|---|---|
| Chain-of-Thought (CoT) | A sequence of reasoning steps | Multi-step problems |
| Tree-of-Thoughts (ToT) | Explore multiple candidate paths | Comparing alternatives |
| Decomposition | Split a large task into smaller tasks | Complex workflows |

```mermaid
flowchart TD
    A[Complex problem] --> B[Chain-of-Thought]
    A --> C[Tree-of-Thoughts]
    A --> D[Decomposition]
    B --> E[One sequence of steps]
    C --> F[Several candidate paths]
    F --> G[Evaluate and select]
    D --> H[Smaller subtasks]
    H --> I[Execute and combine results]
```

**Important distinction:** decomposition is a way of structuring work; CoT and ToT describe approaches to reasoning through it. In production, design for useful plans, decisions, and verifiable outputs. Do not make an application depend on access to private internal reasoning traces.

## 5. Choosing the right model

Not every task needs the most capable or expensive model.

| Model class (generalized) | Typical strengths | Example tasks |
|---|---|---|
| Smaller / faster | Lower latency and cost for simpler tasks | Classification, extraction, routing |
| Mid-sized | Balance of capability, speed, and cost | Summarization, common planning |
| Larger / more capable | More capacity for difficult tasks | Complex reasoning, nuanced analysis, difficult code tasks |

The right choice depends on the task, model quality, latency target, cost, context size, and evaluation results—not just model size.

### Model routing

Use different models for different stages when it improves the overall trade-off.

```mermaid
flowchart TD
    A[Incoming request] --> B[Classify task]
    B --> C{Task complexity}
    C -->|Simple| D[Fast / smaller model]
    C -->|Complex| E[More capable model]
    D --> F[Validate output]
    E --> F
    F --> G[Return or continue workflow]
```

### Example: AI PR reviewer

| Stage | Possible model choice | Why |
|---|---|---|
| Identify changed file types | Smaller / faster | Straightforward classification |
| Categorize changes | Smaller / faster | Structured routing |
| Analyze architectural risk | More capable | Requires broader context and judgment |
| Investigate a complex bug | More capable | Multi-step analysis |
| Format review comments | Smaller / faster | Constrained output task |

**Goal:** optimize quality, latency, and cost together.

## 6. System instructions — the agent's job description

System instructions establish the agent's role, operating boundaries, and expected behavior.

A useful structure:

1. **Role:** who the agent is.
2. **Goal:** what it is responsible for.
3. **Capabilities:** what it can do and which tools it may use.
4. **Constraints:** what it must not do.
5. **Output format:** the shape of the response.
6. **Error handling:** what to do when information is missing or a tool fails.

### Example: frontend AI PR reviewer

```text
ROLE
You are a frontend code reviewer.

GOAL
Review the supplied code changes and identify actionable issues.

CAPABILITIES
- Analyze changed code.
- Inspect relevant surrounding files when provided.
- Identify likely bugs, accessibility issues, and performance risks.

CONSTRAINTS
- Do not invent bugs.
- Do not report pre-existing issues as newly introduced.
- Distinguish confirmed issues from suspicions.
- Do not claim tests passed unless test results are supplied.

OUTPUT
For each finding, provide:
- File and line
- Severity
- Explanation
- Suggested fix

ERROR HANDLING
If the diff or necessary context is missing, state what is needed.
```

**Production reminder:** prompts are not security boundaries. Enforce authorization, validation, permissions, and high-impact action policies in application code.

## 7. Temperature and sampling

Temperature influences the probability distribution used during token sampling. Lower values generally make selection more concentrated around higher-probability tokens; higher values generally introduce more variation.

```text
Lower temperature                         Higher temperature
More focused / less varied  ----------->  More varied / exploratory
```

A practical starting intuition:

| Setting | Typical use |
|---|---|
| Low | Structured extraction, classification, consistent formatting |
| Moderate | General responses and some planning tasks |
| Higher | Brainstorming and creative generation |

Temperature does **not** guarantee correctness or determinism. Even at a low value, model outputs may vary, and API implementations differ.

### Try the intuition

- Classify a bug as P0–P3: prefer low variation and strict criteria.
- Route a UI issue to the frontend team: prefer consistent rules and, where possible, deterministic code.
- Brainstorm five possible product improvements: more variation may be useful.

### Top-K and Top-P

- **Top-K:** restricts sampling to the K most likely candidate tokens.
- **Top-P (nucleus sampling):** restricts sampling to a set of candidates whose cumulative probability reaches a chosen threshold.
- These are sampling controls; availability and interactions vary by model/API.

## 8. Hallucination and grounding

LLMs can generate plausible but incorrect claims. A confident tone is not proof.

For important facts:

- Retrieve information from authoritative sources.
- Ground answers in tool results or supplied documents.
- Validate structured output against a schema.
- Use code for calculations and deterministic checks.
- Ask for clarification when required context is missing.
- Keep a human approval step for consequential actions.

```mermaid
flowchart TD
    A[LLM proposes an answer] --> B{Does the claim need verification?}
    B -->|No / low impact| C[Respond with appropriate caveats]
    B -->|Yes| D[Retrieve authoritative evidence]
    D --> E[Validate claim against evidence]
    E --> F{Supported?}
    F -->|Yes| G[Respond with grounded result]
    F -->|No| H[Qualify, ask, or say it is unknown]
```

## 9. Real-world example — bug triage agent

**Goal:** read new bug reports, classify severity, route them to a team, and draft an investigation plan.

```mermaid
flowchart TD
    A[New bug report] --> B[Classify severity]
    B --> C[Identify owning team]
    C --> D[Retrieve related logs and context]
    D --> E[Draft investigation plan]
    E --> F[Validate evidence / confidence]
    F --> G[Human engineer reviews]
    G --> H[Assign and track bug]
```

How the lesson's concepts apply:

| Concept | Application |
|---|---|
| LLM | Understands and analyzes the report |
| Tokens | Affect input/output usage and cost |
| Context window | Holds report, relevant history, logs, and tool results |
| Attention | Relates details across the supplied context |
| Decomposition | Separates triage into stages |
| Model routing | Lightweight classification; stronger analysis where needed |
| System instructions | Defines severity criteria and routing rules |
| Temperature | Keep classification constrained; allow some flexibility in drafting ideas |
| Tools | Retrieve logs, issue history, ownership data |
| Orchestration | Manages calls, state, retries, approvals, and completion |

## 10. Lesson 02 — quick revision

- An LLM is the agent's **reasoning engine**.
- It generates output by predicting tokens based on preceding context.
- **Tokens** are the units processed; they affect usage and cost.
- The **context window** is the finite working context for a request.
- **Attention** helps the transformer relate and weight information in context.
- CoT, ToT, and decomposition are different approaches to handling complex problems.
- **Model routing** selects a model based on task requirements.
- **System instructions** define role, goal, constraints, and output expectations.
- **Temperature** affects sampling variation, not factual accuracy.
- Ground important claims in trusted data and validate outputs.

---
