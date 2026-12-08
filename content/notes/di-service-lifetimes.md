---
title: Dependency Injection Service Lifetimes
topic: .NET
tags: [dependency-injection, lifetime, transient, scoped, singleton, captive-dependency]
date: 2026-12-08
---

A service lifetime controls how long one resolved instance is reused. ASP.NET Core has three standard choices: transient, scoped, and singleton. Lifetime choice is important because it determines sharing, disposal, and whether a dependency is kept longer than it should be.

## Lifetime comparison

| Lifetime | Instance reuse | Typical use | Thread safety |
| --- | --- | --- | --- |
| **Transient** | New instance every resolution | Stateless helpers, calculators | Shared? No, generally per resolution |
| **Scoped** | One instance per scope; one HTTP request in ASP.NET Core | `DbContext`, per-request workflows | Usually expected within one request |
| **Singleton** | One instance for application lifetime | Caches, configuration, immutable helpers | Must handle concurrent access |

```csharp
builder.Services.AddTransient<ITransientProbe, Probe>();
builder.Services.AddScoped<IScopedProbe, Probe>();
builder.Services.AddSingleton<ISingletonProbe, Probe>();
```

`AddTransient` is appropriate for lightweight state-free services. `AddScoped` is the common choice for EF Core `DbContext`. `AddSingleton` is appropriate for long-lived, safely shared state or dependencies such as configuration and caches.

## Runnable lifetime demonstration

One implementation can expose a `Guid`:

```csharp
public interface ITransientProbe { Guid Id { get; } }
public interface IScopedProbe { Guid Id { get; } }
public interface ISingletonProbe { Guid Id { get; } }

public sealed class Probe :
    ITransientProbe,
    IScopedProbe,
    ISingletonProbe
{
    public Guid Id { get; } = Guid.NewGuid();
}

public sealed class LifetimeA(
    ITransientProbe transient,
    IScopedProbe scoped,
    ISingletonProbe singleton)
{
    public ITransientProbe Transient { get; } = transient;
    public IScopedProbe Scoped { get; } = scoped;
    public ISingletonProbe Singleton { get; } = singleton;
}

public sealed class LifetimeB(
    ITransientProbe transient,
    IScopedProbe scoped,
    ISingletonProbe singleton)
{
    public ITransientProbe Transient { get; } = transient;
    public IScopedProbe Scoped { get; } = scoped;
    public ISingletonProbe Singleton { get; } = singleton;
}
```

Inject both services into a minimal API endpoint:

```csharp
app.MapGet("/", (LifetimeA a, LifetimeB b) => new
{
    ATransient = a.Transient.Id,
    BTransient = b.Transient.Id,
    AScoped = a.Scoped.Id,
    BScoped = b.Scoped.Id,
    ASingleton = a.Singleton.Id,
    BSingleton = b.Singleton.Id
});
```

A test run in a net9.0 ASP.NET Core app showed:

```text
Within one request: AScoped == BScoped
Within one request: ASingleton == BSingleton
ATransient != BTransient

Across two requests: Scoped IDs differ
Across two requests: Singleton IDs are equal
Transient IDs differ
```

This follows lifetime semantics; the exact GUID values will vary.

## Typical choices

- EF Core `DbContext`: scoped.
- Stateless calculators or formatters: transient or singleton.
- Configuration and immutable caches: singleton.
- `HttpClientFactory`-managed HTTP dependencies: singleton for the factory and typed client registration as appropriate.
- Per-request user or operation state: scoped.

## Captive dependencies

A captive dependency occurs when a shorter-lived service is captured by a longer-lived service:

```csharp
builder.Services.AddScoped<IScopedProbe, Probe>();
builder.Services.AddSingleton<CaptiveService>();
```

```mermaid
flowchart LR
    A[Application lifetime] --> B[Singleton CaptiveService]
    B --> C[Scoped service retained]
    D[Request 1] -. scope ends .- C
    E[Request 2] -. scope new .- C
```

The scoped instance is held for the singleton's lifetime instead of one request. ASP.NET Core development builds enable scope validation and call the captive dependency "Cannot consume scoped service ... from singleton ...". `ValidateScopes` controls scope validation, while `ValidateOnBuild` validates the complete container at build time. Do not treat them as the same setting.

## Creating scopes manually

Hosted services are singleton by default. Create a scope before resolving a scoped service:

```csharp
public sealed class Worker(
    IServiceScopeFactory scopeFactory) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var scope = scopeFactory.CreateScope();
        var service = scope.ServiceProvider
            .GetRequiredService<IRequestService>();

        await service.RunAsync(stoppingToken);
    }
}
```

The scope is disposed when the worker's unit of work is complete. See [background services](/content/notes/di-in-practice-aspnet-core.md).

## Disposal

The container disposes `IDisposable` instances it creates when their scope or application lifetime ends. Do not manually dispose an injected service. An instance supplied to `IServiceCollection` as a pre-created instance is not automatically disposed by the container.

## Common mistakes

- Injecting a scoped service into a singleton.
- Putting mutable shared state in a singleton without thread-safe handling.
- Registering every service as singleton for convenience.
- Manually disposing a service owned by the container.

## Quick recap

- Transient: once per resolution.
- Scoped: once per scope; one request in ASP.NET Core.
- Singleton: once for the application.
- Avoid captive dependencies and unprotected singleton state.
