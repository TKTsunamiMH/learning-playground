---
title: Factories and Dependency Injection in C#
topic: C#
tags: [csharp, factory, dependency-injection, di, aspnet-core]
date: 2026-12-02
---

# Factories and Dependency Injection in C#

The **DI container** in ASP.NET Core is itself a big factory. When you register services and inject them, the container creates them for you. This often makes dedicated factory classes unnecessary. However, there are real scenarios where you still need a custom factory: when creation requires runtime parameters, when you need multiple instances, or when you want to choose an implementation at runtime. This note covers when to use the DI container alone, and when to combine it with a custom factory.

## When plain DI registration is enough

For most cases, registering a service in the DI container is simpler and more testable than writing a factory:

```csharp
// Startup
services.AddScoped<IPayment, CreditCardPayment>();

// Anywhere in your code, inject it
public class CheckoutService
{
    private readonly IPayment _payment;

    public CheckoutService(IPayment payment)
    {
        _payment = payment;
    }

    public void ProcessOrder()
    {
        _payment.Charge(100);
    }
}
```

This works because:
- The container creates the instance when needed.
- Lifetime is managed automatically (Scoped, Transient, Singleton).
- Testing is easy: inject a fake `IPayment`.

## When you still need a factory

### 1. The service needs a runtime parameter

```csharp
public interface IPayment
{
    void Charge(decimal amount);
}

public class PaymentService
{
    private readonly Func<string, IPayment> _paymentFactory;

    public PaymentService(Func<string, IPayment> paymentFactory)
    {
        _paymentFactory = paymentFactory;
    }

    public void Process(string paymentMethod, decimal amount)
    {
        // Choose the payment at runtime based on user input
        var payment = _paymentFactory(paymentMethod);
        payment.Charge(amount);
    }
}
```

### 2. You need to choose an implementation at runtime

```csharp
public interface ILogger
{
    void Log(string message);
}

public class ConsoleLogger : ILogger
{
    public void Log(string message)
        => Console.WriteLine($"[Console] {message}");
}

public class FileLogger : ILogger
{
    private readonly string _filePath;

    public FileLogger(string filePath)
    {
        _filePath = filePath;
    }

    public void Log(string message)
        => File.AppendAllText(_filePath, $"[File] {message}\n");
}

// Registered factory delegate
services.AddScoped<ILogger>(sp => 
{
    var env = sp.GetRequiredService<IHostEnvironment>();
    return env.IsProduction()
        ? new FileLogger("/var/logs/app.log")
        : new ConsoleLogger() as ILogger;
});

// Usage: inject ILogger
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

### 3. You need to create multiple instances

```csharp
public interface IPaymentFactory
{
    IPayment CreatePayment(string method);
}

public class PaymentFactory : IPaymentFactory
{
    public IPayment CreatePayment(string method) => method switch
    {
        "creditcard" => new CreditCardPayment(),
        "paypal" => new PayPalPayment(),
        _ => throw new ArgumentException($"Unknown: {method}")
    };
}

// Register the factory
services.AddSingleton<IPaymentFactory, PaymentFactory>();

// Usage: inject the factory, then create instances as needed
public class CheckoutService
{
    private readonly IPaymentFactory _paymentFactory;

    public CheckoutService(IPaymentFactory paymentFactory)
    {
        _paymentFactory = paymentFactory;
    }

    public void ProcessOrder(string paymentMethod, decimal amount)
    {
        var payment = _paymentFactory.CreatePayment(paymentMethod);
        payment.Charge(amount);
    }
}
```

### 4. You need lazy initialization

```csharp
// Inject Func<IExpensiveService>, don't create until needed
public class ReportService
{
    private readonly Func<IExpensiveService> _expensiveServiceFactory;

    public ReportService(Func<IExpensiveService> expensiveServiceFactory)
    {
        _expensiveServiceFactory = expensiveServiceFactory;
    }

    public void GenerateReport(bool needsExpensiveAnalysis)
    {
        if (needsExpensiveAnalysis)
        {
            var service = _expensiveServiceFactory();  // Create only when needed
            service.AnalyzeData();
        }
    }
}

// Register with lazy factory
services.AddTransient<IExpensiveService, ExpensiveService>();
services.AddScoped<ReportService>();
```

## Approaches to implement custom factories with DI

### 1. Register a factory delegate

The simplest: pass a lambda to the DI container.

```csharp
services.AddScoped<IPayment>(sp =>
{
    var config = sp.GetRequiredService<IConfiguration>();
    var method = config["Payment:DefaultMethod"];
    
    return method switch
    {
        "creditcard" => new CreditCardPayment(),
        "paypal" => new PayPalPayment(),
        _ => throw new InvalidOperationException()
    };
});
```

**Pros:** Quick, inline, clear for simple decisions.
**Cons:** Test logic is embedded in Startup.cs.

### 2. Inject Func<T>

The DI container automatically provides `Func<T>` to create instances on demand.

```csharp
public class OrderService
{
    private readonly Func<IPayment> _paymentFactory;

    public OrderService(Func<IPayment> paymentFactory)
    {
        _paymentFactory = paymentFactory;
    }

    public void Pay()
    {
        var payment = _paymentFactory();  // Creates a new instance each time
        payment.Charge(100);
    }
}
```

**Pros:** Built-in; no extra registration needed.
**Cons:** Only works for `Func<T>`; can't pass parameters to `Func<T>`.

### 3. Create your own factory interface

For more control, define a factory interface and register it.

```csharp
public interface IPaymentFactory
{
    IPayment Create(string method);
}

public class PaymentFactory : IPaymentFactory
{
    private readonly IServiceProvider _serviceProvider;

    public PaymentFactory(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }

    public IPayment Create(string method) => method switch
    {
        "creditcard" => new CreditCardPayment(),
        "paypal" => _serviceProvider.GetRequiredService<PayPalPayment>(),
        _ => throw new ArgumentException()
    };
}

// Register
services.AddSingleton<IPaymentFactory, PaymentFactory>();

// Usage
public class CheckoutService
{
    private readonly IPaymentFactory _factory;

    public CheckoutService(IPaymentFactory factory)
    {
        _factory = factory;
    }

    public void Checkout(string paymentMethod)
    {
        var payment = _factory.Create(paymentMethod);
        payment.Charge(100);
    }
}
```

**Pros:** Fully customizable, testable, easy to mock.
**Cons:** More boilerplate than a delegate.

### 4. Inject IEnumerable<T> and pick by property

A clever strategy-plus-factory pattern: register all implementations, inject as a collection, and pick by a property.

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

// A factory that picks from the collection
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
            ?? throw new ArgumentException($"Unknown: {method}");
        payment.Charge(amount);
    }
}

// Register the service
services.AddScoped<PaymentService>();
```

**Pros:** No factory class needed; registry emerges from the registrations.
**Cons:** Relies on a matching property; slightly less explicit than a factory.

### 5. Keyed services (ASP.NET Core 8+)

If you're on .NET 8 or later, keyed services provide a type-safe way to register and retrieve implementations.

```csharp
// Register with keys
services.AddScoped<IPayment>("creditcard", _ => new CreditCardPayment());
services.AddScoped<IPayment>("paypal", _ => new PayPalPayment());

// Inject and use
public class PaymentService
{
    private readonly IServiceProvider _serviceProvider;

    public PaymentService(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }

    public void Pay(string method, decimal amount)
    {
        var payment = _serviceProvider.GetRequiredKeyedService<IPayment>(method);
        payment.Charge(amount);
    }
}
```

**Pros:** Type-safe, clean, no string matching.
**Cons:** Requires .NET 8+; calling `IServiceProvider` directly is a "service locator" pattern and should be minimized.

For official documentation, see [Microsoft.Extensions.DependencyInjection](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection).

## Framework factories you already use

You likely already use factories built into .NET:

### IHttpClientFactory

Creates and manages `HttpClient` instances, reusing sockets and handling lifetimes automatically.

```csharp
// Register
services.AddHttpClient();

// Inject
public class ApiService
{
    private readonly IHttpClientFactory _httpClientFactory;

    public ApiService(IHttpClientFactory httpClientFactory)
    {
        _httpClientFactory = httpClientFactory;
    }

    public async Task Fetch()
    {
        var client = _httpClientFactory.CreateClient();
        var response = await client.GetAsync("https://api.example.com");
    }
}
```

### ILoggerFactory

Creates `ILogger<T>` instances for different types.

```csharp
public class OrderService
{
    private readonly ILogger<OrderService> _logger;

    public OrderService(ILogger<OrderService> logger)
    {
        _logger = logger;
    }

    public void CreateOrder()
    {
        _logger.LogInformation("Order created");
    }
}
```

### IDbContextFactory<T> (EF Core)

Creates new `DbContext` instances when you can't use injection directly (e.g., in background jobs or when you need multiple contexts in the same scope).

```csharp
public class ReportService
{
    private readonly IDbContextFactory<AppDbContext> _contextFactory;

    public ReportService(IDbContextFactory<AppDbContext> contextFactory)
    {
        _contextFactory = contextFactory;
    }

    public async Task GenerateReport()
    {
        // Create a new context manually, outside the injection scope
        await using var context = _contextFactory.CreateDbContext();
        var data = await context.Orders.ToListAsync();
    }
}
```

## Service lifetimes and factories

When a factory creates objects with a different lifetime than expected, be careful:

```csharp
// If you register IPayment as Singleton, the factory should return the same instance
services.AddSingleton<IPayment>(sp => new CreditCardPayment());

// If you register as Transient, each call creates a new instance
services.AddTransient<IPayment>(sp => new CreditCardPayment());
```

**Key point:** The factory's return type is managed by its registration, not by what the factory returns. If a factory returns a cached instance but is registered as Transient, the DI container still considers it a fresh instance per request.

## Flowchart: when to use a factory

```mermaid
flowchart TD
    A["Do I need to create objects?"] -->|DI alone works| B["Register the service, inject it"]
    A -->|Need runtime decision| C["Choose approach"]
    C -->|Simple condition| D["Register factory delegate"]
    C -->|Multiple calls needed| E["Inject Func&lt;T&gt; or factory interface"]
    C -->|Lazy creation| F["Inject Func&lt;T&gt;"]
    C -->|Multiple implementations| G["Inject IEnumerable&lt;T&gt; or use keyed services"]
    B --> H["Done: loose coupling, testable"]
    D --> H
    E --> H
    F --> H
    G --> H
```

## Common mistakes

1. **Calling `new ConcreteClass()` inside services instead of injecting**
   - Defeats DI; makes testing hard.
   - **Solution**: Inject an interface or factory.

2. **Service locator everywhere**
   ```csharp
   // ❌ Anti-pattern: calling IServiceProvider all over
   var payment = serviceProvider.GetRequiredService<IPayment>();
   payment.Charge(100);

   // ✓ Inject what you need
   public class CheckoutService
   {
       private readonly IPaymentFactory _factory;

       public CheckoutService(IPaymentFactory factory)
       {
           _factory = factory;
       }
   }
   ```

3. **A factory that hides too many dependencies**
   ```csharp
   // ❌ The factory becomes a dumping ground
   public class PaymentFactory
   {
       public IPayment Create()
       {
           var logger = LoggerFactory.Instance.GetLogger("Payment");
           var config = ConfigurationProvider.Instance.Load();
           var cache = CacheProvider.Instance.GetCache();
           var payment = new CreditCardPayment(logger, config, cache);
           return payment;
       }
   }

   // ✓ Inject dependencies into the factory
   public class PaymentFactory
   {
       private readonly ILogger<PaymentFactory> _logger;
       private readonly IConfiguration _config;
       private readonly ICache _cache;

       public PaymentFactory(ILogger<PaymentFactory> logger, IConfiguration config, ICache cache)
       {
           _logger = logger;
           _config = config;
           _cache = cache;
       }

       public IPayment Create() => new CreditCardPayment(_logger, _config, _cache);
   }
   ```

## Quick recap

- **DI container is a factory**: It creates and manages object lifetimes.
- **Use plain DI when**: The service type is fixed and doesn't need runtime parameters.
- **Use a custom factory when**: Runtime parameters, runtime decisions, multiple instances, or lazy creation.
- **Factory approaches**: Factory delegate, `Func<T>`, factory interface, `IEnumerable<T>`, keyed services.
- **Framework factories**: `IHttpClientFactory`, `ILoggerFactory`, `IDbContextFactory<T>`.
- **Avoid service locator**: Inject factories, not `IServiceProvider`.

## Learn more

- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Overview of all factory forms.
- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – The simplest factory form.
- [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) – Inheritance-based factory.
- [Abstract Factory Pattern](/content/notes/csharp-abstract-factory-pattern.md) – Factories for families of objects.
- [Dependency Injection](/content/notes/csharp-dependency-injection.md) – Core DI concepts (if available).
- [Factories and Unit Tests](/content/notes/csharp-factory-in-unit-tests.md) – Testing factories in isolation.
- Official docs: [Microsoft.Extensions.DependencyInjection](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection)
