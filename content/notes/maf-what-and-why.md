---
title: Microsoft Agent Framework - What and Why
topic: AI & .NET
tags: [maf, microsoft-agent-framework, ai-agent, dotnet]
date: 2026-12-17
---

Microsoft Agent Framework (MAF) is an open-source framework for building agents and multi-agent workflows in .NET and Python. It combines model reasoning, application context, tools, orchestration, and production hosting so a .NET app can move beyond a single chat request.

An [AI agent](/glossary/ai-agent) combines an [LLM](/glossary/llm) with context and tools and repeats "read context -> decide -> call a tool -> observe -> repeat" to pursue a goal. It is more flexible than fixed code, but also less predictable and usually slower and more expensive.

## Agents, chat calls, and workflows

| Approach | Who decides the next step | Flexibility | Predictability | Typical use |
| --- | --- | --- | --- | --- |
| Plain chat call | The model produces one response | Single request | Moderate | Q&A, rewriting, classification |
| Agent | The model decides when to use tools | High | Lower | Research, support, automation |
| Fixed workflow | Your graph or code | Controlled | Higher | Pipelines, approvals, known business steps |

Do not use an agent for a deterministic operation that normal C# can perform reliably. Use a single [IChatClient](/glossary/ichatclient) call for simple prompts and an agent only when tool use or multi-step decisions add value.

## The main pieces

- **Agents:** model-backed components that can receive instructions and use tools.
- **Workflows:** explicit graphs that connect plain code and agents through typed executors and edges.
- **Model clients:** provider implementations used through Microsoft.Extensions.AI abstractions.
- **Sessions:** per-conversation state, optionally backed by memory or persistence.
- **Context providers:** code that adds relevant context before an invocation.
- **Tools and middleware:** capabilities and cross-cutting behavior around model calls.
- **Hosting and observability:** APIs, endpoints, tracing, logging, metrics, and durable execution.

MAF builds on `IChatClient`, so Ollama, hosted providers, and the existing [Microsoft.Extensions.AI](/glossary/microsoft-extensions-ai) knowledge carry over. The framework is developed around the work of the Semantic Kernel and AutoGen teams as a successor/unifying foundation. Existing users should follow the official [Semantic Kernel migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-semantic-kernel/) and [AutoGen migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/) instead of guessing from preview samples.

## Where it fits

```mermaid
flowchart LR
    A["Your .NET app"] --> B["Microsoft Agent Framework"]
    B --> C["Microsoft.Extensions.AI IChatClient"]
    C --> D["Local Ollama"]
    C --> E["Hosted model provider"]
```

Good candidates include chat assistants, support bots, document helpers, code helpers, and internal automation. Honest limits include cost, latency, incorrect answers, prompt injection, tool-side errors, and reduced predictability. Evaluate important actions and keep a human approval path.

## Common mistakes

- Replacing ordinary C# validation or a deterministic function with an agent.
- Assuming that a fluent demo proves reliability or that evaluation is optional.
- Mixing preview examples with the current package API.

## Quick recap

- Agents combine a model, context, and tools in a repeating loop.
- Use plain code or one chat call unless flexible decisions or tools are necessary.
- MAF provides agents and workflows, with `IChatClient` at the provider boundary.
- The framework is open source and supports .NET and Python.
- Official current API examples are the source of truth.
