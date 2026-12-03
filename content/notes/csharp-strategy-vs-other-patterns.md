---
title: Strategy vs Other Patterns in C#
topic: C#
tags: [csharp, strategy, state, factory, template-method, decorator, design-pattern]
date: 2026-12-03
---

# Strategy vs Other Patterns in C#

This note compares the Strategy pattern with similar behavioral and creational patterns, helping you choose the right tool for each situation. Each pattern solves a different problem and uses different terminology.

## Quick comparison table

| Aspect | Strategy | State | Factory | Template Method | Decorator | if/else |
|--------|----------|-------|---------|---|---|---|
| **Intent** | Client chooses an algorithm | Object changes own behavior when state changes | Chooses which object to create | Inheritance-based variation of fixed steps | Wraps object to add behavior | Direct conditional logic |
| **Who decides** | Client/caller | Object itself (usually by state) | Factory (often client/config) | Inheritance hierarchy | Wrapper | Conditional branch |
| **Can change at runtime** | Yes | Yes | Usually one-time (at creation) | No (depends on subclass) | Yes (wrap differently) | Yes (branch changes) |
| **Typical use** | Multiple interchangeable algorithms (discount, shipping, sort) | Game character (Idle, Running, Jumping) | Multiple related products (database, theme) | Report generation, parsing | Add logging, encryption, compression | Simple 2–3 cases |
| **Relationships** | Has-a (composition); many strategies | Has-a (composition); states know each other | Has-a or Is-a (composition or inheritance); creates objects | Is-a (inheritance); parent + subclasses | Has-a (composition); wraps another | Direct code |
| **Code structure** | Context + IStrategy + implementations | Context + IState + implementations | Factory + product hierarchies | Base class + subclasses | Decorator + wrapped object | switch/if chain |
| **Example** | `OrderCalculator` with `IDiscountStrategy` | `Character` with `ICharacterState` | `DbProviderFactory` creates connections | `ReportBuilder` with steps | `Logger` wraps `Database` | `if (type) {...}` |

## Detailed comparisons

### Strategy vs State

Both use composition and interfaces, but they solve different problems.

**Strategy** – The *client* chooses an algorithm and passes it to the context:

```csharp
// Client decides: "Use this discount strategy"
var calculator = new OrderCalculator(new LoyaltyDiscount());
var price = calculator.CalculateFinalPrice(order);
```

**State** – The *object* changes its own behavior when its state changes:

```csharp
// Character decides: "I'm jumping now, so act like a jumping character"
var character = new Character();
character.Jump();  // Character changes its own state internally
character.Act();   // Behavior changes based on internal state
```

**Key difference:** With Strategy, the caller picks. With State, the object manages itself.

**Example: State pattern**

```csharp
public interface ICharacterState
{
    void Enter(Character character);
    void Act(Character character);
}

public class IdleState : ICharacterState
{
    public void Enter(Character character)
        => Console.WriteLine("Character is idle");

    public void Act(Character character)
        => Console.WriteLine("Character does nothing");
}

public class RunningState : ICharacterState
{
    public void Enter(Character character)
        => Console.WriteLine("Character starts running");

    public void Act(Character character)
        => Console.WriteLine("Character moves forward");
}

public class JumpingState : ICharacterState
{
    public void Enter(Character character)
        => Console.WriteLine("Character jumps");

    public void Act(Character character)
        => Console.WriteLine("Character is in the air");
}

public class Character
{
    private ICharacterState _currentState;

    public Character()
        => _currentState = new IdleState();

    public void Run()
    {
        // Object changes its own state
        _currentState = new RunningState();
        _currentState.Enter(this);
    }

    public void Jump()
    {
        // Object changes its own state
        if (_currentState is RunningState)
        {
            _currentState = new JumpingState();
            _currentState.Enter(this);
        }
    }

    public void Act()
        => _currentState.Act(this);
}

// Usage: Character manages its own state changes
var character = new Character();
character.Act();     // Output: Character does nothing
character.Run();     // Output: Character starts running
character.Act();     // Output: Character moves forward
character.Jump();    // Output: Character jumps
character.Act();     // Output: Character is in the air
```

**When to use State:** Object's behavior depends on its internal state, and the state can change. The states often know about each other (a running character can jump, an idle character cannot).

**When to use Strategy:** The algorithm itself is the main concern; the caller chooses one and might swap it.

### Strategy vs Factory

Both are creational patterns, but Strategy is about algorithms; Factory is about creating objects.

**Factory** – Creates *objects*. The factory decides which class to instantiate:

```csharp
var payment = PaymentFactory.Create("paypal");  // Factory creates PayPal object
payment.ProcessPayment(100);
```

**Strategy** – Encapsulates *algorithms* and lets the caller choose one:

```csharp
var strategy = new LoyaltyDiscount();
var calculator = new OrderCalculator(strategy);
var discount = calculator.CalculateFinalPrice(order);
```

**They often work together:**

```csharp
// Factory creates the right strategy
public class DiscountStrategyFactory
{
    public IDiscountStrategy Create(string type)
    {
        return type switch
        {
            "loyalty" => new LoyaltyDiscount(),
            "vip" => new VipDiscount(),
            _ => new NoDiscount()
        };
    }
}

// Strategy is used by context
var factory = new DiscountStrategyFactory();
var strategy = factory.Create("loyalty");
var calculator = new OrderCalculator(strategy);
```

**When to use Factory:** Choosing which *class to instantiate*; often based on type, configuration, or input.

**When to use Strategy:** Choosing which *algorithm to use*; the caller or configuration decides.

### Strategy vs Template Method

Both allow variation, but Strategy uses composition; Template Method uses inheritance.

**Template Method** – A base class defines the structure (the steps); subclasses override specific steps:

```csharp
// Template Method: inheritance-based, fixed steps
public abstract class ReportBuilder
{
    public void Build()
    {
        GatherData();
        FormatData();
        WriteToFile();
    }

    protected abstract void GatherData();
    protected abstract void FormatData();
    protected abstract void WriteToFile();
}

public class CsvReportBuilder : ReportBuilder
{
    protected override void GatherData()
        => Console.WriteLine("Gathering data for CSV");

    protected override void FormatData()
        => Console.WriteLine("Formatting as CSV");

    protected override void WriteToFile()
        => Console.WriteLine("Writing CSV file");
}

public class JsonReportBuilder : ReportBuilder
{
    protected override void GatherData()
        => Console.WriteLine("Gathering data for JSON");

    protected override void FormatData()
        => Console.WriteLine("Formatting as JSON");

    protected override void WriteToFile()
        => Console.WriteLine("Writing JSON file");
}
```

**Strategy** – Encapsulates each algorithm independently; can be swapped:

```csharp
// Strategy: composition-based, algorithm choice
public interface IReportFormatter
{
    void Format(List<string> data);
}

public class CsvFormatter : IReportFormatter
{
    public void Format(List<string> data)
        => Console.WriteLine("Formatting as CSV");
}

public class JsonFormatter : IReportFormatter
{
    public void Format(List<string> data)
        => Console.WriteLine("Formatting as JSON");
}

public class ReportBuilder
{
    private readonly IReportFormatter _formatter;

    public ReportBuilder(IReportFormatter formatter)
        => _formatter = formatter;

    public void Build(List<string> data)
    {
        GatherData();
        _formatter.Format(data);  // Delegate formatting to strategy
        WriteToFile();
    }

    private void GatherData()
        => Console.WriteLine("Gathering data");

    private void WriteToFile()
        => Console.WriteLine("Writing file");
}
```

**Key difference:**
- **Template Method:** Fixed structure; subclasses fill in the gaps. "These steps always happen in this order; you change the details."
- **Strategy:** Independent algorithms that can be swapped. "Replace this algorithm entirely with another."

**Strategy is preferred in modern C#** because composition is more flexible than inheritance. See [Inheritance vs Composition](/content/notes/csharp-inheritance-vs-composition.md).

### Strategy vs Decorator

Both use composition and can be combined, but they solve different problems.

**Strategy** – Chooses an algorithm:

```csharp
var calculator = new OrderCalculator(new LoyaltyDiscount());
```

**Decorator** – Wraps an object to add behavior. Multiple decorators can stack:

```csharp
var logger = new LoggingDecorator(new Database());
var encrypted = new EncryptionDecorator(logger);
// Now every call to encrypted logs and encrypts
```

**They can work together:**

```csharp
// Use Strategy to pick a discount algorithm
var discountStrategy = new PercentageDiscount(0.1m);

// Use Decorator to add logging around the calculator
var calculator = new OrderCalculator(discountStrategy);
var loggedCalculator = new LoggingDecorator(calculator);

loggedCalculator.CalculateFinalPrice(order);
// Output: LoggingDecorator logs the call, then OrderCalculator uses the strategy
```

### Strategy vs if/else

The simplest question: when is an if/else chain acceptable, and when should you use Strategy?

**if/else is fine for:**
- 2 simple cases that are unlikely to change.
- Simple, one-line conditions (e.g., `if (isExpress) shippingCost *= 2;`).
- Temporary code or exploratory development.

```csharp
// OK: 2 simple cases
public decimal CalculateShipping(Order order)
{
    if (order.IsExpress)
        return order.Weight * 5m;
    else
        return order.Weight * 2m;
}
```

**Use Strategy when:**
- 3+ cases or they keep growing.
- Each case has complex logic.
- Cases change without editing the main method.
- Testability is important (test each strategy independently).
- The algorithm is a first-class concept that deserves its own class.

```csharp
// Use Strategy: many cases, they grow, they're tested separately
var shipping = _shippingStrategyFactory.Create(order.ShippingType);
var cost = shipping.CalculateCost(order.Weight);
```

**Decision guide:**

```mermaid
flowchart TD
    A[Do I need conditional logic?] -->|No| B[Direct code]
    A -->|Yes| C{How many cases?}
    C -->|1-2 simple| D{Will they grow?}
    D -->|No| E[if/else is OK]
    D -->|Yes| F[Use Strategy]
    C -->|3+| F
    C -->|Complex logic| F
```

## Strategy and SOLID principles

The Strategy pattern directly supports SOLID:

- **Single Responsibility Principle (SRP)**: Each strategy class has one reason to change—the algorithm it encapsulates.
  ```csharp
  // SRP: LoyaltyDiscount changes only if loyalty logic changes
  public class LoyaltyDiscount : IDiscountStrategy
  {
      public decimal CalculateDiscount(decimal total)
          => total * 0.1m;
  }
  ```

- **Open/Closed Principle (OCP)**: Open for extension (add new strategies), closed for modification (don't edit existing code).
  ```csharp
  // OCP: Add new strategy without editing OrderCalculator
  public class PremiumDiscount : IDiscountStrategy
  {
      public decimal CalculateDiscount(decimal total)
          => total * 0.3m;
  }
  ```

- **Dependency Inversion Principle (DIP)**: The context depends on the interface, not concrete strategies.
  ```csharp
  public class OrderCalculator
  {
      // Depends on IDiscountStrategy, not LoyaltyDiscount
      private readonly IDiscountStrategy _strategy;
  }
  ```

## Decision guide

**Use Strategy if:**
- Multiple interchangeable algorithms or behaviors exist.
- Algorithms are likely to change or grow.
- You want to avoid if/else chains that get unwieldy.
- Testing each algorithm independently is important.
- The choice can be made at runtime or via configuration.

**Use State if:**
- An object's behavior depends on its internal state.
- The state can change, and transitions are well-defined.
- States often need to know about each other.

**Use Factory if:**
- You need to decide which class to instantiate.
- Creation logic is complex or varies by type.

**Use Template Method if:**
- The algorithm has a fixed structure (steps always in the same order).
- Subclasses fill in specific steps.
- Inheritance fits your design.

**Use Decorator if:**
- You need to add behavior to objects dynamically.
- Multiple behaviors can stack (logging + encryption + compression).
- The wrapped object's interface should remain the same.

**Use if/else if:**
- Only 1–2 simple cases.
- They're unlikely to change.
- Temporary or exploratory code.

## Common mistakes

- **Confusing Strategy with State**: Strategy is chosen by the caller; State is managed by the object. If the object changes its own behavior, it's State.
  ```csharp
  // ❌ Confused: looks like Strategy, but it's State
  if (character.Health < 50)
      character.Strategy = new FleeMovement();  // Wrong: character should decide this

  // ✓ Correct: character manages its own state
  if (character.Health < 50)
      character.CurrentState = new FledMovementState();
  ```

- **A strategy interface with too many methods**: If the interface has 5+ methods, it might not be a single strategy. Split it or reconsider if Template Method is better.
  ```csharp
  // ❌ Too many methods; this is a "god interface"
  public interface IOrderProcessor
  {
      void ValidateOrder();
      void CalculateDiscount();
      void CalculateShipping();
      void ProcessPayment();
      void SendConfirmation();
  }

  // ✓ Better: smaller, focused strategies
  public interface IDiscountStrategy { decimal Calculate(decimal total); }
  public interface IShippingStrategy { decimal Calculate(decimal weight); }
  public interface IPaymentStrategy { void Process(decimal amount); }
  ```

- **Strategy and Factory mixed up**: Strategy chooses an algorithm; Factory chooses a class. Use them for their intended purposes.

## Quick recap

- **Strategy**: Client chooses an algorithm; can be swapped at runtime.
- **State**: Object changes its own behavior when its state changes.
- **Factory**: Creates objects based on type or configuration.
- **Template Method**: Inheritance-based; fixed steps, varying implementations.
- **Decorator**: Wraps objects to add behavior; can stack.
- **if/else**: Fine for 1–2 simple cases; use Strategy for 3+ or complex logic.
- Choose based on what's changing: the algorithm, the object's state, or the type to create.

## Learn more

- [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md)
- [Strategy Implementation](/content/notes/csharp-strategy-implementation.md)
- [Strategy with Delegates and Lambdas](/content/notes/csharp-strategy-with-delegates-and-lambdas.md)
