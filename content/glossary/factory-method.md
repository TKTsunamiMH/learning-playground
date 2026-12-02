---
term: Factory method
fullName: Creational pattern that creates objects through a method instead of a constructor
category: Design Pattern
tags: [csharp, factory, design-pattern, creational]
date: 2026-12-01
---

## In short
A factory method is a static or instance method that creates and returns an object, often with a more descriptive name than a constructor. It encapsulates object creation logic and can return different types or handle complex initialization.

## What it means for a C# developer
Instead of calling `new MyClass(...)`, you call a static method like `MyClass.Create(...)` or `MyClass.CreateStandard()`. Factory methods give meaningful names to different creation scenarios:

```csharp
// Constructor: unclear what parameters mean
var order = new Order("Alice", "alice@example.com", "123 Main St", true);

// Factory methods: self-documenting
var order = Order.CreateStandardOrder("Alice", "alice@example.com", "123 Main St");
var order = Order.CreateExpressOrder("Bob", "bob@example.com", "456 Oak Ave");
```

## Example
```csharp
public class DatabaseConnection
{
    private string _connectionString;
    private DatabaseConnection(string connectionString) => _connectionString = connectionString;

    // Factory methods with descriptive names
    public static DatabaseConnection CreateLocal()
        => new DatabaseConnection("Server=localhost;Database=MyApp;");

    public static DatabaseConnection CreateRemote(string server)
        => new DatabaseConnection($"Server={server};Database=MyApp;");

    public static DatabaseConnection CreateFromConfig(IConfiguration config)
        => new DatabaseConnection(config["ConnectionString"]);
}

// Usage:
var local = DatabaseConnection.CreateLocal();
var remote = DatabaseConnection.CreateRemote("production.example.com");
var fromConfig = DatabaseConnection.CreateFromConfig(config);
```

## Why use factory methods
- **Descriptive names**: `CreateStandard()` is clearer than constructor parameters.
- **Encapsulation**: Hide complex creation logic from callers.
- **Validation**: Validate before creating the object.
- **Polymorphism**: Return different subtypes based on parameters.
- **Testing**: Easier to mock or substitute implementations.

## Factory method vs Builder

| Factory Method | Builder |
|---|---|
| **When**: Predefined configurations | **When**: Flexible, step-by-step construction |
| **How**: Static method with descriptive name | **How**: Fluent chaining with many options |
| **Effort**: Low; just a method | **Effort**: Higher; requires a builder class |
| **Example**: `Order.CreateStandard()` | **Example**: `new OrderBuilder().With(...).Build()` |

## Related terms
- [Builder pattern](/glossary/builder-pattern) (more flexible than factory methods)
- [Design pattern](/glossary/design-pattern) (broader category)
- Singleton (a factory-like pattern for single instances)

## Learn more
- [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) – Classic GoF inheritance-based factory
- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Overview of all factory forms
- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – The simplest and most common form
- [Factory vs. Builder and When to Use](/content/notes/csharp-factory-vs-builder-and-when-to-use.md) – Comparison with other creation patterns
- [Factory Pattern Cheatsheet](/content/cheatsheets/csharp-factory-pattern-cheatsheet.md) – Quick reference
