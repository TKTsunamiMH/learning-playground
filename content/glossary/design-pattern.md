---
term: Design pattern
fullName: A reusable, generalized solution to a common problem in software design
category: Software Design
tags: [pattern, design, oop, architecture]
date: 2026-12-01
---

## In short
A design pattern is a named, proven template for solving a recurring design problem. It describes the problem, the solution, the participants, and the trade-offs. Patterns are language-independent and can be adapted to your specific needs.

## What it means for a C# developer
Design patterns are like best practices or recipes. Rather than inventing a solution from scratch every time, you can recognize a common problem and apply a known, tested pattern. This makes code more consistent, maintainable, and easier for others to understand.

**Common types of patterns:**
- **Creational** – How to create objects: Factory, Builder, Singleton
- **Structural** – How to compose objects and classes: [Adapter](/glossary/adapter-pattern), [Decorator](/glossary/decorator-pattern), [Facade](/glossary/facade-pattern), [Proxy](/glossary/proxy-pattern)
- **Behavioral** – How objects interact and distribute responsibility: Observer, Strategy, Command, [Mediator](/glossary/mediator-pattern)

## Example
```csharp
// Problem: need to create complex objects with many optional parameters
// Solution: Builder pattern (a known, named design pattern)

var request = new HttpRequestBuilder()
    .WithUrl("https://api.example.com/users")
    .WithMethod("POST")
    .AddHeader("Authorization", "Bearer token")
    .WithTimeout(30)
    .Build();

// Or, to choose which payment type to create:
var payment = PaymentFactory.Create("paypal");  // Returns IPayment
```

## Why patterns matter
- **Communication**: "Let's use the Builder pattern" communicates a design clearly.
- **Reusability**: Avoid reinventing the wheel; use proven solutions.
- **Maintainability**: Team members recognize familiar patterns in the code.
- **Trade-offs**: Patterns document pros, cons, and when to use them.

## Related terms
- [Builder pattern](/glossary/builder-pattern) (a specific creational pattern)
- [Factory pattern](/glossary/factory-pattern) (another creational pattern)
- [Factory Method](/glossary/factory-method) (a specific factory variant)
- [Adapter pattern](/glossary/adapter-pattern) (a specific structural pattern)
- [Decorator pattern](/glossary/decorator-pattern) (another structural pattern)
- [Facade pattern](/glossary/facade-pattern) (another structural pattern)
- Singleton (a creational pattern for single instances)
- Observer (a behavioral pattern for event handling)
- [Chain of Responsibility](/glossary/chain-of-responsibility) (a behavioral pattern)

## Learn more
- Gang of Four book: *Design Patterns: Elements of Reusable Object-Oriented Software*
- Refactoring.guru: https://refactoring.guru/design-patterns
