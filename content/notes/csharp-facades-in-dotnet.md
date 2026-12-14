---
title: Facades in the .NET Platform
topic: C#
tags: [csharp, facade, dotnet, file, httpclient, aspnet-core, ef-core]
date: 2026-12-14
---

# Facades in the .NET Platform

.NET already includes many convenience APIs that hide multiple operations behind a simple entry point. They resemble facades because they make common workflows easy, although they are not all textbook examples.

## File, Directory, and Path

`File.ReadAllText(...)` hides opening a `FileStream`, creating a `StreamReader`, reading, and closing resources. `Directory` and `Path` provide related entry points for file-system operations.

```csharp
string text = File.ReadAllText("orders.txt");
string extension = Path.GetExtension("orders.txt");
Console.WriteLine($"{text} / {extension}");
// Output: <orders.txt contents> / .txt
```

The exact first output depends on the file. These static classes are simple entry points, not necessarily a separate application-layer facade.

## HttpClient convenience methods

`HttpClient.GetStringAsync(...)` and `GetFromJsonAsync(...)` hide low-level `HttpRequestMessage`, handlers, response handling, and JSON deserialization details.

```csharp
using var http = new HttpClient();
// Replace the URI with an endpoint that exists in your application or test server.
string response = await http.GetStringAsync("https://example.com");
Console.WriteLine(response.Length);
// Output: the response content length
```

For real applications, configure and reuse `HttpClient` through its supported dependency-injection and factory patterns rather than creating a client for every call.

## Console

`Console.WriteLine(...)` and `Console.ReadLine()` provide a small surface over standard input and output streams.

## ASP.NET Core

`WebApplication.CreateBuilder(args)` is facade-like: one call gathers configuration, logging, dependency injection, and Kestrel setup that could otherwise require several explicit steps. Minimal APIs provide a simpler route surface over more of the ASP.NET Core routing machinery.

See [Builders in .NET](/content/notes/csharp-builders-in-dotnet.md) and [.NET Configuration and Logging](/content/notes/dotnet-configuration-and-logging.md).

## EF Core DbContext

`DbContext` is commonly compared to a facade over database connections, commands, change tracking, and object mapping. This is a useful comparison, not an official label. It also represents an intentional unit-of-work abstraction.

## ILogger<T>

`ILogger<T>` gives application code a common logging surface over providers. It hides provider selection and the underlying logging pipeline.

```csharp
public sealed class OrderService(ILogger<OrderService> logger)
{
    public void PlaceOrder(string sku)
    {
        logger.LogInformation("Placing order for {Sku}", sku);
    }
}
```

Application services and service-layer classes can act as facades when they expose use cases and coordinate domain objects or repositories. If they contain core pricing or validation rules, they are also part of the domain or application logic, not merely a facade.

## Helper and manager classes

A convenience helper is not automatically a facade. A class with many unrelated operations, mutable state, and no use-case boundary is a potential god object. Use names that describe responsibility, such as `OrderService`, `PasswordHasher`, or `ShipmentService`.

## Flowchart

```mermaid
flowchart LR
    Code --> F[File.ReadAllText]
    F --> FS[FileStream]
    F --> SR[StreamReader]
    FS --> Disk
    SR --> Disk
```

## Common mistakes

- Calling every static helper a facade even when it only performs one operation.
- Naming every service `Manager` and hiding unrelated responsibilities.
- Assuming a convenience method owns the domain rules behind it.

## Quick recap

- `File`, `HttpClient`, `Console`, ASP.NET Core, `DbContext`, and `ILogger<T>` offer simplified surfaces.
- Convenience APIs may be architectural facades, but that label does not replace precise responsibility names.
- Application services are facades only when their use-case interface hides meaningful coordination.
- Avoid vague "manager" classes that grow without limits.
