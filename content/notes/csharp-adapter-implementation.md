---
title: Adapter Implementation in C#
topic: C#
tags: [csharp, adapter, design-pattern, structural, composition, inheritance]
date: 2026-12-09
---

# Adapter Implementation in C#

An adapter can be built in two ways: as an **object adapter** (composition) that holds and delegates to an Adaptee instance, or as a **class adapter** (inheritance) that derives from the Adaptee. This note covers both approaches, what adapters actually translate, and best practices for keeping them thin and maintainable.

## Object Adapter vs Class Adapter

### Object Adapter (Composition)

The object adapter holds an Adaptee instance and delegates to it. This is the standard choice in C#.

```csharp
// ✓ Object Adapter: composition
public class PaymentAdapter : IPaymentGateway
{
    private readonly LegacyPaymentService _legacyService;  // Holds the Adaptee

    public PaymentAdapter(LegacyPaymentService legacyService)
        => _legacyService = legacyService;

    public void Pay(decimal amount)
    {
        // Delegates to the Adaptee
        _legacyService.MakeTransaction("USD", (long)(amount * 100), "ref");
    }
}
```

**Advantages:**
- Adapts any instance of the Adaptee at runtime.
- Loosely coupled; adapter and Adaptee are independent.
- Multiple adapters can wrap different Adaptee instances.
- Follows the composition principle; no tight inheritance coupling. See [Inheritance vs Composition](/content/notes/csharp-interface-vs-abstract-class.md).

**Disadvantages:**
- One extra indirection (a small performance cost, almost always negligible).

### Class Adapter (Inheritance)

The class adapter derives from the Adaptee and implements the Target interface.

```csharp
// ❌ Class Adapter: inheritance (rarely used in C#)
public class PaymentAdapter : LegacyPaymentService, IPaymentGateway
{
    // Inherits from Adaptee; can override or call base methods
    public void Pay(decimal amount)
    {
        // Calls inherited method directly
        MakeTransaction("USD", (long)(amount * 100), "ref");
    }
}
```

**Advantages:**
- No separate Adaptee instance needed; the adapter IS the Adaptee.
- Slightly fewer objects in memory.

**Disadvantages:**
- Tight coupling via inheritance; adapter is permanently linked to this Adaptee.
- Cannot adapt multiple Adaptee types.
- C# has single inheritance only; adapter cannot inherit from both a base class and the Adaptee.
- Breaks the composition principle; See [Inheritance vs Composition](/content/notes/csharp-interface-vs-abstract-class.md).
- If the Adaptee is sealed or its methods are sealed, the adapter cannot override them.

### Comparison table

| Aspect | Object Adapter | Class Adapter |
|--------|---|---|
| **Mechanism** | Composition (holds Adaptee instance) | Inheritance (derives from Adaptee) |
| **Coupling** | Loose; independent classes | Tight; adapter is-a Adaptee |
| **Reusability** | One adapter can wrap many Adaptee instances | One adapter per Adaptee type |
| **Multiple Adaptees** | Yes, with different adapters | No; single inheritance limits adapter to one base class |
| **Flexibility** | High; swap instances at runtime | Low; must inherit at compile time |
| **Testing** | Easy to pass fakes; great for DI | Harder; must inherit from real Adaptee or mock |
| **C# Recommendation** | ✓ Use this | Rarely used |

**In C#, almost always use the object adapter.** Class adapters are mainly shown for historical reasons (Gang of Four) and are rarely applicable in modern C#.

## What an adapter actually translates

Adapters perform one or more of these translations:

### 1. Method name and signature translation

```csharp
// Adaptee: MakeTransaction(string currency, long cents, string reference)
// Target: Pay(decimal amount)

public class PaymentAdapter : IPaymentGateway
{
    public void Pay(decimal amount)
    {
        // Rename: Pay -> MakeTransaction
        _legacyService.MakeTransaction("USD", (long)(amount * 100), "order-ref");
    }
}
```

### 2. Parameter and unit conversion

```csharp
public class TemperatureAdapter : ITemperatureSensor
{
    private readonly FahrenheitSensor _legacySensor;

    public TemperatureAdapter(FahrenheitSensor legacySensor)
        => _legacySensor = legacySensor;

    public decimal GetTemperatureCelsius()
    {
        // Convert from Fahrenheit to Celsius
        decimal fahrenheit = _legacySensor.GetTemperature();
        return (fahrenheit - 32) * 5 / 9;
    }
}

public interface ITemperatureSensor
{
    decimal GetTemperatureCelsius();
}

public class FahrenheitSensor
{
    public decimal GetTemperature()
        => 72m;  // Returns Fahrenheit
}

// Usage:
var legacySensor = new FahrenheitSensor();
var adapter = new TemperatureAdapter(legacySensor);
Console.WriteLine(adapter.GetTemperatureCelsius());
// Output: 22.222...
```

### 3. Data type and DTO mapping

```csharp
// Adaptee returns a legacy DTO
public class LegacyUserDto
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}

// Target expects a domain model
public class User
{
    public string FullName { get; set; }
}

public interface IUserRepository
{
    User GetUser(int id);
}

// Adapter maps DTO to domain model
public class UserRepositoryAdapter : IUserRepository
{
    private readonly LegacyUserService _legacyService;

    public UserRepositoryAdapter(LegacyUserService legacyService)
        => _legacyService = legacyService;

    public User GetUser(int id)
    {
        var legacyUser = _legacyService.FetchUser(id);
        return new User
        {
            FullName = $"{legacyUser.FirstName} {legacyUser.LastName}"
        };
    }
}
```

### 4. Return value translation

```csharp
// Adaptee returns bool (success/failure)
public class LegacyService
{
    public bool ExecuteOperation(string input)
    {
        Console.WriteLine($"Executing: {input}");
        return true;
    }
}

// Target returns a result object with detailed info
public class OperationResult
{
    public bool Success { get; set; }
    public string Message { get; set; }
}

public interface IOperationService
{
    OperationResult Execute(string input);
}

public class OperationAdapter : IOperationService
{
    private readonly LegacyService _legacyService;

    public OperationAdapter(LegacyService legacyService)
        => _legacyService = legacyService;

    public OperationResult Execute(string input)
    {
        bool success = _legacyService.ExecuteOperation(input);
        return new OperationResult
        {
            Success = success,
            Message = success ? "Operation completed" : "Operation failed"
        };
    }
}
```

### 5. Exception translation

Catch the Adaptee's exceptions and throw your own:

```csharp
public interface IEmailService
{
    void Send(string email, string subject);
}

public class LegacyEmailService
{
    public void SendEmail(string to, string subject)
    {
        // Throws a low-level exception
        if (string.IsNullOrEmpty(to))
            throw new ArgumentNullException(nameof(to));
        
        Console.WriteLine($"Sending email to {to}");
    }
}

public class EmailServiceAdapter : IEmailService
{
    private readonly LegacyEmailService _legacyService;

    public EmailServiceAdapter(LegacyEmailService legacyService)
        => _legacyService = legacyService;

    public void Send(string email, string subject)
    {
        try
        {
            // Translate method name and delegate
            _legacyService.SendEmail(email, subject);
        }
        catch (ArgumentNullException ex)
        {
            // Catch the low-level exception and throw a domain-specific one
            // See [Custom Exceptions](/content/notes/csharp-custom-exceptions.md)
            throw new InvalidOperationException("Email address is required", ex);
        }
    }
}

// Usage:
var legacyService = new LegacyEmailService();
var adapter = new EmailServiceAdapter(legacyService);

try
{
    adapter.Send("", "Welcome");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Domain error: {ex.Message}");
    // Output: Domain error: Email address is required
}
```

## Two-way adapters and adapting multiple methods

Adapters can translate in both directions and handle multiple methods:

```csharp
// Adaptee with multiple methods
public class LegacyPaymentService
{
    public bool MakeTransaction(string currency, long cents, string reference)
    {
        Console.WriteLine($"Transaction: {currency} {cents} cents");
        return true;
    }

    public string GetLastTransactionId()
        => "TXN-12345";
}

// Target interface
public interface IPaymentGateway
{
    void Pay(decimal amount);
    string GetLastTransactionId();
}

// Adapter handles multiple methods
public class PaymentAdapter : IPaymentGateway
{
    private readonly LegacyPaymentService _legacyService;

    public PaymentAdapter(LegacyPaymentService legacyService)
        => _legacyService = legacyService;

    public void Pay(decimal amount)
    {
        _legacyService.MakeTransaction("USD", (long)(amount * 100), "ref");
    }

    public string GetLastTransactionId()
    {
        // Translate method name: GetLastTransactionId -> GetLastTransactionId
        // (sometimes they're the same, sometimes not)
        return _legacyService.GetLastTransactionId();
    }
}
```

## Keeping adapters thin: translation only

An adapter's job is to **translate**, not to add business logic. Business logic belongs in domain code, not in the adapter.

```csharp
// ❌ Bad: adapter contains business logic
public class PaymentAdapter : IPaymentGateway
{
    public void Pay(decimal amount)
    {
        // Validation logic (belongs in domain code)
        if (amount <= 0) throw new ArgumentException();
        if (amount > 10000) throw new InvalidOperationException();
        
        // Tax calculation (belongs in business services)
        decimal tax = amount * 0.1m;
        decimal total = amount + tax;
        
        _legacyService.MakeTransaction("USD", (long)(total * 100), "ref");
    }
}

// ✓ Good: adapter only translates
public class PaymentAdapter : IPaymentGateway
{
    public void Pay(decimal amount)
    {
        _legacyService.MakeTransaction("USD", (long)(amount * 100), "ref");
    }
}

// Business logic lives in the domain layer
public class OrderService
{
    private readonly IPaymentGateway _paymentGateway;

    public void Checkout(decimal amount)
    {
        // Validation
        if (amount <= 0) throw new ArgumentException();
        
        // Tax calculation
        decimal tax = amount * 0.1m;
        
        // Then use the adapter
        _paymentGateway.Pay(amount + tax);
    }
}
```

## Naming adapters

Use clear, descriptive names:

- `XAdapter` (generic): `PaymentAdapter`, `LoggingAdapter`
- `XGatewayAdapter` (when adapting to a gateway interface): `StripeGatewayAdapter`, `PayPalGatewayAdapter`
- `XClient` (when wrapping an external API): `GitHubClient`, `StripeClient`
- `XRepository` (when wrapping a data access layer): `SqlUserRepository`, `MongoUserRepository`

The key is clarity: a future reader should understand what the adapter adapts.

## Where to put adapters in a solution

Adapters belong in the **infrastructure layer**. See [Project Structure](/content/notes/dotnet-project-structure.md):

```
MyApp.Domain/              (business logic, interfaces)
  IPaymentGateway.cs
  Order.cs

MyApp.Infrastructure/      (adapters, external services)
  Adapters/
    PaymentAdapter.cs
    UserRepositoryAdapter.cs
  ExternalServices/
    LegacyPaymentService.cs
    ThirdPartyApi.cs

MyApp.Application/         (business services, use cases)
  CheckoutService.cs
```

This keeps domain code clean and isolated from third-party concerns.

## Mermaid sequence diagram

```mermaid
sequenceDiagram
    participant Client
    participant Adapter
    participant Adaptee

    Client->>Adapter: Pay(100)
    Adapter->>Adapter: Convert 100 USD to 10000 cents
    Adapter->>Adaptee: MakeTransaction("USD", 10000, "ref")
    Adaptee-->>Adapter: true
    Adapter->>Adapter: Convert bool to void
    Adapter-->>Client: (void)
```

## Common mistakes

1. **Adapter contains business logic**
   - **Fix**: Move validation, calculations, and decisions to domain code. Adapter translates only.

2. **Adaptee types leak through the Target interface**
   ```csharp
   // ❌ Bad: Target interface exposes Adaptee details
   public interface IPaymentGateway
   {
       string MakeTransaction(string currency, long cents, string reference);
   }

   // ✓ Good: Target hides Adaptee details
   public interface IPaymentGateway
   {
       void Pay(decimal amount);
   }
   ```

3. **Creating the Adaptee with `new` inside the adapter**
   - **Fix**: Inject the Adaptee via constructor. This makes the adapter testable and decouples it.

4. **Adapting too much at once**
   - If the Adaptee is very complex, create multiple focused adapters or break it into layers.

## Quick recap

- **Object adapter**: Compose (hold) the Adaptee; this is the C# standard.
- **Class adapter**: Inherit from Adaptee; rarely used in C# due to single inheritance limits.
- **Translations**: Method names, parameters, units, data types, return values, exceptions.
- **Thin adapters**: Translation logic only; no business logic, no creation of dependencies.
- **Naming**: `XAdapter`, `XGatewayAdapter`, `XClient`, or `XRepository` depending on context.
- **Location**: Infrastructure layer, separate from domain code.

## Learn more

- [Adapter Pattern Basics](/content/notes/csharp-adapter-pattern-basics.md) – Overview and roles
- [Adapters in .NET](/content/notes/csharp-adapters-in-dotnet.md) – Real-world examples and use cases
- [Adapter with Dependency Injection and Testing](/content/notes/csharp-adapter-with-dependency-injection-and-testing.md) – DI setup and unit testing
- [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md) – Decorator, Facade, Proxy, Strategy compared
- [Inheritance vs Composition](/content/notes/csharp-interface-vs-abstract-class.md) – Why object adapters are preferred
- [Exception Handling](/content/notes/csharp-exception-handling-best-practices.md) – Exception translation in adapters
- [Project Structure](/content/notes/dotnet-project-structure.md) – Where to place adapters
