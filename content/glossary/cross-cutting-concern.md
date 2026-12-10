---
term: Cross-cutting concern
fullName: Behavior that spans multiple parts of an application
category: Software Design
tags: [csharp, cross-cutting, logging, caching, security]
date: 2026-12-10
---

## In short
A cross-cutting concern is behavior needed across many application areas, such as logging, caching, validation, metrics, security, or retry handling.

## What it means for a C# developer
Keep cross-cutting behavior out of every business method by centralizing it in decorators, middleware, interceptors, or framework features. The chosen mechanism should make the behavior easy to compose and test.

```csharp
IProductRepository repository =
    new CachingRepositoryDecorator(
        new LoggingRepositoryDecorator(
            new SqlProductRepository(),
            logger),
        cache);
```

## Example
```csharp
public async Task<Order> PlaceOrderAsync(PlaceOrder request)
{
    return await _orders.CreateAsync(request);
}

// Logging and caching surround the repository through decorators,
// so this domain method does not repeat those concerns.
```

## Related terms
- [Decorator pattern](/glossary/decorator-pattern)
- [Middleware](/glossary/middleware)
- [Open/Closed principle](/glossary/open-closed-principle)
