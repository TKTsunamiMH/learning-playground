---
title: Strategy with Delegates and Lambdas in C#
topic: C#
tags: [csharp, strategy, delegates, lambdas, design-pattern, functional]
date: 2026-12-03
---

# Strategy with Delegates and Lambdas in C#

In C#, a strategy does not always need to be a class. A delegate (such as `Func<T, TResult>` or `Action<T>`) or a lambda function can serve as a strategy just as effectively. This often results in less boilerplate and is idiomatic in modern C#.

## Strategy as a delegate: same idea, less code

A `Func<T, TResult>` or `Action<T>` can be a strategy. Here's the same discount example with and without an interface:

**With an interface (traditional Strategy pattern):**

```csharp
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal total);
}

public class LoyaltyDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total)
        => total * 0.1m;
}

public class OrderCalculator
{
    private readonly IDiscountStrategy _strategy;

    public OrderCalculator(IDiscountStrategy strategy)
        => _strategy = strategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _strategy.CalculateDiscount(order.Total);
}

var calculator = new OrderCalculator(new LoyaltyDiscount());
Console.WriteLine(calculator.CalculateFinalPrice(new Order { Total = 100 }));
// Output: 90
```

**With a delegate (simpler, no class needed):**

```csharp
public class OrderCalculator
{
    private readonly Func<decimal, decimal> _discountStrategy;

    public OrderCalculator(Func<decimal, decimal> discountStrategy)
        => _discountStrategy = discountStrategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _discountStrategy(order.Total);
}

// No need for a class; pass a lambda directly
var calculator = new OrderCalculator(total => total * 0.1m);
Console.WriteLine(calculator.CalculateFinalPrice(new Order { Total = 100 }));
// Output: 90

// Or use a named method
decimal LoyaltyDiscount(decimal total) => total * 0.1m;
var calculator2 = new OrderCalculator(LoyaltyDiscount);
```

## Comparison: interface vs delegate strategy

| Aspect | Interface Strategy | Delegate Strategy |
|--------|---|---|
| **Boilerplate** | Class definition, constructor, method | Func/Action, one lambda or method reference |
| **State** | Can have fields; instance per context | No state (or closure captures) |
| **Multiple methods** | Natural; several methods in interface | Awkward; use multiple parameters or tuples |
| **Naming** | Class and method names make intent clear | Lambda has no name; less discoverable |
| **Testability** | Mock-friendly; easy to create test doubles | Easy to pass test lambdas inline |
| **Dependency Injection** | Registered in DI container | Passed directly or via factory |
| **Performance** | Small allocation for class instance | Small allocation for delegate |
| **Use case** | Several related methods, state, complex logic | Single operation, simple, one-liner |

## Strategies you already use in .NET

C# and .NET already use the Strategy pattern extensively through delegates and interfaces. You probably use them without realizing it.

### Sorting with IComparer and Comparison

```csharp
var numbers = new[] { 3, 1, 4, 1, 5, 9, 2, 6 };

// Strategy 1: Using IComparer (interface strategy)
numbers.Sort(new DescendingComparer());  // Sort in descending order

public class DescendingComparer : IComparer<int>
{
    public int Compare(int x, int y)
        => y.CompareTo(x);
}

// Strategy 2: Using Comparison<T> (delegate strategy)
numbers.Sort((x, y) => y.CompareTo(x));  // Same result, no class needed
// Output: [9, 6, 5, 4, 3, 2, 1, 1]
```

### LINQ predicates as strategies

`Where` and other LINQ methods accept predicates—functions that decide which items to include:

```csharp
var numbers = new[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// Strategy: "include even numbers"
var evenNumbers = numbers.Where(n => n % 2 == 0);
// Output: [2, 4, 6, 8, 10]

// Strategy: "include numbers greater than 5"
var largeNumbers = numbers.Where(n => n > 5);
// Output: [6, 7, 8, 9, 10]

// Strategies are passed to Where, which uses them to filter
// This is the Strategy pattern applied to filtering
```

### LINQ OrderBy with key selectors

```csharp
var people = new[]
{
    new { Name = "Alice", Age = 30 },
    new { Name = "Bob", Age = 25 },
    new { Name = "Charlie", Age = 35 }
};

// Strategy: "sort by age"
var byAge = people.OrderBy(p => p.Age);
// Output: Bob (25), Alice (30), Charlie (35)

// Strategy: "sort by name"
var byName = people.OrderBy(p => p.Name);
// Output: Alice, Bob, Charlie

// Each lambda is a strategy for extracting the sort key
```

### StringComparison and StringComparer

```csharp
var str1 = "Hello";
var str2 = "hello";

// Strategy: case-sensitive comparison (default)
bool result1 = str1.Equals(str2);
// Output: false

// Strategy: case-insensitive comparison
bool result2 = str1.Equals(str2, StringComparison.OrdinalIgnoreCase);
// Output: true

// Or use StringComparer (interface strategy)
var comparer = StringComparer.OrdinalIgnoreCase;
bool result3 = comparer.Equals(str1, str2);
// Output: true
```

### LINQ Select with transformation strategies

```csharp
var numbers = new[] { 1, 2, 3, 4, 5 };

// Strategy: "multiply by 2"
var doubled = numbers.Select(n => n * 2);
// Output: [2, 4, 6, 8, 10]

// Strategy: "convert to string and add suffix"
var strings = numbers.Select(n => $"Number: {n}");
// Output: ["Number: 1", "Number: 2", ...]

// Select accepts a function that transforms each element—a strategy for transformation
```

## Storing and applying multiple strategies

**Store strategies in a dictionary:**

```csharp
// Dictionary of named discount strategies
var discountStrategies = new Dictionary<string, Func<decimal, decimal>>
{
    ["loyalty"] = total => total * 0.1m,
    ["vip"] = total => total * 0.2m,
    ["bulk"] = total => total * 0.05m,
    ["none"] = total => 0m,
};

var order = new Order { Total = 100 };

// Look up and apply a strategy
string discountType = "vip";
if (discountStrategies.TryGetValue(discountType, out var strategy))
{
    decimal discount = strategy(order.Total);
    Console.WriteLine($"Discount: ${discount}");
    // Output: Discount: $20
}
else
{
    Console.WriteLine("Unknown discount type");
}
```

**Apply multiple strategies in sequence:**

```csharp
// A chain of transformation strategies
var strategies = new List<Func<int, int>>
{
    x => x * 2,      // Double
    x => x + 10,     // Add 10
    x => x / 2       // Divide by 2
};

int value = 5;
foreach (var strategy in strategies)
{
    value = strategy(value);
}

Console.WriteLine(value);
// 5 * 2 = 10, + 10 = 20, / 2 = 10
// Output: 10
```

## When to choose an interface strategy vs a delegate

**Choose an interface (class strategy) when:**
- The strategy has **multiple related methods** (not just one operation).
- The strategy needs **internal state** (fields that persist across calls).
- **Naming clarity** is important (class names document intent better than lambdas).
- **Testability** requires injecting mock implementations.
- The strategy is **registered in a DI container**.
- Strategies grow into **complex logic** that spans multiple lines.

```csharp
// Use an interface: multiple methods, state, complex logic
public interface IPaymentProcessor
{
    bool Validate(PaymentInfo info);
    decimal CalculateFee(decimal amount);
    string Process(PaymentInfo info, decimal amount);
}

public class CreditCardProcessor : IPaymentProcessor
{
    private readonly string _apiKey;

    public CreditCardProcessor(string apiKey)
        => _apiKey = apiKey;

    public bool Validate(PaymentInfo info)
        => !string.IsNullOrEmpty(info.CardNumber);

    public decimal CalculateFee(decimal amount)
        => amount * 0.029m + 0.30m;

    public string Process(PaymentInfo info, decimal amount)
        => $"Processing ${amount} with card ending in {info.CardNumber.Substring(12)}";
}
```

**Choose a delegate (Func/Action) when:**
- The strategy is **one simple operation** (one or two lines).
- **No state** is needed.
- It's used in **LINQ, sorting, or filtering** contexts.
- **Testability** can be achieved by passing test lambdas inline.
- The strategy is **rarely changed** after creation.

```csharp
// Use a delegate: one operation, simple, no state
Func<decimal, decimal> calculateDiscount = total => total * 0.1m;

var calculator = new OrderCalculator(calculateDiscount);
var price = calculator.CalculateFinalPrice(new Order { Total = 100 });
// Output: 90
```

## Decision flowchart: interface or delegate?

```mermaid
flowchart TD
    A[Do I need a strategy?] -->|No| B[Use direct code]
    A -->|Yes| C{Multiple related methods<br/>or state?}
    C -->|Yes| D[Use an interface<br/>with classes]
    C -->|No| E{One simple<br/>operation?}
    E -->|Yes| F[Use Func/Action<br/>with lambda]
    E -->|No| D
```

## Common mistakes

- **A lambda that grows into a monster**: If a lambda becomes more than 3–5 lines, extract it into a named method or class. At that point, the complexity warrants a proper interface strategy.
  ```csharp
  // ❌ Avoid this
  Func<Order, decimal> calculatePrice = order =>
  {
      var basePrice = order.Items.Sum(i => i.Price * i.Quantity);
      var discount = order.IsVip ? basePrice * 0.2m : basePrice * 0.1m;
      var tax = (basePrice - discount) * 0.07m;
      var shipping = order.Weight > 50 ? 25m : 10m;
      return basePrice - discount + tax + shipping;
  };

  // ✓ Better: extract into a method or class
  public class OrderPricingStrategy : IPricingStrategy
  {
      public decimal CalculatePrice(Order order) { /* ... */ }
  }
  ```

- **An interface for a one-line behavior**: If a strategy is a single operation with no state, a delegate is sufficient and clearer.
  ```csharp
  // ❌ Overkill
  public interface IDiscountCalculator
  {
      decimal Calculate(decimal total);
  }

  public class TenPercentDiscount : IDiscountCalculator
  {
      public decimal Calculate(decimal total) => total * 0.1m;
  }

  // ✓ Simpler
  Func<decimal, decimal> tenPercentDiscount = total => total * 0.1m;
  ```

## Quick recap

- In C#, a strategy can be a **delegate** (Func, Action) or a **lambda** without creating a class.
- Delegates are ideal for **single-operation strategies** with no state.
- **Multiple methods or state** require a proper interface and class.
- .NET already uses delegates and interfaces as strategies throughout: `IComparer`, `Comparison<T>`, LINQ predicates, `Select`, `StringComparison`.
- **Choose interfaces** for complex, stateful, or multi-method strategies; **choose delegates** for simple, one-operation cases.
- Avoid lambdas that become too long; extract them into named methods or classes.

## Learn more

- [LINQ Basics](/content/notes/csharp-linq-basics.md) – How LINQ predicates are strategies.
- [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md) – The classical interface-based approach.
- [Strategy Implementation](/content/notes/csharp-strategy-implementation.md) – Fixed and swappable strategies.
