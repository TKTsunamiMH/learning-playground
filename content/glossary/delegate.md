---
term: Delegate
fullName: A type-safe function pointer or callback in C#
category: C# Fundamentals
tags: [csharp, delegate, functional, callback, type-safe]
date: 2026-12-03
---

## In short
A delegate is a type-safe reference to a method. It's like a typed variable that holds a function instead of a value. Delegates are used for callbacks, event handling, and passing behavior as a parameter (the Strategy pattern).

## What it means for a C# developer
Instead of passing just data to a method, delegates let you pass behavior (a function) as a parameter. This is powerful for callbacks and creating flexible, reusable code:

```csharp
// Define a delegate: "a function that takes an int and returns an int"
public delegate int MathOperation(int a, int b);

// Use it: a method can accept a delegate parameter
public void Perform(int x, int y, MathOperation operation)
{
    int result = operation(x, y);
    Console.WriteLine($"Result: {result}");
}

// Pass different functions
Perform(5, 3, Add);      // Pass the Add method
Perform(5, 3, Subtract); // Pass the Subtract method

public int Add(int a, int b) => a + b;
public int Subtract(int a, int b) => a - b;
```

## Common delegate types: Func and Action

You rarely declare custom delegates. Instead, use built-in `Func<T, TResult>` and `Action<T>`:

```csharp
// Action<T>: does something, returns nothing
public Action<string> LogMessage = msg => Console.WriteLine($"[LOG] {msg}");
LogMessage("Hello");

// Func<T, TResult>: takes T, returns TResult
public Func<int, int> Double = x => x * 2;
int result = Double(5);  // Returns 10

// Func with multiple inputs
public Func<int, int, int> Add = (a, b) => a + b;
result = Add(3, 4);  // Returns 7
```

## Delegates as the Strategy pattern

Delegates are lightweight strategies. Instead of an interface and classes, use `Func`:

```csharp
// Interface-based strategy (formal, complex)
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal total);
}

public class LoyaltyDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total) => total * 0.1m;
}

public class OrderCalculator
{
    private readonly IDiscountStrategy _strategy;
    public OrderCalculator(IDiscountStrategy strategy)
        => _strategy = strategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _strategy.CalculateDiscount(order.Total);
}

// Delegate-based strategy (simple, one-liner)
public class OrderCalculator
{
    private readonly Func<decimal, decimal> _strategy;
    public OrderCalculator(Func<decimal, decimal> strategy)
        => _strategy = strategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _strategy(order.Total);
}

// Usage: pass a lambda
var calc = new OrderCalculator(total => total * 0.1m);
var price = calc.CalculateFinalPrice(order);
```

## Delegates in .NET events and callbacks

Delegates are the foundation of .NET events:

```csharp
// Define an event using a delegate
public event EventHandler OnOrderCreated;

// Raise the event
protected void OnOrderCreatedRaised(EventArgs e)
{
    OnOrderCreated?.Invoke(this, e);
}

// Subscribe with a callback (method or lambda)
order.OnOrderCreated += (sender, e) => Console.WriteLine("Order created!");
```

## Delegates in LINQ

LINQ heavily uses delegates as predicates and transformations:

```csharp
// Where() takes a Func<T, bool> (a predicate)
var adults = people.Where(p => p.Age >= 18);

// Select() takes a Func<T, TResult> (a transformation)
var names = people.Select(p => p.Name);

// OrderBy() takes a Func<T, TKey> (a key selector)
var sorted = people.OrderBy(p => p.BirthDate);

// All of these are delegates under the hood
```

## Delegate vs lambda vs method reference

Three ways to pass a delegate:

```csharp
Func<int, int> doubleNumber;

// 1. Anonymous method (C# 2.0, rarely used now)
doubleNumber = delegate(int x) { return x * 2; };

// 2. Lambda expression (modern, concise)
doubleNumber = x => x * 2;

// 3. Method reference (clean if method exists)
doubleNumber = Double;
public int Double(int x) => x * 2;
```

**Lambdas are preferred** for brevity and readability.

## Example: callback using a delegate

```csharp
public class FileProcessor
{
    public void ProcessFile(string path, Action<string> onComplete)
    {
        Console.WriteLine($"Processing {path}...");
        // ... do work ...
        onComplete?.Invoke("Done!");  // Call the callback
    }
}

// Usage: pass a lambda callback
var processor = new FileProcessor();
processor.ProcessFile("data.txt", result => Console.WriteLine(result));
// Output:
// Processing data.txt...
// Done!
```

## Why delegates matter

- **Type-safe callbacks**: Avoid string-based method names or reflection
- **Flexible behavior**: Pass different functions to the same method
- **Functional style**: Treat functions as first-class values
- **Less boilerplate**: No need for interface + class when a `Func` suffices
- **LINQ integration**: Predicates, transformations, and more all use delegates

## Related terms
- [Lambda expression](/glossary/lambda-expression) (concise delegate syntax)
- [Strategy pattern](/glossary/strategy-pattern) (delegates as lightweight strategies)
- [Func and Action](/glossary/func-action) (built-in delegate types)
- [Event](/glossary/event) (delegates as event handlers)

## Learn more
- [Strategy with Delegates and Lambdas](/content/notes/csharp-strategy-with-delegates-and-lambdas.md) – Using delegates as strategies
- [LINQ Basics](/content/notes/csharp-linq-basics.md) – Delegates in LINQ queries
