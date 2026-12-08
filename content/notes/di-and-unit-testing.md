---
title: Dependency Injection and Unit Testing
topic: .NET
tags: [dependency-injection, unit-testing, test-doubles, mocking, webapplicationfactory]
date: 2026-12-08
---

Constructor injection makes unit tests easy because a test can pass a fake or stub directly, with no DI container involved. The test supplies the smallest implementation needed to observe the behavior.

## Arrange-Act-Assert example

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

public sealed class FakeEmailSender : IEmailSender
{
    public int LastOrderId { get; private set; }

    public void Send(int orderId) => LastOrderId = orderId;
}

public sealed class InMemoryOrderRepository : IOrderRepository
{
    public List<int> SavedIds { get; } = [];

    public void Save(int orderId) => SavedIds.Add(orderId);
}
```

A test can now be explicit:

```csharp
[Fact]
public void CreateOrder_saves_and_sends_the_order()
{
    // Arrange
    var repository = new InMemoryOrderRepository();
    var emailSender = new FakeEmailSender();
    var service = new OrderService(repository, emailSender);

    // Act
    service.CreateOrder(42);

    // Assert
    Assert.Contains(42, repository.SavedIds);
    Assert.Equal(42, emailSender.LastOrderId);
}
```

This follows Arrange-Act-Assert; see [xUnit testing basics](/content/notes/csharp-unit-testing-basics.md).

## Before and after

**Not testable:**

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

**Testable:**

```csharp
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
```

Mocking libraries can create configured doubles with fewer hand-written classes. They do not remove the need for clear constructor dependencies. See [test doubles and mocking](/content/notes/csharp-test-doubles-and-mocking.md).

## Integration tests

ASP.NET Core integration tests can use `WebApplicationFactory<Program>` to start the application in a test host. Replace services with `ConfigureTestServices` and a package reference to `Microsoft.AspNetCore.Mvc.Testing`.

```csharp
public class ProductApiTests :
    IClassFixture<WebApplicationFactory<Program>>
{
    [Fact]
    public async Task Get_product_returns_test_result()
    {
        // ConfigureTestServices replaces IProductRepository
        // with a fake before the application resolves the graph.
    }
}
```

The factory allows HTTP requests to exercise the real routing, middleware, endpoint, and DI graph while external dependencies are controlled.

## Testing registrations

A focused test can build a container and resolve important services:

```csharp
var services = new ServiceCollection();
services.AddScoped<IProductRepository, InMemoryProductRepository>();
services.AddScoped<IProductService, ProductService>();

using var provider = services.BuildServiceProvider(
    new ServiceProviderOptions
    {
        ValidateScopes = true,
        ValidateOnBuild = true
    });

var productService =
    provider.GetRequiredService<IProductService>();
```

`ValidateOnBuild` checks registrations during provider construction. It does not replace behavior tests.

```mermaid
flowchart LR
    A[Same OrderService] --> B[Production wiring]
    A --> C[Test wiring]
    B --> D[SqlRepository]
    B --> E[SmtpEmailSender]
    C --> F[InMemoryOrderRepository]
    C --> G[FakeEmailSender]
```

## Common mistakes

- Building a DI container in every unit test when constructor arguments are enough.
- Testing only with real databases or mail servers.
- Replacing one registration while forgetting another that depends on it.

## Quick recap

- Unit tests can construct classes directly and pass doubles.
- Constructor injection makes dependencies visible and replaceable.
- Integration tests replace external services in the test host.
- Container validation catches missing and incompatible registrations early.
