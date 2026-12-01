---
title: Builder Pattern Cheatsheet
topic: C#
tags: [csharp, builder, cheatsheet, reference, pattern]
date: 2026-12-01
---

# Builder Pattern Cheatsheet

Quick reference for implementing and using the Builder pattern in C#.

## Fluent builder template

```csharp
public class Product
{
    public string Name { get; }
    public string Description { get; }
    public decimal Price { get; }

    // Private constructor: only builder can create
    private Product(ProductBuilder builder)
    {
        Name = builder.Name;
        Description = builder.Description;
        Price = builder.Price;
    }

    public class ProductBuilder
    {
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }

        // Configuration methods return "this" for chaining
        public ProductBuilder WithName(string name)
        {
            Name = name;
            return this;
        }

        public ProductBuilder WithDescription(string description)
        {
            Description = description;
            return this;
        }

        public ProductBuilder WithPrice(decimal price)
        {
            Price = price;
            return this;
        }

        // Build() validates and creates the product
        public Product Build()
        {
            if (string.IsNullOrEmpty(Name))
                throw new InvalidOperationException("Name is required");
            if (Price <= 0)
                throw new InvalidOperationException("Price must be positive");

            return new Product(this);
        }
    }
}

// Usage
var product = new Product.ProductBuilder()
    .WithName("Widget")
    .WithDescription("A useful widget")
    .WithPrice(19.99m)
    .Build();
```

## Pattern roles

| Role | Purpose | Example |
|------|---------|---------|
| **Product** | The complex object being built | `Order` class with many properties |
| **Builder** | Collects configuration; has `Build()` method | `OrderBuilder` with fluent methods |
| **Director** | (Optional) Knows a fixed recipe; calls builder steps | `ReportDirector.BuildStandardReport()` |
| **Client** | Uses the builder to create a product | Code calling `.Build()` |

## Fluent vs classic builder comparison

| Aspect | Fluent Builder | Classic (GoF) + Director |
|--------|---|---|
| **What you write** | One builder class with fluent methods | Abstract `IBuilder` + concrete builders + `Director` |
| **Who controls order** | Caller decides which steps to call | Director decides the step order |
| **Multiple formats** | Possible but awkward | Natural and common |
| **Validation** | In `Build()` | In builder methods or `Build()` |
| **Code volume** | Smaller; one builder | Larger; interface + multiple builders |
| **Use case** | Simple objects, flexible configuration | Complex objects, multiple representations |
| **Example** | `PizzaBuilder` for one format | `TextReportBuilder`, `HtmlReportBuilder` |

## Builder or alternative?

| Need | Use | Why |
|------|-----|-----|
| **2–3 simple parameters** | Constructor | Simple and direct |
| **Many optional parameters** | Named constructor arguments | Readable without extra class |
| **Immutable data, simple setup** | Record or object initializer | Less boilerplate |
| **Predefined configurations** | Factory method | Descriptive method names |
| **5+ parameters, complex setup** | Builder | Fluent, flexible, clear |
| **Multiple output formats** | Builder + Director | Each format gets its own builder |

## Decision flowchart

```mermaid
flowchart TD
    A["Need to create an object?"] -->|Yes| B["How many required<br/>parameters?"]
    B -->|1-3| C{"Validation<br/>simple?"}
    C -->|Yes| D["Use constructor<br/>or record"]
    C -->|No| E["Use Builder"]
    B -->|4-5| F{"How many<br/>optional?"}
    F -->|Few| G["Use named<br/>constructor args"]
    F -->|Many| E
    B -->|6+| E
    A -->|Different formats?| H{"Same<br/>construction<br/>steps?"}
    H -->|Yes| I["Use Builder<br/>+ Director"]
    H -->|No| J["Use separate<br/>classes/factories"]
```

## .NET examples

| Builder | Purpose | Build method |
|---------|---------|---|
| **StringBuilder** | Efficient string building | `ToString()` |
| **WebApplication.CreateBuilder()** | ASP.NET Core app setup | `Build()` |
| **UriBuilder** | Construct URIs | `.Uri` property |
| **DbContextOptionsBuilder** | EF Core configuration | `Build()` |
| **HostBuilder** | Host configuration | `Build()` |
| **ConfigurationBuilder** | App configuration | `Build()` |

## Common mistakes and fixes

| Mistake | Problem | Fix |
|---------|---------|-----|
| **Configuration method returns `void`** | Chaining breaks | Return `this` from each method |
| **Build() skips validation** | Invalid objects leak out | Validate required fields in `Build()` |
| **Product has public setters** | Product mutability undermines builder | Use `private set` or init-only properties |
| **Builder for 2-3 params** | Over-engineering | Use constructor or record instead |
| **Shared mutable list in products** | Multiple builds share state | Clone lists in `Build()`: `new List<T>(items)` |
| **Calling Build() twice** | Second call reuses mutable data | Reset or clone in `Build()` |

## Example: quick fluent builder setup

```csharp
// 1. Define the product
public class Request
{
    public string Url { get; }
    public string Method { get; }
    public Dictionary<string, string> Headers { get; }
    public string Body { get; }

    private Request(RequestBuilder builder)
    {
        Url = builder.Url;
        Method = builder.Method;
        Headers = new Dictionary<string, string>(builder.Headers);
        Body = builder.Body;
    }

    // 2. Nested builder
    public class RequestBuilder
    {
        public string Url { get; set; }
        public string Method { get; set; } = "GET";
        public Dictionary<string, string> Headers { get; set; } = new();
        public string Body { get; set; }

        public RequestBuilder WithUrl(string url) { Url = url; return this; }
        public RequestBuilder WithMethod(string method) { Method = method; return this; }
        public RequestBuilder AddHeader(string key, string value) { Headers[key] = value; return this; }
        public RequestBuilder WithBody(string body) { Body = body; return this; }

        public Request Build()
        {
            if (string.IsNullOrEmpty(Url))
                throw new InvalidOperationException("URL is required");
            return new Request(this);
        }
    }
}

// 3. Usage
var request = new Request.RequestBuilder()
    .WithUrl("https://api.example.com/users")
    .WithMethod("POST")
    .AddHeader("Content-Type", "application/json")
    .WithBody("{\"name\":\"Alice\"}")
    .Build();
```

## Related notes

- [Builder Pattern Basics](/content/notes/csharp-builder-pattern-basics.md) – What the pattern is and why
- [Fluent Builder Implementation](/content/notes/csharp-fluent-builder-implementation.md) – Step-by-step details
- [Classic Builder with Director](/content/notes/csharp-classic-builder-with-director.md) – GoF pattern with multiple builders
- [Builders in .NET](/content/notes/csharp-builders-in-dotnet.md) – Real .NET examples
- [Builder Alternatives](/content/notes/csharp-builder-alternatives-and-when-to-use.md) – When to use other patterns
- [Builder in Unit Tests](/content/notes/csharp-builder-in-unit-tests.md) – Test Data Builder pattern
