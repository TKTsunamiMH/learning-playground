---
term: Strategy pattern
fullName: Behavioral design pattern for encapsulating interchangeable algorithms
category: Design Pattern
tags: [csharp, strategy, design-pattern, behavioral, pattern]
date: 2026-12-03
---

## In short
The Strategy pattern is a behavioral design pattern that defines a family of interchangeable algorithms, encapsulates each one, and lets the caller choose or swap one at runtime. Instead of a large if/else chain deciding how to perform a task, you create an interface for the task and separate implementations for each variation.

## What it means for a C# developer
When you have code that says "if type A, do this; if type B, do that," Strategy lets you replace that with pluggable, testable algorithm classes:

```csharp
// Without Strategy: messy if/else
public decimal CalculateDiscount(Order order)
{
    if (order.CustomerType == "loyalty")
        return order.Total * 0.1m;
    else if (order.CustomerType == "vip")
        return order.Total * 0.2m;
    else
        return 0m;
}

// With Strategy: clean, extensible
var calculator = new OrderCalculator(new LoyaltyDiscount());
decimal discount = calculator.CalculateDiscount(order);
```

## Example
```csharp
// Define the strategy interface
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal total);
}

// Each algorithm is a separate class
public class LoyaltyDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total) => total * 0.1m;
}

public class VipDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total) => total * 0.2m;
}

// Context uses a strategy (doesn't choose which one)
public class OrderCalculator
{
    private readonly IDiscountStrategy _strategy;

    public OrderCalculator(IDiscountStrategy strategy)
        => _strategy = strategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _strategy.CalculateDiscount(order.Total);
}

// Usage: pick a strategy and pass it to the calculator
var calc = new OrderCalculator(new LoyaltyDiscount());
var price = calc.CalculateFinalPrice(order);  // Uses LoyaltyDiscount
```

## Why it's useful
- **Open/Closed Principle**: Add new algorithms without editing existing code.
- **Easy to test**: Each strategy is tested independently; context is tested with fake strategies.
- **Runtime swapping**: Change algorithms at runtime without changing the context.
- **No if/else chains**: Polymorphism replaces conditional logic.
- **Single Responsibility**: Each strategy class owns one algorithm.
- **Cleaner code**: Intent is clear when you say "use this strategy" instead of branching on a type.

## Common use cases in .NET
- **Sorting**: `Sort(IComparer<T>)` and `Sort(Comparison<T>)` are Strategy patterns
- **LINQ predicates**: `Where(predicate)` and `OrderBy(keySelector)` accept strategies
- **String comparison**: `StringComparison.OrdinalIgnoreCase` and `StringComparer`
- **Dependency Injection**: Registering `IPaymentProcessor` implementations

## Strategy vs similar patterns
- **State**: Object changes its own behavior when state changes; Strategy is chosen by the caller
- **Factory**: Chooses which class to create; Strategy chooses which algorithm to use
- **Template Method**: Inheritance-based, fixed steps; Strategy is composition-based, full replacement
- **Decorator**: Wraps to add behavior; Strategy replaces behavior

## Related terms
- [Design pattern](/glossary/design-pattern) (broader category)
- [State pattern](/glossary/state-pattern) (similar, but object manages itself)
- [Factory method](/glossary/factory-method) (often used with Strategy to pick one)
- [Open/Closed principle](/glossary/open-closed-principle) (Strategy achieves this)
- [Polymorphism](/glossary/oop) (Strategy relies on interface-based polymorphism)

## Learn more
- [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md) – Full explanation
- [Strategy Implementation](/content/notes/csharp-strategy-implementation.md) – Fixed and swappable strategies
- [Strategy with Delegates and Lambdas](/content/notes/csharp-strategy-with-delegates-and-lambdas.md) – Func-based alternatives
- [Strategy and Dependency Injection](/content/notes/csharp-strategy-and-dependency-injection.md) – Using with DI containers
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – Comparisons
- [Strategy Pattern Cheatsheet](/content/cheatsheets/csharp-strategy-pattern-cheatsheet.md) – Quick reference
