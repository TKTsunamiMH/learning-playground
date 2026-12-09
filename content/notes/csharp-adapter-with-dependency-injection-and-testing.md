---
title: Adapter with Dependency Injection and Testing in C#
topic: C#
tags: [csharp, adapter, design-pattern, dependency-injection, unit-testing]
date: 2026-12-09
---

# Adapter with Dependency Injection and Testing in C#

Adapters shine when combined with [dependency injection](/content/notes/di-what-and-why.md): register adapters in the DI container so your business code depends only on the Target interface. This makes swapping providers trivial and unit testing straightforward. This note covers DI setup, testing strategies, and common pitfalls.

## Registering adapters in the DI container

### Basic registration with `AddScoped`

```csharp
// Infrastructure layer: third-party service
public class StripePaymentService
{
    public bool MakePaymentRequest(string customerId, long amountInCents, string idempotencyKey)
    {
        Console.WriteLine($"[STRIPE] Charging {customerId} {amountInCents} cents");
        return true;
    }
}

// Domain interface
public interface IPaymentGateway
{
    void Pay(decimal amount, string customerId);
}

// Infrastructure layer: adapter
public class StripePaymentAdapter : IPaymentGateway
{
    private readonly StripePaymentService _stripe;

    public StripePaymentAdapter(StripePaymentService stripe)
        => _stripe = stripe;

    public void Pay(decimal amount, string customerId)
    {
        long cents = (long)(amount * 100);
        string key = $"{customerId}-{Guid.NewGuid()}";
        _stripe.MakePaymentRequest(customerId, cents, key);
    }
}

// Domain layer: business code
public class OrderService
{
    private readonly IPaymentGateway _paymentGateway;

    public OrderService(IPaymentGateway paymentGateway)
        => _paymentGateway = paymentGateway;

    public void Checkout(decimal amount, string customerId)
    {
        Console.WriteLine($"Checking out ${amount} for {customerId}");
        _paymentGateway.Pay(amount, customerId);
        Console.WriteLine("Order placed");
    }
}

// Program.cs: DI setup
var services = new ServiceCollection();

// Register the third-party service (usually provided by a NuGet package)
services.AddSingleton<StripePaymentService>();

// Register the adapter
services.AddScoped<IPaymentGateway, StripePaymentAdapter>();

// Register domain services
services.AddScoped<OrderService>();

var serviceProvider = services.BuildServiceProvider();

// Usage: inject IPaymentGateway; get the adapter without asking for it explicitly
var orderService = serviceProvider.GetRequiredService<OrderService>();
orderService.Checkout(99.99m, "customer-123");
// Output:
// Checking out $99.99 for customer-123
// [STRIPE] Charging customer-123 9999 cents
// Order placed
```

**Key point:** `OrderService` only knows about `IPaymentGateway`. It doesn't know, and doesn't need to know, that it received a `StripePaymentAdapter`. This is the power of dependency injection.

## Swapping providers without changing business code

Change which adapter is registered; business code stays the same:

### Setup: two adapters for the same interface

```csharp
// Two different payment providers, same interface
public class PayPalPaymentAdapter : IPaymentGateway
{
    private readonly PayPalPaymentService _paypal;

    public PayPalPaymentAdapter(PayPalPaymentService paypal)
        => _paypal = paypal;

    public void Pay(decimal amount, string customerId)
    {
        _paypal.ExecutePayment(customerId, amount.ToString("F2"), "USD");
    }
}

public class StripePaymentAdapter : IPaymentGateway
{
    // ... (as above)
}

public class PayPalPaymentService
{
    public void ExecutePayment(string customerId, string amountStr, string currency)
    {
        Console.WriteLine($"[PAYPAL] Charging {customerId} {amountStr} {currency}");
    }
}
```

### Configuration-based selection

```csharp
// Program.cs
var config = builder.Configuration;
string paymentProvider = config["Payment:Provider"] ?? "stripe";  // From appsettings.json

services.AddSingleton<StripePaymentService>();
services.AddSingleton<PayPalPaymentService>();

// Choose adapter based on configuration
if (paymentProvider == "paypal")
{
    services.AddScoped<IPaymentGateway, PayPalPaymentAdapter>();
}
else
{
    services.AddScoped<IPaymentGateway, StripePaymentAdapter>();
}

services.AddScoped<OrderService>();
```

**appsettings.json:**
```json
{
  "Payment": {
    "Provider": "stripe"
  }
}
```

**appsettings.Production.json:**
```json
{
  "Payment": {
    "Provider": "paypal"
  }
}
```

**Result:** Same business code, different adapter based on environment. No code changes needed.

### Factory-based selection

For more complex decision logic, use the [Factory pattern](/content/notes/csharp-factory-pattern-basics.md):

```csharp
public interface IPaymentAdapterFactory
{
    IPaymentGateway CreateAdapter();
}

public class PaymentAdapterFactory : IPaymentAdapterFactory
{
    private readonly IConfiguration _config;
    private readonly StripePaymentService _stripe;
    private readonly PayPalPaymentService _paypal;

    public PaymentAdapterFactory(
        IConfiguration config,
        StripePaymentService stripe,
        PayPalPaymentService paypal)
    {
        _config = config;
        _stripe = stripe;
        _paypal = paypal;
    }

    public IPaymentGateway CreateAdapter()
    {
        string provider = _config["Payment:Provider"] ?? "stripe";
        return provider switch
        {
            "paypal" => new PayPalPaymentAdapter(_paypal),
            "stripe" => new StripePaymentAdapter(_stripe),
            _ => throw new InvalidOperationException($"Unknown provider: {provider}")
        };
    }
}

// Register the factory
services.AddSingleton<IPaymentAdapterFactory, PaymentAdapterFactory>();

// Use the factory to get the right adapter
public class OrderService
{
    private readonly IPaymentAdapterFactory _factory;

    public OrderService(IPaymentAdapterFactory factory)
        => _factory = factory;

    public void Checkout(decimal amount, string customerId)
    {
        var paymentGateway = _factory.CreateAdapter();
        paymentGateway.Pay(amount, customerId);
    }
}
```

## Unit testing business code with fake adapters

The key: inject a fake `IPaymentGateway` to test `OrderService` without real payments:

```csharp
// Test double: a fake adapter for testing
public class FakePaymentGateway : IPaymentGateway
{
    public List<(decimal Amount, string CustomerId)> ChargedAmounts { get; } = new();
    public bool ShouldFail { get; set; }

    public void Pay(decimal amount, string customerId)
    {
        if (ShouldFail)
            throw new InvalidOperationException("Payment failed");

        ChargedAmounts.Add((amount, customerId));
    }
}

// Test
public class OrderServiceTests
{
    [Fact]
    public void Checkout_CallsPaymentGateway()
    {
        // Arrange
        var fakeGateway = new FakePaymentGateway();
        var orderService = new OrderService(fakeGateway);

        // Act
        orderService.Checkout(99.99m, "customer-123");

        // Assert
        Assert.Single(fakeGateway.ChargedAmounts);
        Assert.Equal((99.99m, "customer-123"), fakeGateway.ChargedAmounts[0]);
    }

    [Fact]
    public void Checkout_RethrowsPaymentFailure()
    {
        // Arrange
        var fakeGateway = new FakePaymentGateway { ShouldFail = true };
        var orderService = new OrderService(fakeGateway);

        // Act & Assert
        Assert.Throws<InvalidOperationException>(() => orderService.Checkout(50m, "customer-456"));
    }
}
```

**What you're testing:** That `OrderService` calls the payment gateway correctly when given an `IPaymentGateway`. You're **not** testing the third-party payment provider.

## Unit testing the adapter itself

Test that the adapter correctly translates:

```csharp
public class StripePaymentAdapterTests
{
    [Fact]
    public void Pay_TranslatesDecimalToLongCents()
    {
        // Arrange
        var fakeStripe = new FakeStripeService();
        var adapter = new StripePaymentAdapter(fakeStripe);

        // Act
        adapter.Pay(50.25m, "cust-123");

        // Assert: check that the adapter translated correctly
        Assert.Equal(5025, fakeStripe.LastCentsCharged);
        Assert.Equal("cust-123", fakeStripe.LastCustomerId);
    }

    [Fact]
    public void Pay_CatchesStripeExceptionAndThrowsDomainException()
    {
        // Arrange
        var fakeStripe = new FakeStripeService { ShouldThrow = true };
        var adapter = new StripePaymentAdapter(fakeStripe);

        // Act & Assert
        var ex = Assert.Throws<InvalidOperationException>(() => adapter.Pay(50m, "cust-123"));
        Assert.Contains("payment", ex.Message, StringComparison.OrdinalIgnoreCase);
    }
}

// Test double for Stripe (simulates the third-party service)
public class FakeStripeService
{
    public long LastCentsCharged { get; set; }
    public string LastCustomerId { get; set; }
    public bool ShouldThrow { get; set; }

    public void MakePaymentRequest(string customerId, long amountInCents, string idempotencyKey)
    {
        if (ShouldThrow)
            throw new Exception("Stripe error: declined");

        LastCustomerId = customerId;
        LastCentsCharged = amountInCents;
    }
}
```

**What you're testing:** That the adapter translates method names, converts units (decimal to cents), and handles exceptions correctly. You use a fake Stripe service, not the real one.

## Contract tests: testing all implementations uniformly

If you have multiple adapters (Stripe, PayPal, etc.), run the same tests against each:

```csharp
// Shared contract (interface) tests
public abstract class PaymentGatewayContractTests
{
    protected abstract IPaymentGateway CreateGateway();

    [Fact]
    public void Pay_WithValidAmount_Succeeds()
    {
        // Arrange
        var gateway = CreateGateway();

        // Act & Assert (should not throw)
        gateway.Pay(100m, "customer-1");
    }

    [Fact]
    public void Pay_WithZeroAmount_ShouldThrow()
    {
        // Arrange
        var gateway = CreateGateway();

        // Act & Assert
        Assert.Throws<ArgumentException>(() => gateway.Pay(0m, "customer-1"));
    }
}

// Concrete test class for Stripe adapter
public class StripePaymentAdapterContractTests : PaymentGatewayContractTests
{
    protected override IPaymentGateway CreateGateway()
    {
        var fakeStripe = new FakeStripeService();
        return new StripePaymentAdapter(fakeStripe);
    }
}

// Concrete test class for PayPal adapter
public class PayPalPaymentAdapterContractTests : PaymentGatewayContractTests
{
    protected override IPaymentGateway CreateGateway()
    {
        var fakePayPal = new FakePayPalService();
        return new PayPalPaymentAdapter(fakePayPal);
    }
}
```

**Benefit:** Every adapter must pass the same contract. If you add a third provider later, it immediately runs the same tests.

## Mermaid diagram: production vs test wiring

```mermaid
flowchart TD
    subgraph Production["Production"]
        OrdSvc1["OrderService"]
        PayGW1["IPaymentGateway"]
        StripeAdp1["StripePaymentAdapter"]
        StripeAPI["StripePaymentService"]
        OrdSvc1 -->|injected| PayGW1
        PayGW1 ---|implemented by| StripeAdp1
        StripeAdp1 -->|uses| StripeAPI
    end

    subgraph Test["Unit Test"]
        OrdSvc2["OrderService"]
        PayGW2["IPaymentGateway"]
        FakeGW["FakePaymentGateway"]
        OrdSvc2 -->|injected| PayGW2
        PayGW2 ---|implemented by| FakeGW
        FakeGW -->|no external calls|End["✓"]
    end
```

## Common mistakes

1. **Testing the third-party library instead of the adapter**
   ```csharp
   // ❌ Bad: testing the real Stripe service
   [Fact]
   public void Pay_ChargesRealStripeAccount()
   {
       var stripe = new StripePaymentService();
       stripe.MakePaymentRequest("cust-123", 10000, "key");
       // This actually charges a card!
   }

   // ✓ Good: test the adapter with a fake Stripe
   [Fact]
   public void Pay_TranslatesDecimalToCents()
   {
       var fakeStripe = new FakeStripeService();
       var adapter = new StripePaymentAdapter(fakeStripe);
       adapter.Pay(100m, "cust-123");
       Assert.Equal(10000, fakeStripe.LastCentsCharged);
   }
   ```

2. **An adapter that creates the Adaptee with `new` inside its methods**
   ```csharp
   // ❌ Bad: adapter creates Adaptee; can't inject a fake
   public class StripePaymentAdapter : IPaymentGateway
   {
       public void Pay(decimal amount, string customerId)
       {
           var stripe = new StripePaymentService();  // Always the real one!
           stripe.MakePaymentRequest(customerId, (long)(amount * 100), "ref");
       }
   }

   // ✓ Good: adapter receives Adaptee via constructor
   public class StripePaymentAdapter : IPaymentGateway
   {
       private readonly StripePaymentService _stripe;

       public StripePaymentAdapter(StripePaymentService stripe)
           => _stripe = stripe;

       public void Pay(decimal amount, string customerId)
       {
           _stripe.MakePaymentRequest(customerId, (long)(amount * 100), "ref");
       }
   }
   ```

3. **Testing both the adapter and the real Adaptee**
   ```csharp
   // ❌ Bad: test integrates with real Stripe; it's slow and flaky
   [Fact]
   public void Pay_ChargesWithRealStripe()
   {
       var stripe = new StripePaymentService();
       var adapter = new StripePaymentAdapter(stripe);
       adapter.Pay(50m, "cust-123");
       // This calls the real Stripe API!
   }

   // ✓ Good: test the adapter with a fake
   [Fact]
   public void Pay_TranslatesAmount()
   {
       var fakeStripe = new FakeStripeService();
       var adapter = new StripePaymentAdapter(fakeStripe);
       adapter.Pay(50m, "cust-123");
       Assert.Equal(5000, fakeStripe.LastCentsCharged);
   }
   ```

4. **DI configuration that makes swapping providers hard**
   ```csharp
   // ❌ Bad: provider is hard-coded
   services.AddScoped<IPaymentGateway, StripePaymentAdapter>();

   // ✓ Good: provider is configured
   string provider = config["Payment:Provider"];
   if (provider == "paypal")
       services.AddScoped<IPaymentGateway, PayPalPaymentAdapter>();
   else
       services.AddScoped<IPaymentGateway, StripePaymentAdapter>();
   ```

## Quick recap

- **DI setup**: Register the adapter in the container; `AddScoped<IPaymentGateway, YourAdapter>()`.
- **Business code tests**: Inject a fake adapter; test your domain logic without external calls.
- **Adapter tests**: Inject a fake Adaptee; test that the adapter translates correctly.
- **Configuration-based swapping**: Choose which adapter based on config or environment.
- **Contract tests**: Run the same tests against all adapters to ensure consistency.
- **Keep the adapter injectable**: Never create the Adaptee with `new`; always inject it.

## Learn more

- [What Dependency Injection Is and Why](/content/notes/di-what-and-why.md) – DI fundamentals
- [Adapter Pattern Basics](/content/notes/csharp-adapter-pattern-basics.md) – Overview and roles
- [Adapter Implementation](/content/notes/csharp-adapter-implementation.md) – Object vs class adapters
- [C# Test Doubles and Mocking](/content/notes/csharp-test-doubles-and-mocking.md) – Writing fakes, stubs, and mocks
- [Unit Testing Basics](/content/notes/csharp-unit-testing-basics.md) – Testing fundamentals
- [Strategy and Dependency Injection](/content/notes/csharp-strategy-and-dependency-injection.md) – DI with other patterns
- [DI Container in ASP.NET Core](/content/notes/di-container-in-aspnet-core.md) – Advanced DI setup
