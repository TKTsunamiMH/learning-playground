---
term: Extension method
fullName: A method added to an existing type without modifying its source
category: C# Language
tags: [csharp, extension, static, syntactic-sugar]
date: 2026-11-30
---

## In short
An extension method lets you add a method to an existing type (string, int, List, interface, etc.) without changing its source code or recompiling it. It's purely syntactic sugar: the compiler turns `text.Shorten(5)` into `StringExtensions.Shorten(text, 5)`.

## What it means for a C# developer
Extension methods let you write utility methods that feel like they belong to a type, even if you can't modify the type itself. This is essential for LINQ (where methods like `Where()`, `Select()`, `OrderBy()` are extensions) and for adding small helpers to framework types like `string` or `DateTime` without creating wrapper classes.

**Key rule:** Extension methods are always static methods in a static class, with the first parameter using `this`:

```csharp
public static class StringExtensions
{
    public static string Shorten(this string text, int length)
        => text.Length > length ? text.Substring(0, length) + "..." : text;
}

// Called as an instance method (even though it's static):
var result = "Hello, World!".Shorten(5);  // "Hello..."
```

## Example
```csharp
// Define an extension method on int:
public static class IntExtensions
{
    public static bool IsEven(this int number) => number % 2 == 0;
}

// Use it:
Console.WriteLine(5.IsEven());  // false
Console.WriteLine(4.IsEven());  // true
```

## Related terms
- [Static classes](/glossary/static-class)
- [LINQ](/glossary/linq)
- [Fluent interface](/glossary/fluent-interface)
- [Delegate](/glossary/lambda-expression) (extension methods often use lambda parameters)

