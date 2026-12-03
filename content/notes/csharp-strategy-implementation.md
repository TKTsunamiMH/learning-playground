---
title: Strategy Implementation in C#
topic: C#
tags: [csharp, strategy, implementation, design-pattern, behavioral]
date: 2026-12-03
---

# Strategy Implementation in C#

This note covers step-by-step implementation of the Strategy pattern, including fixed strategies chosen at construction time and swappable strategies changed at runtime. We'll also explore choosing strategies through configuration, handling null, and common pitfalls.

## Step 1: Define the strategy interface

The interface declares the algorithm's contract. Keep it focused on one task:

```csharp
public interface IMovementStrategy
{
    void Move(int x, int y);
}
```

## Step 2: Write concrete strategies

Each strategy implements the interface independently:

```csharp
public class PatrolMovement : IMovementStrategy
{
    private readonly int[] _waypoints;

    public PatrolMovement(params int[] waypoints)
        => _waypoints = waypoints;

    public void Move(int x, int y)
        => Console.WriteLine($"Patrolling from ({x}, {y}) along waypoints");
}

public class ChaseMovement : IMovementStrategy
{
    public void Move(int x, int y)
        => Console.WriteLine($"Chasing target from ({x}, {y})");
}

public class FleeMovement : IMovementStrategy
{
    public void Move(int x, int y)
        => Console.WriteLine($"Fleeing from ({x}, {y})");
}
```

## Step 3: Give the context a strategy field or parameter

**Option A: Fixed strategy (constructor injection)**

The strategy is chosen once when the context is created and cannot change:

```csharp
public class Enemy
{
    public string Name { get; }
    public int Health { get; set; }
    private readonly IMovementStrategy _movementStrategy;

    // Strategy is injected and fixed for the object's lifetime
    public Enemy(string name, IMovementStrategy movementStrategy)
    {
        Name = name;
        _movementStrategy = movementStrategy;
        Health = 100;
    }

    public void Act(int x, int y)
    {
        _movementStrategy.Move(x, y);
    }
}

// Usage: Enemy with one fixed strategy
var patrolEnemy = new Enemy("Guard", new PatrolMovement(0, 0, 10, 10, 0, 0));
patrolEnemy.Act(5, 5);
// Output: Patrolling from (5, 5) along waypoints
```

**Option B: Swappable strategy (property or method parameter)**

The strategy can be changed at runtime:

```csharp
public class Enemy
{
    public string Name { get; }
    public int Health { get; set; }
    
    // Strategy can be swapped at runtime
    public IMovementStrategy MovementStrategy { get; set; }

    public Enemy(string name, IMovementStrategy initialStrategy)
    {
        Name = name;
        MovementStrategy = initialStrategy;
        Health = 100;
    }

    public void Act(int x, int y)
    {
        MovementStrategy.Move(x, y);
    }

    // Or pass strategy as a method parameter
    public void ActWith(int x, int y, IMovementStrategy strategy)
    {
        strategy.Move(x, y);
    }
}

// Usage: Swap strategy at runtime
var enemy = new Enemy("Goblin", new PatrolMovement());
enemy.Act(5, 5);
// Output: Patrolling from (5, 5) along waypoints

// Player approaches, switch to chase
enemy.MovementStrategy = new ChaseMovement();
enemy.Act(5, 5);
// Output: Chasing target from (5, 5)

// Player gets too close, flee
enemy.Act(5, 5);
// Output: Fleeing from (5, 5)

// Or pass strategy to a single method call
enemy.ActWith(5, 5, new FleeMovement());
// Output: Fleeing from (5, 5)
```

**Comparison: Fixed vs Swappable**

| Aspect | Fixed (Constructor) | Swappable (Property) |
|--------|---|---|
| **Chosen at** | Construction only | Runtime, any time |
| **Thread-safe** | Yes (immutable after construction) | No; consider locking if multi-threaded |
| **Use case** | Strategy doesn't change during object's lifetime | Strategy changes based on game state or configuration |
| **Example** | `DiscountStrategy` for a customer type | `Enemy.MovementStrategy` changes when spotted |

## Strategies with state vs stateless strategies

**Stateless strategies** have no internal state; instances can be shared:

```csharp
public class LoyaltyDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total)
        => total * 0.1m;  // No state, same behavior every time
}

// Safe to reuse a single instance
var discountStrategy = new LoyaltyDiscount();
var calc1 = new OrderCalculator(discountStrategy);
var calc2 = new OrderCalculator(discountStrategy);  // ✓ OK, they share the same instance
```

**Stateful strategies** have fields that change; each context needs its own instance:

```csharp
public class PercentageDiscount : IDiscountStrategy
{
    private decimal _percentage;  // State that can change

    public PercentageDiscount(decimal percentage)
        => _percentage = percentage;

    public decimal CalculateDiscount(decimal total)
        => total * _percentage;

    public void AdjustPercentage(decimal newPercentage)
        => _percentage = newPercentage;
}

// Each context must have its own instance
var strategy1 = new PercentageDiscount(0.1m);
var strategy2 = new PercentageDiscount(0.2m);

var calc1 = new OrderCalculator(strategy1);
var calc2 = new OrderCalculator(strategy2);

// ❌ Bad: sharing a stateful strategy
var sharedStrategy = new PercentageDiscount(0.1m);
var calc3 = new OrderCalculator(sharedStrategy);
var calc4 = new OrderCalculator(sharedStrategy);
// If calc3 or calc4 calls AdjustPercentage(), both are affected
```

## Choosing the strategy

### A. The client chooses directly

The client instantiates the strategy and passes it to the context:

```csharp
var discountStrategy = new LoyaltyDiscount();
var calculator = new OrderCalculator(discountStrategy);
var price = calculator.CalculateFinalPrice(order);
```

**Simple, explicit, no factory needed. Use when choices are few and decisions are made in one place.**

### B. Configuration-based selection

Read the choice from a config file, environment variable, or database:

```csharp
public class OrderCalculatorFactory
{
    private readonly IConfiguration _config;

    public OrderCalculatorFactory(IConfiguration config)
        => _config = config;

    public OrderCalculator CreateCalculator()
    {
        string discountType = _config["DiscountType"] ?? "none";
        IDiscountStrategy strategy = discountType switch
        {
            "loyalty" => new LoyaltyDiscount(),
            "vip" => new VipDiscount(),
            "percentage" => new PercentageDiscount(_config.GetValue<decimal>("DiscountPercentage")),
            _ => new NoDiscount()
        };
        return new OrderCalculator(strategy);
    }
}

// Usage in ASP.NET Core
services.AddScoped<OrderCalculatorFactory>();

// In a controller
public class OrderController
{
    private readonly OrderCalculatorFactory _factory;

    public OrderController(OrderCalculatorFactory factory)
        => _factory = factory;

    public IActionResult CalculatePrice([FromBody] Order order)
    {
        var calculator = _factory.CreateCalculator();
        decimal price = calculator.CalculateFinalPrice(order);
        return Ok(new { price });
    }
}
```

### C. Using a factory (simple or strategy factory)

A factory class maps names or keys to strategies. This is useful when you have many strategies and choices change:

```csharp
public class DiscountStrategyFactory
{
    public IDiscountStrategy Create(string type)
    {
        return type switch
        {
            "loyalty" => new LoyaltyDiscount(),
            "vip" => new VipDiscount(),
            "percentage" => new PercentageDiscount(0.15m),
            _ => new NoDiscount()
        };
    }
}

// Usage
var factory = new DiscountStrategyFactory();
var strategy = factory.Create("loyalty");
var calculator = new OrderCalculator(strategy);
```

**Better:** Use a dictionary to avoid growing switch statements:

```csharp
public class DiscountStrategyFactory
{
    private readonly Dictionary<string, Func<IDiscountStrategy>> _strategies;

    public DiscountStrategyFactory()
    {
        _strategies = new Dictionary<string, Func<IDiscountStrategy>>
        {
            ["loyalty"] = () => new LoyaltyDiscount(),
            ["vip"] = () => new VipDiscount(),
            ["none"] = () => new NoDiscount(),
        };
    }

    public IDiscountStrategy Create(string type)
    {
        if (_strategies.TryGetValue(type, out var factory))
            return factory();
        throw new InvalidOperationException($"Unknown discount type: {type}");
    }
}
```

## Null handling: the Null Object pattern

Instead of checking for null, use a "do nothing" strategy:

```csharp
// ❌ Bad: null checks scattered in code
public class OrderCalculator
{
    private IDiscountStrategy _strategy;

    public OrderCalculator(IDiscountStrategy strategy)
        => _strategy = strategy;

    public decimal CalculateFinalPrice(Order order)
    {
        decimal discount = 0m;
        if (_strategy != null)  // ❌ Null check
            discount = _strategy.CalculateDiscount(order.Total);
        return order.Total - discount;
    }
}

// ✓ Good: use a strategy that does nothing
public class NoDiscount : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total)
        => 0m;  // No discount
}

public class OrderCalculator
{
    private readonly IDiscountStrategy _strategy;

    public OrderCalculator(IDiscountStrategy strategy)
        => _strategy = strategy ?? new NoDiscount();  // Default if null

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _strategy.CalculateDiscount(order.Total);  // No null check needed
}
```

## Sequence diagram: choosing and switching strategies

```mermaid
sequenceDiagram
    participant Client
    participant Context
    participant Strategy

    Client->>Context: new Context(strategy1)
    Client->>Context: DoWork()
    Context->>Strategy: Execute()
    Strategy-->>Context: result
    Context-->>Client: return result

    Client->>Context: Strategy = strategy2
    Client->>Context: DoWork()
    Context->>Strategy: Execute()
    Strategy-->>Context: result
    Context-->>Client: return result
```

## Common mistakes

- **Context checks the concrete type**: `if (_strategy is LoyaltyDiscount)` violates the pattern. The context should never know concrete strategy names.
  ```csharp
  // ❌ Bad
  if (calculator.Strategy is VipDiscount)
      Console.WriteLine("VIP customer!");

  // ✓ Good: add a method to the strategy interface if you need that info
  public interface IDiscountStrategy
  {
      decimal CalculateDiscount(decimal total);
      string Name { get; }  // Strategies expose their name via the interface
  }
  ```

- **Strategies access private fields in the context**: Strategies should be independent. If a strategy needs data, pass it as a parameter.
  ```csharp
  // ❌ Bad
  public class MyStrategy : IDiscountStrategy
  {
      private readonly OrderCalculator _context;
      
      public decimal CalculateDiscount(decimal total)
          => _context.InternalValue * total;  // Violates encapsulation
  }

  // ✓ Good: pass data as parameters
  public interface IDiscountStrategy
  {
      decimal CalculateDiscount(decimal total, decimal internalValue);
  }
  ```

- **Sharing stateful strategy instances**: If a strategy has mutable state, each context must have its own instance.
  ```csharp
  // ❌ Bad
  var sharedStrategy = new PercentageDiscount(0.1m);
  var calc1 = new OrderCalculator(sharedStrategy);
  var calc2 = new OrderCalculator(sharedStrategy);
  // If calc1 modifies sharedStrategy, calc2 is affected

  // ✓ Good
  var calc1 = new OrderCalculator(new PercentageDiscount(0.1m));
  var calc2 = new OrderCalculator(new PercentageDiscount(0.1m));
  ```

## Quick recap

- **Fixed strategy**: Inject via constructor; strategy doesn't change during the object's lifetime.
- **Swappable strategy**: Use a property or method parameter to change strategy at runtime.
- **Stateless strategies** can be shared; **stateful strategies** need separate instances.
- **Choose strategies** by client decision, configuration, or a factory.
- **Null Object pattern**: Use a "do nothing" strategy instead of null checks.
- Never let the context know concrete strategy types; always program to the interface.
