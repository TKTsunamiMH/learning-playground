---
title: The ASP.NET Core DI Container
topic: .NET
tags: [dependency-injection, di-container, servicecollection, serviceprovider, aspnet-core]
date: 2026-12-08
---

ASP.NET Core uses `Microsoft.Extensions.DependencyInjection` to register services and create object graphs. Registration happens through `IServiceCollection`, usually in `Program.cs`, before `builder.Build()` creates the `IServiceProvider`. This startup configuration is the application's [composition root](/content/notes/di-patterns-and-antipatterns.md).

## Register and resolve

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<OrderService>();

var app = builder.Build();
```

ASP.NET Core can now provide `OrderService` to a controller or endpoint, and it recursively creates `IEmailSender` as `SmtpEmailSender`.

## Registration forms

```csharp
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();
builder.Services.AddSingleton<IEmailSender, SmtpEmailSender>();

// Implementation type only
builder.Services.AddScoped<OrderService>();

// Pre-created instance
builder.Services.AddSingleton<IEmailSender>(new SmtpEmailSender());

// Factory delegate
builder.Services.AddScoped<IEmailSender>(sp =>
    new SmtpEmailSender(
        sp.GetRequiredService<IConfiguration>()));
```

The generic implementation-only form works when callers request `OrderService` directly. In most constructor graphs, register the interface and implementation pair. See [service lifetimes](/content/notes/di-service-lifetimes.md).

## Dependency graph

The container reads a constructor, finds a registration for each parameter, and repeats until every object is created.

```mermaid
flowchart TD
    A[Program.cs registration] --> B[Build]
    B --> C[ServiceProvider]
    C --> D[OrderService]
    D --> E[IOrderRepository]
    D --> F[IEmailSender]
    E --> G[SqlRepository]
    F --> H[SmtpEmailSender]
```

## Multiple implementations

```csharp
builder.Services.AddSingleton<IEmailSender, SmtpEmailSender>();
builder.Services.AddSingleton<IEmailSender, FakeEmailSender>();
```

Injecting `IEmailSender` resolves the last registration: `FakeEmailSender`. Injecting `IEnumerable<IEmailSender>` resolves all registrations.

```csharp
var senders = app.Services.GetServices<IEmailSender>();
```

`TryAddTransient`, `TryAddScoped`, and `TryAddSingleton` add a registration only when that service type has no registration yet.

```csharp
builder.Services.TryAddScoped<IEmailSender, SmtpEmailSender>();
```

Concrete classes can be registered directly, and open generic types can be registered with `typeof`:

```csharp
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
```

Registration extensions keep `Program.cs` small:

```csharp
builder.Services.AddMyServices();
```

See [extension methods for .NET](/content/notes/csharp-extension-methods-in-dotnet.md) and [the Builder pattern](/content/notes/csharp-builders-in-dotnet.md).

## Outside ASP.NET Core

For a console host:

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();
using var host = builder.Build();

var sender = host.Services.GetRequiredService<IEmailSender>();
```

Without a host, use `ServiceCollection` and `BuildServiceProvider`, mainly for small applications or tests.

```csharp
var services = new ServiceCollection();
services.AddScoped<IEmailSender, SmtpEmailSender>();

using var provider = services.BuildServiceProvider();
var sender = provider.GetRequiredService<IEmailSender>();
```

## Resolving manually

`GetService<T>()` returns `null` when no registration exists. `GetRequiredService<T>()` throws instead. Normal application code should let constructor injection resolve dependencies; manual resolution hides dependencies and can become a [service locator](/content/glossary/service-locator.md).

A missing registration commonly looks like:

```text
InvalidOperationException: Unable to resolve service for type 'IEmailSender'
while attempting to activate 'OrderService'.
```

Direct resolution in the same project can report:

```text
InvalidOperationException: No service for type 'IEmailSender' has been registered.
```

Fix the issue by registering the missing interface or implementation, or by checking whether the constructor has a typo or the wrong type.

## Common mistakes

- Forgetting to register an interface or implementation.
- Calling `builder.Build()` before registrations are complete.
- Registering `IEmailSender` but injecting `SmtpEmailSender` without registering the concrete class.

## Quick recap

- `IServiceCollection` registers services; `IServiceProvider` resolves them.
- Register services before `Build()`.
- The container creates dependency graphs recursively.
- Prefer constructor injection over direct container calls.
