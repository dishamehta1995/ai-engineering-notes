> Source lesson notes — paraphrased for personal study.
> Primary source: https://addyosmani.com/agents/01-what-are-ai-agents/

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
