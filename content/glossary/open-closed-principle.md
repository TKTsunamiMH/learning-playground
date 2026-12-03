---
term: Open/Closed principle
fullName: Software should be open for extension but closed for modification
category: SOLID Principle
tags: [csharp, solid, open-closed, ocp, principle, design]
date: 2026-12-03
---

## In short
The Open/Closed Principle (OCP) states that software entities (classes, modules, functions) should be open for *extension* (you can add new behavior) but closed for *modification* (you should not edit existing code). The goal is to add features without changing existing, tested code.

## What it means for a C# developer
Instead of editing an existing method every time you need new behavior, you design your code so new behavior can be added by extending classes or implementing interfaces:

```csharp
// Closed for modification: bad approach
public class DiscountCalculator
{
    public decimal Calculate(Order order)
    {
        // Every time you add a customer type, you edit this method
        if (order.CustomerType == "loyalty")
            return order.Total * 0.1m;
        else if (order.CustomerType == "vip")  // ← You had to modify this method
            return order.Total * 0.2m;
        else
            return 0m;
    }
}

// Open for extension: good approach
public interface IDiscountStrategy
{
    decimal Calculate(decimal total);
}

public class LoyaltyDiscount : IDiscountStrategy
{
    public decimal Calculate(decimal total) => total * 0.1m;
}

public class VipDiscount : IDiscountStrategy
{
    public decimal Calculate(decimal total) => total * 0.2m;
}

// Add a new discount type without touching DiscountCalculator
public class PremiumDiscount : IDiscountStrategy
{
    public decimal Calculate(decimal total) => total * 0.3m;
}

public class DiscountCalculator
{
    private readonly IDiscountStrategy _strategy;

    public DiscountCalculator(IDiscountStrategy strategy)
        => _strategy = strategy;

    public decimal Calculate(Order order)
        => order.Total - _strategy.Calculate(order.Total);  // No changes needed
}
```

## How to achieve Open/Closed

**Use abstraction (interfaces and base classes):**
```csharp
public interface IPaymentProcessor
{
    void ProcessPayment(decimal amount);
}

public class CreditCardProcessor : IPaymentProcessor
{
    public void ProcessPayment(decimal amount) { }
}

// Add new processor: extend, don't modify
public class PayPalProcessor : IPaymentProcessor
{
    public void ProcessPayment(decimal amount) { }
}
```

**Use composition and dependency injection:**
```csharp
public class OrderService
{
    private readonly IPaymentProcessor _processor;

    public OrderService(IPaymentProcessor processor)
        => _processor = processor;  // Open: accepts any processor
}
```

**Use templates and hooks (Template Method pattern):**
```csharp
public abstract class ReportBuilder
{
    public void Build()
    {
        GatherData();
        FormatData();  // Hook: subclasses override
        WriteOutput();
    }

    protected abstract void FormatData();  // Closed: structure doesn't change
}
```

## Open/Closed vs common mistakes

| Approach | Open/Closed? | Why |
|----------|---|---|
| **If/else with type checking** | ❌ Closed | Must edit method for each new type |
| **Strategy/Factory pattern** | ✅ Open | Add new class, inject it; no edits |
| **Inheritance/subclassing** | ✅ Open | Add subclass; base class unchanged |
| **Configuration over code** | ✅ Open | Change behavior via config file |
| **Plugins/extensions** | ✅ Open | Load at runtime; no code change |

## Related to other SOLID principles

- **Single Responsibility Principle (SRP)**: Each class has one reason to change; this makes extension safe
- **Liskov Substitution Principle (LSP)**: New implementations must be substitutable; they don't break callers
- **Dependency Inversion Principle (DIP)**: Depend on abstractions; makes extension possible

## Example: before and after OCP

**❌ Not Open/Closed: Closes the method**
```csharp
public class ShippingCalculator
{
    public decimal CalculateShipping(Order order)
    {
        if (order.ShippingType == "standard")
            return order.Weight * 2;
        else if (order.ShippingType == "express")
            return order.Weight * 5;
        // Add a new type? Edit this method again.
    }
}
```

**✅ Open/Closed: Opens for extension**
```csharp
public interface IShippingStrategy
{
    decimal Calculate(decimal weight);
}

public class StandardShipping : IShippingStrategy
{
    public decimal Calculate(decimal weight) => weight * 2;
}

public class ExpressShipping : IShippingStrategy
{
    public decimal Calculate(decimal weight) => weight * 5;
}

// Add new types by implementing the interface; don't edit existing code
public class OvernightShipping : IShippingStrategy
{
    public decimal Calculate(decimal weight) => weight * 10;
}

public class ShippingCalculator
{
    private readonly IShippingStrategy _strategy;

    public ShippingCalculator(IShippingStrategy strategy)
        => _strategy = strategy;

    public decimal CalculateShipping(Order order)
        => _strategy.Calculate(order.Weight);  // No changes needed
}
```

## Common OCP patterns in .NET

| Pattern | How it achieves OCP |
|---------|---|
| **Strategy** | Each algorithm is a separate class; add new ones without editing context |
| **Factory** | Creation logic in one place; extend by adding new types |
| **Decorator** | Each decorator adds one behavior; stack them in any order |
| **Observer** | Subjects don't know subscribers; add new subscribers without change |
| **Template Method** | Base class structure fixed; subclasses override specific steps |
| **Dependency Injection** | Inject implementations; change behavior without code changes |

## Practical benefits

- **Lower risk**: Existing, tested code stays unchanged
- **Easier testing**: New features can be tested independently
- **Faster development**: Less duplication, more reuse
- **Team scalability**: Developers can extend independently without conflicts
- **Maintainability**: Clear separation of concerns; easier to understand and modify

## Related terms
- [SOLID principles](/glossary/solid) (broader principle set)
- [Single Responsibility Principle (SRP)](/glossary/srp)
- [Liskov Substitution Principle (LSP)](/glossary/lsp)
- [Dependency Inversion Principle (DIP)](/glossary/dip)
- [Strategy pattern](/glossary/strategy-pattern) (implements OCP well)
- [Design pattern](/glossary/design-pattern) (patterns help achieve OCP)

## Learn more
- [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md) – A pattern that embodies OCP
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – How patterns achieve OCP
