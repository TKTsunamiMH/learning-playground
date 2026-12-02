---
title: Simple Factory and Static Factory Methods in C#
topic: C#
tags: [csharp, factory, static-factory, design-pattern, creational]
date: 2026-12-02
---

# Simple Factory and Static Factory Methods in C#

The **simple factory** and **static factory methods** are two lightweight, practical ways to centralize object creation without the overhead of a full Factory Method or Abstract Factory. A simple factory is a class with a method that returns the product based on a parameter; a static factory method is a static method *on the type itself* that acts as an alternative to the constructor. Both are common in .NET and solve the same problem: hiding which concrete class is instantiated.

## Simple Factory: a dedicated factory class

A simple factory is a class (not necessarily part of a framework) that creates objects based on input:

```csharp
public class PaymentFactory
{
    // Static method with an enum parameter
    public static IPayment Create(PaymentType type) => type switch
    {
        PaymentType.CreditCard => new CreditCardPayment(),
        PaymentType.PayPal => new PayPalPayment(),
        PaymentType.Bitcoin => new BitcoinPayment(),
        _ => throw new ArgumentException($"Unknown type: {type}")
    };
}

public enum PaymentType
{
    CreditCard,
    PayPal,
    Bitcoin
}

public interface IPayment
{
    void Charge(decimal amount);
}

public class CreditCardPayment : IPayment
{
    public void Charge(decimal amount)
        => Console.WriteLine($"Charged ${amount} to card");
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

// Usage:
var payment = PaymentFactory.Create(PaymentType.PayPal);
payment.Charge(100);  // Output: Charged $100 via PayPal
```

**Advantages of using an enum:**
- Type-safe: no string typos, and the compiler knows all valid options.
- Discoverable: IDE autocomplete shows all enum values.
- Easier to refactor: renaming an enum member updates all references.

**Modern approach: switch expression**
The switch expression (C# 8+) makes the factory concise and readable. Unknown values throw automatically.

## Static factory methods on the type itself

Instead of a separate factory class, you can add a static method *directly on the type* that acts as an alternative to the constructor. This is a common pattern in .NET and is used in many framework classes:

```csharp
public class Person
{
    public string FirstName { get; }
    public string LastName { get; }
    public int Age { get; }

    // Private constructor: the static factory is the only way to create instances
    private Person(string firstName, string lastName, int age)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }

    // Static factory method: descriptive name instead of constructor overload
    public static Person Create(string firstName, string lastName, int age)
        => new Person(firstName, lastName, age);

    // Another static factory: creates from a full name string
    public static Person CreateFromFullName(string fullName)
    {
        var parts = fullName.Split(' ');
        return new Person(parts[0], parts[1], 0);
    }
}

// Usage:
var alice = Person.Create("Alice", "Smith", 30);
var bob = Person.CreateFromFullName("Bob Jones");
```

**Real-world examples from .NET:**

```csharp
// DateTime.Parse: factory for parsing a date string
var date = DateTime.Parse("2026-12-02");

// DateTime.TryParse: factory that doesn't throw on invalid input
bool success = DateTime.TryParse("invalid", out DateTime result);
// Output: success = false

// TimeSpan.FromSeconds: factory with a descriptive name
var delay = TimeSpan.FromSeconds(30);

// Guid.NewGuid: factory that generates a new unique ID
var id = Guid.NewGuid();

// Task.FromResult: factory for already-completed tasks
Task<int> completed = Task.FromResult(42);
```

## Why static factory methods are useful

| Benefit | Explanation |
|---------|-------------|
| **Descriptive names** | `DateTime.Parse()` is clearer than `new DateTime("2026-12-02")` or guessing the right constructor overload. |
| **Return a cached instance** | Instead of creating a new object every time, return the same one. Example: `bool.TryParse()` can cache true/false. |
| **Return a subtype** | `List<T> integers = CollectionUtil.CreateList<int>()` might return a `List<int>` or a `LinkedList<int>` based on the size. The caller doesn't know or care. |
| **Can fail gracefully** | `TryParse(...)` returns `bool` instead of throwing. No need to wrap in try-catch. |
| **Can return null or a Result type** | For operations that might fail, return `null` or a `Result<T>` instead of an exception. |
| **Lazy initialization** | Create the object only when needed, not in a constructor. |

## Static factory vs. constructor comparison

| Aspect | Constructor | Static Factory |
|--------|-------------|---|
| **Name** | Fixed to class name | Can be descriptive: `Create()`, `CreateFromString()`, `FromSeconds()` |
| **Return type** | Always the class | Can be an interface or base type |
| **Multiple overloads** | Easy to get confused with similar signatures | Each method can have a unique, clear name |
| **Can return cached instance** | No; always creates new | Yes; can return an existing instance |
| **Can return a subtype** | No; always the declared type | Yes; can return any subtype of the return type |
| **Can return null** | No; throws if initialization fails | Yes; explicitly return `null` or `Result<T>` |
| **Mocking in tests** | Hard if the constructor is used directly | Easier if the method is an extension method or interface (but see [Factories and Unit Tests](/content/notes/csharp-factory-in-unit-tests.md)) |

## The Try pattern: a factory that handles errors

Instead of throwing, return a boolean and populate an `out` parameter:

```csharp
public class PaymentFactory
{
    public static bool TryCreate(string paymentMethod, out IPayment? payment)
    {
        payment = paymentMethod switch
        {
            "creditcard" => new CreditCardPayment(),
            "paypal" => new PayPalPayment(),
            _ => null
        };

        return payment != null;
    }
}

// Usage: no try-catch needed
if (PaymentFactory.TryCreate("paypal", out var payment))
{
    payment.Charge(100);  // Output: Charged $100 via PayPal
}
else
{
    Console.WriteLine("Unknown payment method");
}
```

**Drawback:** `out` parameters are less functional and can be awkward with async code. For modern code, consider returning a `Result<T>`:

```csharp
public record Result<T>(bool Success, T? Value, string? ErrorMessage);

public static Result<IPayment> TryCreate(string paymentMethod)
{
    var payment = paymentMethod switch
    {
        "creditcard" => new CreditCardPayment() as IPayment,
        "paypal" => new PayPalPayment(),
        _ => null
    };

    return payment == null
        ? new Result<IPayment>(false, null, $"Unknown method: {paymentMethod}")
        : new Result<IPayment>(true, payment, null);
}

// Usage:
var result = PaymentFactory.TryCreate("paypal");
if (result.Success)
{
    result.Value!.Charge(100);
}
else
{
    Console.WriteLine(result.ErrorMessage);
}
```

## Limits of static factories

1. **Hard to mock in unit tests if the method is called directly**
   - Solution: inject an interface that provides the factory, or use a fake factory (see [Factories and Unit Tests](/content/notes/csharp-factory-in-unit-tests.md)).

2. **Static state and thread safety**
   - If the factory caches instances or has mutable state, ensure it's thread-safe with `lock` or concurrent collections.

## Flowchart: how static factory methods work

```mermaid
flowchart LR
    A["Caller: payment = PaymentFactory.Create(type)"] --> B["Factory method checks type"]
    B --> C["Decide which class to instantiate"]
    C --> D["Create concrete product"]
    D --> E["Return as IPayment interface"]
    E --> F["Caller uses IPayment"]
```

## Common mistakes

1. **A giant switch with 20+ cases**
   - If your factory has many branches, consider a registry pattern or configuration-based factory (see [Factories and Dependency Injection](/content/notes/csharp-factories-and-dependency-injection.md)).

   ```csharp
   // ❌ Grows without bound
   public static IPayment Create(string type) => type switch
   {
       "creditcard" => new CreditCardPayment(),
       "paypal" => new PayPalPayment(),
       "bitcoin" => new BitcoinPayment(),
       "applepay" => new ApplePayPayment(),
       "googlepay" => new GooglePayPayment(),
       "stripe" => new StripePayment(),
       // ... 20 more cases
       _ => throw new ArgumentException()
   };
   ```

2. **Static factory methods that return the concrete class**
   ```csharp
   // ❌ Caller still depends on CreditCardPayment
   public static CreditCardPayment Create()
       => new CreditCardPayment();

   // ✓ Return the interface
   public static IPayment Create()
       => new CreditCardPayment();
   ```

3. **Doing too much logic in the factory**
   - The factory should *create* the object and *possibly* do light configuration. Complex logic belongs in a service, not in the factory.

   ```csharp
   // ❌ Too much responsibility
   public static IPayment Create(string type)
   {
       var payment = type switch { ... };
       var config = LoadConfigFromDatabase();
       payment.SetupWith(config);
       var fees = CalculateTransactionFees();
       payment.ApplyFees(fees);
       return payment;
   }

   // ✓ Factory creates, service configures
   public static IPayment Create(string type)
       => type switch { ... };
   ```

## Quick recap

- **Simple factory**: A class with a method (usually static) that returns the product based on a parameter.
- **Static factory method**: A static method on the type itself that acts as an alternative to the constructor.
- **Why useful**: Descriptive names, return an interface, can return cached instances, can fail gracefully.
- **Common in .NET**: `DateTime.Parse()`, `TimeSpan.FromSeconds()`, `Guid.NewGuid()`, `Task.FromResult()`.
- **Try pattern**: Factory returns `bool` and `out T`, or returns a `Result<T>` for graceful error handling.
- **Mocking in tests**: Inject the factory interface, don't call static methods directly in tests.

## Learn more

- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Overview of all factory forms.
- [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) – The classic GoF pattern.
- [Factories and Dependency Injection](/content/notes/csharp-factories-and-dependency-injection.md) – How factories work with ASP.NET Core DI.
- [Factories and Unit Tests](/content/notes/csharp-factory-in-unit-tests.md) – Making factories testable.
- [Exception Handling Basics](/content/notes/csharp-exceptions-basics.md) – Why exceptions are preferred over error codes.
- [Records](/content/notes/csharp-records.md) – Using records for `Result<T>` patterns.
