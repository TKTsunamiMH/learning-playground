---
title: Ollama with .NET AI Libraries
topic: AI & .NET
tags: [ollama, microsoft-extensions-ai, ichatclient, semantic-kernel]
date: 2026-12-16
---

A library abstraction keeps application code from depending directly on an HTTP response shape or provider SDK. The name and construction API can change, so verify package versions against current [Microsoft Learn documentation](https://learn.microsoft.com/dotnet/ai/).

## Options

- **Microsoft.Extensions.AI** provides abstractions such as `IChatClient` for chat operations and middleware for a chat pipeline.
- **OllamaSharp** is a community Ollama client that can provide chat behavior for abstractions. Check the package and adapter version before compiling.
- **Semantic Kernel** provides orchestration and can connect to providers through a supported Ollama integration. Connector availability and API names vary.

An abstraction follows [interfaces](/notes/csharp-interfaces-basics.md), [dependency injection](/notes/di-in-practice-aspnet-core.md), and design patterns similar to [Adapter](/glossary/adapter-pattern.md) or [Strategy](/glossary/strategy-pattern.md). Register different implementations behind `IChatClient`.

## Conceptual IChatClient use

```csharp
IReadOnlyList<ChatMessage> messages =
[
    new(ChatRole.System, "Answer briefly."),
    new(ChatRole.User, "Explain C# interfaces.")
];

ChatResponse response = await chatClient.GetResponseAsync(messages);
Console.WriteLine(response.Text);
```

Streaming, package names, constructors, and role classes differ by package version. Check the current documentation before copying the registration or construction code:

```csharp
// Register an implementation behind IChatClient in ASP.NET Core.
builder.Services.AddSingleton<IChatClient, /* Ollama implementation */>();
app.MapPost("/chat", async (
    IChatClient chatClient,
    string prompt,
    CancellationToken cancellationToken) =>
{
    ChatResponse response =
        await chatClient.GetResponseAsync(prompt, cancellationToken);
    return Results.Text(response.Text);
});
```

This is a structure example rather than a copy-paste implementation.

## Pipeline middleware

A library pipeline can decorate `IChatClient` with logging, caching, retry, or telemetry. This is conceptually similar to the [Decorator pattern](/glossary/decorator-pattern.md).

## Raw HTTP versus a library

| Approach | Good for | Trade-off |
| --- | --- | --- |
| Raw HttpClient | Learning and minimal dependencies | You own request types and error handling |
| Abstraction library | Provider swaps and reusable application code | Package APIs and versions must be managed |

```mermaid
flowchart LR
    A["Application code"] --> B["IChatClient"]
    B --> C["Ollama implementation"]
    B --> D["Hosted model implementation"]
```

## Common mistakes

- Depending on provider-specific classes throughout the application.
- Copying package setup from an old sample.
- Ignoring package versions and breaking changes.

## Quick recap

- Prefer abstractions when provider replacement is likely.
- Verify OllamaSharp and Microsoft.Extensions.AI APIs before compiling.
- Middleware can decorate the chat pipeline.
- Keep provider-specific registration at the composition root.
