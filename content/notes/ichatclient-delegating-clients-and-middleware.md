---
title: Delegating Chat Clients and Middleware
topic: AI & .NET
tags: [dotnet, ai, ichatclient, middleware, decorator]
date: 2026-12-18
---

A delegating chat client wraps another `IChatClient` and adds behavior before or after one chat call. This is the [Decorator pattern](/glossary/decorator-pattern.md), similar to a [DelegatingHandler](/glossary/delegating-handler.md) in `HttpClient` pipelines.

## DelegatingChatClient

`Microsoft.Extensions.AI.Abstractions` provides `DelegatingChatClient(IChatClient innerClient)`, `InnerClient`, pass-through normal and streaming methods, `GetService`, and disposal behavior. Override only the method you change.

```csharp
// check the current docs
using Microsoft.Extensions.AI;

public sealed class TimingChatClient : DelegatingChatClient
{
    private readonly ILogger<TimingChatClient> logger;

    public TimingChatClient(
        IChatClient innerClient,
        ILogger<TimingChatClient> logger)
        : base(innerClient)
    {
        this.logger = logger;
    }

    public override async Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default)
    {
        long started = Stopwatch.GetTimestamp();
        try
        {
            return await base.GetResponseAsync(
                messages, options, cancellationToken);
        }
        finally
        {
            logger.LogInformation(
                "Chat call took {ElapsedMs} ms",
                Stopwatch.GetElapsedTime(started).TotalMilliseconds);
        }
    }

    public override async IAsyncEnumerable<ChatResponseUpdate>
        GetStreamingResponseAsync(
            IEnumerable<ChatMessage> messages,
            ChatOptions? options = null,
            [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        long started = Stopwatch.GetTimestamp();
        try
        {
            await foreach (ChatResponseUpdate update in base.GetStreamingResponseAsync(
                messages, options, cancellationToken).WithCancellation(cancellationToken))
            {
                yield return update;
            }
        }
        finally
        {
            logger.LogInformation(
                "Chat stream completed after {ElapsedMs} ms",
                Stopwatch.GetElapsedTime(started).TotalMilliseconds);
        }
    }
}
```

Packages: `Microsoft.Extensions.AI.Abstractions` and `Microsoft.Extensions.Logging.Abstractions`. Check the installed override signatures.

## Policy middleware

This policy adds a system message and clones the history list instead of mutating caller-owned messages.

```csharp
// check the current docs
public sealed class PolicyChatClient : DelegatingChatClient
{
    private const string SystemInstruction =
        "Answer briefly. Do not invent facts.";

    public PolicyChatClient(IChatClient innerClient) : base(innerClient) { }

    public override Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default) =>
        base.GetResponseAsync(
            AddPolicy(messages), options, cancellationToken);

    private static IReadOnlyList<ChatMessage> AddPolicy(
        IEnumerable<ChatMessage> messages)
    {
        var copy = messages.Select(message => message.Clone()).ToList();
        if (!copy.Any(message => message.Role == ChatRole.System))
            copy.Insert(0, new(ChatRole.System, SystemInstruction));
        return copy;
    }
}
```

For real content safety, use a dedicated policy service. Prompt text is not a security boundary.

## Compose with ChatClientBuilder

`Microsoft.Extensions.AI` provides `ChatClientBuilder`. The first `Use` added is the outermost middleware.

```csharp
// check the current docs
IChatClient pipeline = new ChatClientBuilder(providerClient)
    .Use(inner => new TimingChatClient(inner, logger))
    .Use(inner => new PolicyChatClient(inner))
    .Build(serviceProvider);
```

Packages: `Microsoft.Extensions.AI` and `Microsoft.Extensions.AI.Abstractions`.

```mermaid
sequenceDiagram
    participant App
    participant Timing
    participant Policy
    participant Provider
    App->>Timing: Request
    Timing->>Policy: Request
    Policy->>Provider: Modified request
    Provider-->>Policy: Response
    Policy-->>Timing: Response
    Timing-->>App: Response
```

The builder also offers lambda overloads that receive the next client; use the overload that matches the installed API. Built-in middleware includes function invocation, caching, logging, and OpenTelemetry clients. Telemetry and logging are commonly outer; function invocation may sit near the provider. Check the recommended order in current docs.

## Common mistakes

- Implementing only the normal response and leaving streaming unwrapped.
- Reversing the pipeline order and expecting the first `Use` to be innermost.
- Mutating caller-provided message lists or doing slow synchronous work.

## Quick recap

- Derive from `DelegatingChatClient` for reusable wrappers.
- Override both normal and streaming methods when behavior applies to both.
- The first builder stage is outermost.
- Built-in middleware covers caching, logging, telemetry, and function invocation.
