---
title: Facade Pattern Basics in C#
topic: C#
tags: [csharp, facade, design-pattern, structural, pattern]
date: 2026-12-14
---

# Facade Pattern Basics in C#

The **Facade pattern** is a structural pattern that provides one simple, unified interface to a complex subsystem. The subsystem may contain several classes that must be used together and in the right order. A facade coordinates those classes; it does not normally add new domain behavior.

Think of a hotel front desk or a one-button home cinema remote. The desk or remote presents a small operation, while several behind-the-scenes services perform the real work.

## The problem: clients coordinate too much

Placing an order repeatedly requires the client to know five subsystem details:

```csharp
public sealed class InventoryService
{
    public bool CheckStock(string sku, int quantity) => true;
    public void Reserve(string sku, int quantity) { }
}

public sealed class PaymentService
{
    public string Charge(decimal amount) => "payment-123";
}

public sealed class ShippingService
{
    public string CreateShipment(string address) => "shipment-456";
}

public sealed class NotificationService
{
    public void SendConfirmation(string email) { }
}
```

The repeated workflow couples the client to every class and to the required order:

```csharp
var inventory = new InventoryService();
var payment = new PaymentService();
var shipping = new ShippingService();
var notification = new NotificationService();

if (!inventory.CheckStock("sku-1", 2))
    throw new InvalidOperationException("Out of stock");

inventory.Reserve("sku-1", 2);
var paymentId = payment.Charge(49.98m);
var shipmentId = shipping.CreateShipment("123 Main St");
notification.SendConfirmation("alice@example.com");

Console.WriteLine($"{paymentId} / {shipmentId}");
// Output: payment-123 / shipment-456
```

Every caller needs subsystem knowledge. Changes to the order or a reservation step can affect many clients. This is tight coupling; use interfaces and constructor injection as shown in [Programming to an Interface](/content/notes/csharp-programming-to-an-interface.md) and [DI: What and Why](/content/notes/di-what-and-why.md).

## The solution: one use-case operation

An `OrderFacade` exposes `PlaceOrder(...)` and coordinates the subsystem:

```csharp
public record OrderResult(string PaymentId, string ShipmentId);

public sealed class OrderFacade
{
    private readonly InventoryService _inventory;
    private readonly PaymentService _payments;
    private readonly ShippingService _shipping;
    private readonly NotificationService _notifications;

    public OrderFacade(
        InventoryService inventory,
        PaymentService payments,
        ShippingService shipping,
        NotificationService notifications)
    {
        _inventory = inventory;
        _payments = payments;
        _shipping = shipping;
        _notifications = notifications;
    }

    public OrderResult PlaceOrder(string sku, int quantity, decimal amount, string address, string email)
    {
        if (!_inventory.CheckStock(sku, quantity))
            throw new InvalidOperationException("Out of stock");

        _inventory.Reserve(sku, quantity);
        var paymentId = _payments.Charge(amount);
        var shipmentId = _shipping.CreateShipment(address);
        _notifications.SendConfirmation(email);

        return new OrderResult(paymentId, shipmentId);
    }
}

var facade = new OrderFacade(
    new InventoryService(),
    new PaymentService(),
    new ShippingService(),
    new NotificationService());

var result = facade.PlaceOrder("sku-1", 2, 49.98m, "123 Main St", "alice@example.com");
Console.WriteLine($"{result.PaymentId} / {result.ShipmentId}");
// Output: payment-123 / shipment-456
```

The client still depends on the facade, but no longer coordinates the subsystem.

## Roles

| Role | Responsibility | `OrderFacade` example |
|---|---|---|
| Facade | Exposes use cases and coordinates subsystem calls | `PlaceOrder(...)` |
| Subsystem classes | Perform focused operations | Inventory, payment, shipping, notification |
| Client | Requests a use case without knowing internal steps | Controller or application service |

The facade knows the order and shared flow. The client only supplies information and receives a result.

## Class diagram

```mermaid
classDiagram
    class Client
    class OrderFacade {
        +PlaceOrder(...) OrderResult
    }
    class InventoryService
    class PaymentService
    class ShippingService
    class NotificationService

    Client --> OrderFacade
    OrderFacade --> InventoryService
    OrderFacade --> PaymentService
    OrderFacade --> ShippingService
    OrderFacade --> NotificationService
```

## Common mistakes

- Exposing every subsystem method: that creates a pass-through wrapper, not a useful facade.
- Putting reusable domain rules into the facade when they belong to domain or application services.
- Creating the subsystem with `new` inside the facade, making it hard to test and configure.

## Quick recap

- A facade gives a complex subsystem one simpler use-case interface.
- It coordinates ordering and hides subsystem details from clients.
- Subsystem classes remain available for advanced or low-level work.
- Keep the facade thin and make dependencies injectable.
