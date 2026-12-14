---
title: Facade Pattern Cheatsheet
tags: [csharp, facade, design-pattern, structural, cheatsheet]
date: 2026-12-14
---

# Facade Pattern Cheatsheet

## Roles

| Role | Responsibility | Example |
|---|---|---|
| Facade | Exposes use cases and coordinates the subsystem | `OrderFacade.PlaceOrder(...)` |
| Subsystem | Provides focused operations used by the facade | Inventory, payment, shipping, notification |
| Client | Requests use cases without knowing subsystem details | Controller or application service |

## Constructor-injected template

```csharp
public interface IOrderFacade
{
    OrderResult PlaceOrder(OrderRequest request);
}

public sealed class OrderFacade(
    IInventoryService inventory,
    IPaymentService payments,
    IShippingService shipping,
    INotificationService notifications) : IOrderFacade
{
    public OrderResult PlaceOrder(OrderRequest request)
    {
        if (!inventory.CheckStock(request.Sku, request.Quantity))
            throw new InvalidOperationException("Out of stock");

        inventory.Reserve(request.Sku, request.Quantity);
        var paymentId = payments.Charge(request.Amount);
        var shipmentId = shipping.CreateShipment(request.Address);
        notifications.SendConfirmation(request.Email);
        return new OrderResult(paymentId, shipmentId);
    }
}
```

## Thin facade rule

- **Facades coordinate:** check, reserve, charge, ship, notify.
- **Subsystem/domain code owns business rules:** pricing, eligibility, inventory policy.
- **Facades translate boundaries:** exceptions, SDK types, or external result shapes.
- **Advanced clients can bypass the convenience:** subsystem classes remain usable.

## Error handling

- Stop later steps after failure.
- Perform compensating actions for earlier side effects when possible.
- Translate stable boundary exceptions only when callers need a different contract.
- Preserve useful detail; do not hide infrastructure failures or return fake success.
- Use a result record for expected, user-facing failures.

```csharp
public sealed record FacadeResult(bool Success, string? Error);
```

## .NET examples

- `File.ReadAllText(...)`: a simple entry point over streams and readers.
- `HttpClient.GetStringAsync(...)` / `GetFromJsonAsync(...)`: convenience over request, handlers, response, and serialization.
- `Console`: facade-like access to standard input and output.
- `WebApplication.CreateBuilder(...)`: convenience over configuration, logging, DI, and server setup.
- `DbContext`: commonly compared to a facade over connections, commands, change tracking, and mapping.
- `ILogger<T>`: a common surface over logging providers.

## Pattern comparison

| Pattern | Key difference |
|---|---|
| Facade | New simpler interface over several subsystem classes |
| Adapter | One incompatible interface translated to another |
| Decorator | Same interface, additional behavior |
| Proxy | Same or close interface, controls access |
| Mediator | Many peers communicate through a mediator |

See [Facade vs Other Patterns](/content/notes/csharp-facade-vs-other-patterns.md).

## Do I need a facade?

- [ ] Does one common use case repeat coordination across many classes?
- [ ] Do calls need to happen in a strict order?
- [ ] Would clients benefit from a smaller, application-oriented API?
- [ ] Can the subsystem remain usable directly?
- [ ] Is the facade thin enough to avoid becoming a god object?

If most answers are yes, a facade may help.

## Common mistakes and fixes

- Exposing every subsystem method: **fix it** by exposing use cases instead.
- Creating dependencies with `new`: **fix it** with constructor-injected abstractions.
- Storing business rules in the facade: **move them** to domain or application services.
- Hiding an exception and claiming success: **preserve it** or translate it explicitly.
- Building a giant manager: **split it** into focused facades or services.
- Adding a pass-through wrapper: **remove it** unless it reduces real coupling.

## Where to learn more

- [Facade Pattern Basics](/content/notes/csharp-facade-pattern-basics.md)
- [Facade Implementation](/content/notes/csharp-facade-implementation.md)
- [Practical Facade Examples](/content/notes/csharp-facade-practical-examples.md)
- [Facades in the .NET Platform](/content/notes/csharp-facades-in-dotnet.md)
- [Facade and Testing](/content/notes/csharp-facade-and-testing.md)
