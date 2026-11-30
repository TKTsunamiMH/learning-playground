---
term: Static class
fullName: A class that only contains static members and cannot be instantiated
category: C# Language
tags: [csharp, static, class, utility]
date: 2026-11-30
---

## In short
A static class is declared with the `static` keyword and contains only static members (methods, properties, fields, constants). You cannot create instances of a static class with `new`. Static classes are used for utility methods and helpers.

## What it means for a C# developer
Static classes are the standard container for utility methods, helper functions, and extension methods. Because all members are static, you access them via the class name: `Math.Abs()`, `Console.WriteLine()`, `StringExtensions.Shorten()`. The compiler prevents you from accidentally trying to instantiate a static class, keeping the design intent clear.

## Example
```csharp
public static class MathHelper
{
    public static double Square(double x) => x * x;
    public static double Cube(double x) => x * x * x;
}

// Usage: via class name
var squared = MathHelper.Square(5);  // 25

// ❌ Cannot instantiate
// var helper = new MathHelper();  // Compiler error!
```

## Related terms
- [Static](/notes/csharp-static) (members that belong to a type, not instances)
- [Extension method](/glossary/extension-method) (always defined in a static class)
- [Const vs static readonly](/notes/csharp-static) (compile-time vs runtime constants)

