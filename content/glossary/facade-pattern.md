---
term: Facade pattern
fullName: Structural design pattern for providing a simple interface to a complex subsystem
category: Design Pattern
tags: [csharp, facade, design-pattern, structural, pattern]
date: 2026-12-09
---

## In short
The Facade pattern provides a single, simplified interface to a complex subsystem of many classes and interactions. Instead of clients dealing with many related classes directly, they use a facade that orchestrates the complex behavior and hides the details.

## What it means for a C# developer
When you have a complex system with many classes that must work together, create a facade that offers a few key operations and handles all the internal complexity.

```csharp
// Complex subsystem: many classes, many methods
public class ReportEngine { public void Compile(string template) { } }
public class DataProcessor { public List<Record> Process(List<string> raw) { } }
public class Formatter { public string Format(List<Record> data) { } }
public class Scheduler { public void Schedule(string report, DateTime time) { } }

// Facade: simple interface to complex subsystem
public class ReportFacade
{
    public void GenerateReport(string template, List<string> rawData)
    {
        var processor = new DataProcessor();
        var data = processor.Process(rawData);

        var formatter = new Formatter();
        var formatted = formatter.Format(data);

        var engine = new ReportEngine();
        engine.Compile(formatted);
    }

    public void ScheduleReport(string reportName, DateTime time)
    {
        var scheduler = new Scheduler();
        scheduler.Schedule(reportName, time);
    }
}

// Client: clean, simple usage
var facade = new ReportFacade();
facade.GenerateReport("template", rawData);
```

## Why it's useful
- **Simplifies complex interfaces**: One method instead of coordinating many.
- **Decouples clients from subsystem**: Changes to internal implementation don't affect clients.
- **Organizes code**: Complex logic is in the facade, not scattered through clients.
- **Encapsulation**: Hides implementation details and interdependencies.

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
- [Design pattern](/glossary/design-pattern) (broader category)
- [Composition](/glossary/composition) (how facades work)

## Learn more
- [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md) – Facade compared to other patterns
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – More pattern comparisons
