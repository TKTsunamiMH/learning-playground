---
term: Singleton
fullName: Singleton service lifetime
category: Backend & .NET
tags: [dependency-injection, lifetime, singleton]
date: 2026-12-08
---

## In short
A singleton DI registration creates one application-lifetime instance and reuses it across scopes and requests.

## What it means for a .NET developer
Use singleton lifetimes for safely shared caches, configuration, and immutable helpers. The instance is shared across threads, so mutable state must be thread-safe or avoided. A singleton must not consume a scoped service.

```csharp
builder.Services.AddSingleton<ICache, MemoryCache>();
```

## Related terms
- [Service lifetime](/glossary/service-lifetime)
- [Scoped service](/glossary/scoped-service)
