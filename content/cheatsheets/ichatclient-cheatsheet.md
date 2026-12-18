---
title: IChatClient Cheatsheet
topic: AI & .NET
tags: [dotnet, ai, ichatclient, cheatsheet]
date: 2026-12-18
---

# IChatClient Cheatsheet

Use [IChatClient anatomy](/notes/ichatclient-anatomy.md), [consuming](/notes/ichatclient-consuming.md), [custom clients](/notes/ichatclient-implement-custom-client.md), [middleware](/notes/ichatclient-delegating-clients-and-middleware.md), [tools](/notes/ichatclient-tools-and-function-invocation.md), [DI](/notes/ichatclient-dependency-injection-and-configuration.md), [testing](/notes/ichatclient-testing.md), and [pitfalls](/notes/ichatclient-versions-pitfalls-and-checklist.md). APIs change: check the current docs.

## Members

| Member | Signature |
| --- | --- |
| Normal response | `Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = default, CancellationToken cancellationToken = default)` |
| Streaming | `IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(...)` |
| Service lookup | `object? GetService(Type serviceType, object? serviceKey = null)` |
| Dispose | `void Dispose()` |

## Core types

| Type | Purpose |
| --- | --- |
| `ChatMessage` | Role plus content items |
| `ChatRole` | `System`, `User`, `Assistant`, or `Tool` |
| `ChatOptions` | Model, temperature, token limit, tools, and provider options |
| `ChatResponse` | Messages, text, usage, finish reason, and metadata |
| `ChatResponseUpdate` | One incremental streamed update |

## Minimal custom client template

```csharp
// check the current docs
public sealed class MyAiGatewayClient : IChatClient
{
    private readonly HttpClient httpClient;

    public MyAiGatewayClient(HttpClient httpClient)
    {
        ArgumentNullException.ThrowIfNull(httpClient);
        this.httpClient = httpClient;
    }

    public Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default) =>
        throw new NotImplementedException();

    public IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default) =>
        throw new NotImplementedException();

    public object? GetService(Type serviceType, object? serviceKey = null) =>
        serviceType == typeof(IChatClient) ? this : null;

    public void Dispose() { } // Do not dispose injected HttpClient.
}
```

Package: `Microsoft.Extensions.AI.Abstractions`.

## Delegating client template

```csharp
// check the current docs
public sealed class TimingChatClient : DelegatingChatClient
{
    public TimingChatClient(IChatClient innerClient) : base(innerClient) { }

    public override async Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default)
    {
        long started = Stopwatch.GetTimestamp();
        ChatResponse response =
            await base.GetResponseAsync(messages, options, cancellationToken);
        Console.WriteLine(
            $"Elapsed: {Stopwatch.GetElapsedTime(started).TotalMilliseconds} ms");
        return response;
    }

    public override async IAsyncEnumerable<ChatResponseUpdate>
        GetStreamingResponseAsync(
            IEnumerable<ChatMessage> messages,
            ChatOptions? options = null,
            [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        await foreach (ChatResponseUpdate update in
            base.GetStreamingResponseAsync(messages, options, cancellationToken)
                .WithCancellation(cancellationToken))
        {
            yield return update;
        }
    }
}
```

## Builder and order

```csharp
IChatClient pipeline = new ChatClientBuilder(providerClient)
    .Use(inner => new LoggingChatClient(inner))
    .Use(inner => new PolicyChatClient(inner))
    .Build(serviceProvider);
```

The first `Use` is the outermost middleware. A request flows first-stage -> next-stage -> provider and responses return in reverse.

## Registration

```csharp
builder.Services.AddSingleton<IChatClient>(sp =>
    new ChatClientBuilder(providerClient)
        .UseFunctionInvocation()
        .Build(sp));
```

For providers without a package helper:

```csharp
builder.Services.AddSingleton<IChatClient>(sp =>
    new MyAiGatewayClient(
        sp.GetRequiredService<IHttpClientFactory>()
            .CreateClient("MyAiGateway")));
```

## Fake template

```csharp
// check the current docs
public sealed class FakeChatClient : IChatClient
{
    public List<ChatMessage> Messages { get; } = [];

    public Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default)
    {
        Messages.AddRange(messages);
        return Task.FromResult(
            new ChatResponse(new ChatMessage(ChatRole.Assistant, "Fixed answer")));
    }

    public async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        Messages.AddRange(messages);
        yield return new ChatResponseUpdate(ChatRole.Assistant, "Fixed ");
        yield return new ChatResponseUpdate(ChatRole.Assistant, "answer");
    }

    public object? GetService(Type serviceType, object? serviceKey = null) =>
        serviceType == typeof(IChatClient) ? this : null;

    public void Dispose() { }
}
```

## Writing checklist

- [ ] Stateless and thread-safe
- [ ] Cancellation passed everywhere
- [ ] Normal response implemented
- [ ] Streaming implemented
- [ ] Roles, text, tools, and options mapped
- [ ] Provider errors translated
- [ ] Secrets absent from logs
- [ ] Injected `HttpClient` not disposed
- [ ] Unit, streaming, and HTTP-handler tests included

## One-line fixes

| Problem | Fix |
| --- | --- |
| Never streams | Implement `GetStreamingResponseAsync` and add `await foreach` |
| History grows forever | Trim or summarize older messages |
| Tool never runs | Check model support and enable function invocation |
| New provider answers differently | Map options and capabilities explicitly |
| `ObjectDisposedException` | Check shared-client lifetime and disposal |
| Usage missing | Make usage optional and check provider response |
| Options ignored | Verify provider support; add provider-specific mapping |

Official docs: [Microsoft Learn](https://learn.microsoft.com/dotnet/ai/) and [dotnet/extensions](https://github.com/dotnet/extensions).
