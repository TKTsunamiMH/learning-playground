---
title: Builder Pattern in Unit Tests in C#
topic: C#
tags: [csharp, builder, unit-test, testing, test-data]
date: 2026-12-01
---

# Builder Pattern in Unit Tests in C#

The **Test Data Builder** (also called **Object Mother**) pattern uses builders to create valid test objects with sensible defaults, reducing boilerplate and making tests less fragile when object construction changes. Each test only configures what matters for that test.

## The problem: test setup boilerplate

Imagine testing a `Player` class:

```csharp
public class Player
{
    public string Name { get; }
    public int Level { get; }
    public int Health { get; }
    public string Class { get; }
    public List<string> Skills { get; }
    public decimal Experience { get; }
    public bool IsAlive { get; }

    public Player(string name, int level, int health, string playerClass, 
                  List<string> skills, decimal experience, bool isAlive)
    {
        Name = name;
        Level = level;
        Health = health;
        Class = playerClass;
        Skills = skills;
        Experience = experience;
        IsAlive = isAlive;
    }

    public void TakeDamage(int damage)
    {
        // Deduct health, set IsAlive to false if health <= 0
    }
}

// ❌ Boilerplate: every test must set up all parameters
[Fact]
public void TakeDamage_ReducesHealth()
{
    // Arrange: too much setup noise, hard to see what matters
    var player = new Player(
        name: "Hero",
        level: 10,
        health: 100,
        playerClass: "Warrior",
        skills: new List<string> { "Slash", "Block" },
        experience: 5000.5m,
        isAlive: true
    );
    int damageTaken = 25;

    // Act
    player.TakeDamage(damageTaken);

    // Assert
    Assert.Equal(75, player.Health);
}

// When constructor changes, all these tests break too:
[Fact]
public void TakeDamage_KillsPlayerWhenHealthReachesZero()
{
    var player = new Player(
        "Hero", 10, 100, "Warrior",
        new List<string> { "Slash", "Block" }, 5000.5m, true
    );
    int damageTaken = 150;

    player.TakeDamage(damageTaken);

    Assert.False(player.IsAlive);
}
```

**Problems:**
- Too much setup code for simple tests.
- It's unclear what configuration matters for the test.
- Changing the constructor means updating every test.
- Tests are fragile and expensive to maintain.

## Solution: Test Data Builder

Create a builder with sensible defaults for all fields. Tests only override what matters:

```csharp
// Builder for test data: provides sensible defaults
public class PlayerTestBuilder
{
    private string _name = "TestPlayer";
    private int _level = 1;
    private int _health = 100;
    private string _playerClass = "Warrior";
    private List<string> _skills = new() { "Attack" };
    private decimal _experience = 0m;
    private bool _isAlive = true;

    public PlayerTestBuilder WithName(string name)
    {
        _name = name;
        return this;
    }

    public PlayerTestBuilder WithLevel(int level)
    {
        _level = level;
        return this;
    }

    public PlayerTestBuilder WithHealth(int health)
    {
        _health = health;
        return this;
    }

    public PlayerTestBuilder WithClass(string playerClass)
    {
        _playerClass = playerClass;
        return this;
    }

    public PlayerTestBuilder WithSkills(List<string> skills)
    {
        _skills = new List<string>(skills);
        return this;
    }

    public PlayerTestBuilder WithExperience(decimal experience)
    {
        _experience = experience;
        return this;
    }

    public PlayerTestBuilder WithIsAlive(bool isAlive)
    {
        _isAlive = isAlive;
        return this;
    }

    public Player Build()
    {
        return new Player(
            name: _name,
            level: _level,
            health: _health,
            playerClass: _playerClass,
            skills: _skills,
            experience: _experience,
            isAlive: _isAlive
        );
    }
}

// ✓ Much cleaner tests: only set what matters
[Fact]
public void TakeDamage_ReducesHealth()
{
    // Arrange: builder provides defaults; test only overrides health
    var player = new PlayerTestBuilder()
        .WithHealth(100)
        .Build();
    int damageTaken = 25;

    // Act
    player.TakeDamage(damageTaken);

    // Assert
    Assert.Equal(75, player.Health);
}

[Fact]
public void TakeDamage_KillsPlayerWhenHealthReachesZero()
{
    // Arrange: only override health
    var player = new PlayerTestBuilder()
        .WithHealth(50)
        .Build();

    // Act
    player.TakeDamage(150);

    // Assert
    Assert.False(player.IsAlive);
}

[Fact]
public void LevelUpWithHighExperience_IncreasesLevel()
{
    // Arrange: only override experience
    var player = new PlayerTestBuilder()
        .WithExperience(10000m)
        .Build();
    int initialLevel = player.Level;

    // Act
    player.LevelUp();

    // Assert
    Assert.True(player.Level > initialLevel);
}

// If the Player constructor changes, only the builder needs updating:
// All tests automatically get the new defaults.
```

## Why Test Data Builders work

| Benefit | Why |
|---------|-----|
| **Less boilerplate** | Defaults eliminate setup noise |
| **Readable** | Each test shows only what matters |
| **Maintainable** | Constructor changes? Update the builder once. |
| **Focused tests** | Defaults make it obvious what the test is checking |
| **Faster to write** | Copy-paste a builder line, then override one field |

## Real-world example: Order tests

```csharp
public class Order
{
    public string CustomerId { get; }
    public List<OrderItem> Items { get; }
    public decimal TotalPrice { get; }
    public string Status { get; }

    public Order(string customerId, List<OrderItem> items, decimal totalPrice, string status)
    {
        CustomerId = customerId;
        Items = items;
        TotalPrice = totalPrice;
        Status = status;
    }

    public void Cancel()
    {
        // Set Status to "Cancelled"
    }
}

public class OrderTestBuilder
{
    private string _customerId = "CUST-001";
    private List<OrderItem> _items = new() { new OrderItem("ITEM-1", 1, 10.00m) };
    private decimal _totalPrice = 10.00m;
    private string _status = "Pending";

    public OrderTestBuilder WithCustomerId(string customerId)
    {
        _customerId = customerId;
        return this;
    }

    public OrderTestBuilder WithItems(List<OrderItem> items)
    {
        _items = new List<OrderItem>(items);
        return this;
    }

    public OrderTestBuilder WithTotalPrice(decimal totalPrice)
    {
        _totalPrice = totalPrice;
        return this;
    }

    public OrderTestBuilder WithStatus(string status)
    {
        _status = status;
        return this;
    }

    public Order Build()
    {
        return new Order(_customerId, _items, _totalPrice, _status);
    }
}

// Tests are concise and clear:
[Fact]
public void Cancel_SetsStatusToCancelled()
{
    // Arrange: builder sets up a default order
    var order = new OrderTestBuilder().Build();

    // Act
    order.Cancel();

    // Assert
    Assert.Equal("Cancelled", order.Status);
}

[Fact]
public void Cancel_OnExpensiveOrder_LogsWarning()
{
    // Arrange: only override totalPrice; everything else is default
    var order = new OrderTestBuilder()
        .WithTotalPrice(5000m)
        .Build();

    // Act
    order.Cancel();

    // Assert: verify cancellation of high-value order is logged
    // (Assuming a logger is injected or testable)
}
```

## Naming conventions for Test Data Builders

| Naming Pattern | Use |
|---|---|
| **XxxTestBuilder** | Builder for test data of class `Xxx` |
| **XxxBuilder** | Same; shorter variant |
| **AXxx** (e.g., APlayer) | "An Xxx"; very common in Scala/Kotlin; less common in C# but used by some |
| **BuilderFor<Xxx>** | Generic builder for type `Xxx`; less common |

**Most C# projects use `PlayerTestBuilder` or `PlayerBuilder`.**

## Common mistakes

- **Hiding important test conditions in defaults** – If a test's behavior depends on a specific value, don't hide it in the builder default. Override it explicitly in the test.
  ```csharp
  // ❌ Unclear: does this test need level = 10?
  var player = new PlayerTestBuilder().Build();
  
  // ✓ Clear: explicitly override what matters
  var player = new PlayerTestBuilder().WithLevel(10).Build();
  ```

- **Putting business logic in the builder** – The builder is only for test setup. Don't add methods that do calculations or side effects.
  ```csharp
  // ❌ Business logic in builder
  public PlayerTestBuilder LevelUp()
  {
      _level++;
      return this;
  }
  
  // ✓ Just set up data
  public PlayerTestBuilder WithLevel(int level)
  {
      _level = level;
      return this;
  }
  ```

- **Making builders mutable between builds** – Use defaults; don't share mutable state between test instances.
  ```csharp
  // ❌ Bad: skills list shared between instances
  private List<string> _skills = new() { "Attack" };
  
  // ✓ Good: clone the list in Build()
  public Player Build()
  {
      return new Player(..., new List<string>(_skills), ...);
  }
  ```

## Quick recap

- Test Data Builders reduce test setup boilerplate by providing sensible defaults.
- Each test only configures what matters, making the test intent clear.
- When constructors change, update the builder once; all tests automatically adapt.
- Use fluent methods that return `this` to enable method chaining.
- Naming: `XxxTestBuilder` or `XxxBuilder` for class `Xxx`.
- Don't hide important test conditions in defaults; override explicitly.
- Builders are for setup only; don't add business logic.
- For detailed testing practices, see [C# Unit Testing Basics](/content/notes/csharp-unit-testing-basics.md).
