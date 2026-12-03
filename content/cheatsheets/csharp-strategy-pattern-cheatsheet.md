---
title: Strategy Pattern Cheatsheet
topic: C#
tags: [csharp, strategy, cheatsheet, reference, pattern]
date: 2026-12-03
---

# Strategy Pattern Cheatsheet

Quick reference for the Strategy pattern in C#: templates, roles, comparisons, when to use it, and common mistakes.

## Basic interface strategy template

```csharp
// 1. Define the strategy interface
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal total);
}

// 2. Implement concrete strategies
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

public class NoDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total)
        => 0m;
}

// 3. Create a context that uses a strategy
public class OrderCalculator
{
    private readonly IDiscountStrategy _discountStrategy;

    public OrderCalculator(IDiscountStrategy discountStrategy)
        => _discountStrategy = discountStrategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _discountStrategy.CalculateDiscount(order.Total);
}

// 4. Use it
var calculator = new OrderCalculator(new LoyaltyDiscount());
decimal price = calculator.CalculateFinalPrice(order);
```

## Delegate strategy template (simple, one operation)

```csharp
// Define context with Func<T, TResult> strategy
public class OrderCalculator
{
    private readonly Func<decimal, decimal> _discountStrategy;

    public OrderCalculator(Func<decimal, decimal> discountStrategy)
        => _discountStrategy = discountStrategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _discountStrategy(order.Total);
}

// Use it with a lambda
var calculator = new OrderCalculator(total => total * 0.1m);
var price = calculator.CalculateFinalPrice(order);

// Or use a named method
decimal LoyaltyDiscount(decimal total) => total * 0.1m;
var calc2 = new OrderCalculator(LoyaltyDiscount);
```

## Strategy pattern roles

| Role | Responsibility | Example |
|------|---|---|
| **Strategy** | Interface defining the algorithm contract | `IDiscountStrategy` |
| **ConcreteStrategy** | Implements the strategy | `LoyaltyDiscount`, `VipDiscount` |
| **Context** | Uses a strategy; doesn't create or choose it | `OrderCalculator` with injected strategy |
| **Client** | Creates a strategy and passes it to context | Code calling `new OrderCalculator(new LoyaltyDiscount())` |

## Interface strategy vs delegate strategy

| Aspect | Interface | Delegate |
|--------|---|---|
| **When to use** | Multiple methods, state, complex logic | Single operation, stateless, simple |
| **Boilerplate** | Class definition + methods | Func/Action + lambda |
| **Testability** | Mock-friendly; easy test doubles | Test lambdas inline |
| **Performance** | Small allocation for class instance | Small allocation for delegate |
| **Example** | `IPaymentProcessor` with 5 methods | `Func<decimal, decimal>` for discount |
| **Naming** | Class names document intent | Lambda has no name; less discoverable |

## Strategy in .NET—you already use it

| Feature | Strategy Type | Example |
|---------|---|---|
| `List<T>.Sort(IComparer<T>)` | Interface | Sort by custom comparison |
| `List<T>.Sort(Comparison<T>)` | Delegate | Sort with lambda: `Sort((x,y) => ...)` |
| `IEnumerable.Where(predicate)` | Delegate | Filter: `Where(x => x.Age > 18)` |
| `IEnumerable.OrderBy(keySelector)` | Delegate | Sort by key: `OrderBy(p => p.Name)` |
| `string.Equals(StringComparison)` | Enum/Strategy | Case-sensitive or case-insensitive |
| `IEnumerable.Select(transformation)` | Delegate | Transform: `Select(x => x * 2)` |

## Dependency Injection registration patterns

**Single strategy:**
```csharp
builder.Services.AddScoped<IDiscountStrategy, LoyaltyDiscount>();
// In class: public MyService(IDiscountStrategy strategy) => _strategy = strategy;
```

**Multiple strategies, pick by IEnumerable:**
```csharp
builder.Services.AddScoped<IShippingStrategy, StandardShipping>();
builder.Services.AddScoped<IShippingStrategy, ExpressShipping>();

// In class:
public MyService(IEnumerable<IShippingStrategy> strategies)
{
    var strategy = strategies.FirstOrDefault(s => s.Name == "express");
}
```

**Multiple strategies with a resolver:**
```csharp
builder.Services.AddScoped<IPaymentStrategyResolver, PaymentStrategyResolver>();

// Resolver maps names to instances
public class PaymentStrategyResolver
{
    public IPaymentStrategy Resolve(string type) => type switch
    {
        "credit-card" => new CreditCardPayment(),
        "paypal" => new PayPalPayment(),
        _ => throw new InvalidOperationException()
    };
}
```

**Keyed services (.NET 8+):**
```csharp
builder.Services.AddKeyedScoped<INotificationStrategy, EmailNotification>("email");
builder.Services.AddKeyedScoped<INotificationStrategy, SmsNotification>("sms");

// In class:
public MyService(IServiceProvider serviceProvider)
{
    var strategy = serviceProvider.GetRequiredKeyedService<INotificationStrategy>("email");
}
```

## Strategy vs other patterns

| Pattern | Intent | Who decides | Can change at runtime | Typical use |
|---------|--------|---|---|---|
| **Strategy** | Choose an algorithm | Client/caller | Yes | Discount, shipping, sort order |
| **State** | Object changes own behavior | Object itself | Yes | Game character (Idle → Running → Jumping) |
| **Factory** | Choose which class to create | Factory | No (one-time) | Database provider, theme family |
| **Template Method** | Fixed steps, varying parts | Subclass | No (inheritance) | Report builder (HTML/CSV formats) |
| **Decorator** | Add behavior to object | Wrapper | Yes (stack) | Logger, encryption, compression |
| **if/else** | Direct conditional | Branch | Yes (condition changes) | Simple 2–3 cases |

## Decision: when do I need Strategy?

| Condition | Use Strategy? |
|-----------|---|
| Only 1–2 simple cases | No, if/else is fine |
| 3+ cases or growing | **Yes** |
| Cases are complex or multi-line | **Yes** |
| Cases change without editing main code | **Yes** |
| Need to test each case independently | **Yes** |
| Object manages its own behavior | No, use State |
| Choosing which class to create | No, use Factory |
| Fixed algorithm structure | No, use Template Method |

## Common mistakes and fixes

| Mistake | Why it's wrong | Fix |
|---------|---|---|
| **Context checks concrete type** `if (strategy is LoyaltyDiscount)` | Defeats the pattern; context should only know interface | Remove the type check; use interface methods only |
| **Strategy accesses private context fields** | Violates encapsulation; strategies can't be independent | Pass data as method parameters, not through shared state |
| **Sharing stateful strategy instances** | One context's changes affect another | Create separate instances: `new MyStrategy()` for each context |
| **Interface with 10+ methods** | "God interface"; not a focused strategy | Split into smaller, focused strategy interfaces |
| **Lambda that becomes 20 lines** | Too complex for a lambda | Extract into a named method or strategy class |
| **Null checks for missing strategy** | Null handling scattered | Use Null Object pattern: `new NoDiscount()` |
| **Service locator in strategy** `_serviceProvider.GetService(...)` | Anti-pattern; strategies should be independent | Inject dependencies in the constructor, not inside methods |

## Quick recap checklist

- ✅ Define a **strategy interface** with the algorithm contract
- ✅ Create **concrete strategy classes** implementing the interface
- ✅ Give the **context** a strategy field (via constructor or property)
- ✅ The context **delegates to the strategy**, never checks its type
- ✅ **Client chooses** and passes the strategy
- ✅ Test strategies **independently**; test context with **fake strategies**
- ✅ Use **composition**, not inheritance (Strategy uses has-a)
- ✅ Avoid if/else chains; prefer the Strategy pattern for 3+ cases
- ✅ For **simple, one-operation strategies**, use `Func<T, TResult>` instead of a class
- ✅ In **ASP.NET Core**, register strategies in DI and inject them

## Learn more

- [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md) – Full explanation
- [Strategy Implementation](/content/notes/csharp-strategy-implementation.md) – Fixed and swappable strategies
- [Strategy with Delegates and Lambdas](/content/notes/csharp-strategy-with-delegates-and-lambdas.md) – Func-based strategies
- [Strategy and Dependency Injection](/content/notes/csharp-strategy-and-dependency-injection.md) – DI patterns
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – Comparisons
- [Strategy in Unit Tests](/content/notes/csharp-strategy-in-unit-tests.md) – Testing patterns
