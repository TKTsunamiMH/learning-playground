---
title: Adapter vs Other Patterns in C#
topic: C#
tags: [csharp, adapter, design-pattern, structural, comparison]
date: 2026-12-09
---

# Adapter vs Other Patterns in C#

The Adapter pattern is often confused with Decorator, Facade, Proxy, Bridge, and Strategy. This note clarifies the differences with a comparison table, decision guide, and examples that show when to use each pattern.

## Pattern comparison table

| Aspect | Adapter | Decorator | Facade | Proxy | Bridge | Strategy | Extension Method |
|--------|---------|-----------|--------|-------|--------|----------|------------------|
| **Intent** | Change interface so it fits | Add behavior; keep interface | Provide simpler interface to subsystem | Control access or defer work | Separate abstraction from implementation | Replace algorithm/behavior | Add convenience members |
| **Does interface change?** | Yes; adapts incompatible interface | No; keeps the same interface | Yes; simplifies | No; keeps the same interface | No; both sides implement their own | No; keeps the same interface | No; adds new members |
| **How many classes it wraps** | 1 (the Adaptee) | 1 (the component) | Many (whole subsystem) | 1 (the subject) | 2+ (abstraction and implementation) | Usually none; replaces algorithm | Extends existing type |
| **Main relationship** | "has-a" with incompatible type | "has-a" with same interface | "has-a" with many types | "has-a" with controlled subject | 1-to-many abstraction choices | "has-a" or "is-a" strategy | External method |
| **Example** | Stripe SDK → IPaymentGateway | Logger wrapping database | Library with 20 methods → 3 key operations | FileSystemWatcher with caching | Shape abstraction (circle, square) with color variants | Discount logic (loyalty, VIP, standard) | String.IsNullOrEmpty |
| **Stacking** | Adapters don't usually stack | Decorators stack easily | Facades don't typically stack | Proxies can wrap each other | Bridge is built in advance | Strategies don't stack | N/A |
| **Typical use** | Third-party/legacy code with wrong interface | Logging, encryption, caching on top of existing service | Wrapping complex subsystem | Lazy loading, security, caching | Multiple variations on same abstraction | Multiple ways to do the same thing | Add convenience to framework types |

## Detailed comparisons

### Adapter vs Decorator

Both wrap something, but with different goals:

**Adapter: Change interface so it fits**
```csharp
// Adaptee has wrong interface
public class LegacyPaymentService
{
    public bool MakeTransaction(string currency, long cents, string reference) { ... }
}

// Adapter implements the interface we expect
public class PaymentAdapter : IPaymentGateway
{
    private readonly LegacyPaymentService _service;

    public void Pay(decimal amount)
    {
        _service.MakeTransaction("USD", (long)(amount * 100), "ref");
    }
}
```

**Decorator: Keep interface, add behavior**
```csharp
// Component has the right interface
public interface ILogger
{
    void Log(string message);
}

// Decorator adds behavior (encryption) but keeps the same interface
public class EncryptingLogger : ILogger
{
    private readonly ILogger _innerLogger;

    public EncryptingLogger(ILogger innerLogger)
        => _innerLogger = innerLogger;

    public void Log(string message)
    {
        string encrypted = Encrypt(message);
        _innerLogger.Log(encrypted);
    }
}
```

**Key difference:**
- **Adapter**: "The interface is wrong; change it." Adapts incompatible interfaces.
- **Decorator**: "The interface is right; add more to it." Wraps to add behavior.

### Adapter vs Facade

**Adapter: Makes one incompatible interface fit**
```csharp
// One Adaptee with wrong interface
public class LegacyService
{
    public void DoWork(string input) { ... }
}

// One adapter to fit it
public class ServiceAdapter : IMyInterface
{
    public void Execute(string input)
    {
        _legacyService.DoWork(input);
    }
}
```

**Facade: Simplifies a complex subsystem**
```csharp
// Complex subsystem with many classes
public class ReportEngine { ... }
public class DataProcessor { ... }
public class Formatter { ... }

// Facade provides a simple interface to the whole thing
public class ReportFacade
{
    private readonly ReportEngine _engine;
    private readonly DataProcessor _processor;
    private readonly Formatter _formatter;

    public void GenerateReport(string input)
    {
        var data = _processor.Process(input);
        var formatted = _formatter.Format(data);
        _engine.Render(formatted);
    }
}
```

**Key difference:**
- **Adapter**: Makes one incompatible thing fit into one interface.
- **Facade**: Wraps many related things and provides a simple interface to all of them.

See [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) for more on Facade.

### Adapter vs Proxy

Both wrap something, but with different goals:

**Adapter: Change interface so it fits**
```csharp
// Goal: translate between incompatible interfaces
public class PaymentAdapter : IPaymentGateway
{
    public void Pay(decimal amount)
    {
        // Translate method name, convert units, call Adaptee
        _legacyService.MakeTransaction("USD", (long)(amount * 100), "ref");
    }
}
```

**Proxy: Control access or defer work**
```csharp
// Goal: control when/how the subject is accessed
public class PaymentGatewayProxy : IPaymentGateway
{
    private IPaymentGateway _realGateway;

    public void Pay(decimal amount)
    {
        // Lazy loading: create the real gateway on first use
        if (_realGateway == null)
            _realGateway = new StripePaymentGateway();

        // Control: check authorization
        if (!IsUserAuthorized())
            throw new UnauthorizedAccessException();

        // Delegate to the real gateway
        _realGateway.Pay(amount);
    }
}
```

**Key difference:**
- **Adapter**: The interfaces are different; adapter translates between them.
- **Proxy**: The interfaces are the same (or proxy mimics the subject's interface); proxy controls access.

### Adapter vs Bridge

Both separate concerns, but at different times:

**Adapter: Retrofit solution**
```csharp
// Existing: incompatible interfaces that you're gluing together
public class LegacyService { ... }
public interface IMyInterface { ... }

// Solution: adapter connects them
public class ServiceAdapter : IMyInterface
{
    private readonly LegacyService _service;
    // ... translates calls
}
```

**Bridge: Designed-in solution**
```csharp
// Built from the start to separate concerns
public interface IShape { void Draw(); }
public interface IColor { void Apply(); }

public class Circle : IShape
{
    private readonly IColor _color;  // Bridge to color implementation

    public Circle(IColor color)
        => _color = color;

    public void Draw()
    {
        _color.Apply();
        Console.WriteLine("Drawing circle");
    }
}

// Now you can combine shapes and colors freely
var redCircle = new Circle(new RedColor());
var blueSquare = new Square(new BlueColor());
```

**Key difference:**
- **Adapter**: "I have existing code; let me connect them."
- **Bridge**: "I'm designing this; let me separate concerns from the start."

See [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) for Bridge details.

### Adapter vs Strategy

**Adapter: Change interface so it fits (usually for existing code)**
```csharp
// Goal: make incompatible interface compatible
public interface IPaymentGateway
{
    void Pay(decimal amount);
}

public class StripePaymentAdapter : IPaymentGateway
{
    public void Pay(decimal amount)
    {
        // Adapt Stripe's interface to mine
        _stripe.MakePaymentRequest(customerId, (long)(amount * 100), "ref");
    }
}
```

**Strategy: Choose an interchangeable algorithm**
```csharp
// Goal: swap algorithms/approaches at runtime
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal total);
}

public class LoyaltyDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total) => total * 0.1m;
}

public class VipDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total) => total * 0.2m;
}

// Context chooses which strategy
var calculator = new OrderCalculator(new LoyaltyDiscount());
```

**Key difference:**
- **Adapter**: "I have an existing incompatible API; make it fit."
- **Strategy**: "I have multiple interchangeable algorithms; let me choose one."

See [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md) for details.

### Adapter vs Extension Methods

**Adapter: Implements interface and translates**
```csharp
// Goal: make Adaptee implement the interface you expect
public interface IPaymentGateway
{
    void Pay(decimal amount);
}

public class PaymentAdapter : IPaymentGateway
{
    public void Pay(decimal amount)
    {
        _legacyService.MakeTransaction("USD", (long)(amount * 100), "ref");
    }
}

// Now you can inject IPaymentGateway
public class OrderService(IPaymentGateway gateway) { ... }
```

**Extension Method: Add convenience members**
```csharp
// Goal: add methods to an existing type (can't change the type itself)
public static class PaymentExtensions
{
    public static void PayInCents(this IPaymentGateway gateway, long cents)
    {
        gateway.Pay(cents / 100m);
    }
}

// Usage: convenient, but doesn't make the type implement a new interface
paymentGateway.PayInCents(5000);
```

**Key difference:**
- **Adapter**: Makes a type implement an interface it doesn't currently implement.
- **Extension Method**: Adds convenience members but cannot make a type implement an interface.

See [Extension Methods](/content/notes/csharp-extension-methods-basics.md) for details.

## Decision guide: when to use an Adapter

**Use an Adapter when:**
- You have third-party or legacy code with an incompatible interface.
- You want to isolate your domain code from external dependencies.
- You want to swap providers without changing business code.
- You need to make code testable by wrapping hard-to-test code (like static APIs).
- You're integrating multiple external libraries and want a unified interface.

**Example scenarios:**
- Wrapping a payment SDK: stripe, PayPal, Square all have different APIs.
- Adapting legacy code: old static methods, COM objects, etc.
- Integrating external APIs: GitHub, AWS, Azure clients.
- Making static code injectable: wrapping `System.IO.File` for testing.

```csharp
// Real-world example: payment provider agnostic
public interface IPaymentGateway { void Pay(decimal amount, string customerId); }
public class StripeAdapter : IPaymentGateway { ... }
public class PayPalAdapter : IPaymentGateway { ... }

// Business code is provider-agnostic
public class OrderService(IPaymentGateway gateway) { ... }
```

## Decision guide: when NOT to use an Adapter

**Don't use an Adapter when:**
- You can change the class yourself: just change it instead.
- The incompatibility is trivial (one parameter rename): consider extension methods.
- You're adapting everything "just in case": creates unnecessary layers.
- You're leaking the third-party types through the Target interface: defeats the purpose.

**Anti-patterns:**
```csharp
// ❌ Bad: can change the class; don't need an adapter
public class MyClass
{
    public void OldMethod() { ... }
}

// Instead of an adapter, just rename:
public class MyClass
{
    public void NewMethod() { ... }  // Changed
}

// ❌ Bad: trivial one-line translation; might be an extension method instead
public interface ISimple { void Do(int x); }
public class SimpleAdapter : ISimple
{
    public void Do(int x) => _legacy.OldMethod(x);  // One line!
}

// ❌ Bad: leaking third-party types; defeats the purpose
public interface IPaymentGateway
{
    StripePaymentIntent Pay(decimal amount);  // StripePaymentIntent is Stripe's type!
}
```

## Flowchart: Adapter, Decorator, Facade, or Proxy?

```mermaid
flowchart TD
    A["Do you have an<br/>existing incompatible<br/>interface?"] -->|Yes| B["Adapter"]
    A -->|No| C["Do you want to add<br/>behavior to an object<br/>without changing<br/>its interface?"]
    C -->|Yes| D["Decorator"]
    C -->|No| E["Do you want to simplify<br/>access to a complex<br/>subsystem?"]
    E -->|Yes| F["Facade"]
    E -->|No| G["Do you want to control<br/>access or defer<br/>creation?"]
    G -->|Yes| H["Proxy"]
    G -->|No| I["Do you want to swap<br/>algorithms or approaches?"]
    I -->|Yes| J["Strategy"]
    I -->|No| K["Something else"]
```

## Mermaid class diagram: all patterns together

```mermaid
classDiagram
    class Target {
        <<interface>>
        +Operation()
    }

    class Adapter {
        -adaptee: Adaptee
        +Operation()
    }

    class Adaptee {
        +DifferentOperation()
    }

    class Component {
        <<interface>>
        +Operation()
    }

    class Decorator {
        -component: Component
        +Operation()
    }

    class Subsystem1
    class Subsystem2
    class Facade {
        -subsystem1: Subsystem1
        -subsystem2: Subsystem2
        +SimpleOperation()
    }

    class Subject {
        <<interface>>
        +Request()
    }

    class Proxy {
        -subject: Subject
        +Request()
    }

    class RealSubject {
        +Request()
    }

    Target <|-- Adapter
    Adapter --> Adaptee

    Component <|-- Decorator
    Decorator --> Component

    Facade --> Subsystem1
    Facade --> Subsystem2

    Subject <|-- Proxy
    Subject <|-- RealSubject
    Proxy --> RealSubject
```

## Common mistakes

1. **Calling every wrapper an adapter**
   - Adapters specifically translate incompatible interfaces. Not every wrapper is an adapter.
   - **Fix**: Use precise names: `EncryptingLogger` (Decorator), `DatabaseFacade` (Facade), `PaymentAdapter` (Adapter).

2. **Wrapping framework types that are already abstractions**
   ```csharp
   // ❌ Bad: ILogger is already an abstraction; don't wrap it
   public interface ILoggerWrapper
   {
       void Log(string message);
   }

   public class LoggerAdapter : ILoggerWrapper
   {
       private readonly ILogger _logger;
       public void Log(string message) => _logger.LogInformation(message);
   }

   // ✓ Good: use ILogger directly; it's already the abstraction you want
   public class MyService(ILogger logger) { ... }
   ```

3. **Adapter that exposes implementation details**
   ```csharp
   // ❌ Bad: Target interface leaks Stripe details
   public interface IPaymentGateway
   {
       StripePaymentIntent CreateIntent(long cents);
   }

   // ✓ Good: clean, simple Target interface
   public interface IPaymentGateway
   {
       void Pay(decimal amount);
   }
   ```

## Quick recap

- **Adapter**: Makes incompatible interfaces compatible.
- **Decorator**: Adds behavior; keeps the interface.
- **Facade**: Simplifies a complex subsystem.
- **Proxy**: Controls access or defers work.
- **Bridge**: Separates abstraction from implementation (designed in advance).
- **Strategy**: Swaps algorithms/approaches.
- **Extension Method**: Adds convenience members; can't implement interfaces.

**Golden rule:** Use the simplest pattern that solves your problem. If you can just change the class, do that. If you can only add members, use an extension method. If you need a new interface, use an adapter.

## Learn more

- [Adapter Pattern Basics](/content/notes/csharp-adapter-pattern-basics.md) – Overview and roles
- [Adapter Implementation](/content/notes/csharp-adapter-implementation.md) – Object vs class adapters
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – Strategy, Decorator, Facade compared
- [Observer vs Other Patterns](/content/notes/csharp-observer-vs-other-patterns-and-unit-tests.md) – Observer comparisons
- [Extension Methods](/content/notes/csharp-extension-methods-basics.md) – When to add members vs adapt
- [Design Patterns](/content/glossary/design-pattern.md) – Overview of all patterns
