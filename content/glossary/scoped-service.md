---
term: Scoped service
fullName: Scoped Dependency Injection Lifetime
category: Backend & .NET
tags: [dependency-injection, lifetime, scoped]
date: 2026-12-08
---

## In short
A scoped service is reused within one scope and is new in another scope.

## What it means for an ASP.NET Core developer
An HTTP request is a scope, so EF Core `DbContext` instances registered as scoped are reused within that request and disposed at the end of it.

```csharp
builder.Services.AddScoped<IProductRepository, EfProductRepository>();
```

## Related terms
- [Service lifetime](/glossary/service-lifetime)
- [Singleton](/glossary/singleton)
