---
term: Dependency Inversion Principle
fullName: Dependency Inversion Principle (D in SOLID)
category: Architecture
tags: [solid, abstraction, dependency-injection]
date: 2026-12-08
---

## In short
High-level modules should depend on abstractions, not on low-level concrete implementations.

## What it means for a C# developer
Use an interface or another abstraction for a meaningful dependency, then let DI select the implementation. The principle is about direction of dependency: business code should not be coupled to database, email, or framework details.

```csharp
public class OrderService(IOrderRepository repository)
{
}
```

See [DI: what and why](/content/notes/di-what-and-why.md).

## Related terms
- [Dependency Injection (DI)](/glossary/dependency-injection-di)
- [SOLID](/glossary/solid)
- [Interfaces](/glossary/api)
