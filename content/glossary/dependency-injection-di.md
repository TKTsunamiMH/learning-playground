---
term: Dependency Injection (DI)
fullName: Dependency Injection
category: Backend & .NET
tags: [patterns, aspnet-core, architecture]
date: 2026-10-29
---

## In short
Dependency Injection (DI) is a technique that provides a class with the objects it needs instead of having the class create them internally.

## What it means for a .NET Full Stack developer
ASP.NET Core has built-in DI, so services are registered in `IServiceCollection` and injected through constructors or handler parameters. Constructor injection is the default for required dependencies. DI improves testability and reduces hidden coupling.

## Example
```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
```

## Related terms
- [DI container](/glossary/di-container)
- [Composition root](/glossary/composition-root)
- [Service lifetime](/glossary/service-lifetime)
- [Factory pattern](/glossary/factory-pattern) (sometimes combined with DI for runtime decisions)
- [Service locator](/glossary/service-locator) (anti-pattern to avoid; use DI instead)
- [IoC](/glossary/ioc)
- [Clean Architecture](/glossary/clean-architecture)

