---
term: God object
fullName: A class that knows or does too much
category: Anti-pattern
tags: [csharp, god-object, responsibility, coupling, antipattern]
date: 2026-12-14
---

## In short
A **god object** is a class that absorbs too many responsibilities or dependencies. It becomes the wrong kind of central point for an application and makes change, testing, and ownership harder.

## What it means for a C# developer
Classes named `OrderManager`, `AppService`, or `GodFacade` can grow into god objects when unrelated workflows, infrastructure, validation, and UI rules all accumulate inside them.

```csharp
public sealed class OrderManager
{
    // Orders, payments, shipping, email, reports, settings,
    // database access, and UI formatting all in one class.
}
```

Split responsibilities along use cases or domain boundaries. Keep a facade focused on coordinating a coherent subsystem; a service layer should expose application use cases rather than every operation in the system.

## Related terms
- [Facade pattern](/glossary/facade-pattern)
- [Service layer](/glossary/service-layer)
- [Law of Demeter](/glossary/law-of-demeter)
