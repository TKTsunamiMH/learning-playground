---
title: Decorators in the .NET Platform
topic: C#
tags: [csharp, decorator, dotnet, aspnet-core, streams, httpclient, di]
date: 2026-12-10
---

# Decorators in the .NET Platform

Decorator structure appears in several .NET APIs, although the framework does not always use the pattern name. Streams, HTTP message handlers, middleware, and LINQ sequences are useful places to recognize wrapper behavior.

## Stream wrappers

`BufferedStream`, `GZipStream`, and `CryptoStream` wrap another `Stream`. `StreamReader` and `StreamWriter` adapt text encoding around a stream, but the `Decorator` pattern is clearest in the stream wrappers.

```csharp
await using var file = File.Create("data.gz");
await using var gzip = new GZipStream(file, CompressionLevel.SmallestSize);
await using var buffered = new BufferedStream(gzip);

byte[] bytes = "Hello"u8.ToArray();
await buffered.WriteAsync(bytes);
// Output is written to data.gz in gzip-compressed, buffered form.
```

For more, see [Stream-related APIs in Microsoft Docs](https://learn.microsoft.com/dotnet/api/system.io.stream).

## ASP.NET Core middleware

Each middleware can inspect the request, call the next middleware, and inspect or modify the response on the way back. This is close to the Chain of Responsibility and decorator structure, but it is an HTTP pipeline rather than the textbook object Decorator pattern.

```csharp
app.Use(async (context, next) =>
{
    await next(context);
    context.Response.Headers["X-Pipeline"] = "completed";
});
```

## HttpClient message handlers

`DelegatingHandler` is a clear wrapper-style example. A logging handler can wrap a retry handler, which wraps `HttpClientHandler`, and the chain can add headers or authentication before delegating.

```mermaid
flowchart LR
    Client[HttpClient] --> Logging
    Logging --> Retry
    Retry --> NetworkHandler[HttpClientHandler]
    NetworkHandler --> Network
```

Registering handlers is normally done with `IHttpClientFactory`; see [Dependency Injection in ASP.NET Core](/content/notes/di-in-practice-aspnet-core.md).

## Manual service decoration in DI

The built-in ASP.NET Core container has no general `Decorate` method. A factory delegate can wrap one registration while explicitly registering the concrete implementation.

```csharp
builder.Services.AddScoped<SqlProductRepository>();
builder.Services.AddScoped<IProductRepository>(sp =>
{
    var sql = sp.GetRequiredService<SqlProductRepository>();
    var cache = sp.GetRequiredService<IMemoryCache>();
    return new CachingRepositoryDecorator(sql, cache);
});
```

Libraries such as Scrutor provide a `Decorate` extension, but they add project dependencies and are not built into .NET.

## LINQ chains

LINQ operators such as `Where` and `Select` can conceptually wrap or transform an existing sequence, but this is deferred execution and sequence composition rather than a textbook Decorator implementation.

## C# attributes and AOP

C# attributes add metadata to code; they do not by themselves wrap objects and add behavior. AOP and interceptors, such as Castle DynamicProxy, provide runtime automatic decoration. They reduce explicit wrapper code but can make behavior harder to discover.

## Common mistakes

- Calling attributes decorators as if they implemented the GoF pattern.
- Assuming middleware is a literal Decorator object graph; it is a pipeline with a related structure.
- Treating LINQ as a direct Decorator example without noting that it is a related composition idea.

## Quick recap

- Stream wrappers are direct real-world decorator examples.
- Delegating handlers wrap HTTP behavior in clear layers.
- Middleware is a close relative, not exactly the textbook pattern.
- The built-in DI container needs a factory or third-party decoration support.
