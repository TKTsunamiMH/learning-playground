---
title: Implementing the Facade Pattern in C#
topic: C#
tags: [csharp, facade, implementation, dependency-injection, structural-pattern]
date: 2026-12-14
---

# Implementing the Facade Pattern in C#

Implement a facade around common subsystem workflows, not around the subsystem's complete method set. Constructor-injected dependencies keep the implementation replaceable and testable.

## Step 1: identify the subsystem and use cases

For ordering, list common goals rather than classes:

- Place an order.
- Cancel an order.
- Replace a shipment.

The first method is a use case. A list such as `CheckStock`, `Reserve`, `Charge`, `Ship`, and `Notify` is the subsystem implementation, not necessarily the public API.

## Step 2: compose the subsystem by constructor

```csharp
public interface IInventoryService
{
    bool CheckStock(string sku, int quantity);
    void Reserve(string sku, int quantity);
}

public interface IPaymentService
{
    string Charge(decimal amount);
}

public interface IShippingService
{
    string CreateShipment(string address);
}

public interface INotificationService
{
    void SendConfirmation(string email);
}

public interface IOrderFacade
{
    OrderResult PlaceOrder(OrderRequest request);
}

public record OrderRequest(string Sku, int Quantity, decimal Amount, string Address, string Email);
public record OrderResult(string PaymentId, string ShipmentId);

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

Primary constructors use modern C#, but a regular constructor also works. The important point is that dependencies arrive through an abstraction. See [Dependency Injection](/content/notes/di-what-and-why.md).

Keep the subsystem usable directly. A facade is a convenience entry point, not a wall that blocks advanced callers.

## Step 3: keep it thin

Coordination, ordering, simple translation, and error handling belong in the facade. Reusable business rules belong in the domain or application layer.

```csharp
// Too fat: domain and policy decisions live in the facade
public sealed class FatOrderFacade
{
    public void PlaceOrder(OrderRequest request)
    {
        if (request.Quantity < 1)
            throw new ArgumentOutOfRangeException(nameof(request.Quantity));
        // pricing, tax, discount, inventory policy, and compensation logic
    }
}

// Better: domain rules move to focused services
public sealed class OrderPlacementRules
{
    public void Validate(OrderRequest request)
    {
        if (request.Quantity < 1)
            throw new ArgumentOutOfRangeException(nameof(request.Quantity));
    }
}
```

The facade can call `OrderPlacementRules.Validate(request)`, but the rules remain reusable outside the facade.

## Error handling and compensation

If step three fails, the facade should stop later steps. If earlier steps have side effects, perform compensating actions: for example, refund a charge and release reserved inventory. If the failed operation has no automatic rollback, surface that fact rather than pretending the workflow succeeded.

Translate subsystem exceptions into a stable facade or application exception only at the boundary. Preserve detail in `InnerException` or structured data where useful. See [Exception Handling Best Practices](/content/notes/csharp-exception-handling-best-practices.md).

Several facades can serve different use cases or audiences; one huge facade tends to become a god object. Prefer `IOrderFacade`, `IShippingFacade`, or another focused abstraction over a class with every subsystem operation.

## Instance facade vs static facade

```csharp
// Avoid static state and hidden construction
public static class OrderFacadeStatic
{
    public static OrderResult PlaceOrder(OrderRequest request)
    {
        var inventory = new InventoryService();
        // Hidden dependencies and static state make testing harder.
        throw new NotImplementedException();
    }
}
```

An instance with constructor-injected dependencies is easier to configure and test. Static conveniences can be useful for pure, framework-style helpers, but they are poor places for a subsystem workflow. See [C# Static Members](/content/notes/csharp-static.md).

## Sequence diagram

```mermaid
sequenceDiagram
    participant Client
    participant Facade
    participant Inventory
    participant Payment
    participant Shipping
    participant Notification

    Client->>Facade: PlaceOrder(request)
    Facade->>Inventory: CheckStock
    Facade->>Inventory: Reserve
    Facade->>Payment: Charge
    Facade->>Shipping: CreateShipment
    Facade->>Notification: SendConfirmation
    Facade-->>Client: OrderResult
```

## Common mistakes

- Exposing every subsystem method, which makes the facade a pass-through.
- Hiding an exception and returning a fabricated success result.
- Creating dependencies with `new` inside the facade instead of accepting abstractions.

## Quick recap

- Start with subsystem use cases, then design a small interface.
- Compose injected subsystem services and keep coordination thin.
- Move reusable business rules into domain or application services.
- Stop on failure and document or implement compensation.
