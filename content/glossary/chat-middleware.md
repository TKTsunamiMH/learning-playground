---
term: Chat Middleware
fullName: IChatClient Middleware
category: AI & .NET
tags: [dotnet, ai, middleware, pipeline]
date: 2026-12-18
---

## In short
Chat middleware is a wrapper around `IChatClient` that adds behavior to chat requests and responses.

## What it means for a .NET Full Stack developer
Middleware can log calls, cache responses, reduce history, invoke tools, configure options, or export telemetry. It uses the same [Decorator](/glossary/decorator-pattern.md) idea as HTTP middleware and [DelegatingHandler](/glossary/delegating-handler.md).

## Example
Compose logging and function-invoking clients with `ChatClientBuilder`, then build one outer `IChatClient` for application code.

## Related terms
- [IChatClient](/glossary/ichatclient)
- [Delegating Chat Client](/glossary/delegating-handler)
- [Function Invocation](/glossary/function-invocation)
