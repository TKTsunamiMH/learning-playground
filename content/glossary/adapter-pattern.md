---
term: Adapter pattern
fullName: Structural design pattern for making incompatible interfaces compatible
category: Design Pattern
tags: [csharp, adapter, design-pattern, structural, pattern]
date: 2026-12-09
---

## In short
The Adapter pattern is a structural design pattern that makes two classes with incompatible interfaces work together by putting a translating class (the adapter) in between. The adapter implements an interface your code expects and delegates to the existing incompatible class.

## What it means for a C# developer
Instead of scattering calls to a third-party API all over your code, create an adapter that hides the incompatible API behind a clean interface you define. Your code depends only on the interface; the adapter handles the translation.

```csharp
// Without Adapter: scattered, tight coupling to third-party API
var payment = new StripePaymentService();
payment.MakePaymentRequest("USD", 10000, "order-123");  // Raw API call

// With Adapter: clean, isolated
var gateway = new StripePaymentAdapter(stripeService);
gateway.Pay(100);  // Implements IPaymentGateway; hides StripePaymentService
```

## Example
```csharp
// Target: the interface your code expects
public interface IPaymentGateway
{
    void Pay(decimal amount);
}

// Adaptee: the existing incompatible class
public class LegacyPaymentService
{
    public bool MakeTransaction(string currency, long cents, string reference)
    {
        Console.WriteLine($"Processing {currency} {cents} cents");
        return true;
    }
}

// Adapter: implements Target, delegates to Adaptee
public class PaymentAdapter : IPaymentGateway
{
    private readonly LegacyPaymentService _legacyService;

    public PaymentAdapter(LegacyPaymentService legacyService)
        => _legacyService = legacyService;

    public void Pay(decimal amount)
    {
        // Translate from modern interface to legacy API
        _legacyService.MakeTransaction("USD", (long)(amount * 100), "order-ref");
    }
}

// Business code uses only IPaymentGateway; doesn't know about LegacyPaymentService
var adapter = new PaymentAdapter(new LegacyPaymentService());
var gateway = (IPaymentGateway)adapter;
gateway.Pay(100);
// Output: Processing USD 10000 cents
```

## Why it's useful
- **Loose coupling**: Business code depends on an interface, not a third-party API.
- **Easy to test**: Inject a fake adapter; don't call the real external service.
- **Easy to swap**: Change providers without touching business code.
- **Centralized translation**: All conversion logic (units, types, error handling) is in one place.
- **Isolation**: Third-party concerns stay in the infrastructure layer.

## Adapter vs Decorator
- **Adapter**: Changes the interface so it fits. ("The interface is wrong; fix it.")
- **Decorator**: Keeps the interface the same but adds behavior. ("The interface is right; enhance it.")

## Adapter vs Facade
- **Adapter**: Makes one incompatible interface fit.
- **Facade**: Provides a simple interface to many related classes.

## Common use cases in .NET
- Wrapping payment providers (Stripe, PayPal, Square)
- Adapting legacy code or static APIs for injection
- Mapping DTOs to domain models
- Creating typed HTTP API clients that hide `HttpClient` details
- Wrapping data-access layers from databases to external APIs

## Related terms
- [Design pattern](/glossary/design-pattern) (broader category)
- [Decorator pattern](/glossary/decorator-pattern) (similar structure, different intent)
- [Facade pattern](/glossary/facade-pattern) (simplifies complex subsystems)
- [Proxy pattern](/glossary/proxy-pattern) (controls access; keeps same interface)
- [Composition](/glossary/composition) (Adapters use composition, not inheritance)
- [Anti-corruption layer](/glossary/anti-corruption-layer) (adapter as a DDD boundary)

## Learn more
- [Adapter Pattern Basics](/content/notes/csharp-adapter-pattern-basics.md) – Full explanation with examples
- [Adapter Implementation](/content/notes/csharp-adapter-implementation.md) – Object vs class adapters, translation techniques
- [Adapters in .NET](/content/notes/csharp-adapters-in-dotnet.md) – Real-world examples and use cases
- [Adapter with DI and Testing](/content/notes/csharp-adapter-with-dependency-injection-and-testing.md) – Dependency injection setup and unit testing
- [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md) – Comparison with Decorator, Facade, Proxy
- [Adapter Pattern Cheatsheet](/content/cheatsheets/csharp-adapter-pattern-cheatsheet.md) – Quick reference
