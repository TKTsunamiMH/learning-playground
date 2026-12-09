---
title: Adapter Pattern Basics in C#
topic: C#
tags: [csharp, adapter, design-pattern, structural, pattern]
date: 2026-12-09
---

# Adapter Pattern Basics in C#

The **Adapter pattern** is a structural design pattern that lets two classes with incompatible interfaces work together by putting a translating class (the adapter) in between. The adapter implements an interface your code expects and delegates to an existing class that has a different interface. It's like a travel power plug adapter: the outlet expects one shape, the plug has another, so an adapter bridges the gap.

## The problem: incompatible interfaces

Imagine your application expects an `IPaymentGateway` interface:

```csharp
public interface IPaymentGateway
{
    void Pay(decimal amount);
}
```

But you're integrating a third-party payment SDK or legacy class with a completely different interface:

```csharp
// Third-party SDK (you cannot change this)
public class LegacyPaymentService
{
    public bool MakeTransaction(string currency, long cents, string reference)
    {
        Console.WriteLine($"Processing {currency} {cents} cents with ref {reference}");
        return true;
    }
}
```

Your business code is written to call `IPaymentGateway.Pay(100)`, but the third-party class expects `MakeTransaction("USD", 10000, "order-123")`. You cannot change the SDK, and calling it directly all over your code couples everything to it:

```csharp
// ❌ Bad: scattered coupling to the third-party API
public class CheckoutService
{
    public void Checkout(decimal amount)
    {
        var payment = new LegacyPaymentService();
        
        // Raw, low-level calls scattered through the code
        payment.MakeTransaction("USD", (long)(amount * 100), "order-123");
        
        // If the SDK changes, we must edit everywhere
        Console.WriteLine("Payment processed");
    }
}
```

**Problems:**
- **Tight coupling**: Your code knows about `LegacyPaymentService` directly.
- **Scattered logic**: Currency conversion and unit translation are repeated.
- **Hard to test**: Testing your business logic requires the real third-party service.
- **Hard to swap**: Switching to a different payment provider requires editing all these call sites.

## The solution: use an Adapter

Create an adapter that implements `IPaymentGateway` and translates calls to the third-party API:

```csharp
// ✓ The adapter: implements the interface your code expects
public class PaymentAdapter : IPaymentGateway
{
    private readonly LegacyPaymentService _legacyService;

    public PaymentAdapter(LegacyPaymentService legacyService)
        => _legacyService = legacyService;

    public void Pay(decimal amount)
    {
        // Translate from IPaymentGateway to LegacyPaymentService:
        // - Convert decimal to string currency
        // - Convert decimal dollars to long cents
        // - Provide a reference
        _legacyService.MakeTransaction("USD", (long)(amount * 100), "order-ref");
    }
}

// ✓ Business code now depends only on IPaymentGateway
public class CheckoutService
{
    private readonly IPaymentGateway _paymentGateway;

    public CheckoutService(IPaymentGateway paymentGateway)
        => _paymentGateway = paymentGateway;

    public void Checkout(decimal amount)
    {
        _paymentGateway.Pay(amount);
        Console.WriteLine("Payment processed");
    }
}

// Usage:
var legacyService = new LegacyPaymentService();
var adapter = new PaymentAdapter(legacyService);
var checkout = new CheckoutService(adapter);
checkout.Checkout(100);
// Output:
// Processing USD 10000 cents with ref order-ref
// Payment processed
```

**Benefits:**
- **Loose coupling**: `CheckoutService` depends only on `IPaymentGateway`, not `LegacyPaymentService`.
- **Centralized translation**: All conversion logic is in one place.
- **Easy to test**: Inject a fake `IPaymentGateway` to test `CheckoutService`.
- **Easy to swap**: Replace the adapter with another that calls a different provider.

## Roles in the Adapter pattern

| Role | Responsibility | Example |
|------|---|---|
| **Target** | The interface your code expects | `IPaymentGateway` |
| **Adaptee** | The existing class with an incompatible interface | `LegacyPaymentService` |
| **Adapter** | Implements the Target interface and translates calls to the Adaptee | `PaymentAdapter` |
| **Client** | Uses the Target interface; doesn't know the Adaptee exists | `CheckoutService` |

## First complete example with console output

```csharp
// Target: the interface your code expects
public interface IPaymentGateway
{
    void Pay(decimal amount);
}

// Adaptee: the existing class with an incompatible interface
public class LegacyPaymentService
{
    public bool MakeTransaction(string currency, long cents, string reference)
    {
        Console.WriteLine($"[LEGACY] Processing {currency} {cents} cents (ref: {reference})");
        return true;
    }
}

// Adapter: translates between Target and Adaptee
public class PaymentAdapter : IPaymentGateway
{
    private readonly LegacyPaymentService _legacyService;

    public PaymentAdapter(LegacyPaymentService legacyService)
        => _legacyService = legacyService;

    public void Pay(decimal amount)
    {
        // Translate from modern interface to legacy interface
        long cents = (long)(amount * 100);
        _legacyService.MakeTransaction("USD", cents, $"order-{Guid.NewGuid()}");
    }
}

// Client: uses the Target interface only
public class CheckoutService
{
    private readonly IPaymentGateway _paymentGateway;

    public CheckoutService(IPaymentGateway paymentGateway)
        => _paymentGateway = paymentGateway;

    public void ProcessOrder(decimal amount)
    {
        Console.WriteLine($"Checking out ${amount}");
        _paymentGateway.Pay(amount);
        Console.WriteLine("Order complete");
    }
}

// Program.cs
var legacyService = new LegacyPaymentService();
var adapter = new PaymentAdapter(legacyService);
var checkout = new CheckoutService(adapter);

checkout.ProcessOrder(50.25m);
// Output:
// Checking out $50.25
// [LEGACY] Processing USD 5025 cents (ref: order-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx)
// Order complete
```

## Class diagram

```mermaid
classDiagram
    class Client {
        Uses Target
    }
    class IPaymentGateway {
        <<interface>>
        +Pay(decimal)
    }
    class PaymentAdapter {
        -legacyService: LegacyPaymentService
        +Pay(decimal)
    }
    class LegacyPaymentService {
        +MakeTransaction(string, long, string): bool
    }

    Client --> IPaymentGateway
    IPaymentGateway <|-- PaymentAdapter
    PaymentAdapter --> LegacyPaymentService
```

## Common mistakes

1. **The adapter leaks the Adaptee's types through the Target interface**
   ```csharp
   // ❌ Bad: Target method signature exposes Adaptee details
   public interface IPaymentGateway
   {
       bool MakeTransaction(string currency, long cents, string reference);
   }

   // ✓ Good: Target interface is clean; adapter translates
   public interface IPaymentGateway
   {
       void Pay(decimal amount);
   }
   ```

2. **Putting business logic in the adapter**
   ```csharp
   // ❌ Bad: adapter is doing more than translating
   public class PaymentAdapter : IPaymentGateway
   {
       public void Pay(decimal amount)
       {
           if (amount < 0) throw new InvalidOperationException();  // Business logic!
           var cents = (long)(amount * 100);
           _legacyService.MakeTransaction("USD", cents, "ref");
       }
   }

   // ✓ Good: adapter only translates; validation belongs in domain code
   public class PaymentAdapter : IPaymentGateway
   {
       public void Pay(decimal amount)
       {
           var cents = (long)(amount * 100);
           _legacyService.MakeTransaction("USD", cents, "ref");
       }
   }
   ```

3. **The adapter creates the Adaptee with `new`**
   ```csharp
   // ❌ Bad: adapter creates the dependency; hard to test
   public class PaymentAdapter : IPaymentGateway
   {
       public void Pay(decimal amount)
       {
           var legacyService = new LegacyPaymentService();  // New instance!
           legacyService.MakeTransaction("USD", (long)(amount * 100), "ref");
       }
   }

   // ✓ Good: adapter receives the dependency injected
   public class PaymentAdapter : IPaymentGateway
   {
       private readonly LegacyPaymentService _legacyService;

       public PaymentAdapter(LegacyPaymentService legacyService)
           => _legacyService = legacyService;

       public void Pay(decimal amount)
       {
           _legacyService.MakeTransaction("USD", (long)(amount * 100), "ref");
       }
   }
   ```

## Quick recap

- **What it does**: Bridges two incompatible interfaces by implementing one and delegating to the other.
- **Target**: The interface your code expects.
- **Adaptee**: The existing class you cannot change.
- **Adapter**: Translates between them.
- **Main benefit**: Isolates your code from third-party or legacy APIs; easy to swap implementations.
- **Common use**: Wrapping third-party SDKs, legacy code, or external APIs.

## Learn more

- [Adapter Implementation](/content/notes/csharp-adapter-implementation.md) – Object vs class adapters, translation techniques, naming
- [Adapters in .NET](/content/notes/csharp-adapters-in-dotnet.md) – Real-world examples: Stream wrappers, data mappers, legacy API wrapping
- [Adapter with Dependency Injection and Testing](/content/notes/csharp-adapter-with-dependency-injection-and-testing.md) – DI registration, unit testing adapters and consumers
- [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md) – Decorator, Facade, Proxy, Bridge, Strategy compared
- [Adapter Pattern Cheatsheet](/content/cheatsheets/csharp-adapter-pattern-cheatsheet.md) – Quick templates and checklist
- [Interfaces Basics](/content/notes/csharp-interfaces-basics.md) – The contract adapters implement
- [Inheritance vs Composition](/content/notes/csharp-interface-vs-abstract-class.md) – Why composition (object adapter) is preferred
