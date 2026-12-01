---
title: Classic Builder Pattern with Director in C#
topic: C#
tags: [csharp, builder, director, design-pattern, gof]
date: 2026-12-01
---

# Classic Builder Pattern with Director in C#

The original Gang of Four (GoF) Builder pattern includes a **Director** class that orchestrates a fixed recipe of construction steps. The Director works with an abstract **IBuilder** interface, so different concrete builders can produce different representations of the same product from the same steps. This is powerful when you have multiple output formats or complex, standardized recipes.

## When a Director is useful

A Director shines when:
- **Multiple representations of the same product**: Build the same data as text, HTML, or JSON using different builders.
- **Complex recipes**: A standard sequence of steps that shouldn't change (e.g., "always set title, then sections, then footer").
- **Reusable configuration**: Callers don't need to know *how* to build correctly; they just call a Director method.

A Director is **overkill** for simple cases where:
- Only one builder exists.
- Callers usually configure different subsets of fields.
- The construction sequence is not important.

## The pattern: IBuilder interface and concrete builders

```csharp
// 1. Abstract builder interface: defines the construction steps
public interface IReportBuilder
{
    void SetTitle(string title);
    void AddSection(string sectionTitle, string content);
    void AddFooter(string footerText);
    // Build() is often in the interface but sometimes separate
}

// 2. Concrete builder: produces one representation (plain text)
public class TextReportBuilder : IReportBuilder
{
    private StringBuilder _report = new();

    public void SetTitle(string title)
    {
        _report.AppendLine("=" + new string('=', title.Length));
        _report.AppendLine(title);
        _report.AppendLine("=" + new string('=', title.Length));
        _report.AppendLine();
    }

    public void AddSection(string sectionTitle, string content)
    {
        _report.AppendLine($"--- {sectionTitle} ---");
        _report.AppendLine(content);
        _report.AppendLine();
    }

    public void AddFooter(string footerText)
    {
        _report.AppendLine($"Footer: {footerText}");
    }

    public string Build() => _report.ToString();
}

// 3. Another concrete builder: produces HTML
public class HtmlReportBuilder : IReportBuilder
{
    private StringBuilder _html = new();

    private bool _inBody = false;

    public void SetTitle(string title)
    {
        _html.AppendLine("<!DOCTYPE html>");
        _html.AppendLine("<html><head>");
        _html.AppendLine($"<title>{HtmlEscape(title)}</title>");
        _html.AppendLine("</head><body>");
        _html.AppendLine($"<h1>{HtmlEscape(title)}</h1>");
        _inBody = true;
    }

    public void AddSection(string sectionTitle, string content)
    {
        _html.AppendLine($"<h2>{HtmlEscape(sectionTitle)}</h2>");
        _html.AppendLine($"<p>{HtmlEscape(content)}</p>");
    }

    public void AddFooter(string footerText)
    {
        _html.AppendLine($"<footer>{HtmlEscape(footerText)}</footer>");
    }

    public string Build()
    {
        if (_inBody)
            _html.AppendLine("</body></html>");
        return _html.ToString();
    }

    private string HtmlEscape(string text) => text
        .Replace("&", "&amp;")
        .Replace("<", "&lt;")
        .Replace(">", "&gt;")
        .Replace("\"", "&quot;");
}

// 4. Director: knows the recipe and calls the builder in order
public class ReportDirector
{
    private readonly IReportBuilder _builder;

    public ReportDirector(IReportBuilder builder)
    {
        _builder = builder;
    }

    // Standard recipe: title, then sections, then footer
    public void BuildStandardReport(string title, List<(string SectionTitle, string Content)> sections, string footer)
    {
        _builder.SetTitle(title);

        foreach (var (sectionTitle, content) in sections)
        {
            _builder.AddSection(sectionTitle, content);
        }

        _builder.AddFooter(footer);
    }
}

// Usage:
var sections = new List<(string, string)>
{
    ("Introduction", "This is the intro section."),
    ("Findings", "Here are the key findings."),
    ("Conclusion", "In summary...")
};

// Build as text
var textBuilder = new TextReportBuilder();
var textDirector = new ReportDirector(textBuilder);
textDirector.BuildStandardReport("Q4 Report", sections, "© 2026");
string textReport = textBuilder.Build();
Console.WriteLine(textReport);
/*
Output:
===========
Q4 Report
===========

--- Introduction ---
This is the intro section.

--- Findings ---
Here are the key findings.

--- Conclusion ---
In summary...

Footer: © 2026
*/

// Build as HTML
var htmlBuilder = new HtmlReportBuilder();
var htmlDirector = new ReportDirector(htmlBuilder);
htmlDirector.BuildStandardReport("Q4 Report", sections, "© 2026");
string htmlReport = htmlBuilder.Build();
Console.WriteLine(htmlReport);
/*
Output:
<!DOCTYPE html>
<html><head>
<title>Q4 Report</title>
</head><body>
<h1>Q4 Report</h1>
<h2>Introduction</h2>
<p>This is the intro section.</p>
<h2>Findings</h2>
<p>Here are the key findings.</p>
<h2>Conclusion</h2>
<p>In summary...</p>
<footer>© 2026</footer>
</body></html>
*/
```

## Class diagram: Classic Builder pattern

```mermaid
classDiagram
    class Director {
        -builder: IReportBuilder
        +BuildStandardReport(title, sections, footer)
    }
    
    class IReportBuilder {
        <<interface>>
        +SetTitle(title)*
        +AddSection(title, content)*
        +AddFooter(footer)*
    }
    
    class TextReportBuilder {
        -report: StringBuilder
        +SetTitle(title)
        +AddSection(title, content)
        +AddFooter(footer)
        +Build(): string
    }
    
    class HtmlReportBuilder {
        -html: StringBuilder
        +SetTitle(title)
        +AddSection(title, content)
        +AddFooter(footer)
        +Build(): string
    }
    
    Director --> IReportBuilder: uses
    TextReportBuilder --|> IReportBuilder: implements
    HtmlReportBuilder --|> IReportBuilder: implements
```

## Fluent builder vs classic builder with Director

| Aspect | Fluent Builder | Classic Builder + Director |
|--------|---|---|
| **Structure** | Single builder class with fluent methods | Abstract IBuilder interface + concrete builders + optional Director |
| **Flexibility** | Caller controls step order and selection | Director enforces a standard recipe |
| **Multiple representations** | Harder; builder produces one type | Natural; each concrete builder produces a different representation |
| **Caller complexity** | Caller must know all configuration options | Caller just calls `BuildStandardReport()`; Director handles order |
| **Code amount** | Smaller; one builder class | Larger; interface + multiple builders + director |
| **Use cases** | Simple, single-format objects; flexible configuration | Complex objects with multiple output formats; standardized recipes |

**Example decision:** 
- **Fluent builder**: "I want to create a customized pizza with any toppings in any order."
- **Classic builder**: "I want to generate reports as text, HTML, and PDF following the same standard structure."

## When NOT to use a Director

```csharp
// ❌ Director is unnecessary here (overkill for a single builder)
public interface ICarBuilder { void SetBrand(string brand); }
public class CarBuilder : ICarBuilder { /* ... */ }
public class CarDirector
{
    public void BuildStandardCar(ICarBuilder builder)
    {
        // Just calls SetBrand once? Use a fluent builder instead.
        builder.SetBrand("Toyota");
    }
}

// ✓ Simpler: fluent builder
public class CarBuilder
{
    private string _brand;
    public CarBuilder WithBrand(string brand) { _brand = brand; return this; }
    public Car Build() => new Car(_brand);
}
```

## Factory methods vs Director

A Director can also be replaced by **factory methods** when recipes are simple and fixed:

```csharp
// ✓ Simple factory method (no Director needed)
public class PizzaFactory
{
    public static Pizza CreateMargherita()
    {
        return new PizzaBuilder()
            .WithSize("medium")
            .AddCheese()
            .AddTopping("tomato")
            .AddTopping("basil")
            .Build();
    }

    public static Pizza CreateMeatLover()
    {
        return new PizzaBuilder()
            .WithSize("large")
            .AddCheese()
            .AddTopping("pepperoni")
            .AddTopping("sausage")
            .AddTopping("bacon")
            .Build();
    }
}

// Usage:
var margherita = PizzaFactory.CreateMargherita();
var meatLover = PizzaFactory.CreateMeatLover();
```

**Use a factory when:** Recipes are fixed and simple. **Use a Director when:** Recipes are complex, involve many steps, or you have multiple builders implementing the same interface.

## Common mistakes

- **Director doing validation**: The Director should orchestrate steps; validation belongs in the builders' methods or in the product's constructor. Don't put business logic in the Director.
  ```csharp
  // ❌ Validation in Director is wrong
  public void BuildStandardReport(string title)
  {
      if (string.IsNullOrEmpty(title))  // ← belongs in the builder
          throw new ArgumentException();
      _builder.SetTitle(title);
  }
  
  // ✓ Let the builder validate
  public class TextReportBuilder : IReportBuilder
  {
      public void SetTitle(string title)
      {
          if (string.IsNullOrEmpty(title))
              throw new ArgumentException(nameof(title));
          // ... actual building logic
      }
  }
  ```

- **Too many Builders for one pattern**: If you have 10 builders implementing `IReportBuilder`, consider whether a single fluent builder with format options is simpler.

- **Director not adding value**: If the Director just calls each step once in order with no logic, a factory method is clearer.

## Quick recap

- The classic GoF Builder includes a Director that orchestrates construction steps.
- The Director works with an abstract `IBuilder` interface, allowing multiple concrete builders.
- Each concrete builder produces a different representation (text, HTML, JSON, etc.) from the same steps.
- The Director enforces a standard recipe; callers don't need to know the construction order.
- Use a Director for complex, multi-format products; use fluent builders for flexible, single-format objects.
- Use simple factory methods for small, fixed recipes.
- Keep validation in builders, not in the Director.
