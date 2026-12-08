---
title: Dependency Injection Cheatsheet
topic: .NET
tags: [.net, dependency-injection, di, cheatsheet, lifetimes]
date: 2026-12-08
---

# Dependency Injection Cheatsheet

Quick reference for .NET DI terms, registrations, lifetimes, and testing.

## Core terms

| Term | Meaning |
| --- | --- |
| **Dependency** | An object a class needs, such as a repository, logger, email sender, or clock. |
| **DIP** | Dependency Inversion Principle: depend on abstractions rather than concrete implementations. |
| **IoC** | Inversion of Control: a framework/caller controls object creation and flow. |
| **DI** | Pass dependencies into a class instead of having the class create them. |
| **DI container** | Automates registration, creation, resolution, lifetimes, and disposal. |
| **Composition root** | The startup location that knows concrete implementations and wires registrations. |

Related notes: [What DI is and why](/content/notes/di-what-and-why.md), [container](/content/notes/di-container-in-aspnet-core.md), [lifetimes](/content/notes/di-service-lifetimes.md).

## Registration forms

```csharp
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();
builder.Services.AddSingleton<IEmailSender, SmtpEmailSender>();

builder.Services.AddScoped<OrderService>(); // implementation type only
builder.Services.AddSingleton<IEmailSender>(new SmtpEmailSender()); // instance
builder.Services.AddScoped<IEmailSender>(sp =>
    new SmtpEmailSender(sp.GetRequiredService<IConfiguration>())); // factory

builder.Services.TryAddScoped<IEmailSender, SmtpEmailSender>();
```

- Multiple implementations: direct `IEmailSender` gets the **last** registration.
- `IEnumerable<IEmailSender>` receives all implementations.
- Open generic: `AddScoped(typeof(IRepository<>), typeof(Repository<>))`.
- Keyed: `AddKeyedScoped<IEmailSender, SmtpEmailSender>("smtp")`.
- `TryAdd...` adds only when the service type is not registered.

## Lifetimes

| Lifetime | Reuse | Typical choices | Main caution |
| --- | --- | --- | --- |
| **Transient** | Every resolution | Stateless helpers and calculators | New objects can be more numerous |
| **Scoped** | One per scope; HTTP request in ASP.NET Core | `DbContext`, per-request workflows | Never capture a scoped service in a singleton |
| **Singleton** | Application lifetime | Caches, configuration, immutable services | Mutable state must be thread-safe |

```text
Captive dependency rule:
Singleton -> Scoped = WRONG
Singleton -> Transient = usually WRONG
Scoped -> Transient = normal
Scoped -> Scoped = normal
Transient -> any = usually normal
```

## Constructor injection template

```csharp
public interface IEmailSender { void Send(int orderId); }

public sealed class SmtpEmailSender : IEmailSender
{
    public void Send(int orderId) { /* SMTP implementation */ }
}

public sealed class OrderService(
    IOrderRepository repository,
    IEmailSender emailSender,
    ILogger<OrderService> logger)
{
    private readonly IOrderRepository _repository = repository;
    private readonly IEmailSender _emailSender = emailSender;
    private readonly ILogger<OrderService> _logger = logger;
}
```

Primary-constructor parameters are not automatically `readonly` fields. Assign them to readonly fields if stored.

## Resolution

```csharp
IEmailSender? optional = provider.GetService<IEmailSender>();
IEmailSender required = provider.GetRequiredService<IEmailSender>();
```

- `GetService<T>()`: returns `null` when missing.
- `GetRequiredService<T>()`: throws when missing.
- Resolve manually only in factories, infrastructure, or startup code.

## Service locator warning

Injecting `IServiceProvider` into business classes and calling `GetService` or `GetRequiredService` hides dependencies and makes failures harder to test. Constructor injection is preferable.

## Common runtime errors

| Problem | Typical message | Fix |
| --- | --- | --- |
| Missing registration | `Unable to resolve service for type 'X' while attempting to activate 'Y'` or `No service for type 'X' has been registered.` | Register `X` or the expected implementation before `Build()`. |
| Circular dependency | `A circular dependency was detected for the service of type 'A'. A -> B -> A` | Extract a service, break the graph with events/abstraction, or merge responsibilities. |
| Scoped in singleton | `Cannot consume scoped service 'X' from singleton 'Y'.` | Change lifetimes or resolve `X` inside an `IServiceScopeFactory.CreateScope()`. |

## How to test with DI

- Pass fakes or stubs into constructors in unit tests.
- Do not use the container merely to construct a unit under test.
- Use in-memory implementations or mocks instead of real databases/mail servers.
- Replace services in `WebApplicationFactory<Program>` integration tests.
- Use `ValidateScopes` and `ValidateOnBuild` when building containers for validation.
- Keep one production composition root and one test composition root.

See [DI and unit testing](/content/notes/di-and-unit-testing.md), [Factory and DI](/content/notes/csharp-factories-and-dependency-injection.md), and [Strategy and DI](/content/notes/csharp-strategy-and-dependency-injection.md).
