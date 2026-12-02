---
term: Abstract Factory
fullName: Creational pattern for creating families of related objects
category: Design Pattern
tags: [csharp, abstract-factory, design-pattern, creational, pattern]
date: 2026-12-02
---

## In short
Abstract Factory is a creational design pattern that creates *families* of related or dependent objects without specifying their concrete classes. It provides an interface for creating multiple related products (e.g., Button, Checkbox, TextBox) that must stay consistent and work together.

## What it means for a C# developer
When you need to swap entire families of implementations based on configuration or platform, use Abstract Factory. Each family is created by one factory instance, ensuring consistency.

**Without Abstract Factory:**
```csharp
// ❌ Easy to mix incompatible widgets
var button = new DarkButton();
var checkbox = new LightCheckbox();  // Oops! Inconsistent themes
```

**With Abstract Factory:**
```csharp
// ✓ All widgets come from one factory, staying consistent
IUiFactory factory = new DarkThemeFactory();
var button = factory.CreateButton();      // Dark button
var checkbox = factory.CreateCheckbox();  // Dark checkbox (consistent!)
```

## Example
```csharp
// Product interfaces
public interface IButton { void Paint(); }
public interface ICheckbox { void Paint(); }

// Concrete products
public class DarkButton : IButton { public void Paint() => Console.WriteLine("Dark button"); }
public class LightButton : IButton { public void Paint() => Console.WriteLine("Light button"); }
public class DarkCheckbox : ICheckbox { public void Paint() => Console.WriteLine("Dark checkbox"); }
public class LightCheckbox : ICheckbox { public void Paint() => Console.WriteLine("Light checkbox"); }

// Abstract factory
public interface IUiFactory
{
    IButton CreateButton();
    ICheckbox CreateCheckbox();
}

// Concrete factories
public class DarkThemeFactory : IUiFactory
{
    public IButton CreateButton() => new DarkButton();
    public ICheckbox CreateCheckbox() => new DarkCheckbox();
}

public class LightThemeFactory : IUiFactory
{
    public IButton CreateButton() => new LightButton();
    public ICheckbox CreateCheckbox() => new LightCheckbox();
}

// Usage: all products from one factory
IUiFactory factory = new DarkThemeFactory();
factory.CreateButton().Paint();     // Output: Dark button
factory.CreateCheckbox().Paint();   // Output: Dark checkbox
```

## Why it's useful
- **Consistency**: Products from one family are guaranteed to match.
- **Easy to swap**: Change the theme or database provider by switching factory instances.
- **Extensible**: Add a new family (e.g., HighContrastTheme) without changing existing code.
- **Loose coupling**: Client code depends on `IUiFactory`, not concrete factories.

## Common use cases
- UI themes (Light, Dark, HighContrast)
- Database providers (SQL Server, PostgreSQL)
- Cross-platform implementations
- Test vs. production configurations

## Related terms
- [Factory pattern](/glossary/factory-pattern) (broader category; Abstract Factory is one variant)
- [Factory Method](/glossary/factory-method) (creates one product; Abstract Factory creates multiple related products)
- [Design pattern](/glossary/design-pattern) (broader category)
- [Dependency Injection (DI)](/glossary/dependency-injection-di) (often replaces Abstract Factory in ASP.NET Core by registering each family in the container)

## Learn more
- [Abstract Factory Pattern](/content/notes/csharp-abstract-factory-pattern.md) – Full explanation with detailed examples
- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Overview of all factory forms
- [Factory vs. Builder and When to Use](/content/notes/csharp-factory-vs-builder-and-when-to-use.md) – Comparison with other patterns
- [Factory Pattern Cheatsheet](/content/cheatsheets/csharp-factory-pattern-cheatsheet.md) – Quick reference
