---
term: Factory pattern
fullName: Creational design pattern for centralizing object creation
category: Design Pattern
tags: [csharp, factory, design-pattern, creational, pattern]
date: 2026-12-02
---

## In short
The Factory pattern is a creational design pattern that centralizes object creation into a dedicated method or class. Instead of scattering `new ConcreteClass()` throughout your code, you ask a factory for "an object of kind X" without knowing which concrete class is created. The factory returns an interface, decoupling callers from concrete implementations.

## What it means for a C# developer
Instead of your code knowing about every payment type:

```csharp
// ❌ Without factory: tight coupling
if (method == "creditcard")
    payment = new CreditCardPayment();
else if (method == "paypal")
    payment = new PayPalPayment();
```

You ask a factory:

```csharp
// ✓ With factory: loose coupling
var payment = PaymentFactory.Create("paypal");  // Returns IPayment
```

## Example
```csharp
public interface IPayment
{
    void Charge(decimal amount);
}

public class PaymentFactory
{
    public static IPayment Create(string method) => method switch
    {
        "creditcard" => new CreditCardPayment(),
        "paypal" => new PayPalPayment(),
        _ => throw new ArgumentException()
    };
}

// Usage:
var payment = PaymentFactory.Create("paypal");
payment.Charge(100);  // Works without knowing it's PayPalPayment
```

## Why it's useful
- **Loose coupling**: Code depends on `IPayment`, not concrete classes.
- **Easy to extend**: Add a new payment type without changing existing code (Open/Closed Principle).
- **Testable**: Replace the factory with a fake for testing.
- **Centralized logic**: All creation rules are in one place.

## Factory pattern variants
- **Simple Factory**: A static method that returns the product based on a parameter.
- **Factory Method (GoF)**: An abstract method that subclasses override to create products.
- **Abstract Factory (GoF)**: An interface for creating multiple related products that belong together.

## Related terms
- [Factory Method](/glossary/factory-method) (a specific GoF variant)
- [Design pattern](/glossary/design-pattern) (broader category)
- [Builder pattern](/glossary/builder-pattern) (alternative for complex objects; different goal: builder controls *how* to assemble, factory controls *which* type)
- [Dependency Injection (DI)](/glossary/dependency-injection-di) (often replaces custom factories in ASP.NET Core)

## Learn more
- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Full explanation with examples
- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – The simplest and most common form
- [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) – Classic GoF inheritance-based variant
- [Abstract Factory Pattern](/content/notes/csharp-abstract-factory-pattern.md) – For families of related objects
- [Factory Pattern Cheatsheet](/content/cheatsheets/csharp-factory-pattern-cheatsheet.md) – Quick reference
