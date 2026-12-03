---
title: Strategy and Dependency Injection in C#
topic: C#
tags: [csharp, strategy, dependency-injection, di, dotnet, aspnet]
date: 2026-12-03
---

# Strategy and Dependency Injection in C#

The Strategy pattern fits naturally into ASP.NET Core's dependency injection (DI) system. The context receives `IStrategy` in its constructor, the DI container supplies the implementation, and swapping the registration changes behavior without touching the context. This note covers DI registration patterns for strategies, selecting one at runtime, and realistic examples.

## Basic strategy registration with DI

The simplest case: register a strategy in `Program.cs`, inject it into a service, and that service uses it:

```csharp
// Program.cs in ASP.NET Core 7+
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IDiscountStrategy, LoyaltyDiscountStrategy>();

builder.Services.AddScoped<OrderService>();

var app = builder.Build();
app.Run();

// OrderService.cs
public class OrderService
{
    private readonly IDiscountStrategy _discountStrategy;

    // The DI container injects IDiscountStrategy
    public OrderService(IDiscountStrategy discountStrategy)
        => _discountStrategy = discountStrategy;

    public decimal CalculateFinalPrice(Order order)
        => order.Total - _discountStrategy.CalculateDiscount(order.Total);
}

// Controller
public class OrderController : ControllerBase
{
    private readonly OrderService _orderService;

    public OrderController(OrderService orderService)
        => _orderService = orderService;

    [HttpPost("calculate")]
    public IActionResult CalculatePrice([FromBody] Order order)
    {
        decimal price = _orderService.CalculateFinalPrice(order);
        return Ok(new { price });
    }
}

// Strategies
public interface IDiscountStrategy
{
    decimal CalculateDiscount(decimal total);
}

public class LoyaltyDiscountStrategy : IDiscountStrategy
{
    public decimal CalculateDiscount(decimal total)
        => total * 0.1m;
}
```

**Swapping strategies:** To use `VipDiscountStrategy` instead, change one line:

```csharp
// Program.cs
builder.Services.AddScoped<IDiscountStrategy, VipDiscountStrategy>();
```

No other code changes. The `OrderService` and controller are unaware of which implementation is registered.

## Selecting one strategy at runtime

Often you have multiple strategies and need to pick one at runtime based on the order, customer, or configuration. Here are three common approaches:

### A. Inject `IEnumerable<IStrategy>` and select by property

```csharp
// Program.cs
builder.Services.AddScoped<IShippingStrategy, StandardShipping>();
builder.Services.AddScoped<IShippingStrategy, ExpressShipping>();
builder.Services.AddScoped<IShippingStrategy, FreeShippingOverAmount>();

builder.Services.AddScoped<OrderService>();

// OrderService.cs
public class OrderService
{
    private readonly IEnumerable<IShippingStrategy> _shippingStrategies;

    public OrderService(IEnumerable<IShippingStrategy> shippingStrategies)
        => _shippingStrategies = shippingStrategies;

    public decimal CalculateShippingCost(Order order, string shippingType)
    {
        // Find the strategy by name
        var strategy = _shippingStrategies.FirstOrDefault(s => s.Name == shippingType);
        if (strategy == null)
            throw new InvalidOperationException($"Unknown shipping type: {shippingType}");

        return strategy.CalculateShippingCost(order.Weight);
    }
}

// Strategies
public interface IShippingStrategy
{
    string Name { get; }
    decimal CalculateShippingCost(decimal weight);
}

public class StandardShipping : IShippingStrategy
{
    public string Name => "standard";
    public decimal CalculateShippingCost(decimal weight)
        => weight * 2m;
}

public class ExpressShipping : IShippingStrategy
{
    public string Name => "express";
    public decimal CalculateShippingCost(decimal weight)
        => weight * 5m;
}

public class FreeShippingOverAmount : IShippingStrategy
{
    public string Name => "free-over-50";
    public decimal CalculateShippingCost(decimal weight)
        => weight > 50 ? 0 : weight * 1.5m;
}

// Controller
public class OrderController : ControllerBase
{
    private readonly OrderService _orderService;

    public OrderController(OrderService orderService)
        => _orderService = orderService;

    [HttpPost("shipping-cost")]
    public IActionResult GetShippingCost([FromBody] Order order, [FromQuery] string type = "standard")
    {
        decimal cost = _orderService.CalculateShippingCost(order, type);
        return Ok(new { cost });
    }
}
```

**Most flexible and common.** Each strategy declares itself, and the service picks the right one.

### B. Resolver/factory class that maps names to strategies

A dedicated factory resolves strategy names:

```csharp
// Program.cs
builder.Services.AddScoped<IPaymentStrategyResolver, PaymentStrategyResolver>();
builder.Services.AddScoped<OrderService>();

// PaymentStrategyResolver.cs
public interface IPaymentStrategyResolver
{
    IPaymentStrategy Resolve(string paymentType);
}

public class PaymentStrategyResolver : IPaymentStrategyResolver
{
    private readonly IServiceProvider _serviceProvider;

    public PaymentStrategyResolver(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public IPaymentStrategy Resolve(string paymentType)
    {
        return paymentType switch
        {
            "credit-card" => _serviceProvider.GetRequiredService<CreditCardPayment>(),
            "paypal" => _serviceProvider.GetRequiredService<PayPalPayment>(),
            "stripe" => _serviceProvider.GetRequiredService<StripePayment>(),
            _ => throw new InvalidOperationException($"Unknown payment type: {paymentType}")
        };
    }
}

// OrderService.cs
public class OrderService
{
    private readonly IPaymentStrategyResolver _resolver;

    public OrderService(IPaymentStrategyResolver resolver)
        => _resolver = resolver;

    public void ProcessPayment(Order order, string paymentType)
    {
        var strategy = _resolver.Resolve(paymentType);
        strategy.Pay(order.Total);
    }
}

// Strategies
public interface IPaymentStrategy
{
    void Pay(decimal amount);
}

public class CreditCardPayment : IPaymentStrategy
{
    public void Pay(decimal amount)
        => Console.WriteLine($"Processing credit card payment: ${amount}");
}

public class PayPalPayment : IPaymentStrategy
{
    public void Pay(decimal amount)
        => Console.WriteLine($"Processing PayPal payment: ${amount}");
}

public class StripePayment : IPaymentStrategy
{
    public void Pay(decimal amount)
        => Console.WriteLine($"Processing Stripe payment: ${amount}");
}
```

**Better for complex mapping.** The resolver is a bridge between names and implementations, isolating the mapping logic.

### C. Keyed services (new in .NET 8)

```csharp
// Program.cs (.NET 8+)
builder.Services.AddKeyedScoped<INotificationStrategy, EmailNotification>("email");
builder.Services.AddKeyedScoped<INotificationStrategy, SmsNotification>("sms");
builder.Services.AddKeyedScoped<INotificationStrategy, PushNotification>("push");

builder.Services.AddScoped<OrderService>();

// OrderService.cs
public class OrderService
{
    private readonly IServiceProvider _serviceProvider;

    public OrderService(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public void NotifyCustomer(Order order, string notificationType)
    {
        // Get the strategy by key
        var strategy = _serviceProvider.GetRequiredKeyedService<INotificationStrategy>(notificationType);
        strategy.Notify($"Order {order.Id} confirmed");
    }
}

// Strategies
public interface INotificationStrategy
{
    void Notify(string message);
}

public class EmailNotification : INotificationStrategy
{
    public void Notify(string message)
        => Console.WriteLine($"Email: {message}");
}

public class SmsNotification : INotificationStrategy
{
    public void Notify(string message)
        => Console.WriteLine($"SMS: {message}");
}

public class PushNotification : INotificationStrategy
{
    public void Notify(string message)
        => Console.WriteLine($"Push notification: {message}");
}
```

**Modern and clean.** Check the [Microsoft.Extensions.DependencyInjection docs](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection) for current API details.

## Realistic example: payment and discount strategies in a web API

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IDiscountStrategy, CustomerDiscountStrategy>();
builder.Services.AddScoped<IPaymentProcessorSelector, PaymentProcessorSelector>();
builder.Services.AddScoped<OrderService>();

builder.Services.MapPost("/orders", CreateOrder);

var app = builder.Build();
app.Run();

// Order and related types
public class Order
{
    public string CustomerId { get; set; }
    public decimal Total { get; set; }
    public List<OrderItem> Items { get; set; }
}

public class OrderItem
{
    public string ProductId { get; set; }
    public decimal Price { get; set; }
    public int Quantity { get; set; }
}

// Strategies
public interface IDiscountStrategy
{
    decimal CalculateDiscount(Order order);
}

public class CustomerDiscountStrategy : IDiscountStrategy
{
    private readonly ICustomerRepository _customerRepository;

    public CustomerDiscountStrategy(ICustomerRepository customerRepository)
        => _customerRepository = customerRepository;

    public decimal CalculateDiscount(Order order)
    {
        var customer = _customerRepository.GetById(order.CustomerId);
        return customer.IsVip
            ? order.Total * 0.2m
            : order.Total * 0.05m;
    }
}

public interface IPaymentProcessor
{
    void ProcessPayment(decimal amount);
}

public class CreditCardProcessor : IPaymentProcessor
{
    public void ProcessPayment(decimal amount)
        => Console.WriteLine($"Processing credit card: ${amount}");
}

public class PayPalProcessor : IPaymentProcessor
{
    public void ProcessPayment(decimal amount)
        => Console.WriteLine($"Processing PayPal: ${amount}");
}

public interface IPaymentProcessorSelector
{
    IPaymentProcessor SelectProcessor(string type);
}

public class PaymentProcessorSelector : IPaymentProcessorSelector
{
    private readonly IServiceProvider _serviceProvider;

    public PaymentProcessorSelector(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public IPaymentProcessor SelectProcessor(string type)
    {
        return type switch
        {
            "credit-card" => _serviceProvider.GetRequiredService<CreditCardProcessor>(),
            "paypal" => _serviceProvider.GetRequiredService<PayPalProcessor>(),
            _ => throw new InvalidOperationException($"Unknown processor: {type}")
        };
    }
}

// OrderService.cs
public class OrderService
{
    private readonly IDiscountStrategy _discountStrategy;
    private readonly IPaymentProcessorSelector _paymentSelector;

    public OrderService(IDiscountStrategy discountStrategy, IPaymentProcessorSelector paymentSelector)
    {
        _discountStrategy = discountStrategy;
        _paymentSelector = paymentSelector;
    }

    public void ProcessOrder(Order order, string paymentType)
    {
        decimal discount = _discountStrategy.CalculateDiscount(order);
        decimal finalPrice = order.Total - discount;

        var processor = _paymentSelector.SelectProcessor(paymentType);
        processor.ProcessPayment(finalPrice);

        Console.WriteLine($"Order processed: ${finalPrice:F2} (discount: ${discount:F2})");
    }
}

// Endpoint
async Task CreateOrder(Order order, [FromQuery] string paymentType, OrderService orderService)
{
    orderService.ProcessOrder(order, paymentType);
    return Results.Ok(new { message = "Order created" });
}
```

## Choosing strategy from configuration

Use `IOptions<T>` to read settings and choose a strategy:

```csharp
// appsettings.json
{
  "OrderProcessing": {
    "DefaultShippingType": "express",
    "DiscountPercentage": 0.15
  }
}

// Program.cs
builder.Services.Configure<OrderProcessingOptions>(
    builder.Configuration.GetSection("OrderProcessing"));

builder.Services.AddScoped<OrderService>();

// OrderProcessingOptions.cs
public class OrderProcessingOptions
{
    public string DefaultShippingType { get; set; }
    public decimal DiscountPercentage { get; set; }
}

// OrderService.cs
public class OrderService
{
    private readonly IOptions<OrderProcessingOptions> _options;
    private readonly IShippingStrategyResolver _shippingResolver;

    public OrderService(IOptions<OrderProcessingOptions> options, IShippingStrategyResolver resolver)
    {
        _options = options;
        _shippingResolver = resolver;
    }

    public decimal CalculateShipping(Order order)
    {
        string shippingType = _options.Value.DefaultShippingType;
        var strategy = _shippingResolver.Resolve(shippingType);
        return strategy.CalculateShippingCost(order.Weight);
    }
}
```

## Service lifetimes and stateful strategies

- **Stateless strategies** (no internal state): `Scoped` or `Singleton` are safe; `Singleton` can be reused across requests.
- **Stateful strategies** (fields that change): Use `Scoped` or `Transient` to ensure each request or object gets a fresh instance. Never use `Singleton` with stateful strategies in a multi-threaded environment.

```csharp
// Stateless: safe as Singleton
builder.Services.AddSingleton<IDiscountStrategy, FixedPercentageDiscount>();

// Stateful: use Scoped (one instance per HTTP request)
builder.Services.AddScoped<IPaymentStrategy, ConfigurablePaymentStrategy>();
```

## Common mistakes

- **A giant switch statement in the resolver**: This defeats the point of Strategy. If the mapping becomes large, consider:
  - Using `IEnumerable<IStrategy>` where each strategy declares itself.
  - Registering strategies in a configuration file or database.
  - Using a dictionary to map names to factory methods.

  ```csharp
  // ❌ Bad: switch grows and grows
  public IPaymentStrategy SelectPayment(string type)
  {
      return type switch
      {
          "cc" => new CreditCard(),
          "pp" => new PayPal(),
          "stripe" => new Stripe(),
          "apple" => new ApplePay(),
          "google" => new GooglePay(),
          // ... 20 more cases
      };
  }

  // ✓ Good: strategies register themselves or use a dictionary
  private readonly Dictionary<string, Func<IPaymentStrategy>> _strategies = new()
  {
      ["cc"] = () => new CreditCard(),
      ["pp"] = () => new PayPal(),
      ["stripe"] = () => new Stripe(),
  };
  ```

- **Injecting concrete strategies directly**: Inject the interface, not the concrete class.
  ```csharp
  // ❌ Bad
  public OrderService(LoyaltyDiscount discount)
      => _discount = discount;

  // ✓ Good
  public OrderService(IDiscountStrategy discount)
      => _discount = discount;
  ```

- **Service locator pattern inside strategies**: Don't inject `IServiceProvider` into strategies to fetch their own dependencies. That's the service locator anti-pattern. Instead, inject dependencies when constructing the strategy.
  ```csharp
  // ❌ Bad
  public class MyStrategy : IDiscountStrategy
  {
      private readonly IServiceProvider _serviceProvider;

      public decimal Calculate(decimal total)
      {
          var repo = _serviceProvider.GetService<ICustomerRepository>();
          // ...
      }
  }

  // ✓ Good
  public class MyStrategy : IDiscountStrategy
  {
      private readonly ICustomerRepository _repo;

      public MyStrategy(ICustomerRepository repo)
          => _repo = repo;

      public decimal Calculate(decimal total)
          => _repo.GetSomeData();
  }
  ```

## Quick recap

- **DI container supplies strategies**: Register `IStrategy` and its implementations, inject `IStrategy` into the context.
- **Multiple strategies at runtime**: Use `IEnumerable<IStrategy>`, a resolver, or keyed services to pick one.
- **Configuration-driven selection**: Use `IOptions<T>` to read settings and choose strategies dynamically.
- **Stateless strategies** can be `Singleton`; **stateful strategies** should be `Scoped` or `Transient`.
- Avoid giant switches, concrete injections, and service locator patterns inside strategies.

## Learn more

- [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md) – The classical approach.
- [Strategy Implementation](/content/notes/csharp-strategy-implementation.md) – Fixed and swappable strategies.
- [Interfaces and Programming to an Interface](/content/notes/csharp-programming-to-an-interface.md) – Why injecting interfaces matters.
- [Microsoft Dependency Injection docs](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
