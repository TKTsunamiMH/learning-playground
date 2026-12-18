---
title: IChatClient Anatomy
topic: AI & .NET
tags: [dotnet, ai, ichatclient, microsoft-extensions-ai]
date: 2026-12-18
---

`IChatClient` is the common chat-model abstraction in Microsoft.Extensions.AI. Application code can send messages and receive text or structured updates without depending directly on a provider SDK. It follows [programming to an interface](/notes/csharp-programming-to-an-interface.md), and is an [Adapter](/glossary/adapter-pattern.md)-style boundary behind [Strategy](/glossary/strategy-pattern.md) and [Dependency Injection](/notes/di-in-practice-aspnet-core.md).

## Packages

The package split is application-facing rather than provider-facing:

- `Microsoft.Extensions.AI.Abstractions` contains interfaces and types such as `IChatClient`, `ChatMessage`, `ChatOptions`, and `ChatResponse`.
- `Microsoft.Extensions.AI` contains the pipeline and middleware helpers such as `ChatClientBuilder` and `UseFunctionInvocation`.

A client implementation or reusable library should normally reference abstractions only. An application that composes middleware should reference the main package too. Exact package availability can change, so check the current Microsoft Learn and NuGet pages.

```xml
<!-- check the current docs -->
<PackageReference Include="Microsoft.Extensions.AI.Abstractions" />
<PackageReference Include="Microsoft.Extensions.AI" />
```

## Members

These are the stable names and signatures in the current API documentation.

| Member | Purpose |
| --- | --- |
| `Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = default, CancellationToken cancellationToken = default)` | Sends the full conversation and returns a complete response |
| `IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(...)` | Sends the conversation and yields response updates |
| `object? GetService(Type serviceType, object? serviceKey = null)` | Returns a client-provided service or metadata for a compatible type/key |
| `void Dispose()` | Releases resources owned by the client |

The parameter name and types of early preview samples may differ. Do not assume an overload from memory; inspect the installed package and [IChatClient API documentation](https://learn.microsoft.com/dotnet/api/microsoft.extensions.ai.ichatclient).

## Core types

| Type | Role |
| --- | --- |
| `ChatMessage` | A role plus ordered `AIContent` items |
| `ChatRole` | `System`, `User`, `Assistant`, or `Tool` |
| `TextContent` | Plain text |
| `FunctionCallContent` | A model-requested function call |
| `FunctionResultContent` | The result returned for a function call |
| `ChatOptions` | Request settings such as `ModelId`, `Temperature`, `MaxOutputTokens`, `StopSequences`, and `Tools` |
| `ChatResponse` | One or more messages, text, usage, finish reason, and model metadata |
| `ChatResponseUpdate` | A piece of a streamed response |

```mermaid
classDiagram
    IChatClient --> ChatMessage
    IChatClient --> ChatOptions
    IChatClient --> ChatResponse
    IChatClient --> ChatResponseUpdate
    ChatMessage --> ChatRole
    ChatMessage --> AIContent
    AIContent <|-- TextContent
    AIContent <|-- FunctionCallContent
    AIContent <|-- FunctionResultContent
    ChatResponse --> ChatMessage
    ChatResponseUpdate --> AIContent
```

Providers do not retain chat history automatically. The application sends the conversation list again on every call, as in the [Ollama REST API note](/notes/ollama-rest-api.md).

## Common short helpers

The abstractions package includes string and single-message overloads for common calls, plus conversion helpers for streamed updates. The exact overload set varies by package version.

```csharp
// check the current docs
ChatResponse response =
    await chatClient.GetResponseAsync("Explain C# interfaces.");

IAsyncEnumerable<ChatResponseUpdate> updates =
    chatClient.GetStreamingResponseAsync("Explain streaming.");

ChatResponse combined = await updates.ToChatResponseAsync();
history.AddRange(combined.Messages);
```

Package: `Microsoft.Extensions.AI.Abstractions`.

## Common mistakes

- Creating provider-specific request types throughout application code.
- Assuming `ChatResponse.Text` exists in an older or different abstraction package.
- Mutating shared message or options instances while calls run concurrently.

## Quick recap

- `IChatClient` is the provider-independent chat boundary.
- Abstractions define the types; the main package adds pipeline helpers.
- A response is complete, while a streaming update is incremental.
- Send conversation history explicitly on every call.

Official reference: [Microsoft Learn - Microsoft.Extensions.AI](https://learn.microsoft.com/dotnet/ai/) and [dotnet/extensions](https://github.com/dotnet/extensions).
