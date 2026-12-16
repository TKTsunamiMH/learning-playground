---
title: Ollama with C# and HttpClient
topic: AI & .NET
tags: [ollama, csharp, httpclient, aspnet-core]
date: 2026-12-16
---

You can call Ollama with the BCL and no extra package. These examples target modern C# and .NET 10 (`net10.0`) and use `System.Text.Json`, [records](/notes/csharp-records), and [async/await](/notes/csharp-async-await-basics.md).

## Chat request

Replace `MODEL_NAME` with a model you have pulled. Endpoint fields may evolve; check the current Ollama API docs.

```csharp
using System.Net.Http.Json;

public record ChatMessage(string Role, string Content);
public record ChatRequest(string Model, IReadOnlyList<ChatMessage> Messages, bool Stream);
public record ChatResponse(ChatMessage Message, bool Done);

public static class Program
{
    public static async Task Main()
    {
        using var client = new HttpClient
        {
            BaseAddress = new Uri("http://localhost:11434"),
            Timeout = TimeSpan.FromMinutes(5)
        };

        var history = new List<ChatMessage>
        {
            new("system", "Answer briefly and clearly.")
        };

        try
        {
            while (true)
            {
                Console.Write("You: ");
                string? input = Console.ReadLine();
                if (string.IsNullOrWhiteSpace(input))
                    break;

                history.Add(new("user", input));
                string answer = await ChatAsync(client, history);
                history.Add(new("assistant", answer));
                Console.WriteLine($"Assistant: {answer}");
            }
        }
        catch (HttpRequestException)
        {
            Console.Error.WriteLine(
                "Could not reach Ollama. Start the server and verify it runs on port 11434.");
        }
    }

    private static async Task<string> ChatAsync(
        HttpClient client,
        IReadOnlyList<ChatMessage> history)
    {
        ChatRequest request = new(
            "MODEL_NAME",
            history,
            false);

        using HttpResponseMessage response =
            await client.PostAsJsonAsync("/api/chat", request);

        if (!response.IsSuccessStatusCode)
        {
            string details = await response.Content.ReadAsStringAsync();
            throw new HttpRequestException(
                $"Ollama returned {(int)response.StatusCode}: {details}");
        }

        ChatResponse? result =
            await response.Content.ReadFromJsonAsync<ChatResponse>();

        return result?.Message.Content ?? "";
    }
}
```

This complete console example is net10-compatible and requires replacing `MODEL_NAME`
with a model already available locally. See [Ollama installation](/notes/ollama-installation-and-first-run).

The smaller method below is useful as a building block:

```csharp
using System.Net.Http.Json;

public record ChatMessage(string Role, string Content);
public record ChatRequest(string Model, IReadOnlyList<ChatMessage> Messages, bool Stream);
public record ChatResponse(ChatMessage Message, bool Done);

async Task<string> ChatAsync(
    HttpClient client,
    IReadOnlyList<ChatMessage> history,
    CancellationToken cancellationToken)
{
    ChatRequest request = new(
        "MODEL_NAME",
        history,
        false);

    using HttpResponseMessage response =
        await client.PostAsJsonAsync("/api/chat", request, cancellationToken);

    response.EnsureSuccessStatusCode();
    ChatResponse? result =
        await response.Content.ReadFromJsonAsync<ChatResponse>(cancellationToken);

    return result?.Message.Content ?? "";
}
```

The complete app should use one `HttpClient` with a base address such as `http://localhost:11434`, and handle `HttpRequestException` plus non-success status codes. See [exception handling](/notes/csharp-exceptions-basics.md).

## Streaming

Use `ResponseHeadersRead` and read one JSON object per line. This shape depends on the current API.

```csharp
using var response = await client.PostAsJsonAsync(
    "/api/chat",
    new ChatRequest("MODEL_NAME",
        [new ChatMessage("user", "Write a short summary")], true),
    HttpCompletionOption.ResponseHeadersRead,
    cancellationToken);

response.EnsureSuccessStatusCode();
await using Stream stream = await response.Content.ReadAsStreamAsync(cancellationToken);
using var reader = new StreamReader(stream);

while (await reader.ReadLineAsync(cancellationToken) is { } line)
{
    if (string.IsNullOrWhiteSpace(line))
        continue;

    ChatResponse? chunk =
        JsonSerializer.Deserialize<ChatResponse>(line);
    Console.Write(chunk?.Message.Content);
}
```

## Console chat history

```csharp
var history = new List<ChatMessage>
{
    new("system", "Answer briefly and clearly.")
};

while (true)
{
    Console.Write("You: ");
    string? input = Console.ReadLine();
    if (string.IsNullOrWhiteSpace(input))
        break;

    history.Add(new("user", input));
    string answer =
        await ChatAsync(client, history, CancellationToken.None);
    history.Add(new("assistant", answer));
    Console.WriteLine($"Assistant: {answer}");
}
```

Use `CancellationToken.None` only for a short sample. Real applications pass a request-scoped cancellation token.

## Configuration and ASP.NET Core

Store the base address and model in `appsettings.json`, bind an options record, and inject a typed client. This follows the [.NET configuration](/notes/dotnet-configuration-and-logging.md) and [DI notes](/notes/di-in-practice-aspnet-core.md).

```json
{
  "Ollama": {
    "BaseAddress": "http://localhost:11434",
    "Model": "MODEL_NAME"
  }
}
```

Register `IHttpClientFactory` or a typed HttpClient in the DI container. In Docker Compose, use the Ollama service name as the hostname rather than `localhost` from inside the API container.

## Common mistakes

- Creating a new `HttpClient` for every request.
- Blocking with `.Result` or `.Wait()` instead of using async/await.
- Hard-coding the model name and ignoring the first model-load delay.

## Quick recap

- `HttpClient` and `System.Text.Json` are enough for a basic chat client.
- Use `ResponseHeadersRead` for streaming.
- Resend chat history with every request.
- Configure the address and model outside source code.
