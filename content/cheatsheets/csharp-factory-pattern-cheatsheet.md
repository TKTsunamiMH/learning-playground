---
title: Factory Pattern Cheatsheet
tags: [csharp, factory, design-pattern, creational, cheatsheet]
date: 2026-12-02
---

# Factory Pattern Cheatsheet

Quick templates and decision guides for factory patterns in C#.

## Simple Factory with Enum + Switch Expression

```csharp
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

public class PaymentFactory
{
    public static IPayment Create(PaymentType type) => type switch
    {
        PaymentType.CreditCard => new CreditCardPayment(),
        PaymentType.PayPal => new PayPalPayment(),
        PaymentType.Bitcoin => new BitcoinPayment(),
        _ => throw new ArgumentException($"Unknown type: {type}")
    };
}

// Usage:
var payment = PaymentFactory.Create(PaymentType.PayPal);
payment.Charge(100);
```

## Static Factory Method with Private Constructor

```csharp
public class Person
{
    public string FirstName { get; }
    public string LastName { get; }
    public int Age { get; }

    // Private constructor: only the factory can create instances
    private Person(string firstName, string lastName, int age)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }

    // Descriptive factory method (alternative to constructor)
    public static Person Create(string firstName, string lastName, int age)
        => new Person(firstName, lastName, age);

    // Factory with custom logic
    public static Person CreateFromFullName(string fullName)
    {
        var parts = fullName.Split(' ');
        return new Person(parts[0], parts.Length > 1 ? parts[1] : "", 0);
    }
}

// Usage:
var alice = Person.Create("Alice", "Smith", 30);
var bob = Person.CreateFromFullName("Bob Jones");
```

## Factory Method Pattern (Inheritance-Based)

```csharp
// Abstract creator: declares the factory method
public abstract class Logistics
{
    public void PlanDelivery()
    {
        var transport = CreateTransport();
        Console.WriteLine("Planning delivery...");
        transport.Deliver();
    }

    // Factory method: abstract, to be overridden
    protected abstract ITransport CreateTransport();
}

// Concrete creators: each decides which product to create
public class RoadLogistics : Logistics
{
    protected override ITransport CreateTransport()
        => new Truck();
}

public class SeaLogistics : Logistics
{
    protected override ITransport CreateTransport()
        => new Ship();
}

// Product interface
public interface ITransport
{
    void Deliver();
}

public class Truck : ITransport
{
    public void Deliver()
        => Console.WriteLine("Delivering by truck");
}

public class Ship : ITransport
{
    public void Deliver()
        => Console.WriteLine("Delivering by ship");
}

// Usage:
Logistics logistics = new RoadLogistics();
logistics.PlanDelivery();
// Output:
// Planning delivery...
// Delivering by truck
```

## Abstract Factory Pattern

```csharp
// Product families
public interface IButton
{
    void Paint();
}

public interface ICheckbox
{
    void Paint();
}

public class LightButton : IButton
{
    public void Paint() => Console.WriteLine("Light button");
}

public class DarkButton : IButton
{
    public void Paint() => Console.WriteLine("Dark button");
}

public class LightCheckbox : ICheckbox
{
    public void Paint() => Console.WriteLine("Light checkbox");
}

public class DarkCheckbox : ICheckbox
{
    public void Paint() => Console.WriteLine("Dark checkbox");
}

// Abstract factory
public interface IUiFactory
{
    IButton CreateButton();
    ICheckbox CreateCheckbox();
}

// Concrete factories
public class LightThemeFactory : IUiFactory
{
    public IButton CreateButton() => new LightButton();
    public ICheckbox CreateCheckbox() => new LightCheckbox();
}

public class DarkThemeFactory : IUiFactory
{
    public IButton CreateButton() => new DarkButton();
    public ICheckbox CreateCheckbox() => new DarkCheckbox();
}

// Usage: all products from one factory
IUiFactory factory = new DarkThemeFactory();
var button = factory.CreateButton();
var checkbox = factory.CreateCheckbox();
button.Paint();     // Output: Dark button
checkbox.Paint();   // Output: Dark checkbox
```

## Dependency Injection: Factory Delegate

```csharp
public interface ILogger
{
    void Log(string message);
}

// Register with a factory delegate
services.AddScoped<ILogger>(sp =>
{
    var env = sp.GetRequiredService<IHostEnvironment>();
    return env.IsProduction()
        ? new FileLogger("/var/logs/app.log") as ILogger
        : new ConsoleLogger();
});

// Usage: inject and use
public class OrderService
{
    private readonly ILogger _logger;

    public OrderService(ILogger logger)
    {
        _logger = logger;
    }

    public void CreateOrder()
    {
        _logger.Log("Order created");
    }
}
```

## Dependency Injection: Custom Factory Interface

```csharp
public interface IPaymentFactory
{
    IPayment Create(string method);
}

public class PaymentFactory : IPaymentFactory
{
    public IPayment Create(string method) => method switch
    {
        "creditcard" => new CreditCardPayment(),
        "paypal" => new PayPalPayment(),
        _ => throw new ArgumentException()
    };
}

// Register the factory
services.AddSingleton<IPaymentFactory, PaymentFactory>();

// Usage: inject and use
public class CheckoutService
{
    private readonly IPaymentFactory _paymentFactory;

    public CheckoutService(IPaymentFactory paymentFactory)
    {
        _paymentFactory = paymentFactory;
    }

    public void Checkout(string paymentMethod, decimal amount)
    {
        var payment = _paymentFactory.Create(paymentMethod);
        payment.Charge(amount);
    }
}
```

## Dependency Injection: Inject Func<T>

```csharp
// Inject Func<T>; the DI container provides it automatically
public class ReportService
{
    private readonly Func<IExpensiveService> _serviceFactory;

    public ReportService(Func<IExpensiveService> serviceFactory)
    {
        _serviceFactory = serviceFactory;
    }

    public void GenerateReport(bool needsAnalysis)
    {
        if (needsAnalysis)
        {
            var service = _serviceFactory();  // Create on demand
            service.Analyze();
        }
    }
}

// No special registration needed!
services.AddTransient<IExpensiveService, ExpensiveService>();
services.AddScoped<ReportService>();
```

## Dependency Injection: IEnumerable<T> Strategy

```csharp
public interface IPayment
{
    string Name { get; }
    void Charge(decimal amount);
}

public class CreditCardPayment : IPayment
{
    public string Name => "creditcard";
    public void Charge(decimal amount)
        => Console.WriteLine($"Card: ${amount}");
}

public class PayPalPayment : IPayment
{
    public string Name => "paypal";
    public void Charge(decimal amount)
        => Console.WriteLine($"PayPal: ${amount}");
}

// Register all implementations
services.AddScoped<IPayment, CreditCardPayment>();
services.AddScoped<IPayment, PayPalPayment>();

// Inject as collection, pick by property
public class PaymentService
{
    private readonly IEnumerable<IPayment> _payments;

    public PaymentService(IEnumerable<IPayment> payments)
    {
        _payments = payments;
    }

    public void Pay(string method, decimal amount)
    {
        var payment = _payments.FirstOrDefault(p => p.Name == method)
            ?? throw new ArgumentException();
        payment.Charge(amount);
    }
}
```

## The Three Forms Compared

| Form | Mechanism | Extension | Complexity | Use When |
|------|-----------|-----------|-----------|----------|
| **Simple Factory** | Static or instance method with parameter | Edit the switch/if-else | Low | Few types, simple decision logic |
| **Factory Method** | Subclass overrides factory method | Add new subclass | Medium | Family of creators, inheritance-based design |
| **Abstract Factory** | Interface with multiple factory methods | Implement interface | High | Families of related products, need consistency |

## Factory vs. Builder vs. Constructor

| When to Use | Pattern | Example |
|-------------|---------|---------|
| **1–3 simple parameters** | Constructor | `new Person("Alice", 30)` |
| **Many optional/validated fields** | Builder | `new OrderBuilder().WithName(...).WithEmail(...).Build()` |
| **Choose between types at runtime** | Factory | `PaymentFactory.Create("paypal")` returns `IPayment` |
| **Families of matching objects** | Abstract Factory | Dark theme: button + checkbox together |
| **Data-only object** | Record | `record Person(string Name, int Age);` |
| **Optional properties, fluent** | Initializer | `new Person { Name = "Alice", Age = 30 }` |

## "Do I need a factory?" Checklist

- [ ] Am I creating multiple different types based on input? → **Yes: Factory**
- [ ] Is the object complex with many optional fields? → **Yes: Builder**
- [ ] Is the object simple? → **No: Just use constructor**
- [ ] Do I need to swap entire families of implementations? → **Yes: Abstract Factory**
- [ ] Is the object managed by a DI container? → **Yes: Register, inject; use custom factory only if runtime decision needed**
- [ ] Am I doing this in every test? → **Consider: Test data factory / object mother**

## Common Mistakes & One-Line Fixes

| Mistake | Fix |
|---------|-----|
| Factory returns concrete class | Return the interface: `public static IPayment Create()` instead of `public static CreditCardPayment Create()` |
| Giant switch that grows forever | Move to DI registry or strategy pattern with `IEnumerable<T>` |
| Factory does too much logic | Move business logic elsewhere; factory's job is *create*, not *configure* |
| Calling `new ConcreteClass()` in services | Inject a factory or use DI container |
| Factory everywhere, even for one type | Only use factory if you have variety; constructor is simpler |
| Testing the factory with static method calls | Inject the factory interface; extract to a testable dependency |
| Hidden static state in factory | Inject dependencies; avoid global state |
| Mixing builder and factory | Factory decides WHICH type; builder decides HOW to assemble |

## Learn More

- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Full overview
- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – The simplest approach
- [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) – Classic inheritance-based
- [Abstract Factory Pattern](/content/notes/csharp-abstract-factory-pattern.md) – Families of objects
- [Factories and Dependency Injection](/content/notes/csharp-factories-and-dependency-injection.md) – With ASP.NET Core DI
- [Factory vs. Builder and When to Use](/content/notes/csharp-factory-vs-builder-and-when-to-use.md) – Comparison guide
- [Factories in Unit Tests](/content/notes/csharp-factory-in-unit-tests.md) – Testing strategies
