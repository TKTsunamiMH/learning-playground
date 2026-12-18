---
term: Microsoft.Extensions.AI
fullName: Microsoft.Extensions.AI
category: AI & .NET AI
tags: [dotnet, ai, abstractions]
date: 2026-10-29
---

## In short
Microsoft.Extensions.AI is a .NET library set that provides common AI abstractions and middleware. `IChatClient` is the chat abstraction.

## What it means for a .NET Full Stack developer
The abstractions package contains interfaces and core types for provider implementations and libraries. The main package provides builder and middleware helpers for applications. Provider-specific packages or custom clients supply the `IChatClient` implementation.

## Example
Register an `IChatClient` through DI and compose it with `ChatClientBuilder`, middleware, or a provider adapter.

## Related terms
- [Semantic Kernel](/glossary/semantic-kernel)
- [Azure OpenAI](/glossary/azure-openai)
- [Dependency Injection (DI)](/glossary/dependency-injection-di)
- [IChatClient](/glossary/ichatclient)
