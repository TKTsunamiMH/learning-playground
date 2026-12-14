---
term: Service layer
fullName: Application boundary that exposes use cases and coordinates domain and infrastructure operations
category: Architecture
tags: [architecture, application-service, service-layer, use-case]
date: 2026-12-14
---

## In short
A **service layer** exposes application use cases and coordinates domain objects, repositories, and infrastructure. It keeps controllers and UI code from spreading application workflows across presentation code.

## What it means for a C# developer
An `OrderService` can check stock, reserve inventory, charge payment, create shipment, and publish a confirmation. It overlaps with a facade when it simplifies a subsystem behind a use-case API, but a service layer has a broader application-architecture role.

```csharp
public sealed class OrderService(IOrderRepository repository)
{
    public void MarkSubmitted(int orderId)
    {
        var order = repository.Get(orderId)
            ?? throw new InvalidOperationException("Order not found");
        order.Submit();
        repository.Save(order);
    }
}
```

A service may contain real application logic. It is not a facade merely because it has many dependencies or the name "Service".

## Related terms
- [Facade pattern](/glossary/facade-pattern)
- [Dependency Injection (DI)](/glossary/dependency-injection-di)
- [.NET project structure](/content/notes/dotnet-project-structure.md)
