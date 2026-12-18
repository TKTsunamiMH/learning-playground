---
title: Consuming IChatClient
topic: AI & .NET
tags: [dotnet, ai, ichatclient, streaming, consumption]
date: 2026-12-18
---

Application code should use `IChatClient` as a service boundary, keep provider construction at the composition root, and pass a request cancellation token. Provider setup is covered in [Ollama with C# and HttpClient](/notes/ollama-with-csharp-and-httpclient.md) and [Ollama with .NET AI Libraries](/notes/ollama-with-dotnet-ai-libraries.md).

## Send a message

The exact provider constructor or Ollama package name can change. Verify it against current docs before compiling.

```csharp
// check the current docs
ChatResponse response =
    await chatClient.GetResponseAsync("Explain C# interfaces.");

Console.WriteLine(response.Text);
```

Package: `Microsoft.Extensions.AI.Abstractions`.

For a conversation, add a system message and user message explicitly:

```csharp
// check the current docs
IReadOnlyList<ChatMessage> messages =
[
    new(ChatRole.System, "Answer briefly."),
    new(ChatRole.User, "Why use interfaces?")
];

ChatResponse response =
    await chatClient.GetResponseAsync(messages);
Console.WriteLine(response.Text);
```

## Streaming and cancellation

```csharp
// check the current docs
await foreach (ChatResponseUpdate update in
    chatClient.GetStreamingResponseAsync("Explain async and await.",
        cancellationToken: cancellationToken))
{
    Console.Write(update.Text);
}

ChatResponse combined = await chatClient
    .GetStreamingResponseAsync("Explain async and await.",
        cancellationToken: cancellationToken)
    .ToChatResponseAsync(cancellationToken);
```

Package: `Microsoft.Extensions.AI.Abstractions`.

`ChatOptions` overrides request settings such as `ModelId`, `Temperature`, and `MaxOutputTokens`. Provider-specific configured defaults may fill values not supplied.

```csharp
ChatOptions options = new()
{
    MaxOutputTokens = 300,
    Temperature = 0.2f
};

ChatResponse response =
    await chatClient.GetResponseAsync("Summarize records.", options);
```

Usage, when returned, is available through `ChatResponse.Usage`; a provider may omit it or expose provider-specific fields. Do not assume token counts exist.

## Console history

```csharp
// check the current docs
var history = new List<ChatMessage>
{
    new(ChatRole.System, "Answer briefly and clearly.")
};

while (true)
{
    Console.Write("You: ");
    string? input = Console.ReadLine();
    if (string.IsNullOrWhiteSpace(input))
        break;

    history.Add(new(ChatRole.User, input));
    ChatResponse response =
        await chatClient.GetResponseAsync(history, cancellationToken: cancellationToken);

    history.AddRange(response.Messages);
    Console.WriteLine($"Assistant: {response.Text}");
}
```

Lists and history are [C# List basics](/notes/csharp-lists.md). Limit history by message count or an estimated token budget, or use a reducer service. Keep the system message and remove or summarize older turns.

## Errors and flow

```mermaid
sequenceDiagram
    participant App
    participant IChatClient
    participant Provider
    participant Model
    App->>IChatClient: Send messages and options
    IChatClient->>Provider: Provider request
    Provider->>Model: Prompt
    Model-->>Provider: Response or stream
    Provider-->>IChatClient: ChatResponse
    IChatClient-->>App: Text or updates
```

Translate provider failures into useful application exceptions: unreachable provider, timeout, cancellation, authentication, or rate limit. Follow [exception handling](/notes/csharp-exceptions-basics.md) and pass cancellation through every async layer.

## Common mistakes

- Creating a chat client for every request instead of reusing a thread-safe singleton.
- Forgetting cancellation or using `.Result`.
- Letting history grow forever without a token or message limit.

## Quick recap

- Send a string for the common case or an explicit message list.
- Stream through `IAsyncEnumerable<ChatResponseUpdate>`.
- Pass cancellation and set options per request.
- Bound conversation history.
- Treat usage and provider capabilities as optional.
