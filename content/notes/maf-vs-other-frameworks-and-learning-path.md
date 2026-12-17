---
title: Microsoft Agent Framework Compared and a Learning Path
topic: AI & .NET
tags: [maf,  semantic-kernel, autogen, ichatclient, learning-path]
date: 2026-12-17
---

Choose an abstraction from the problem rather than from framework popularity. Plain C#, Microsoft.Extensions.AI, MAF, existing Semantic Kernel or AutoGen code, and LangGraph solve different parts of an AI application.

## Comparison

| Option | Main language or environment | Abstraction | Typical use |
| --- | --- | --- | --- |
| Plain code or loop | C# or Python | Custom control flow | Deterministic or tightly controlled work |
| Microsoft.Extensions.AI / `IChatClient` | .NET | Provider and chat abstraction | One chat request or reusable middleware |
| Microsoft Agent Framework | .NET and Python | Agents, tools, workflows, sessions | Production agent and workflow systems |
| Semantic Kernel | .NET and Python | Plugins, prompts, orchestration, agents | Existing SK applications |
| AutoGen | Primarily Python ecosystem | Agent and multi-agent runtime concepts | Existing multi-agent applications |
| LangChain / LangGraph | Primarily Python, also JavaScript | Components and graph orchestration | Python model and workflow applications |

This is intentionally general; feature matrices change. Microsoft describes Agent Framework as a successor/unifying foundation built with the Semantic Kernel and AutoGen communities. Existing migration work should use the official [Semantic Kernel migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-semantic-kernel/) and [AutoGen migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/).

## Decision flow

```mermaid
flowchart TD
    A["What do you need?"] --> B{"One model call?"}
    B -->|Yes| C["IChatClient"]
    B -->|No| D{"Fixed process?"}
    D -->|Yes| E["Workflow or plain code"]
    D -->|No| F{"Tools or multi-step decisions?"}
    F -->|Yes| G["Agent Framework agent"]
    F -->|No| C
    H["Existing code"] --> I{"Semantic Kernel or AutoGen?"}
    I -->|Yes| J["Check migration guide"]
```

## Learning path

```mermaid
flowchart LR
    A["C# basics"] --> B["Async and exceptions"]
    B --> C["Dependency injection"]
    C --> D["Ollama in terminal"]
    D --> E["IChatClient"]
    E --> F["First MAF agent"]
    F --> G["Tools"]
    G --> H["Sessions and RAG"]
    H --> I["Workflows"]
    I --> J["MCP"]
    J --> K["Hosting and observability"]
    K --> L["Testing and safety"]
```

Existing notes for this path include [async-await](/glossary/async-await), [DI](/notes/di-in-practice-aspnet-core.md), [Ollama REST API](/notes/ollama-rest-api.md), [IChatClient](/glossary/ichatclient), and [RAG](/notes/ollama-embeddings-and-rag-basics.md).

## Practice projects

- **Notes assistant:** retrieve relevant learning-site notes and answer with source names.
- **Git helper:** use a read-only repository tool and never allow shell commands.
- **Note summarizer workflow:** validate the note, summarize, then review.
- **Support-ticket classifier:** classify in C#, ask for approval only for account changes, and draft a response.
- **ASP.NET Core chat endpoint:** add authentication and streaming.

Official resources:

- [Microsoft Learn Agent Framework](https://learn.microsoft.com/en-us/agent-framework/)
- [Microsoft Agent Framework GitHub repository](https://github.com/microsoft/agent-framework)
- [.NET blog](https://devblogs.microsoft.com/dotnet/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## Common mistakes

- Starting with a multi-agent swarm before understanding one agent.
- Copying preview-package samples without checking the current API.
- Ignoring cost and safety because a prototype works in a demo.

## Quick recap

- Use plain C# or `IChatClient` for simple deterministic or one-shot work.
- Use MAF agents for tools and adaptive multi-step behavior.
- Use workflows for fixed, inspectable processes.
- Follow official migration guidance for existing frameworks.
- Learn in stages and measure each new abstraction.
