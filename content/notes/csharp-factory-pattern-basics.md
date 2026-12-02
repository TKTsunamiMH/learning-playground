---
title: Factory Pattern Basics in C#
topic: C#
tags: [csharp, factory, design-pattern, creational, pattern]
date: 2026-12-02
---

# Factory Pattern Basics in C#

The **Factory pattern** is a creational design pattern that moves the creation of objects into a dedicated place (a method or class), so the calling code asks for "an object of kind X" without knowing which concrete class is created or how. Instead of scattering `new ConcreteClass()` throughout your code, you centralize creation logic in a factory, which returns an interface or base class. This decouples callers from concrete implementations.

## The problem: scattered creation and tight coupling

Imagine you need to work with different payment methods:

```csharp
// ❌ Tight coupling: callers must know all concrete classes
public class CheckoutService
{
    public void ProcessOrder(string paymentMethod)
    {
        IPayment payment;
        
        // Lots of if/else or switch to decide which class to instantiate
        if (paymentMethod == "creditcard")
            payment = new CreditCardPayment();
        else if (paymentMethod == "paypal")
            payment = new PayPalPayment();
        else if (paymentMethod == "bitcoin")
            payment = new BitcoinPayment();
        else
            throw new ArgumentException("Unknown payment method");
        
        payment.Charge(100);
    }
}

public interface IPayment
{
    void Charge(decimal amount);
}

public class CreditCardPayment : IPayment
{
    public void Charge(decimal amount) => Console.WriteLine($"Charged ${amount} to credit card");
}

public class PayPalPayment : IPayment
{
    public void Charge(decimal amount) => Console.WriteLine($"Charged ${amount} via PayPal");
}

public class BitcoinPayment : IPayment
{
    public void Charge(decimal amount) => Console.WriteLine($"Charged {amount / 50000} BTC");
}

// Usage:
var checkout = new CheckoutService();
checkout.ProcessOrder("creditcard");
// Output: Charged $100 to credit card
```

**Problems:**
- **Tight coupling**: `CheckoutService` must know about every concrete payment class.
- **Maintainability**: Adding a new payment method (say, `ApplePayPayment`) requires editing `CheckoutService`, not just adding a new class.
- **Testing**: Hard to replace real payments with fakes without mocking the entire `CheckoutService`.
- **Violation of Open/Closed Principle**: The class is not open for extension; you must modify it to extend it.

## The solution: use a Factory

```csharp
// ✓ Decouple creation from usage
public class PaymentFactory
{
    public static IPayment Create(string paymentMethod) => paymentMethod switch
    {
        "creditcard" => new CreditCardPayment(),
        "paypal" => new PayPalPayment(),
        "bitcoin" => new BitcoinPayment(),
        _ => throw new ArgumentException($"Unknown payment method: {paymentMethod}")
    };
}

public class CheckoutService
{
    public void ProcessOrder(string paymentMethod)
    {
        // The caller no longer knows concrete classes—only the interface
        var payment = PaymentFactory.Create(paymentMethod);
        payment.Charge(100);
    }
}

// Usage:
var checkout = new CheckoutService();
checkout.ProcessOrder("creditcard");
// Output: Charged $100 to credit card
```

**Benefits:**
- **Loose coupling**: `CheckoutService` depends only on `IPayment` and `PaymentFactory`, not concrete classes.
- **Easier to extend**: Add a new payment method? Create a new class and update only the factory.
- **Centralized logic**: All creation rules are in one place.
- **Testable**: Easy to inject a fake factory or mock `IPayment`.
- **Respects Open/Closed Principle**: The class is open for extension (new payment types) without modification (no need to edit `CheckoutService`).

## Roles in the Factory pattern

| Role | Responsibility | Example |
|------|---|---|
| **Product** (Interface or Abstract Class) | Declares the interface that all created objects must follow | `IPayment` |
| **ConcreteProduct** | Implements the product interface | `CreditCardPayment`, `PayPalPayment`, `BitcoinPayment` |
| **Factory** | Creates and returns the correct concrete product based on input | `PaymentFactory.Create()` |
| **Client** | Requests an object from the factory; never instantiates concrete products directly | `CheckoutService` |

## First complete example: payments

```csharp
public interface IPayment
{
    void Charge(decimal amount);
}

public class CreditCardPayment : IPayment
{
    public void Charge(decimal amount)
        => Console.WriteLine($"Charged ${amount} to credit card");
}

public class PayPalPayment : IPayment
{
    public void Charge(decimal amount)
        => Console.WriteLine($"Charged ${amount} via PayPal");
}

public class BitcoinPayment : IPayment
{
    public void Charge(decimal amount)
        => Console.WriteLine($"Charged {amount / 50000:F4} BTC");
}

public class PaymentFactory
{
    public static IPayment Create(string paymentMethod) => paymentMethod switch
    {
        "creditcard" => new CreditCardPayment(),
        "paypal" => new PayPalPayment(),
        "bitcoin" => new BitcoinPayment(),
        _ => throw new ArgumentException($"Unknown payment method: {paymentMethod}")
    };
}

// Usage:
var payment1 = PaymentFactory.Create("creditcard");
payment1.Charge(100);  // Output: Charged $100 to credit card

var payment2 = PaymentFactory.Create("paypal");
payment2.Charge(50);   // Output: Charged $50 via PayPal

var payment3 = PaymentFactory.Create("bitcoin");
payment3.Charge(0.001m);  // Output: Charged 0.0000 BTC
```

## Three main forms of the Factory pattern

| Form | What It Is | When to Use | Link |
|------|-----------|-------------|------|
| **Simple Factory** | A class (often with a static method) that returns the product based on a parameter (not an official GoF pattern, just a common practice) | Small number of types, simple decision logic, doesn't need to change often | [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) |
| **Factory Method (GoF)** | An abstract or virtual method in a base class that subclasses override to create different products | A framework or base class needs a hook for creation; you want to extend by subclassing | [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) |
| **Abstract Factory (GoF)** | An interface (or abstract class) for creating FAMILIES of related objects that belong together | You need to swap entire families of implementations (e.g., theme, database provider, test vs. production) | [Abstract Factory Pattern](/content/notes/csharp-abstract-factory-pattern.md) |

## Diagram: how a factory works

```mermaid
classDiagram
    class Client
    class Factory
    class IPayment {
        <<interface>>
        Charge(decimal)
    }
    class CreditCardPayment
    class PayPalPayment

    Client --> Factory : uses
    Factory --> IPayment : creates
    IPayment <|-- CreditCardPayment
    IPayment <|-- PayPalPayment
```

## Common mistakes

1. **A factory that returns the concrete class instead of an interface**
   ```csharp
   // ❌ Defeats the purpose—callers still depend on CreditCardPayment
   public static CreditCardPayment Create(string method)
       => new CreditCardPayment();

   // ✓ Return the interface
   public static IPayment Create(string method)
       => method == "creditcard" ? new CreditCardPayment() : throw new ArgumentException();
   ```

2. **A giant switch that grows forever without organization**
   - If your factory's switch has 20+ branches, consider splitting into multiple factories or a registry pattern. See [Factories and Dependency Injection](/content/notes/csharp-factories-and-dependency-injection.md).

3. **Putting all application logic into the factory**
   - The factory should *create* and return the product. Configuration and business logic belong elsewhere (often in the product, or in a service that uses the factory).

## Quick recap

- **What it does**: Centralizes object creation so callers depend on an interface, not concrete classes.
- **Main benefit**: Loose coupling and extensibility—add new types without changing existing code.
- **Three forms**: Simple Factory (static method), Factory Method (inheritance-based), Abstract Factory (family of objects).
- **When to use**: Many related types to create, decision logic scattered everywhere, or new types arrive frequently.
- **Trade-off**: One more layer of indirection; use it when you have genuine variety, not for every single class.

## Learn more

- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – The simplest and most common form.
- [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) – Classic GoF pattern with inheritance.
- [Abstract Factory Pattern](/content/notes/csharp-abstract-factory-pattern.md) – For families of related objects.
- [Factories and Dependency Injection](/content/notes/csharp-factories-and-dependency-injection.md) – How factories fit with ASP.NET Core DI.
- [Factory vs. Builder and When to Use](/content/notes/csharp-factory-vs-builder-and-when-to-use.md) – Key differences and decision guide.
- [Interfaces Basics](/content/notes/csharp-interfaces-basics.md) – The contract factories rely on.
- [Polymorphism Explained](/content/notes/csharp-polymorphism-explained.md) – Why returning an interface matters.
