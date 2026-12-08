---
title: Dependency Injection Patterns and Anti-patterns
topic: .NET
tags: [dependency-injection, patterns, anti-pattern, composition-root, constructors]
date: 2026-12-08
---

Good DI style keeps object creation in the composition root and keeps application classes focused on behavior. Constructors should state required dependencies clearly, and business code should not reach into static state or the container at runtime.

## Good practices

```csharp
public class OrderService(
    IOrderRepository repository,
    IEmailSender emailSender,
    ILogger<OrderService> logger)
{
    private readonly IOrderRepository _repository = repository;
    private readonly IEmailSender _emailSender = emailSender;
    private readonly ILogger<OrderService> _logger = logger;
}
```

- Use constructor injection for required dependencies.
- Depend on abstractions that represent a meaningful boundary, not interfaces for every class.
- Keep `Program.cs` or a startup extension as the composition root.
- Keep constructors free of work or I/O.
- Make required dependencies non-null and avoid optional `null` parameters.

Primary constructors make this concise, but parameters are primary-constructor parameters, not automatically declared `readonly` fields. Assign captured parameters to explicitly readonly fields when the class should store them immutably:

```csharp
public class OrderService(
    IOrderRepository repository,
    ILogger<OrderService> logger)
{
    private readonly IOrderRepository _repository = repository;
    private readonly ILogger<OrderService> _logger = logger;
}
```

## Service locator

**Bad:**

```csharp
public class OrderService(IServiceProvider services)
{
    public void CreateOrder()
    {
        var repository = services.GetRequiredService<IOrderRepository>();
    }
}
```

**Better:**

```csharp
public class OrderService(IOrderRepository repository)
{
}
```

Service locator hides dependencies and makes testing harder. It is sometimes acceptable in factory or infrastructure code, as described in [Factories and Dependency Injection](/content/notes/csharp-factories-and-dependency-injection.md).

## New inside services

**Bad:**

```csharp
public class OrderService
{
    private readonly IEmailSender _emailSender =
        new SmtpEmailSender();
}
```

**Better:**

```csharp
public class OrderService(IEmailSender emailSender)
{
    private readonly IEmailSender _emailSender = emailSender;
}
```

## Constructor over-injection

Five or more constructor dependencies can indicate too many responsibilities. Split the class by responsibility or extract a cohesive collaborator. This is a signal to examine [SOLID](/glossary/solid.md) and the Single Responsibility Principle.

## Static state

Static classes and mutable static state hide configuration and make tests leak state across runs. Inject services instead. See [static classes and static members](/content/notes/csharp-static.md).

## Concrete dependencies

Do not inject a concrete class everywhere merely to follow DIP; abstractions should hide a real variation or external boundary.

## Circular dependencies

```mermaid
flowchart LR
    A[ServiceA] --> B[ServiceB]
    B --> A
```

If `ServiceA` needs `ServiceB` and `ServiceB` needs `ServiceA`, resolution can report:

```text
InvalidOperationException: A circular dependency was detected for the service of type 'ServiceA'.
ServiceA -> ServiceB -> ServiceA
```

Break the cycle by extracting a third collaboration, using events or callbacks, merging overly split classes, or introducing an abstraction that only exposes the needed operation.

## Factories, Func, and Lazy

Use `Func<T>` or a factory interface when creation is repeated or selected at runtime:

```csharp
public class ReportService(Func<IReportGenerator> generatorFactory)
{
    public void Generate(bool detailed)
    {
        if (detailed)
        {
            var generator = generatorFactory();
            generator.Generate();
        }
    }
}
```

See [factory patterns](/content/notes/csharp-factory-pattern-basics.md).

## Optional dependencies

Optional services can use a default parameter, but only when the behavior truly makes sense:

```csharp
public class OrderService(
    IOrderRepository repository,
    IEmailSender? emailSender = null)
{
    private readonly IEmailSender? _emailSender = emailSender;
}
```

Prefer required constructor dependencies for normal application behavior.

## Common mistakes

- Injecting `IServiceProvider` and resolving dependencies inside business methods.
- Putting I/O or validation logic in constructors.
- Adding abstractions with no meaningful variation or testing benefit.

## Quick recap

- Constructor injection and a clear composition root are the default.
- Avoid service locators, hidden global state, and excessive constructors.
- Break circular graphs instead of hiding them.
- Use factories only for runtime or repeated creation.
