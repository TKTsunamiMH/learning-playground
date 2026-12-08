---
term: Composition root
fullName: Application composition root
category: Architecture
tags: [dependency-injection, startup, composition]
date: 2026-12-08
---

## In short
The composition root is the application startup area that knows concrete implementations and connects them to abstractions.

## What it means for a .NET developer
In ASP.NET Core, `Program.cs` and organized startup extension methods form the composition root. Application classes should receive dependencies instead of knowing how to construct them.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IOrderRepository, SqlRepository>();
builder.Services.AddScoped<OrderService>();
```

## Related terms
- [DI container](/glossary/di-container)
- [Dependency Injection (DI)](/glossary/dependency-injection-di)
