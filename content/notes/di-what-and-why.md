---
title: What Dependency Injection Is and Why It Matters
topic: .NET
tags: [dependency-injection, di, ioc, solid, constructor-injection]
date: 2026-12-08
---

A dependency is any object or service a class needs to do its work, such as a logger, repository, email sender, clock, or configuration service. Dependency Injection (DI) means those dependencies are provided from outside instead of being created by the class. This makes designs easier to change, test, and understand.

## The problem: creating dependencies inside a class

```csharp
public class OrderService
{
    public void CreateOrder(int orderId)
    {
        var repository = new SqlRepository();
        var emailSender = new SmtpEmailSender();

        repository.Save(orderId);
        emailSender.Send(orderId);
    }
}
```

Here `OrderService` is tightly coupled to concrete classes and hidden from its public constructor. A test would need to replace or use the real database and mail server, and changing implementations would require editing this class.

## The solution: receive abstractions

```csharp
public interface IOrderRepository
{
    void Save(int orderId);
}

public interface IEmailSender
{
    void Send(int orderId);
}

public class OrderService(
    IOrderRepository repository,
    IEmailSender emailSender)
{
    public void CreateOrder(int orderId)
    {
        repository.Save(orderId);
        emailSender.Send(orderId);
    }
}

public sealed class SqlRepository : IOrderRepository
{
    public void Save(int orderId) { /* database implementation */ }
}

public sealed class SmtpEmailSender : IEmailSender
{
    public void Send(int orderId) { /* SMTP implementation */ }
}
```

The service now declares exactly what it needs. For tests, pass `InMemoryOrderRepository` or `FakeEmailSender`. See [interfaces in .NET projects](/content/notes/csharp-interfaces-in-dotnet-projects.md), [test doubles](/content/notes/csharp-test-doubles-and-mocking.md), and [DI and unit testing](/content/notes/di-and-unit-testing.md).

## DI terms

| Term | Meaning |
| --- | --- |
| Dependency Inversion Principle (DIP) | SOLID's D: depend on abstractions rather than concrete implementations. |
| Inversion of Control (IoC) | A framework or caller takes control of object creation and flow. |
| Dependency Injection (DI) | A technique that passes dependencies into a class. |
| DI container | A tool that registers, creates, and resolves services automatically. |

## Injection styles

### Constructor injection: preferred

```csharp
public class OrderService(IOrderRepository repository)
{
}
```

Use this by default. Required dependencies are visible and available throughout the class.

### Method injection

```csharp
public void Process(int orderId, IEmailSender emailSender)
{
    emailSender.Send(orderId);
}
```

Use this when only one operation needs the dependency.

### Property injection

```csharp
public ILogger<OrderService>? Logger { get; set; }
```

It is rarely appropriate because the dependency is not guaranteed to be set. Constructor injection is clearer for required services.

## Poor man's DI

You do not need a container to use DI. Applications can wire objects in `Main` or `Program.cs`:

```csharp
IOrderRepository repository = new SqlRepository();
IEmailSender emailSender = new SmtpEmailSender();
var orderService = new OrderService(repository, emailSender);

orderService.CreateOrder(42);
// No output by default; the code saves order 42 and sends an email.
```

This is manual composition. The container mainly automates the same wiring.

```mermaid
flowchart LR
    A[OrderService] -->|creates| B[SqlRepository]
    A -->|creates| C[SmtpEmailSender]
    D[Main / composition root] -->|passes| A
    D -->|passes| B
    D -->|passes| C
```

## Common mistakes

- Creating dependencies with `new` inside business services when implementations should be replaceable.
- Depending on concrete classes instead of sensible abstractions.
- Hiding dependencies in methods or static state instead of exposing them through constructor parameters.

## Quick recap

- A dependency is an object a class needs to do work.
- Constructor injection exposes required dependencies.
- DIP, IoC, DI, and the DI container are related but different ideas.
- A container is optional for understanding and using DI.
