---
term: Facade pattern
fullName: Structural design pattern for providing a simple interface to a complex subsystem
category: Design Pattern
tags: [csharp, facade, design-pattern, structural, pattern]
date: 2026-12-09
---

## In short
The **Facade pattern** provides a new, simplified interface to a complex subsystem of many classes. A client calls a use case, while the facade coordinates the subsystem and hides the required order.

## What it means for a C# developer
When several classes must work together, expose a small use-case interface rather than requiring every client to know the subsystem.

```csharp
public sealed class ReportFacade
{
    private readonly ReportEngine _engine;
    private readonly DataProcessor _processor;
    private readonly Formatter _formatter;

    public ReportFacade(
        ReportEngine engine,
        DataProcessor processor,
        Formatter formatter)
    {
        _engine = engine;
        _processor = processor;
        _formatter = formatter;
    }

    public void GenerateReport(string template, List<string> rawData)
    {
        var data = _processor.Process(rawData);
        var formatted = _formatter.Format(data);
        _engine.Compile(template, formatted);
    }
}
```

## Why it's useful
- A facade keeps orchestration in one place.
- Subsystem classes remain usable by advanced clients.
- Constructor-injected dependencies make the facade replaceable and testable.
- A thin facade coordinates; reusable business rules belong elsewhere.

## Facade vs Adapter
- **Facade**: Provides a simple interface to a *complex subsystem*.
- **Adapter**: Makes one incompatible interface fit another (usually for one class).

## Common use cases
- Wrapping a complex library with a simple API
- Simplifying interactions with multiple related services
- Providing a clean interface over a messy subsystem
- Orchestrating complex workflows

## Related terms
- [Adapter pattern](/glossary/adapter-pattern) (similar structure, different purpose)
- [Mediator pattern](/glossary/mediator-pattern)
- [Service layer](/glossary/service-layer)
- [Law of Demeter](/glossary/law-of-demeter)
- [God object](/glossary/god-object)
- [Design pattern](/glossary/design-pattern) (broader category)
- [Composition](/glossary/composition)

## Learn more
- [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md) – Facade compared to other patterns
- [Facade Pattern Basics](/content/notes/csharp-facade-pattern-basics.md)
- [Facade Pattern Cheatsheet](/content/cheatsheets/csharp-facade-pattern-cheatsheet.md)
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – More pattern comparisons
