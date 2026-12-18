---
title: Implement a Custom IChatClient
topic: AI & .NET
tags: [dotnet, ai, ichatclient, httpclient, custom-provider]
date: 2026-12-18
---

Implement `IChatClient` when a provider or internal gateway has no maintained adapter. Prefer an existing provider package for hosted providers and [Ollama with C# and HttpClient](/notes/ollama-with-csharp-and-httpclient.md) for a complete local HTTP example. The custom client below uses the Ollama `/api/chat` shape and the injected `HttpClient` pattern.

## Complete example

> **check the current docs:** package APIs and Ollama fields can change. This example uses `Microsoft.Extensions.AI.Abstractions` for `IChatClient` types and `System.Net.Http` plus `System.Text.Json`.

```csharp
// check the current docs
using System.Net.Http.Json;
using System.Runtime.CompilerServices;
using System.Text.Json.Serialization;
using Microsoft.Extensions.AI;

public sealed record ChatRequest(
    [property: JsonPropertyName("model")] string Model,
    [property: JsonPropertyName("messages")] IReadOnlyList<ChatRequestMessage> Messages,
    [property: JsonPropertyName("stream")] bool Stream,
    [property: JsonPropertyName("temperature")] float? Temperature);

public sealed record ChatRequestMessage(
    [property: JsonPropertyName("role")] string Role,
    [property: JsonPropertyName("content")] string Content);

public sealed record OllamaChatResponse(
    [property: JsonPropertyName("message")] OllamaChatMessage Message,
    [property: JsonPropertyName("done")] bool Done);

public sealed record OllamaChatMessage(
    [property: JsonPropertyName("role")] string Role,
    [property: JsonPropertyName("content")] string Content);

public sealed record OllamaStreamResponse(
    [property: JsonPropertyName("message")] OllamaChatMessage? Message,
    [property: JsonPropertyName("done")] bool Done);

public sealed class OllamaChatClient : IChatClient
{
    private readonly HttpClient httpClient;
    private readonly string model;

    public OllamaChatClient(HttpClient httpClient, string model)
    {
        ArgumentNullException.ThrowIfNull(httpClient);
        this.model = model ?? throw new ArgumentNullException(nameof(model));
        if (string.IsNullOrWhiteSpace(model))
            throw new ArgumentException("A model name is required.", nameof(model));
        this.httpClient = httpClient;
    }

    public async Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(messages);

        ChatRequest request = new(
            options?.ModelId ?? model,
            messages.Select(MapMessage).ToArray(),
            false,
            options?.Temperature);

        using HttpResponseMessage response = await httpClient.PostAsJsonAsync(
            "/api/chat", request, cancellationToken);
        await EnsureSuccessAsync(response, cancellationToken);

        OllamaChatResponse? providerResponse =
            await response.Content.ReadFromJsonAsync<OllamaChatResponse>(cancellationToken);
        ChatMessage answer = new(
            ChatRole.Assistant,
            providerResponse?.Message.Content ?? string.Empty);

        return new ChatResponse(answer);
    }

    public async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(messages);

        ChatRequest request = new(
            options?.ModelId ?? model,
            messages.Select(MapMessage).ToArray(),
            true,
            options?.Temperature);

        using HttpRequestMessage httpRequest = JsonContent.Create(request).CreateHttpRequest();
        using HttpResponseMessage response = await httpClient.SendAsync(
            httpRequest, HttpCompletionOption.ResponseHeadersRead, cancellationToken);
        await EnsureSuccessAsync(response, cancellationToken);

        await using Stream stream =
            await response.Content.ReadAsStreamAsync(cancellationToken);
        using var reader = new StreamReader(stream);

        while (await reader.ReadLineAsync(cancellationToken) is { } line)
        {
            cancellationToken.ThrowIfCancellationRequested();
            if (string.IsNullOrWhiteSpace(line))
                continue;

            OllamaStreamResponse? update =
                System.Text.Json.JsonSerializer.Deserialize<OllamaStreamResponse>(line);
            if (update?.Message is not null)
            {
                yield return new ChatResponseUpdate(
                    ChatRole.Assistant,
                    update.Message.Content);
            }
        }
    }

    public object? GetService(Type serviceType, object? serviceKey = null)
    {
        ArgumentNullException.ThrowIfNull(serviceType);
        return serviceType == typeof(IChatClient) ? this : null;
    }

    public void Dispose()
    {
        // The injected HttpClient is owned by HttpClientFactory or the caller.
    }

    private static ChatRequestMessage MapMessage(ChatMessage message) =>
        new(message.Role == ChatRole.System ? "system"
            : message.Role == ChatRole.Assistant ? "assistant"
            : "user",
            message.Text);

    private static async Task EnsureSuccessAsync(
        HttpResponseMessage response,
        CancellationToken cancellationToken)
    {
        if (response.IsSuccessStatusCode)
            return;

        string details = await response.Content.ReadAsStringAsync(cancellationToken);
        throw new HttpRequestException(
            $"Provider returned {(int)response.StatusCode}: {details}",
            null,
            response.StatusCode);
    }
}

public static class JsonContentExtensions
{
    public static HttpRequestMessage CreateHttpRequest(this JsonContent content) =>
        new(HttpMethod.Post, "/api/chat") { Content = content };
}
```

The example does not dispose an injected `HttpClient`. Add provider request records and JSON names in the project rather than changing the framework types. Usage and finish reason may not be available from this provider response, so leave them unset unless current provider data confirms them.

```mermaid
flowchart LR
    A["GetResponseAsync"] --> B["Map ChatMessages"]
    B --> C["POST /api/chat"]
    C --> D["Check status"]
    D --> E["Map response"]
    E --> F["ChatResponse"]
```

```mermaid
flowchart LR
    A["GetStreamingResponseAsync"] --> B["Map history"]
    B --> C["ResponseHeadersRead"]
    C --> D["Read JSON lines"]
    D --> E["Yield ChatResponseUpdate"]
```

Tool calls and tool results are `FunctionCallContent` and `FunctionResultContent` content in messages. A custom provider client maps only the provider representation and passes tool content through. Automatic invocation belongs to [function-invoking middleware](/notes/ichatclient-tools-and-function-invocation.md), not the provider client.

## Common mistakes

- Creating and disposing an `HttpClient` inside each call.
- Storing conversation history as mutable client state.
- Returning provider JSON as text or swallowing provider errors.

## Quick recap

- Implement only when no maintained adapter exists.
- Inject `HttpClient` and configuration.
- Map roles, content, options, response text, and provider metadata.
- Implement streaming separately and pass cancellation.
- Keep the client stateless and thread-safe.
