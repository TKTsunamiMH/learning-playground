---
term: IChatClient
fullName: Microsoft.Extensions.AI IChatClient
category: AI & .NET
tags: [dotnet, ai, abstraction, chat]
date: 2026-12-16
---

## In short
`IChatClient` is a .NET abstraction for sending chat requests and receiving model responses.

## What it means for a .NET Full Stack developer
Application code can depend on the interface instead of a provider SDK. A local Ollama implementation can be used during development and a hosted implementation in production through dependency injection.

## Example
Inject `IChatClient` into an ASP.NET Core endpoint and use it for chat. Verify package versions and exact APIs in Microsoft Learn.

## Related terms
- [Microsoft.Extensions.AI](/glossary/microsoft-extensions-ai)
- [Ollama](/glossary/ollama)
- [Dependency Injection](/glossary/dependency-injection-di)
