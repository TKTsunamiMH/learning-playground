---
term: AI Gateway
fullName: AI API Gateway
category: AI & .NET
tags: [dotnet, ai, gateway, provider]
date: 2026-12-18
---

## In short
An AI gateway is an internal HTTP service that routes, secures, observes, or transforms requests to one or more AI providers.

## What it means for a .NET Full Stack developer
The gateway can centralize credentials, rate limits, policy checks, auditing, model routing, and provider differences. Applications can implement an internal `IChatClient` adapter that calls the gateway through `HttpClient`, or use a provider package behind the gateway.

## Example
The application sends `IChatClient.GetResponseAsync` to a custom client. The client posts chat history to `/chat`, checks status codes, and maps the result to `ChatResponse`.

## Related terms
- [IChatClient](/glossary/ichatclient)
- [API](/glossary/api)
- [REST](/glossary/rest)
