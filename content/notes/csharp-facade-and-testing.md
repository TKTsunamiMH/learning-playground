---
title: Facade Pattern and Testing
topic: C#
tags: [csharp, facade, testing, xunit, test-doubles, dependency-injection]
date: 2026-12-14
---

# Facade Pattern and Testing

A facade helps isolate tests. Client code can replace `IOrderFacade` with a fake, while the facade itself can be tested against small fakes for each subsystem service.

## Test the client and the facade separately

- **Client test:** fake `IOrderFacade`; verify that the client asks for the intended use case.
- **Facade test:** fake inventory, payment, shipping, and notification services; verify coordination and failure behavior.

Use hand-written fakes and a shared call log to test order without a mocking library. See [Test Doubles and Mocking](/content/notes/csharp-test-doubles-and-mocking.md).

```csharp
public sealed record PlaceOrderRequest(string Sku, int Quantity, decimal Amount);

public sealed record PlaceOrderResult(string PaymentId, string ShipmentId);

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
    PlaceOrderResult PlaceOrder(PlaceOrderRequest request);
}

public sealed class OrderFacade(
    IInventoryService inventory,
    IPaymentService payments,
    IShippingService shipping,
    INotificationService notifications) : IOrderFacade
{
    public PlaceOrderResult PlaceOrder(PlaceOrderRequest request)
    {
        if (!inventory.CheckStock(request.Sku, request.Quantity))
            throw new InvalidOperationException("Out of stock");

        inventory.Reserve(request.Sku, request.Quantity);
        var paymentId = payments.Charge(request.Amount);
        var shipmentId = shipping.CreateShipment("123 Main St");
        notifications.SendConfirmation("alice@example.com");
        return new PlaceOrderResult(paymentId, shipmentId);
    }
}
```

## Hand-written fakes and xUnit style

```csharp
using Xunit;

public sealed class FakeInventory : IInventoryService
{
    private readonly List<string> _calls;
    public bool IsInStock { get; init; } = true;

    public FakeInventory(List<string> calls) => _calls = calls;

    public bool CheckStock(string sku, int quantity)
    {
        _calls.Add("check-stock");
        return IsInStock;
    }

    public void Reserve(string sku, int quantity) => _calls.Add("reserve");
}

public sealed class FakePayments : IPaymentService
{
    private readonly List<string> _calls;
    public bool ShouldFail { get; init; }

    public FakePayments(List<string> calls) => _calls = calls;

    public string Charge(decimal amount)
    {
        _calls.Add("charge");
        if (ShouldFail)
            throw new InvalidOperationException("Payment failed");
        return "payment-123";
    }
}

public sealed class FakeShipping : IShippingService
{
    private readonly List<string> _calls;
    public FakeShipping(List<string> calls) => _calls = calls;
    public string CreateShipment(string address)
    {
        _calls.Add("ship");
        return "shipment-456";
    }
}

public sealed class FakeNotifications : INotificationService
{
    private readonly List<string> _calls;
    public FakeNotifications(List<string> calls) => _calls = calls;
    public void SendConfirmation(string email) => _calls.Add("notify");
}

public sealed class OrderFacadeTests
{
    [Fact]
    public void PlaceOrder_calls_subsystem_steps_in_order()
    {
        // Arrange
        var calls = new List<string>();
        var facade = new OrderFacade(
            new FakeInventory(calls),
            new FakePayments(calls),
            new FakeShipping(calls),
            new FakeNotifications(calls));

        // Act
        var result = facade.PlaceOrder(new PlaceOrderRequest("sku-1", 2, 49.98m));

        // Assert
        Assert.Equal(new[] { "check-stock", "reserve", "charge", "ship", "notify" }, calls);
        Assert.Equal("payment-123", result.PaymentId);
    }

    [Fact]
    public void PlaceOrder_stops_when_payment_fails()
    {
        // Arrange
        var calls = new List<string>();
        var facade = new OrderFacade(
            new FakeInventory(calls),
            new FakePayments(calls) { ShouldFail = true },
            new FakeShipping(calls),
            new FakeNotifications(calls));

        // Act and Assert
        Assert.Throws<InvalidOperationException>(() =>
            facade.PlaceOrder(new PlaceOrderRequest("sku-1", 2, 49.98m)));
        Assert.DoesNotContain("ship", calls);
        Assert.DoesNotContain("notify", calls);
    }
}
```

The call log is shared test state, not production code. Mocking libraries can set the same expectations, but the log makes interaction order explicit.

## Registering the composition

ASP.NET Core can register the facade and subsystem services:

```csharp
builder.Services.AddScoped<IInventoryService, InventoryService>();
builder.Services.AddScoped<IPaymentService, PaymentService>();
builder.Services.AddScoped<IShippingService, ShippingService>();
builder.Services.AddScoped<INotificationService, NotificationService>();
builder.Services.AddScoped<IOrderFacade, OrderFacade>();
```

See [DI in ASP.NET Core](/content/notes/di-container-in-aspnet-core.md). Test the composition separately with a few integration tests that use the real subsystem or a controlled test boundary.

## Common mistakes

- Testing every subsystem call only through the facade and never testing subsystem behavior itself.
- Asserting on private fields or incidental call order instead of observable use-case behavior.
- Making a facade impossible to test because it constructs dependencies with `new`.

## Quick recap

- Test clients against a fake `IOrderFacade`.
- Test the facade with fakes for each subsystem dependency.
- Record call names to verify workflow order and failure stopping.
- Register all services through DI and keep integration tests focused.
