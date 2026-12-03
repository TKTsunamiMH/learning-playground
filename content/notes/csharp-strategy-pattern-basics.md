---
title: Strategy Pattern Basics in C#
topic: C#
tags: [csharp, strategy, design-pattern, behavioral, pattern]
date: 2026-12-03
---

# Strategy Pattern Basics in C#

The **Strategy pattern** is a behavioral design pattern that defines a family of interchangeable algorithms, encapsulates each one behind a common interface, and lets the calling code choose or swap one at runtime. It converts an algorithm or decision into an object that can be passed around, selected, or changed without modifying the code that uses it.

## The problem: growing if/else chains

Imagine calculating a discount based on customer type. As new customer types are added, the code grows unmaintainable:

```csharp
// ❌ Without Strategy: switch chain that must be edited every time
public class OrderCalculator
{
    public decimal CalculateDiscount(Order order, string customerType)
    {
        if (customerType == "regular")
            return order.Total * 0.0m;  // No discount
        else if (customerType == "loyalty")
            return order.Total * 0.1m;  // 10% discount
        else if (customerType == "vip")
            return order.Total * 0.20m;  // 20% discount
        else if (customerType == "premium")
            return order.Total * 0.25m;  // 25% discount
        else
            throw new InvalidOperationException($"Unknown type: {customerType}");
    }
}

public class Order
{
    public decimal Total { get; set; }
}

// Usage:
var calculator = new OrderCalculator();
Console.WriteLine(calculator.CalculateDiscount(new Order { Total = 100 }, "loyalty"));
// Output: 10
```

**Problems:**
- The method must be edited when a new type is added.
- Logic is scattered in one large conditional.
- Hard to test each case independently.
- Each type knows how to calculate itself; why isn't that separate?

## The solution: Strategy pattern

Create an interface for the discount logic, and let each type implement it:

```csharp
// Strategy: the common interface
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal total);
}

// Concrete strategies: each implements the interface
public class NoDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total)
        => 0m;
}

public class PercentageDiscount : IDiscountStrategy
{
    private readonly decimal _percentage;

    public PercentageDiscount(decimal percentage)
        => _percentage = percentage;

    public decimal CalculateDiscount(decimal total)
        => total * _percentage;
}

public class LoyaltyDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total)
        => total * 0.1m;
}

public class VipDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total)
        => total * 0.2m;
}

// Context: uses a strategy without knowing which concrete one
public class OrderCalculator
{
    private readonly IDiscountStrategy _discountStrategy;

    public OrderCalculator(IDiscountStrategy discountStrategy)
        => _discountStrategy = discountStrategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _discountStrategy.CalculateDiscount(order.Total);
}

public class Order
{
    public decimal Total { get; set; }
}

// Usage:
var order = new Order { Total = 100 };

// Use different strategies without changing OrderCalculator
var calculator1 = new OrderCalculator(new NoDiscount());
Console.WriteLine(calculator1.CalculateFinalPrice(order));  // Output: 100

var calculator2 = new OrderCalculator(new LoyaltyDiscount());
Console.WriteLine(calculator2.CalculateFinalPrice(order));  // Output: 90

var calculator3 = new OrderCalculator(new VipDiscount());
Console.WriteLine(calculator3.CalculateFinalPrice(order));  // Output: 80

var calculator4 = new OrderCalculator(new PercentageDiscount(0.25m));
Console.WriteLine(calculator4.CalculateFinalPrice(order));  // Output: 75
```

**Key benefit:** `OrderCalculator` knows nothing about `LoyaltyDiscount` or `VipDiscount`. It only knows `IDiscountStrategy`. Add a new strategy without touching the calculator.

## Roles in the Strategy pattern

| Role | Purpose | Example |
|------|---------|---------|
| **Strategy** | The interface defining the algorithm contract | `IDiscountStrategy` |
| **ConcreteStrategy** | Implements the strategy interface | `LoyaltyDiscount`, `VipDiscount` |
| **Context** | The class that uses a strategy; doesn't create or choose it | `OrderCalculator` receives a strategy in constructor |
| **Client** | Instantiates a concrete strategy and passes it to the context | Code creating `new OrderCalculator(new LoyaltyDiscount())` |

## Class diagram

```mermaid
classDiagram
    class IDiscountStrategy {
        <<interface>>
        +CalculateDiscount(decimal): decimal
    }
    class NoDiscount {
        +CalculateDiscount(decimal): decimal
    }
    class PercentageDiscount {
        -percentage: decimal
        +CalculateDiscount(decimal): decimal
    }
    class LoyaltyDiscount {
        +CalculateDiscount(decimal): decimal
    }
    class OrderCalculator {
        -strategy: IDiscountStrategy
        +OrderCalculator(IDiscountStrategy)
        +CalculateFinalPrice(Order): decimal
    }
    class Order {
        +Total: decimal
    }

    IDiscountStrategy <|-- NoDiscount
    IDiscountStrategy <|-- PercentageDiscount
    IDiscountStrategy <|-- LoyaltyDiscount
    OrderCalculator --> IDiscountStrategy
    OrderCalculator --> Order
```

## Comparison with hard-coded if/else

| Aspect | if/else | Strategy |
|--------|---------|----------|
| **Adding a new type** | Edit the method | Add a new class implementing the interface |
| **Testing** | Test all cases in one test | Test each strategy independently |
| **Dependencies** | Context knows all concrete types | Context knows only the interface |
| **Responsibility** | Context decides logic for each case | Each strategy owns its logic |
| **Code change** | Edit existing code | Add new code |

## First complete example with console output

```csharp
public interface IShippingStrategy
{
    decimal CalculateShippingCost(decimal weight);
}

public class StandardShipping : IShippingStrategy
{
    public decimal CalculateShippingCost(decimal weight)
        => weight * 2m;
}

public class ExpressShipping : IShippingStrategy
{
    public decimal CalculateShippingCost(decimal weight)
        => weight * 5m;
}

public class FreeShippingOverAmount : IShippingStrategy
{
    private readonly decimal _threshold;

    public FreeShippingOverAmount(decimal threshold)
        => _threshold = threshold;

    public decimal CalculateShippingCost(decimal orderTotal)
        => orderTotal >= _threshold ? 0 : orderTotal * 1.5m;
}

public class Order
{
    public string Product { get; set; }
    public decimal Weight { get; set; }
    public decimal Total { get; set; }
}

public class ShippingCalculator
{
    private readonly IShippingStrategy _strategy;

    public ShippingCalculator(IShippingStrategy strategy)
        => _strategy = strategy;

    public void PrintShippingCost(Order order)
    {
        decimal cost = _strategy.CalculateShippingCost(order.Weight);
        Console.WriteLine($"Shipping for {order.Product}: ${cost:F2}");
    }
}

// Program.cs
var order = new Order { Product = "Book", Weight = 2m, Total = 50m };

var standardCalc = new ShippingCalculator(new StandardShipping());
standardCalc.PrintShippingCost(order);
// Output: Shipping for Book: $4.00

var expressCalc = new ShippingCalculator(new ExpressShipping());
expressCalc.PrintShippingCost(order);
// Output: Shipping for Book: $10.00

var freeCalc = new ShippingCalculator(new FreeShippingOverAmount(100m));
freeCalc.PrintShippingCost(order);
// Output: Shipping for Book: $3.00
```

## Common mistakes

- **Context still checks the concrete type**: `if (strategy is LoyaltyDiscount)` defeats the purpose. The context should only know the interface.
- **A strategy that accesses private fields in the context**: Strategies should be independent. If a strategy needs data from the context, pass it as a parameter to the strategy method, not through shared state.
- **Strategies with hidden state**: If a strategy has fields that change, make sure instances are not shared between different contexts. Otherwise, one context's use of the strategy affects another.

## Quick recap

- The Strategy pattern replaces a switch or if/else chain with an interface and concrete implementations.
- Each algorithm is a separate class that implements the strategy interface.
- The context receives a strategy (usually via constructor injection) and delegates to it.
- Adding a new algorithm is as simple as adding a new class; no existing code changes.
- Strategies are testable in isolation.
- Use when you have several interchangeable ways to do the same thing.
