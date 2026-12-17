---
term: AI Agent
fullName: AI Agent System
category: AI & .NET
tags: [ai, automation, tools, orchestration]
date: 2026-12-17
---

## In short
An AI agent combines an [LLM](/glossary/llm) with context and tools to pursue a goal through repeated model decisions.

## What it means for a .NET Full Stack developer
The loop is read context, decide, call a tool, observe the result, and repeat. An agent should have scoped permissions, bounded steps, session state, error handling, and observability.

Use plain C# or one chat call for deterministic work. Use an agent when the model must choose among tools or adapt a multi-step process. Keep approval for risky actions.

## Example
NotesAssistant reads a question, searches relevant notes, returns grounded context, and cites the source note.

## Related terms
- [Microsoft Agent Framework](/glossary/microsoft-agent-framework)
- [Tool Calling](/glossary/tool-calling)
- [Agent Session](/glossary/agent-session)
- [Semantic Kernel](/glossary/semantic-kernel)
- [RAG](/glossary/rag)

