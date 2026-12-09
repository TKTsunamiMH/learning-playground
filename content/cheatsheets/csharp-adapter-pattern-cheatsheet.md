---
title: Adapter Pattern Cheatsheet
tags: [csharp, adapter, design-pattern, structural, cheatsheet]
date: 2026-12-09
---

# Adapter Pattern Cheatsheet

Quick templates and decision guides for the Adapter pattern in C#.

## Roles at a glance

| Role | What It Does | Example |
|------|---|---|
| **Target** | The interface your code expects | `IPaymentGateway` |
| **Adaptee** | Existing code with incompatible interface | `LegacyPaymentService`, third-party SDK |
| **Adapter** | Implements Target; delegates to Adaptee | `PaymentAdapter` |
| **Client** | Uses Target interface; doesn't know about Adaptee | `CheckoutService` |

## Object Adapter Template (C# Standard)

```csharp
// 1. Define what your code expects
public interface ITarget
{
    void Do(int x);
}

// 2. Define the existing incompatible class
public class Adaptee
{
    public void DifferentMethod(string input)
    {
        Console.WriteLine($"Adaptee: {input}");
    }
}

// 3. Create the adapter: implements Target, holds Adaptee
public class Adapter : ITarget
{
    private readonly Adaptee _adaptee;

    public Adapter(Adaptee adaptee)
        => _adaptee = adaptee;

    // Translate from Target to Adaptee
    public void Do(int x)
    {
        // Convert types, units, method names, etc.
        _adaptee.DifferentMethod($"Value: {x}");
    }
}

// 4. Use Target interface in business code
public class Client
{
    private readonly ITarget _target;

    public Client(ITarget target)
        => _target = target;

    public void Execute()
    {
        _target.Do(42);
    }
}

// Usage:
var adaptee = new Adaptee();
var adapter = new Adapter(adaptee);
var client = new Client(adapter);
client.Execute();
// Output: Adaptee: Value: 42
```

## Class Adapter Template (Rarely Used)

```csharp
// Class adapter: derive from Adaptee, implement Target
// (rarely recommended in C# due to single inheritance limits)
public class ClassAdapter : Adaptee, ITarget
{
    public void Do(int x)
    {
        DifferentMethod($"Value: {x}");  // Call inherited method
    }
}
```

## Object Adapter vs Class Adapter

| Aspect | Object Adapter | Class Adapter |
|--------|---|---|
| **Mechanism** | Composition (holds Adaptee) | Inheritance (derives from Adaptee) |
| **Coupling** | Loose; independent | Tight; adapter is-a Adaptee |
| **Reusability** | One adapter, many Adaptee instances | One adapter per Adaptee type |
| **Multiple Adaptees** | Easy; create more adapters | Impossible; single inheritance |
| **Testability** | Excellent; can inject fakes | Harder; must inherit |
| **C# Recommendation** | ✓ Use this | Rarely used |

## Common translations in adapters

### Method name translation
```csharp
public void Do(int x)  // Target
{
    _adaptee.DifferentMethod(x);  // Adaptee
}
```

### Unit conversion
```csharp
public decimal GetTemperatureCelsius()
{
    decimal fahrenheit = _adaptee.GetTemperature();
    return (fahrenheit - 32) * 5 / 9;  // F to C
}
```

### Data type mapping
```csharp
public User GetUser(int id)
{
    var dto = _adaptee.FetchUserDto(id);
    return new User { Name = dto.FirstName + " " + dto.LastName };
}
```

### Return value translation
```csharp
public OperationResult Execute(string input)
{
    bool success = _adaptee.DoWork(input);
    return new OperationResult { Success = success, Message = success ? "OK" : "Failed" };
}
```

### Exception translation
```csharp
public void Pay(decimal amount)
{
    try
    {
        _adaptee.MakeTransaction((long)(amount * 100));
    }
    catch (ArgumentNullException ex)
    {
        throw new InvalidOperationException("Invalid payment", ex);
    }
}
```

## Real-world example: payment provider

```csharp
// Target: your domain interface
public interface IPaymentGateway
{
    void Charge(decimal amount, string customerId);
}

// Adaptee: third-party SDK
public class StripeService
{
    public StripePaymentResult CreatePaymentIntent(
        string customerId, long amountInCents, string idempotencyKey)
    {
        Console.WriteLine($"Stripe: {customerId}, {amountInCents} cents");
        return new StripePaymentResult { Status = "succeeded" };
    }
}

// Adapter: bridges the gap
public class StripePaymentAdapter : IPaymentGateway
{
    private readonly StripeService _stripe;

    public StripePaymentAdapter(StripeService stripe)
        => _stripe = stripe;

    public void Charge(decimal amount, string customerId)
    {
        long cents = (long)(amount * 100);
        string key = $"{customerId}-{Guid.NewGuid()}";
        var result = _stripe.CreatePaymentIntent(customerId, cents, key);
        
        if (result.Status != "succeeded")
            throw new InvalidOperationException("Payment failed");
    }
}

// Usage in domain code
public class OrderService
{
    private readonly IPaymentGateway _gateway;

    public OrderService(IPaymentGateway gateway)
        => _gateway = gateway;

    public void Checkout(decimal amount, string customerId)
    {
        _gateway.Charge(amount, customerId);
        Console.WriteLine("Order placed");
    }
}
```

## Dependency Injection: registering adapters

### Basic registration
```csharp
// Program.cs
var services = new ServiceCollection();

// Register the third-party service
services.AddSingleton<StripeService>();

// Register the adapter
services.AddScoped<IPaymentGateway, StripePaymentAdapter>();

// Register domain code
services.AddScoped<OrderService>();
```

### Configuration-based swapping
```csharp
string provider = config["Payment:Provider"] ?? "stripe";

if (provider == "paypal")
{
    services.AddSingleton<PayPalService>();
    services.AddScoped<IPaymentGateway, PayPalPaymentAdapter>();
}
else
{
    services.AddSingleton<StripeService>();
    services.AddScoped<IPaymentGateway, StripePaymentAdapter>();
}
```

## Unit testing: testing business code with fake adapter

```csharp
// Fake adapter for testing
public class FakePaymentGateway : IPaymentGateway
{
    public List<(decimal Amount, string CustomerId)> Charges { get; } = new();
    public bool ShouldFail { get; set; }

    public void Charge(decimal amount, string customerId)
    {
        if (ShouldFail)
            throw new InvalidOperationException("Payment failed");
        Charges.Add((amount, customerId));
    }
}

// Test: business logic is isolated from real payment gateway
[Fact]
public void Checkout_CallsPaymentGateway()
{
    // Arrange
    var fake = new FakePaymentGateway();
    var service = new OrderService(fake);

    // Act
    service.Checkout(99.99m, "customer-123");

    // Assert
    Assert.Single(fake.Charges);
    Assert.Equal((99.99m, "customer-123"), fake.Charges[0]);
}
```

## Unit testing: testing the adapter itself

```csharp
// Fake Adaptee for testing
public class FakeStripeService
{
    public long LastCents { get; set; }
    public bool ShouldThrow { get; set; }

    public StripePaymentResult CreatePaymentIntent(
        string customerId, long amountInCents, string idempotencyKey)
    {
        if (ShouldThrow)
            throw new Exception("Stripe declined");
        LastCents = amountInCents;
        return new StripePaymentResult { Status = "succeeded" };
    }
}

// Test: adapter translates correctly
[Fact]
public void Charge_TranslatesDecimalToLongCents()
{
    // Arrange
    var fakeStripe = new FakeStripeService();
    var adapter = new StripePaymentAdapter(fakeStripe);

    // Act
    adapter.Charge(50.25m, "cust-123");

    // Assert: decimal $50.25 → long 5025 cents
    Assert.Equal(5025, fakeStripe.LastCents);
}

// Test: adapter translates exceptions
[Fact]
public void Charge_CatchesStripeExceptionAndThrowsDomainException()
{
    var fakeStripe = new FakeStripeService { ShouldThrow = true };
    var adapter = new StripePaymentAdapter(fakeStripe);

    var ex = Assert.Throws<InvalidOperationException>(() => adapter.Charge(50m, "cust-123"));
    Assert.Contains("Payment failed", ex.Message);
}
```

## Naming conventions

| Pattern | Use When | Example |
|---------|----------|---------|
| `XAdapter` | Generic adapter | `PaymentAdapter`, `LoggingAdapter` |
| `XGatewayAdapter` | Adapting to a gateway interface | `StripeGatewayAdapter`, `PayPalGatewayAdapter` |
| `XClient` | Wrapping an external API | `GitHubClient`, `AwsS3Client` |
| `XRepository` | Wrapping data access | `SqlUserRepository`, `MongoUserRepository` |

## Adapter vs other patterns comparison

| Pattern | Does Interface Change? | Stacks? | Main Goal | Example |
|---------|---|---|---|---|
| **Adapter** | Yes | Rarely | Make incompatible interface fit | Stripe SDK → `IPaymentGateway` |
| **Decorator** | No | Yes | Add behavior to object | Add logging/encryption to `ILogger` |
| **Facade** | Yes | No | Simplify complex subsystem | Hide 20 methods behind 3 key operations |
| **Proxy** | No | Rarely | Control access or defer work | Lazy loading, caching, security |
| **Strategy** | No | No | Replace algorithm/behavior | Discount calculation logic |

**Key point:** Adapter changes the interface; Decorator keeps it the same but adds behavior.

## "Do I need an adapter?" checklist

- [ ] **Incompatible interface?** → Adapter
- [ ] **Can you change the class?** → Just change it (don't use adapter)
- [ ] **Trivial one-line translation?** → Consider extension method
- [ ] **Multiple unrelated classes to wrap?** → Facade (not adapter)
- [ ] **Keep interface, add behavior?** → Decorator (not adapter)
- [ ] **Isolate third-party dependency?** → Adapter (yes!)
- [ ] **Swap providers at runtime?** → Adapter (yes!)
- [ ] **Make legacy code testable?** → Adapter (yes!)

## Common mistakes & one-line fixes

| Mistake | Fix |
|---------|-----|
| Adapter exposes Adaptee types in Target interface | Make Target interface clean; hide Adaptee details inside adapter |
| Adapter contains business logic | Move to domain code; adapter translates only |
| Adapter creates Adaptee with `new` | Inject Adaptee via constructor for testability |
| Leaking Target types in business code | Depend only on Target interface, never on adapter directly |
| Adapter for every single class | Only use for incompatibility; don't over-engineer |
| Testing the real Adaptee instead of with a fake | Inject a fake Adaptee or fake adapter in tests |
| Adapters everywhere "just in case" | Use sparingly; keeps architecture simple |

## Decision flowchart

```
Do you have an existing class with the wrong interface?
├─ No → Not an adapter problem
└─ Yes
   ├─ Can you change the class? → Yes: just change it; No: continue
   ├─ Do you want one unified interface for many classes? → Yes: Facade; No: continue
   ├─ Do you just want to add methods? → Yes: extension method; No: continue
   └─ Do you want to make it fit your interface? → Yes: Adapter ✓
```

## "Adapter pattern in 30 seconds"

1. You have an interface you expect: `IPaymentGateway.Pay(decimal)`
2. You have incompatible code: `LegacyService.MakeTransaction(string, long, string)`
3. Create an adapter that implements your interface and delegates to the incompatible code
4. Inject the adapter; your code only knows about `IPaymentGateway`
5. Swap implementations without changing business code

## Learn more

- [Adapter Pattern Basics](/content/notes/csharp-adapter-pattern-basics.md) – Full overview
- [Adapter Implementation](/content/notes/csharp-adapter-implementation.md) – Object vs class adapters, translation techniques
- [Adapters in .NET](/content/notes/csharp-adapters-in-dotnet.md) – Real-world examples
- [Adapter with DI and Testing](/content/notes/csharp-adapter-with-dependency-injection-and-testing.md) – DI setup and unit tests
- [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md) – Decorator, Facade, Proxy compared
- [Interfaces Basics](/content/notes/csharp-interfaces-basics.md) – The contract adapters implement
