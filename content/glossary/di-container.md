---
term: DI container
fullName: Dependency Injection Container
category: Backend & .NET
tags: [dependency-injection, serviceprovider, servicecollection]
date: 2026-12-08
---

## In short
A DI container registers service abstractions and implementations, resolves dependency graphs, applies lifetimes, and disposes owned objects.

## What it means for a .NET developer
In ASP.NET Core, `IServiceCollection` is used during registration and `IServiceProvider` resolves services after `builder.Build()`.

```csharp
builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();
```

## Related terms
- [Dependency Injection (DI)](/glossary/dependency-injection-di)
- [Composition root](/glossary/composition-root)
- [Service lifetime](/glossary/service-lifetime)
