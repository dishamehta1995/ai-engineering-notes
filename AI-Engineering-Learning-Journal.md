# AI Engineering Learning Journal

> A visual, revision-friendly set of notes for learning AI engineering, LLMs, and agentic systems.
>
> **Source lessons:** Addy Osmani — *Agent Engineer*, Lessons 01 and 02  
> **Approach:** Concepts are paraphrased in my own words. Handwritten notes are incorporated and clarified. Mermaid diagrams can be rendered by GitHub, VS Code extensions, and many Markdown viewers.

## Contents

- [Lesson 01 — What are AI Agents?](#lesson-01--what-are-ai-agents)
- [Lesson 02 — How Agents Think](#lesson-02--how-agents-think)
- [How the two lessons connect](#how-the-two-lessons-connect)
- [Revision checklist](#revision-checklist)
- [Sources and notes](#sources-and-notes)

---

# Lesson 01 — What are AI Agents?

**Source:** [Addy Osmani — What are AI Agents?](https://addyosmani.com/agents/01-what-are-ai-agents/)

## 1. The mental model

An **AI agent** is a software system that uses a language model as its reasoning engine and gives it the ability to use tools, take actions, observe outcomes, and continue working toward a goal.

A chatbot generally responds to a prompt. An agent can take a goal, decide what steps are needed, execute those steps, inspect the results, and adapt until it finishes or determines it cannot finish.

> **Remember:** LLM = brain. Agent = brain + hands + memory/state + a control loop.

```mermaid
flowchart LR
    U[User goal] --> O[Orchestration layer]
    O <--> M[LLM / Model<br/>Brain]
    O <--> T[Tools<br/>Hands]
    O <--> S[State / Memory]
    O --> R[Final response]
```

- **Brain — Model:** understands the goal, reasons, chooses tools, interprets results, and generates a response.
- **Hands — Tools:** let the system interact with things outside text generation.
- **Memory/state:** keeps track of what has happened and what still needs to happen. This may be short-lived session state or deliberately persisted information.
- **Orchestration — Controller:** connects the pieces and manages execution.

## 2. LLM vs. AI agent

| Dimension | LLM by itself | AI agent system |
|---|---|---|
| Main job | Generates a response to input | Works toward a goal |
| Flow | Prompt → response | Goal → plan/action/observation loop |
| Tools | No external action unless connected by an application | Can use functions, APIs, search, files, etc. |
| Decisions | Responds to the request | Chooses what to do next within its instructions |
| State | Uses the context supplied to it | Application can maintain state across steps |
| Errors | May return an incorrect answer | Can inspect tool errors/results and retry or change approach |
| Best fit | Single-step text tasks | Tasks needing tools, dependent steps, or actions |

### Example: checking an order

**LLM-only interaction**

```text
User: Where is my order?
LLM: I don't have access to your order information.
```

**Agent interaction**

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent / Orchestrator
    participant L as LLM
    participant T as Order API

    U->>A: Where is my order?
    A->>L: Interpret goal and available tools
    L-->>A: Call lookup_order(order_id)
    A->>T: lookup_order(...)
    T-->>A: Shipped + tracking details
    A->>L: Interpret tool result
    L-->>A: Compose answer
    A-->>U: Order status and tracking details
```

The key difference is not that the model's brain magically changes. The surrounding system gives it access to tools and a process for acting and checking results.

## 3. The three core components

### A. Model — the brain

The model is responsible for:

1. Understanding the user's goal.
2. Reasoning about what steps may be needed.
3. Deciding which tool to use and preparing its arguments.
4. Interpreting tool results.
5. Generating the final response.

**Important limitation:** a model can produce plausible but incorrect information. It does not automatically have live data, guaranteed computation, persistent memory, or the ability to act in external systems.

### B. Tools — the hands

Tools allow an agent to interact beyond text generation.

| Tool category | What it enables | Examples |
|---|---|---|
| Retrieve information | Read external or current data | Web search, database query, read a file |
| Take actions | Change something in another system | Send email, create ticket, deploy code |
| Compute / transform | Perform deterministic operations | Run code, calculate, transform data |

Tools are commonly exposed as functions with:

- A clear **name**
- A useful **description**
- A defined **parameter schema**
- An implementation that executes the operation

The model can decide **when** and **how** to call a tool, but the application executes it and should validate permissions and arguments.

**Without tools:** the system can only generate text from the context it has.  
**With tools:** it can retrieve information, compute, and perform permitted actions.

### C. Orchestration layer — the controller

The orchestration layer connects the model and tools into a functioning system. It manages:

1. **Agent loop:** Think → Act → Observe → Repeat.
2. **State management:** what has happened and what context is needed next.
3. **Error handling:** what to do when a tool call fails.
4. **Termination conditions:** when to stop and return a result.
5. **Guardrails:** safety checks, validation, permissions, and scope limits.

The simplest control flow:

```mermaid
flowchart TD
    A[Receive user goal] --> B[Send goal + tool definitions to model]
    B --> C{Model response}
    C -->|Final answer| D[Return response]
    C -->|Tool call| E[Validate tool call]
    E --> F[Execute tool]
    F --> G[Add tool result to context/state]
    G --> B
```

This think/act/observe loop is commonly associated with **ReAct** (Reasoning + Acting). The simplest implementation is a repeat loop; more sophisticated orchestration patterns add planning, delegation, approvals, and other controls.

## 4. Agent autonomy levels

Agent systems can be thought of as a spectrum. More autonomy generally means more capability and more complexity.

| Level | Name | Main capability | Example |
|---|---|---|---|
| 0 | Basic reasoning | Text in, text out; no tools | Basic Q&A chatbot |
| 1 | Connected problem-solver | Tool use; retrieval; simple actions | Order lookup assistant |
| 2 | Strategic agent | Multi-step planning, context, adaptation | Research or debugging agent |
| 3 | Collaborative multi-agent | Specialized agents delegate and coordinate | Developer, tester, and reviewer agents |
| 4 | Self-evolving agent | Uses outcomes over time to improve strategies | Adaptive operations agent |

### The progression

```mermaid
flowchart TD
    L0["Level 0<br/>Basic reasoning<br/>No tools"]
    L1["Level 1<br/>Connected problem-solver<br/>Tool use"]
    L2["Level 2<br/>Strategic agent<br/>Multi-step planning"]
    L3["Level 3<br/>Collaborative agents<br/>Delegation"]
    L4["Level 4<br/>Self-evolving<br/>Improvement over time"]
    L0 --> L1 --> L2 --> L3 --> L4
```

**Engineering principle:** start at the lowest level that solves the problem. Multi-agent or self-evolving architectures are not automatically better; they add coordination, evaluation, and operational complexity.

## 5. When should I use an agent?

Do not turn every LLM feature into an agent.

```mermaid
flowchart TD
    A[What does the task need?] --> B{External data or action needed?}
    B -->|No| C{Can the model answer from supplied context / knowledge?}
    C -->|Yes| D[Use a simple prompt]
    C -->|No| E[Consider retrieval / RAG]
    B -->|Yes| F{Is one tool call enough?}
    F -->|Yes| G[Simple function-calling workflow]
    F -->|No| H[Agent + orchestration]
```

### A simple prompt is usually enough when

- The task is one step.
- No external data or action is needed.
- The necessary information is already in the prompt or model knowledge.
- Low latency matters and an agent loop would add unnecessary round trips.

Examples: summarize a paragraph, explain TCP vs UDP, reformat JSON, draft a regex.

### Consider an agent when

- Steps depend on the results of earlier steps.
- External systems or current data are required.
- The system needs to take an action.
- The plan may change based on intermediate results.

Examples: investigate a bug, research several sources, check an order and send an update, review a PR and run tests.

### Important middle ground

If the task needs external information but only one retrieval step, a retrieval or function-calling workflow may be enough. It does not always need a fully autonomous agent.

## 6. Cost, latency, and reliability trade-offs

Every additional model call and tool round trip can add time and cost.

```mermaid
flowchart LR
    A[Single prompt] -->|one model interaction| B[Response]
    C[Multi-step agent] --> D[Model call 1]
    D --> E[Tool call]
    E --> F[Model call 2]
    F --> G[Tool call]
    G --> H[Model call 3]
    H --> I[Response]
```

| Dimension | What happens as steps increase? |
|---|---|
| Latency | More model/tool round trips can increase end-to-end time |
| Token usage | Each model call may include instructions, history, tool schemas, and results |
| Cost | More input/output tokens and tool execution can increase cost |
| Reliability | More transitions create more opportunities for errors, bad tool arguments, or unsupported conclusions |
| Debugging | More states and transitions make failures harder to reproduce |

The original lesson gives illustrative estimates: a model call may take around 1–10 seconds depending on model and prompt size; a five-step workflow may take around 15–30 seconds; agent workflows may use 10–50× the tokens of a single prompt. These are examples, **not universal performance guarantees**. Measure the actual model, prompts, tools, and workload.

### Reliability intuition

If every step has a chance of failure, adding dependent steps can reduce the chance that the entire workflow completes successfully without recovery. Retries, validation, checkpoints, and human approval can improve end-to-end reliability.

## 7. Real-world agent examples

### Customer support agent

1. User asks for an order update.
2. Agent calls the order lookup tool.
3. Tool returns shipment status.
4. Agent explains the result.
5. If requested and authorized, it may call an address-update tool.

**Typical level:** 1–2.

### Code assistant / bug investigation agent

1. Developer describes a bug.
2. Agent reads relevant source files.
3. Searches for related tests.
4. Forms a diagnosis.
5. Suggests a fix.
6. Optionally runs tests and inspects the results.

**Typical level:** 2.

### Research agent

1. Receives a research question.
2. Searches multiple sources.
3. Reads and extracts relevant information.
4. Cross-checks claims.
5. Produces a structured summary with citations.

**Typical level:** 2.

### DevOps incident response agent

1. Receives an alert.
2. Queries monitoring dashboards.
3. Checks recent deployments.
4. Inspects logs.
5. Correlates evidence.
6. Suggests a response and drafts an incident report.

**Typical level:** 2–3, depending on delegation and autonomy.

## 8. The new-hire analogy

Think of an agent as a new software engineer joining a team.

On day one, they need to:

- Read documentation.
- Use tools such as an IDE, terminal, and browser.
- Ask questions when something is unclear.
- Break down tasks.
- Check their work before declaring it done.
- Learn from mistakes and adjust.

An LLM alone is like a capable new hire who can talk but has no computer or access to the codebase. An agent is that same new hire with tools, context, and a process for doing and checking work.

## 9. Lesson 01 — quick revision

- An **agent** is a system that uses an LLM to reason and tools to act toward a goal.
- **Autonomy** is the key distinction: the agent can decide and execute next steps rather than only answer a prompt.
- The three core components are **model, tools, and orchestration**; state/memory supports continuity.
- The core loop is **Receive goal → Think → Act → Observe → Repeat → Finish**.
- Agents range from basic reasoning (Level 0) to self-evolving systems (Level 4).
- Start simple. Use an agent only when tools, multi-step reasoning, or actions justify the extra complexity.
- More steps can mean more latency, token cost, failure points, and debugging effort.

---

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

# How the two lessons connect

Lesson 01 explains the **whole agent system**. Lesson 02 explains the **model inside that system**.

```mermaid
flowchart TB
    U[User goal] --> O[Orchestration / controller]
    O --> M[LLM — Lesson 02]
    M -->|Tool call decision| O
    O --> T[Tools — Lesson 01]
    T -->|Tool result| O
    O --> S[State / context management]
    S --> O
    O -->|Repeat or finish| M
    O --> R[Final response]
```

| Lesson 01 question | Lesson 02 adds detail |
|---|---|
| What is an agent? | What is the model doing inside it? |
| What are the core components? | How does the model process and generate information? |
| What is the agent loop? | How does the model choose its next action? |
| When do we need an agent? | Which model and settings suit each step? |
| What are the cost and reliability trade-offs? | How do tokens, context, model choice, and sampling affect them? |

## One end-to-end example

**Request:** “Review this pull request, run relevant tests, and summarize any risks.”

1. **Goal received:** orchestration creates a run and tracks its state.
2. **Model interprets:** identifies that it needs the PR diff and test information.
3. **Tool call:** repository tool retrieves the diff.
4. **Observation:** the diff is added to the context.
5. **Model decides:** inspect relevant files and identify tests.
6. **Tool calls:** read files and run tests.
7. **Observation:** test output and code context return to the orchestrator.
8. **Model synthesizes:** prepares findings and distinguishes evidence from uncertainty.
9. **Validation:** application checks output shape and policy.
10. **Completion:** final review is returned; any write action requires appropriate authorization.

---

# Revision checklist

Use this after revisiting both lessons.

## Lesson 01 — Agents

- [ ] Can I explain the difference between an LLM and an agent?
- [ ] Can I name the model, tools, and orchestration responsibilities?
- [ ] Can I draw the Think → Act → Observe → Repeat loop?
- [ ] Can I explain Levels 0–4?
- [ ] Can I decide between a prompt, retrieval, function calling, and an agent?
- [ ] Can I explain why more steps can increase cost, latency, and failure opportunities?

## Lesson 02 — How agents think

- [ ] Can I explain next-token prediction?
- [ ] Can I distinguish tokens, context window, and attention?
- [ ] Can I explain CoT, ToT, and decomposition?
- [ ] Can I justify model routing for a multi-stage workflow?
- [ ] Can I write a structured system instruction?
- [ ] Can I explain temperature, Top-K, and Top-P?
- [ ] Can I describe how to ground and validate an LLM response?

## Self-test questions

Try answering these without looking at the notes:

1. What makes an agent different from a chatbot?
2. Why does an agent need an orchestration layer?
3. When would a single function call be better than an agent loop?
4. What is the difference between context and persistent memory?
5. Why can a five-step workflow cost more than a single prompt?
6. What is the difference between tokenization and attention?
7. When might you route a task to a smaller model?
8. Why is temperature not a reliability control?
9. What should happen if a tool returns an error?
10. How would you design a PR-review agent with evidence-based findings?

---

# Sources and notes

## Primary sources

- [Lesson 01 — What are AI Agents?](https://addyosmani.com/agents/01-what-are-ai-agents/)
- [Lesson 02 — How Agents Think](https://addyosmani.com/agents/02-how-agents-think/)
- [Agent Engineer — course overview](https://addyosmani.com/agents/)

## Notes on interpretation

- The concepts and examples are paraphrased for personal study; this is not a reproduction of the source lessons.
- Your handwritten notes are incorporated, including the new-hire analogy, agent components, controller responsibilities, autonomy levels, the single-prompt-vs-agent decision, and cost/latency/reliability trade-offs.
- Numerical latency and token multipliers are illustrative estimates from the source lesson, not universal guarantees.
- Some technical clarifications have been added for precision, especially around context vs persistent memory, prompt instructions vs application security, and sampling vs correctness.