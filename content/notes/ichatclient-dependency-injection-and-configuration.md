---
title: IChatClient Dependency Injection and Configuration
topic: AI & .NET
tags: [dotnet, ai, ichatclient, dependency-injection, aspnet-core]
date: 2026-12-18
---

Register `IChatClient` at the ASP.NET Core or generic-host composition root. Provider-specific setup stays outside controllers and services. A thread-safe singleton is normally appropriate because providers and HTTP clients are reused concurrently.

## Factory registration

Use `AddSingleton<IChatClient>(sp => ...)` when a provider package helper is not being used.

```csharp
// check the current docs
builder.Services.AddSingleton<IChatClient>(sp =>
{
    HttpClient httpClient = sp.GetRequiredService<IHttpClientFactory>()
        .CreateClient("MyAiGateway");
    return new OllamaChatClient(httpClient, "MODEL_NAME");
});
```

Packages: `Microsoft.Extensions.AI.Abstractions`, `Microsoft.Extensions.Http`, and the project-specific client implementation.

## Pipeline registration

```csharp
// check the current docs
builder.Services.AddSingleton<IChatClient>(sp =>
{
    IChatClient providerClient =
        sp.GetRequiredService<IChatProviderClient>();

    return new ChatClientBuilder(providerClient)
        .UseFunctionInvocation()
        .Build(sp);
});
```

This is a structure example; exact helpers and provider constructor APIs vary. Package: `Microsoft.Extensions.AI`.

## Options and secrets

Bind endpoint, model, timeout, and provider options with the [options pattern](/notes/dotnet-configuration-and-logging.md). Store API keys in user secrets or environment/secret managers, never in source.

```json
{
  "MyAiGateway": {
    "Endpoint": "https://gateway.example/",
    "Model": "MODEL_NAME"
  }
}
```

Several clients can use keyed or named services if the application targets two models.

```csharp
builder.Services.AddKeyedSingleton<IChatClient>("small",
    (sp, _) => CreateProviderClient(sp, "SMALL_MODEL"));

builder.Services.AddKeyedSingleton<IChatClient>("large",
    (sp, _) => CreateProviderClient(sp, "LARGE_MODEL"));
```

Package availability for keyed services depends on the target framework and package set. The [Factory pattern](/glossary/factory-pattern.md) and [Strategy pattern](/glossary/strategy-pattern.md) remain useful alternatives.

## Minimal API and streaming

```csharp
app.MapPost("/chat", async (
    IChatClient chatClient,
    string prompt,
    CancellationToken cancellationToken) =>
{
    ChatResponse response =
        await chatClient.GetResponseAsync(prompt,
            cancellationToken: cancellationToken);
    return Results.Text(response.Text);
});
```

For streaming HTTP, return server-sent events or newline-delimited JSON and pass the HTTP request's cancellation token. Keep provider chunks behind application framing.

```mermaid
flowchart LR
    A["Program.cs"] --> B["Register HttpClientFactory"]
    B --> C["Register IChatClient"]
    C --> D["ChatClientBuilder pipeline"]
    D --> E["Minimal API or service"]
```

Use `IHttpClientFactory` or a typed client for custom provider clients. It centralizes base addresses and handlers and follows [HttpClient in ASP.NET Core](/notes/ollama-with-csharp-and-httpclient.md).

## Common mistakes

- Registering a scoped chat client inside a singleton service.
- Creating provider clients directly in controllers.
- Committing keys or relying on hard-coded production endpoints.

## Quick recap

- Register provider construction once at the composition root.
- Singleton is typical for a thread-safe stateless client.
- Use options and secret stores for configuration.
- Pass cancellation from endpoints and streaming handlers.
- Use keyed/named clients only when several provider choices are needed.
