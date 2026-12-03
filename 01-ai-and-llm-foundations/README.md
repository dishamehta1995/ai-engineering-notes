# 01 — AI and LLM Foundations

## Source lessons
- [01 — What are AI Agents?](./source-lessons/01-what-are-ai-agents.md)
- [02 — How Agents Think](./source-lessons/02-how-agents-think.md)

## Concept notes
- [01 — LLM as a Reasoning Engine](./concept-notes/01-llm-as-a-reasoning-engine.md)

## Revision
- [Foundations cheat sheet](./revision/foundations-cheatsheet.md)
- [Foundations quiz](./revision/foundations-quiz.md)

## How the lessons connect

Lesson 01 explains the whole agent system. Lesson 02 zooms in on the LLM inside that system: how it processes context, proposes next steps, and generates outputs. Together, they connect the agent's model, tools, orchestration, and state into one execution loop.

```mermaid
flowchart TB
  U[User goal] --> O[Orchestration / controller]
  O --> M[LLM reasoning engine]
  M -->|Tool call decision| O
  O --> T[Tools]
  T -->|Tool result| O
  O --> S[State / context]
  S --> O
  O --> R[Final response]
```
