---
term: Template Method pattern
fullName: Behavioral design pattern that defines the structure of an algorithm in a base class
category: Design Pattern
tags: [csharp, template-method, design-pattern, behavioral, pattern, inheritance]
date: 2026-12-03
---

## In short
The Template Method pattern is a behavioral design pattern where a base class defines the skeleton (steps) of an algorithm, and subclasses override specific steps to vary the behavior. The overall structure remains the same; only the details change.

## What it means for a C# developer
Instead of duplicating an algorithm's structure in multiple places, you define the fixed steps in a base class (using `protected abstract` methods for the varying parts), and each subclass fills in those steps:

```csharp
// Base class defines the structure (template)
public abstract class ReportBuilder
{
    public void Build()
    {
        GatherData();      // Step 1: fixed
        FormatData();      // Step 2: varies by subclass
        WriteToFile();     // Step 3: fixed
    }

    protected abstract void FormatData();  // Subclasses override
}

// Subclass fills in the varying steps
public class CsvReportBuilder : ReportBuilder
{
    protected override void FormatData()
        => Console.WriteLine("Formatting as CSV");
}
```

## Example
```csharp
public abstract class DocumentProcessor
{
    // Template method: defines the algorithm structure
    public void Process()
    {
        LoadFile();
        ParseContent();
        ValidateContent();
        SaveOutput();
    }

    // Fixed steps (can have implementations)
    protected void LoadFile() => Console.WriteLine("Loading file");
    protected void SaveOutput() => Console.WriteLine("Saving output");

    // Abstract methods for subclasses to override
    protected abstract void ParseContent();
    protected abstract void ValidateContent();
}

public class JsonDocumentProcessor : DocumentProcessor
{
    protected override void ParseContent()
        => Console.WriteLine("Parsing JSON");

    protected override void ValidateContent()
        => Console.WriteLine("Validating JSON schema");
}

public class XmlDocumentProcessor : DocumentProcessor
{
    protected override void ParseContent()
        => Console.WriteLine("Parsing XML");

    protected override void ValidateContent()
        => Console.WriteLine("Validating XSD");
}

// Usage: same structure, different implementations
var json = new JsonDocumentProcessor();
json.Process();  // LoadFile → ParseJson → ValidateJson → SaveOutput

var xml = new XmlDocumentProcessor();
xml.Process();   // LoadFile → ParseXml → ValidateXml → SaveOutput
```

## Why it's useful
- **Code reuse**: Fixed steps are defined once; subclasses don't repeat them
- **Clear structure**: The algorithm's flow is visible in one place (the template method)
- **Consistent behavior**: All variants follow the same process
- **Easy to extend**: Add new variants by subclassing and implementing abstract methods

## Template Method vs Strategy
- **Template Method**: "These steps always happen in this order; you change the details" (inheritance)
- **Strategy**: "Replace this algorithm entirely with another" (composition)
- Modern C# prefers **Strategy** (composition over inheritance)

## Common use cases
- Report generation (CSV, HTML, PDF formats)
- Document parsing (JSON, XML, YAML)
- Data import/export workflows

## Related terms
- [Strategy pattern](/glossary/strategy-pattern) (composition-based alternative)
- [Design pattern](/glossary/design-pattern) (broader category)

## Learn more
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – Comparison
