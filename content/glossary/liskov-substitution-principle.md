---
term: Liskov Substitution Principle
fullName: Objects of a derived type must remain substitutable for their base type
category: SOLID Principle
tags: [csharp, solid, lsp, inheritance, substitutability]
date: 2026-12-10
---

## In short
The Liskov Substitution Principle (LSP) says code written for an interface or base type must continue to work correctly with any conforming implementation.

## What it means for a C# developer
An implementation must keep the interface's promised behavior, inputs, outputs, and exceptions. A decorator must remain a valid `ICoffee`, `IProductRepository`, or other component instead of surprising clients.

```csharp
ICoffee coffee = new MilkDecorator(new Espresso());

decimal cost = coffee.Cost();
string description = coffee.Description();
```

Both the original component and the decorated component support the same operations. A decorator that throws for otherwise valid calls or changes the meaning of `Cost` breaks substitutability.

## Related terms
- [Decorator pattern](/glossary/decorator-pattern)
- [Open/Closed principle](/glossary/open-closed-principle)
