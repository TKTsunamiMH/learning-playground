---
term: Fluent interface
fullName: Method chaining API that reads like natural language
category: Design Pattern
tags: [csharp, fluent, chaining, api, builder]
date: 2026-11-30
---

## In short
A fluent interface (or "fluent API") is a design pattern where methods return `this` or the same type, so you can chain method calls together. It reads like natural language and is especially common in LINQ, builders, and configuration APIs.

## What it means for a C# developer
Instead of writing multiple statements, you can chain calls on the same line. This is what makes LINQ queries and ASP.NET Core configuration so readable:

```csharp
// Fluent: readable and natural
var result = collection
    .Where(x => x > 10)
    .OrderBy(x => x)
    .Select(x => x.ToString())
    .ToList();

// Without fluent style (much more verbose):
var filtered = new List<int>();
foreach (var x in collection)
    if (x > 10)
        filtered.Add(x);
var sorted = filtered.OrderBy(x => x).ToList();
var strings = new List<string>();
foreach (var x in sorted)
    strings.Add(x.ToString());
```

## Example
```csharp
// Builder pattern using fluent interface:
var message = new EmailBuilder()
    .To("user@example.com")
    .Subject("Hello")
    .Body("This is a test.")
    .Send();
```

## Related terms
- [Extension method](/glossary/extension-method) (commonly used in fluent APIs)
- [Builder pattern](/glossary/builder-pattern) (uses method chaining)
- [LINQ](/glossary/linq) (the quintessential fluent API)

