---
title: Abstract Factory Pattern in C#
topic: C#
tags: [csharp, abstract-factory, design-pattern, creational, families]
date: 2026-12-02
---

# Abstract Factory Pattern in C#

The **Abstract Factory** (a Gang of Four pattern) is a creational design pattern that creates *families* of related or dependent objects without specifying their concrete classes. Instead of a factory that creates one product at a time, an Abstract Factory is an interface that declares methods for creating multiple related products (e.g., a button, a checkbox, a text box) that belong together and must stay consistent. This is useful when you need to swap entire families of implementations based on a configuration or platform.

## The problem: inconsistent families

Imagine a UI framework with light and dark themes. Each theme has related widgets that must match:

```csharp
// ❌ Without Abstract Factory: easy to mix incompatible widgets
public class Application
{
    public void Render()
    {
        // Developer accidentally mixes light theme button with dark theme checkbox
        IButton button = new LightButton();
        ICheckbox checkbox = new DarkCheckbox();  // Oops! Inconsistent

        button.Paint();
        checkbox.Paint();
    }
}

public interface IButton
{
    void Paint();
}

public interface ICheckbox
{
    void Paint();
}

public class LightButton : IButton
{
    public void Paint()
        => Console.WriteLine("Painting light button");
}

public class DarkButton : IButton
{
    public void Paint()
        => Console.WriteLine("Painting dark button");
}

public class LightCheckbox : ICheckbox
{
    public void Paint()
        => Console.WriteLine("Painting light checkbox");
}

public class DarkCheckbox : ICheckbox
{
    public void Paint()
        => Console.WriteLine("Painting dark checkbox");
}

// Usage:
var app = new Application();
app.Render();
// Output:
// Painting light button
// Painting dark checkbox  ← Inconsistent!
```

## The solution: Abstract Factory

An Abstract Factory creates *all* products in a family from a single point, ensuring they match:

```csharp
// Product families
public interface IButton
{
    void Paint();
}

public interface ICheckbox
{
    void Paint();
}

public class LightButton : IButton
{
    public void Paint()
        => Console.WriteLine("Painting light button");
}

public class DarkButton : IButton
{
    public void Paint()
        => Console.WriteLine("Painting dark button");
}

public class LightCheckbox : ICheckbox
{
    public void Paint()
        => Console.WriteLine("Painting light checkbox");
}

public class DarkCheckbox : ICheckbox
{
    public void Paint()
        => Console.WriteLine("Painting dark checkbox");
}

// Abstract factory: declares methods for creating each product
public interface IUiFactory
{
    IButton CreateButton();
    ICheckbox CreateCheckbox();
}

// Concrete factories: each creates a consistent family
public class LightThemeFactory : IUiFactory
{
    public IButton CreateButton()
        => new LightButton();

    public ICheckbox CreateCheckbox()
        => new LightCheckbox();
}

public class DarkThemeFactory : IUiFactory
{
    public IButton CreateButton()
        => new DarkButton();

    public ICheckbox CreateCheckbox()
        => new DarkCheckbox();
}

// Application: works with the factory, not concrete classes
public class Application
{
    private readonly IUiFactory _factory;

    public Application(IUiFactory factory)
    {
        _factory = factory;
    }

    public void Render()
    {
        // All products come from the same factory, so they match
        var button = _factory.CreateButton();
        var checkbox = _factory.CreateCheckbox();

        button.Paint();
        checkbox.Paint();
    }
}

// Usage:
IUiFactory lightFactory = new LightThemeFactory();
var lightApp = new Application(lightFactory);
lightApp.Render();
// Output:
// Painting light button
// Painting light checkbox  ← Consistent!

IUiFactory darkFactory = new DarkThemeFactory();
var darkApp = new Application(darkFactory);
darkApp.Render();
// Output:
// Painting dark button
// Painting dark checkbox  ← Consistent!
```

**Key benefit:** The application never instantiates `LightButton` or `DarkCheckbox` directly. It asks the factory, which guarantees consistency.

## Real-world example: database providers

```csharp
// Product interfaces
public interface IDbConnection
{
    void Open();
}

public interface IDbCommand
{
    void Execute();
}

// Concrete products for SQL Server
public class SqlConnection : IDbConnection
{
    public void Open()
        => Console.WriteLine("Opening SQL Server connection");
}

public class SqlCommand : IDbCommand
{
    public void Execute()
        => Console.WriteLine("Executing SQL Server command");
}

// Concrete products for PostgreSQL
public class PostgresConnection : IDbConnection
{
    public void Open()
        => Console.WriteLine("Opening PostgreSQL connection");
}

public class PostgresCommand : IDbCommand
{
    public void Execute()
        => Console.WriteLine("Executing PostgreSQL command");
}

// Abstract factory
public interface IDbFactory
{
    IDbConnection CreateConnection();
    IDbCommand CreateCommand();
}

// Concrete factories
public class SqlDbFactory : IDbFactory
{
    public IDbConnection CreateConnection()
        => new SqlConnection();

    public IDbCommand CreateCommand()
        => new SqlCommand();
}

public class PostgresDbFactory : IDbFactory
{
    public IDbConnection CreateConnection()
        => new PostgresConnection();

    public IDbCommand CreateCommand()
        => new PostgresCommand();
}

// Usage:
IDbFactory factory = GetFactoryBasedOnConfig("sql");  // or "postgres"
var connection = factory.CreateConnection();
var command = factory.CreateCommand();

connection.Open();    // Output: Opening SQL Server connection
command.Execute();    // Output: Executing SQL Server command
```

This pattern is used in .NET through `DbProviderFactory` for ADO.NET.

## Keeping families consistent

The Abstract Factory prevents mixing incompatible products by centralizing creation. All products for a "family" (a theme, a database type, a region) are created by the same factory instance.

## Diagram: Abstract Factory structure

```mermaid
classDiagram
    class IUiFactory {
        <<interface>>
        +CreateButton() IButton
        +CreateCheckbox() ICheckbox
    }
    class LightThemeFactory {
        +CreateButton() IButton
        +CreateCheckbox() ICheckbox
    }
    class DarkThemeFactory {
        +CreateButton() IButton
        +CreateCheckbox() ICheckbox
    }
    class IButton {
        <<interface>>
        +Paint()
    }
    class ICheckbox {
        <<interface>>
        +Paint()
    }
    class LightButton {
        +Paint()
    }
    class DarkButton {
        +Paint()
    }
    class LightCheckbox {
        +Paint()
    }
    class DarkCheckbox {
        +Paint()
    }

    IUiFactory <|-- LightThemeFactory
    IUiFactory <|-- DarkThemeFactory
    LightThemeFactory --> LightButton
    LightThemeFactory --> LightCheckbox
    DarkThemeFactory --> DarkButton
    DarkThemeFactory --> DarkCheckbox
    IButton <|-- LightButton
    IButton <|-- DarkButton
    ICheckbox <|-- LightCheckbox
    ICheckbox <|-- DarkCheckbox
```

## Difference from Factory Method

| Aspect | Factory Method | Abstract Factory |
|--------|---|---|
| **What it creates** | One product per factory method | Multiple related products per factory |
| **Decision** | Subclass decides which product to create | Factory instance decides which family to create |
| **Hierarchy** | Creator subclasses; uses inheritance | Factory interface; uses composition |
| **When to use** | Extending a base class's behavior | Swapping entire families of implementations |
| **Example** | Logistics (Road/Sea) creates one Transport | UI framework creates Button + Checkbox + TextBox together |

## When Abstract Factory fits

1. **Swapping entire families of implementations**
   - Light/Dark theme, SQL/PostgreSQL, test/production services.

2. **Consistency within families is critical**
   - All dark theme widgets must work together.

3. **Adding new families is common**
   - Add a new theme without changing the application.

## When Abstract Factory is overkill

- **Only one product to create**: Use Simple Factory or Static Factory Methods.
- **Products are rarely swapped**: Just instantiate concrete classes.
- **Few families**: Conditional logic is simpler than the full pattern.
- **Everyday code**: Dependency Injection in ASP.NET Core often makes Abstract Factory unnecessary; register each family in the DI container.

## Common mistakes

1. **Declaring too many methods in the factory**
   ```csharp
   // ❌ The factory becomes a dumping ground for all UI creation
   public interface IUiFactory
   {
       IButton CreateButton();
       ICheckbox CreateCheckbox();
       ITextBox CreateTextBox();
       IDropdown CreateDropdown();
       IRadioButton CreateRadioButton();
       // ... 15 more products
   }

   // ✓ Group related products; consider splitting into smaller factories
   public interface ISimpleUiFactory
   {
       IButton CreateButton();
       ICheckbox CreateCheckbox();
   }

   public interface IComplexUiFactory
   {
       ITextBox CreateTextBox();
       IDropdown CreateDropdown();
   }
   ```

2. **Mixing products from different families**
   - If the application has access to multiple factories, it can still mix them. Inject *one* factory per application or scope.

3. **Overengineering for a single swap**
   - If you're never going to change themes or databases, Abstract Factory is unnecessary complexity.

## Quick recap

- **What it does**: Creates entire families of related objects through a factory interface, ensuring consistency.
- **Main benefit**: Swap entire implementations (theme, database, test/production) in one place.
- **Key rule**: All products in a family come from one factory instance.
- **When to use**: Multiple related types that must stay consistent, or platforms/configurations that change together.
- **Trade-off**: More complex than Simple Factory; use when you have genuine family swapping.

## Learn more

- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Overview of all factory forms.
- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – The simpler factory form.
- [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) – Inheritance-based factory.
- [Factories and Dependency Injection](/content/notes/csharp-factories-and-dependency-injection.md) – How DI often replaces Abstract Factory.
- [Interfaces Basics](/content/notes/csharp-interfaces-basics.md) – The contracts factories implement.
