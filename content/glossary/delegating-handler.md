---
term: DelegatingHandler
fullName: HttpClient DelegatingHandler
category: .NET
tags: [dotnet, httpclient, middleware, pipeline]
date: 2026-12-18
---

## In short
A `DelegatingHandler` wraps an inner HTTP handler and can add behavior to an `HttpClient` request pipeline.

## What it means for a .NET Full Stack developer
Use handlers for authentication, logging, retries, policy headers, and tracing. This is the HTTP equivalent of a [DelegatingChatClient](/glossary/chat-middleware). The handler should be registered once and use `HttpClientFactory` lifetimes.

## Example
```csharp
// Conceptual pipeline:
// AuthenticationHandler -> LoggingHandler -> HTTP transport
```

## Related terms
- [Chat Middleware](/glossary/chat-middleware)
- [Pipeline](/glossary/pipeline)
- [Http and REST](/glossary/http-https)
