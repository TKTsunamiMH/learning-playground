---
term: IChatClient
fullName: Microsoft.Extensions.AI IChatClient
category: AI & .NET
tags: [dotnet, ai, abstraction, chat]
date: 2026-12-16
---

## In short
`IChatClient` is the Microsoft.Extensions.AI abstraction for sending chat messages and receiving normal or streaming model responses.

## What it means for a .NET Full Stack developer
Application code depends on `IChatClient` instead of a provider SDK. Provider implementations can be swapped through [Dependency Injection](/glossary/dependency-injection-di), and middleware can add logging, caching, tool invocation, or telemetry. See [IChatClient Anatomy](/notes/ichatclient-anatomy.md).

## Example
Inject `IChatClient` into an ASP.NET Core service or endpoint. Current method signatures use `IEnumerable<ChatMessage>` and `ChatOptions`; verify package versions in [Microsoft Learn](https://learn.microsoft.com/dotnet/api/microsoft.extensions.ai.ichatclient).

## Related terms
- [Microsoft.Extensions.AI](/glossary/microsoft-extensions-ai)
- [Ollama](/glossary/ollama)
- [Dependency Injection](/glossary/dependency-injection-di)
- [Chat Middleware](/glossary/chat-middleware)
