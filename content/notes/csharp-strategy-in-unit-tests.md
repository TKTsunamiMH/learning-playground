---
title: Strategy in Unit Tests in C#
topic: C#
tags: [csharp, strategy, unit-testing, test-doubles, xunit, mocking]
date: 2026-12-03
---

# Strategy in Unit Tests in C#

The Strategy pattern makes code easy to test. Each strategy is tested independently with simple inputs and outputs, and the context is tested with fake or stub strategies so the test doesn't depend on the real algorithms. This note covers testing strategies with xUnit, test doubles, and common patterns.

## Why Strategy makes testing easier

**Without Strategy** – Testing a calculator tied to one algorithm:

```csharp
public class OrderCalculator
{
    public decimal CalculateFinalPrice(Order order)
    {
        decimal discount = 0m;
        
        // Complex logic mixed with the calculator
        if (order.CustomerType == "loyalty")
            discount = order.Total * 0.1m;
        else if (order.CustomerType == "vip")
            discount = order.Total * 0.2m;
        // ... more cases
        
        return order.Total - discount;
    }
}

// Test: must test all discount logic, can't test just the calculator
[Fact]
public void CalculateFinalPrice_WithLoyaltyCustomer_AppliesCorrectDiscount()
{
    var calculator = new OrderCalculator();
    var order = new Order { CustomerType = "loyalty", Total = 100 };
    
    decimal result = calculator.CalculateFinalPrice(order);
    
    Assert.Equal(90, result);  // 10% discount
}
```

**With Strategy** – Strategies and context are tested separately:

```csharp
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal total);
}

public class OrderCalculator
{
    private readonly IDiscountStrategy _strategy;

    public OrderCalculator(IDiscountStrategy strategy)
        => _strategy = strategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _strategy.CalculateDiscount(order.Total);
}

// Test the strategy independently
[Fact]
public void LoyaltyDiscount_AppliesTenPercent()
{
    var strategy = new LoyaltyDiscount();
    
    decimal discount = strategy.CalculateDiscount(100);
    
    Assert.Equal(10, discount);
}

// Test the calculator with a fake strategy
[Fact]
public void CalculateFinalPrice_UsesProvidedStrategy()
{
    var fakeStrategy = new FakeDiscount(20);  // Always returns 20
    var calculator = new OrderCalculator(fakeStrategy);
    var order = new Order { Total = 100 };
    
    decimal result = calculator.CalculateFinalPrice(order);
    
    Assert.Equal(80, result);  // 100 - 20
}
```

**Benefits:**
- Test each strategy independently (no mocks needed).
- Test the context with simple fake strategies (no complex mocking).
- Tests are fast and focused.
- Changes to one strategy don't break other tests.

## Testing individual strategies

Each strategy is a simple function. Test with `Theory` and `InlineData`:

```csharp
public class DiscountStrategyTests
{
    [Theory]
    [InlineData(100, 10)]   // 10% of 100
    [InlineData(50, 5)]     // 10% of 50
    [InlineData(0, 0)]      // No discount on zero
    public void LoyaltyDiscount_CalculatesCorrectly(decimal total, decimal expected)
    {
        var strategy = new LoyaltyDiscount();
        
        decimal discount = strategy.CalculateDiscount(total);
        
        Assert.Equal(expected, discount);
    }

    [Theory]
    [InlineData(100, 0.15, 15)]   // 15% of 100
    [InlineData(50, 0.2, 10)]     // 20% of 50
    [InlineData(1000, 0.05, 50)]  // 5% of 1000
    public void PercentageDiscount_CalculatesCorrectly(decimal total, decimal percent, decimal expected)
    {
        var strategy = new PercentageDiscount(percent);
        
        decimal discount = strategy.CalculateDiscount(total);
        
        Assert.Equal(expected, discount);
    }

    [Fact]
    public void NoDiscount_ReturnsZero()
    {
        var strategy = new NoDiscount();
        
        decimal discount = strategy.CalculateDiscount(100);
        
        Assert.Equal(0, discount);
    }
}
```

## Testing the context with a fake strategy

Create a simple test double strategy that returns predictable values:

```csharp
// Test double: simple, predictable behavior
public class FakeDiscount : IDiscountStrategy
{
    private readonly decimal _amount;

    public FakeDiscount(decimal amount)
        => _amount = amount;

    public decimal CalculateDiscount(decimal total)
        => _amount;  // Always return the same amount
}

public class OrderCalculatorTests
{
    [Fact]
    public void CalculateFinalPrice_WithFakeStrategy_ReturnsCorrectPrice()
    {
        var fakeDiscount = new FakeDiscount(20);
        var calculator = new OrderCalculator(fakeDiscount);
        var order = new Order { Total = 100 };
        
        decimal result = calculator.CalculateFinalPrice(order);
        
        Assert.Equal(80, result);
    }

    [Fact]
    public void CalculateFinalPrice_WithZeroDiscount_ReturnsTotalUnchanged()
    {
        var noDiscount = new FakeDiscount(0);
        var calculator = new OrderCalculator(noDiscount);
        var order = new Order { Total = 100 };
        
        decimal result = calculator.CalculateFinalPrice(order);
        
        Assert.Equal(100, result);
    }

    [Fact]
    public void CalculateFinalPrice_WithLargeDiscount_ReturnsLowPrice()
    {
        var largeDiscount = new FakeDiscount(50);
        var calculator = new OrderCalculator(largeDiscount);
        var order = new Order { Total = 100 };
        
        decimal result = calculator.CalculateFinalPrice(order);
        
        Assert.Equal(50, result);
    }
}
```

## Testing strategy selection logic

If you have a factory or selector that picks strategies, test that the right strategy is returned:

```csharp
public class DiscountStrategyFactoryTests
{
    private readonly DiscountStrategyFactory _factory = new();

    [Theory]
    [InlineData("loyalty", typeof(LoyaltyDiscount))]
    [InlineData("vip", typeof(VipDiscount))]
    [InlineData("none", typeof(NoDiscount))]
    public void Create_ReturnsCorrectStrategyType(string type, Type expectedType)
    {
        var strategy = _factory.Create(type);
        
        Assert.IsType(expectedType, strategy);
    }

    [Fact]
    public void Create_WithUnknownType_ThrowsInvalidOperationException()
    {
        Assert.Throws<InvalidOperationException>(() => _factory.Create("unknown"));
    }

    [Theory]
    [InlineData("loyalty")]
    [InlineData("vip")]
    [InlineData("none")]
    public void Create_ReturnsNonNull(string type)
    {
        var strategy = _factory.Create(type);
        
        Assert.NotNull(strategy);
    }
}
```

## Testing context behavior with spyable strategy

A spy strategy tracks what methods were called and with what arguments:

```csharp
// Spy: a test double that records calls
public class SpyDiscount : IDiscountStrategy
{
    public decimal CallCount { get; private set; }
    public decimal LastTotal { get; private set; }

    public decimal CalculateDiscount(decimal total)
    {
        CallCount++;
        LastTotal = total;
        return total * 0.1m;
    }
}

[Fact]
public void CalculateFinalPrice_CallsStrategyWithOrderTotal()
{
    // Arrange
    var spy = new SpyDiscount();
    var calculator = new OrderCalculator(spy);
    var order = new Order { Total = 100 };
    
    // Act
    var result = calculator.CalculateFinalPrice(order);
    
    // Assert
    Assert.Equal(1, spy.CallCount);
    Assert.Equal(100, spy.LastTotal);
    Assert.Equal(90, result);
}
```

## Testing exception handling and edge cases

Test that the context handles unknown strategies or errors gracefully:

```csharp
public class OrderCalculatorExceptionTests
{
    // Test double that throws an exception
    public class ErrorStrategy : IDiscountStrategy
    {
        public decimal CalculateDiscount(decimal total)
            => throw new InvalidOperationException("Discount calculation failed");
    }

    [Fact]
    public void CalculateFinalPrice_WhenStrategyThrows_PropagatesException()
    {
        var errorStrategy = new ErrorStrategy();
        var calculator = new OrderCalculator(errorStrategy);
        var order = new Order { Total = 100 };
        
        var ex = Assert.Throws<InvalidOperationException>(() =>
            calculator.CalculateFinalPrice(order));
        
        Assert.Equal("Discount calculation failed", ex.Message);
    }
}
```

## Testing with parametrized strategies

If a strategy accepts parameters, test both construction and behavior:

```csharp
public class PercentageDiscountTests
{
    [Theory]
    [InlineData(0.0)]
    [InlineData(0.5)]
    [InlineData(1.0)]
    public void PercentageDiscount_WithValidPercentage_Succeeds(decimal percent)
    {
        var strategy = new PercentageDiscount(percent);
        
        // Does not throw
        decimal discount = strategy.CalculateDiscount(100);
        Assert.True(discount >= 0);
    }

    [Theory]
    [InlineData(-0.1)]  // Negative percentage
    [InlineData(1.1)]   // Over 100%
    public void PercentageDiscount_WithInvalidPercentage_ThrowsArgumentException(decimal percent)
    {
        Assert.Throws<ArgumentException>(() => new PercentageDiscount(percent));
    }
}
```

## Testing with mocking libraries (Moq)

For more complex scenarios, use Moq to create test doubles:

```csharp
using Moq;

public class OrderServiceTests
{
    [Fact]
    public void ProcessOrder_WithMockedStrategy_AppliesDiscount()
    {
        // Arrange
        var mockStrategy = new Mock<IDiscountStrategy>();
        mockStrategy.Setup(s => s.CalculateDiscount(It.IsAny<decimal>()))
            .Returns(20);  // Always return 20

        var calculator = new OrderCalculator(mockStrategy.Object);
        var order = new Order { Total = 100 };

        // Act
        decimal result = calculator.CalculateFinalPrice(order);

        // Assert
        Assert.Equal(80, result);
        mockStrategy.Verify(s => s.CalculateDiscount(100), Times.Once);  // Verify it was called
    }

    [Fact]
    public void ProcessOrder_VerifiesStrategyCalledWithCorrectArgs()
    {
        var mockStrategy = new Mock<IDiscountStrategy>();
        var calculator = new OrderCalculator(mockStrategy.Object);
        var order = new Order { Total = 150 };

        calculator.CalculateFinalPrice(order);

        // Verify the strategy was called with the order's total
        mockStrategy.Verify(s => s.CalculateDiscount(150), Times.Once);
    }
}
```

## Testing DI container registration (ASP.NET Core)

When using dependency injection, test that the right strategy is registered:

```csharp
using Microsoft.Extensions.DependencyInjection;

[Fact]
public void ServiceCollection_WithValidRegistration_ResolvesStrategy()
{
    var services = new ServiceCollection();
    services.AddScoped<IDiscountStrategy, LoyaltyDiscount>();
    var provider = services.BuildServiceProvider();

    var strategy = provider.GetRequiredService<IDiscountStrategy>();

    Assert.IsType<LoyaltyDiscount>(strategy);
}

[Fact]
public void ServiceCollection_WithoutRegistration_ThrowsInvalidOperationException()
{
    var services = new ServiceCollection();
    // Don't register IDiscountStrategy
    var provider = services.BuildServiceProvider();

    Assert.Throws<InvalidOperationException>(() =>
        provider.GetRequiredService<IDiscountStrategy>());
}
```

## Arrange-Act-Assert pattern

Always structure tests clearly:

```csharp
[Fact]
public void CalculateFinalPrice_AppliesDiscount_ReturnsCorrectPrice()
{
    // Arrange: set up objects and test conditions
    var strategy = new LoyaltyDiscount();
    var calculator = new OrderCalculator(strategy);
    var order = new Order { Total = 100 };
    var expectedPrice = 90;  // 100 - (100 * 0.1)

    // Act: perform the operation
    decimal result = calculator.CalculateFinalPrice(order);

    // Assert: verify the result
    Assert.Equal(expectedPrice, result);
}
```

## Common mistakes

- **Testing context and all strategies together**: This defeats the benefit of Strategy. Test them separately.
  ```csharp
  // ❌ Bad: tests all strategies at once
  [Fact]
  public void CalculateFinalPrice_TestsAllDiscounts()
  {
      var calc1 = new OrderCalculator(new LoyaltyDiscount());
      var calc2 = new OrderCalculator(new VipDiscount());
      var calc3 = new OrderCalculator(new NoDiscount());
      // ... test all three in one test
  }

  // ✓ Good: test strategies and context separately
  [Fact]
  public void LoyaltyDiscount_CalculatesCorrectly() { /* ... */ }

  [Fact]
  public void CalculateFinalPrice_WithFakeStrategy_Works() { /* ... */ }
  ```

- **Strategies with hidden static dependencies**: A strategy that calls `Console.WriteLine` or accesses a static database connection is hard to test.
  ```csharp
  // ❌ Bad: hidden dependency on static logger
  public class MyStrategy : IDiscountStrategy
  {
      public decimal CalculateDiscount(decimal total)
      {
          Logger.Log("Calculating...");  // Static dependency
          return total * 0.1m;
      }
  }

  // ✓ Good: inject dependencies or accept them as parameters
  public class MyStrategy : IDiscountStrategy
  {
      private readonly ILogger _logger;

      public MyStrategy(ILogger logger)
          => _logger = logger;

      public decimal CalculateDiscount(decimal total)
      {
          _logger.Log("Calculating...");
          return total * 0.1m;
      }
  }
  ```

- **Overly complex test doubles**: Keep test doubles simple and focused.
  ```csharp
  // ❌ Overly complex
  public class ComplexFakeStrategy : IDiscountStrategy
  {
      private List<CalculationHistory> _history = new();
      public decimal CalculateDiscount(decimal total)
      {
          // Complex logic, state tracking, side effects
      }
  }

  // ✓ Simple and focused
  public class SimpleFakeStrategy : IDiscountStrategy
  {
      private readonly decimal _fixedDiscount;
      public SimpleFakeStrategy(decimal fixedDiscount)
          => _fixedDiscount = fixedDiscount;

      public decimal CalculateDiscount(decimal total)
          => _fixedDiscount;
  }
  ```

## Quick recap

- **Test strategies independently** with simple inputs and outputs; use `Theory` and `InlineData`.
- **Test the context with fake strategies** so you don't depend on real algorithm implementations.
- Use test doubles: fakes (always return fixed values), spies (track calls), or mocks (Moq).
- Test selection logic: verify the factory returns the correct strategy type.
- Test edge cases: unknown strategies, exceptions, boundary values.
- Keep test doubles simple and focused.
- Never test the context and all strategies together.
- Use Arrange-Act-Assert structure for clarity.

## Learn more

- [Unit Testing Basics](/content/notes/csharp-unit-testing-basics.md) – xUnit fundamentals.
- [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md) – The pattern itself.
- [Strategy Implementation](/content/notes/csharp-strategy-implementation.md) – Fixed and swappable strategies.
