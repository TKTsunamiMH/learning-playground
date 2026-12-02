---
term: Service locator
fullName: Anti-pattern of using a global registry to retrieve services at runtime
category: Patterns & Anti-patterns
tags: [csharp, anti-pattern, service-locator, ioc, dependency-injection]
date: 2026-12-02
---

## In short
Service locator is a pattern (often considered an anti-pattern) where a global registry or container is used to retrieve services at runtime, rather than injecting them through constructors. Instead of "ask for what you need," it's "look it up when you need it."

## What it means for a C# developer

**Service Locator (avoid):**
```csharp
// ❌ Anti-pattern: calling the container to get services
public class CheckoutService
{
    public void Checkout(decimal amount)
    {
        var payment = ServiceLocator.Instance.GetService<IPayment>();
        payment.Charge(amount);
    }
}
```

**Dependency Injection (prefer):**
```csharp
// ✓ Modern approach: inject what you need
public class CheckoutService
{
    private readonly IPayment _payment;

    public CheckoutService(IPayment payment)
    {
        _payment = payment;
    }

    public void Checkout(decimal amount)
    {
        _payment.Charge(amount);
    }
}
```

## Why it's considered an anti-pattern

1. **Hidden dependencies**: Looking at the class constructor, you can't see what services it uses; they're hidden in the method body.
2. **Hard to test**: To test, you must configure the global service locator; mocking individual dependencies is harder.
3. **Runtime failures**: Errors occur when the service is requested, not at startup.
4. **Unclear contract**: A class's dependencies are not visible at a glance.

## Limited, acceptable uses

Service locator *can* be acceptable in very limited contexts:

- **Factory pattern**: A factory may need to access the DI container to resolve services, but this should be minimized.
  ```csharp
  public class PaymentFactory
  {
      private readonly IServiceProvider _serviceProvider;

      public PaymentFactory(IServiceProvider serviceProvider)
      {
          _serviceProvider = serviceProvider;
      }

      public IPayment Create(string method)
      {
          return method switch
          {
              "paypal" => _serviceProvider.GetRequiredService<PayPalPayment>(),
              _ => throw new ArgumentException()
          };
      }
  }
  ```
  Even here, it's better to inject the specific service directly if possible.

- **Legacy code**: Migrating away from an old service locator framework; use DI where new code is written.

## ASP.NET Core: DI container is not service locator

The ASP.NET Core `IServiceProvider` (DI container) is not service locator when used correctly:

```csharp
// ✓ Proper: DI container provides at startup
services.AddScoped<IPayment, CreditCardPayment>();
services.AddScoped<CheckoutService>();

// In services: inject, don't look up
public class CheckoutService
{
    private readonly IPayment _payment;
    public CheckoutService(IPayment payment) => _payment = payment;
}

// ❌ Anti-pattern: calling IServiceProvider manually
public class CheckoutService
{
    private readonly IServiceProvider _serviceProvider;
    public CheckoutService(IServiceProvider serviceProvider) => _serviceProvider = serviceProvider;

    public void Checkout()
    {
        var payment = _serviceProvider.GetRequiredService<IPayment>();  // Service locator!
    }
}
```

## Calling IServiceProvider as a last resort

If you *must* call `IServiceProvider` (e.g., in a factory), do so explicitly and sparingly:

```csharp
// Acceptable: factory needs flexibility
services.AddScoped<IPaymentFactory>(sp =>
    new PaymentFactory(sp.GetRequiredService<IConfiguration>())
);

// Then use the factory
services.AddScoped<CheckoutService>();
public class CheckoutService
{
    private readonly IPaymentFactory _factory;
    public CheckoutService(IPaymentFactory factory) => _factory = factory;
}
```

## Related terms
- [Dependency Injection (DI)](/glossary/dependency-injection-di) (the preferred approach)
- [IoC](/glossary/ioc) (Inversion of Control; DI is one implementation)
- [Factory pattern](/glossary/factory-pattern) (sometimes needs access to the container, but should be minimized)
- Anti-pattern (a pattern to avoid)

## Learn more
- [Factories and Dependency Injection](/content/notes/csharp-factories-and-dependency-injection.md) – When factories are needed in a DI world
- [Dependency Injection](/content/glossary/dependency-injection-di) – The right way to resolve dependencies
- Official docs: [.NET Dependency Injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection)
