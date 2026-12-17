---
title: Hosting Microsoft Agent Framework with DI and Observability
topic: AI & .NET
tags: [maf, aspnet-core, di, observability, opentelemetry]
date: 2026-12-17
---

An agent can live in an ASP.NET Core service behind a minimal API, but sessions belong to users or conversations rather than the global application container. Register provider implementations and the agent through dependency injection, then pass per-request session state to runs.

## Registration shape

The provider's exact registration API changes. Keep provider construction in the composition root and inject an application service or `IChatClient` into endpoints.

```csharp
// Conceptual shape; check the current docs
builder.Services.AddSingleton<IChatClient, NotesChatClient>();
builder.Services.AddScoped<NotesAssistantService>();
```

Use [dependency injection](/notes/di-in-practice-aspnet-core.md) to keep provider choice out of controllers and tools. A stateless agent may be reusable, while an [agent session](/glossary/agent-session) is per user or request.

## API endpoint

Expose a minimal API with authentication, input limits, cancellation, and provider error mapping.

```csharp
// check the current docs
app.MapPost("/chat", async (
    NotesAssistantService service,
    ChatRequest request,
    CancellationToken cancellationToken) =>
{
    var response = await service.AnswerAsync(
        request.Message,
        cancellationToken);

    return Results.Ok(new { response = response.Text });
});
```

Streaming can use server-sent events or a provider-supported response stream. Exact ASP.NET Core mapping and MAF streaming APIs should follow the current hosting guide.

## Middleware and configuration

Middleware around `IChatClient` or the agent can add logging, caching, content filtering, rate limiting, and cost accounting. This is the pipeline idea behind [Decorator](/glossary/decorator-pattern.md).

Store model name, endpoint, and secret values through [configuration and logging](/notes/dotnet-configuration-and-logging.md) and the options pattern:

- development: Ollama endpoint and local model;
- production: hosted endpoint and credential;
- limits: timeout, token ceiling, and tool-call ceiling.

Switch implementations at startup by configuration rather than branching in endpoint code.

## Observability

Log with `ILogger` and correlate traces using [OpenTelemetry](/glossary/opentelemetry). A useful trace connects:

- user request;
- agent run;
- provider call;
- tool calls;
- retries;
- latency and token usage;
- errors.

Do not log full prompts or personal data by default. Emit metrics for cost, latency, tool failure, approval time, and session count.

## Hosting and cost

Options include containers, Azure services, Microsoft Foundry, and managed or durable execution for long-running agents. Check package lifecycle and deployment documentation rather than relying on a preview blog.

Protect cost and capacity with max tokens, max tool calls, wall-clock timeouts, caching, and provider rate-limit handling.

```mermaid
sequenceDiagram
    participant Browser as React browser
    participant API as ASP.NET Core API
    participant Agent
    participant Model
    participant Tool
    Browser->>API: POST chat + auth
    API->>Agent: RunAsync(session, message)
    Agent->>Model: IChatClient request
    Model-->>Agent: Tool call
    Agent->>Tool: Authorized call
    Tool-->>Agent: Result
    Agent-->>API: Response
    API-->>Browser: JSON or stream
```

## Common mistakes

- Using one global session for every user.
- No timeout or tool-call limit.
- Logging secrets or full private prompts.
- Publishing an agent endpoint without authentication.

## Quick recap

- Keep provider choice at the composition root.
- Reuse stateless services, not conversation sessions.
- Apply limits and authentication at the HTTP boundary.
- Use middleware for cross-cutting behavior.
- Trace agent, model, and tool activity without unsafe logging.
