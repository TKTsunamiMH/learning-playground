---
title: Factories in Unit Tests in C#
topic: C#
tags: [csharp, factory, unit-test, testing, test-doubles, mocking]
date: 2026-12-02
---

# Factories in Unit Tests in C#

Factories make testing easier because you can replace a real factory with a fake one, testing the calling code in isolation. You can also test the factory itself—ensuring each input returns the expected type and unknown inputs throw or fail gracefully. This note covers both testing code that uses factories and testing factories themselves.

## Testing code that uses factories: replace the real factory with a fake

When a service depends on a factory, inject a fake factory in your test so the service behaves predictably:

```csharp
public interface IPayment
{
    void Charge(decimal amount);
}

public class CreditCardPayment : IPayment
{
    public void Charge(decimal amount)
        => Console.WriteLine($"Card: ${amount}");
}

public class PayPalPayment : IPayment
{
    public void Charge(decimal amount)
        => Console.WriteLine($"PayPal: ${amount}");
}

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

public class CheckoutService
{
    private readonly IPaymentFactory _factory;

    public CheckoutService(IPaymentFactory factory)
    {
        _factory = factory;
    }

    public void Checkout(string paymentMethod, decimal amount)
    {
        var payment = _factory.Create(paymentMethod);
        payment.Charge(amount);
    }
}

// Test: inject a fake factory
public class CheckoutServiceTests
{
    [Fact]
    public void Checkout_CallsPaymentCharge()
    {
        // Arrange: create a fake payment and fake factory
        var fakePayment = new FakePayment();
        var fakeFactory = new FakePaymentFactory(fakePayment);

        var service = new CheckoutService(fakeFactory);

        // Act
        service.Checkout("any-method", 100);

        // Assert
        Assert.Equal(100, fakePayment.ChargedAmount);
    }

    private class FakePayment : IPayment
    {
        public decimal ChargedAmount { get; private set; }

        public void Charge(decimal amount)
        {
            ChargedAmount = amount;
        }
    }

    private class FakePaymentFactory : IPaymentFactory
    {
        private readonly IPayment _fakePayment;

        public FakePaymentFactory(IPayment fakePayment)
        {
            _fakePayment = fakePayment;
        }

        public IPayment Create(string method)
            => _fakePayment;  // Always return the fake
    }
}
```

**Why this is better:**
- The test controls what the factory returns, so the service's behavior is predictable.
- No real payment processing happens.
- The test focuses on the service's logic, not the factory's.

## Testing the factory itself: verify each branch

A factory's job is to decide which type to create based on input. Test each branch:

```csharp
public class PaymentFactoryTests
{
    private readonly PaymentFactory _factory = new();

    [Theory]
    [InlineData("creditcard", typeof(CreditCardPayment))]
    [InlineData("paypal", typeof(PayPalPayment))]
    public void Create_ReturnsCorrectType(string method, Type expectedType)
    {
        // Act
        var payment = _factory.Create(method);

        // Assert: check the type, not the class name
        Assert.IsType(expectedType, payment);
    }

    [Fact]
    public void Create_WithUnknownMethod_ThrowsArgumentException()
    {
        // Act & Assert
        var ex = Assert.Throws<ArgumentException>(() => _factory.Create("unknown"));
        Assert.Contains("Unknown", ex.Message);
    }

    [Fact]
    public void Create_ReturnsIPaymentInterface()
    {
        // Act
        var payment = _factory.Create("creditcard");

        // Assert: the factory returns an interface, not a concrete class
        Assert.IsAssignableFrom<IPayment>(payment);
    }
}
```

**Key assertions:**
- **`Assert.IsType<T>()`**: Verify the exact type (useful for checking which concrete class was returned).
- **`Assert.Throws<T>()`**: Verify the factory throws the expected exception for bad input.
- **`Assert.IsAssignableFrom<T>()`**: Verify the return type is compatible with the interface.

## Test data factories / Object mothers

For tests, you often need to create valid test objects quickly. A "test data factory" or "object mother" is a helper method that creates pre-configured objects:

```csharp
public class OrderTestData
{
    // Object mother: creates a valid order with sensible defaults
    public static Order CreateValidOrder()
    {
        return new Order.OrderBuilder()
            .WithCustomerName("Test Customer")
            .WithEmail("test@example.com")
            .WithAddress("123 Test St")
            .Build();
    }

    // With variation for specific test scenarios
    public static Order CreateOrderWithExpress()
    {
        return CreateValidOrder()
            .ToBuilder()
            .ExpressShipping()
            .Build();
    }

    public static Order CreateOrderWithoutTaxId()
    {
        return CreateValidOrder();
    }
}

public class OrderServiceTests
{
    [Fact]
    public void ProcessOrder_ChargesCorrectAmount()
    {
        // Arrange: use the test data factory
        var order = OrderTestData.CreateValidOrder();
        var service = new OrderService();

        // Act
        var total = service.CalculateTotal(order);

        // Assert
        Assert.Equal(0, total);  // No items, no charge
    }

    [Fact]
    public void ProcessOrder_ExpressAddsCharge()
    {
        // Arrange
        var order = OrderTestData.CreateOrderWithExpress();
        var service = new OrderService();

        // Act
        var total = service.CalculateTotal(order);

        // Assert: express shipping costs extra
        Assert.True(total > 0);
    }
}
```

**Benefits:**
- **Readability**: `OrderTestData.CreateValidOrder()` is clearer than manually building an order in every test.
- **Consistency**: All tests use the same defaults, so changes propagate automatically.
- **Maintenance**: If the Order class changes, update the factory once instead of a dozen tests.

See also [Builder Pattern in Unit Tests](/content/notes/csharp-builder-in-unit-tests.md) for more on using builders for test data.

## Using Moq or similar libraries

For more complex factories or when you want to verify that the factory was called with specific arguments, use a mocking library:

```csharp
using Moq;
using Xunit;

public class CheckoutServiceTests
{
    [Fact]
    public void Checkout_CallsFactoryWithUserInput()
    {
        // Arrange: mock the factory
        var mockFactory = new Mock<IPaymentFactory>();
        var mockPayment = new Mock<IPayment>();
        mockFactory
            .Setup(f => f.Create("paypal"))
            .Returns(mockPayment.Object);

        var service = new CheckoutService(mockFactory.Object);

        // Act
        service.Checkout("paypal", 100);

        // Assert: verify the factory was called with the correct argument
        mockFactory.Verify(f => f.Create("paypal"), Times.Once);
        mockPayment.Verify(p => p.Charge(100), Times.Once);
    }

    [Fact]
    public void Checkout_WithUnknownMethod_PropagatesException()
    {
        // Arrange
        var mockFactory = new Mock<IPaymentFactory>();
        mockFactory
            .Setup(f => f.Create("unknown"))
            .Throws<ArgumentException>();

        var service = new CheckoutService(mockFactory.Object);

        // Act & Assert
        Assert.Throws<ArgumentException>(() => service.Checkout("unknown", 100));
    }
}
```

## Common testing mistakes

1. **Testing implementation details instead of behavior**
   ```csharp
   // ❌ Tests the internal switch, not the behavior
   [Fact]
   public void Create_UsesSwchExpression()
   {
       var factory = new PaymentFactory();
       var payment = factory.Create("creditcard");
       // No real assertion; just calls the method
   }

   // ✓ Tests the actual behavior: type and interface
   [Fact]
   public void Create_CreditCard_ReturnsCreditCardPayment()
   {
       var factory = new PaymentFactory();
       var payment = factory.Create("creditcard");
       Assert.IsType<CreditCardPayment>(payment);
       Assert.IsAssignableFrom<IPayment>(payment);
   }
   ```

2. **Factories with hidden static state**
   - If a factory caches instances or modifies global state, tests can interfere with each other.

   ```csharp
   // ❌ Hidden state: test order matters
   public class BadPaymentFactory
   {
       private static IPayment _cachedPayment;

       public static IPayment Create(string method)
       {
           if (_cachedPayment != null)
               return _cachedPayment;  // Unexpected cache

           _cachedPayment = method switch { ... };
           return _cachedPayment;
       }
   }

   // ✓ Injected dependencies, no hidden state
   public class GoodPaymentFactory
   {
       private readonly ICache _cache;

       public GoodPaymentFactory(ICache cache)
       {
           _cache = cache;
       }

       public IPayment Create(string method)
       {
           // Explicitly uses injected cache, predictable
       }
   }
   ```

3. **Testing the factory without testing the calling code**
   - Both matter. Test the factory's branches, *and* test that the calling code uses the factory correctly.

## Theory with InlineData: test all branches at once

Use `[Theory]` with `[InlineData]` to test multiple branches concisely:

```csharp
[Theory]
[InlineData("creditcard", typeof(CreditCardPayment))]
[InlineData("paypal", typeof(PayPalPayment))]
[InlineData("bitcoin", typeof(BitcoinPayment))]
public void Create_AllMethods_ReturnCorrectType(string method, Type expectedType)
{
    var factory = new PaymentFactory();
    var payment = factory.Create(method);
    Assert.IsType(expectedType, payment);
}

[Theory]
[InlineData("unknown")]
[InlineData("")]
[InlineData(null)]
public void Create_InvalidInput_Throws(string method)
{
    var factory = new PaymentFactory();
    Assert.Throws<ArgumentException>(() => factory.Create(method));
}
```

**Benefits:**
- Concise: one test method covers many inputs.
- Easier to add new inputs: just add an `[InlineData]` line.
- Clear intent: you can see all tested cases at a glance.

## Quick recap

- **Testing code that uses factories**: Inject a fake factory; verify the calling code behaves correctly.
- **Testing the factory itself**: Each branch should return the correct type, and bad input should throw or fail gracefully.
- **Test data factories / object mothers**: Helper methods that create valid test objects with sensible defaults.
- **Mocking libraries**: Use Moq to verify method calls and configure complex behaviors.
- **Avoid**: Testing implementation details, hidden state, or mixing unit and integration tests.

## Learn more

- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Overview of all factory forms.
- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – Simple factories are easy to test.
- [Unit Testing Basics](/content/notes/csharp-unit-testing-basics.md) – Testing fundamentals.
- [Test Doubles and Mocking](/content/notes/csharp-test-doubles-and-mocking.md) – Fakes, stubs, and mocks.
- [Builder Pattern in Unit Tests](/content/notes/csharp-builder-in-unit-tests.md) – Test data factories with builders.
- [xUnit Assertions](/content/notes/csharp-xunit-assertions.md) – Assertion reference.
