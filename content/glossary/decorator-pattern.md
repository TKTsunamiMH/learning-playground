---
term: Decorator pattern
fullName: Structural design pattern for adding behavior to objects dynamically
category: Design Pattern
tags: [csharp, decorator, design-pattern, structural, pattern, composition]
date: 2026-12-03
---

## In short
The Decorator pattern is a structural design pattern that lets you attach additional behavior to objects dynamically without altering their structure. Instead of subclassing, you wrap the object with decorator classes that add functionality.

Every decorator implements the component interface and delegates to a wrapped component. See [Decorator Pattern Basics](/content/notes/csharp-decorator-pattern-basics.md).

## What it means for a C# developer
Instead of creating subclasses for every combination of features (e.g., `EncryptedLogger`, `EncryptedCachedLogger`), you wrap objects with decorators that add one behavior each. Decorators can be stacked:

```csharp
// Without Decorator: explosion of subclasses
public class Logger : ILogger { }
public class EncryptedLogger : ILogger { }
public class CachedLogger : ILogger { }
public class EncryptedCachedLogger : ILogger { }

// With Decorator: one wrapper for each behavior
var logger = new Logger();
var encrypted = new EncryptionDecorator(logger);
var cached = new CachingDecorator(encrypted);
// Now 'cached' is a logger that caches, encrypts, and logs
```

## Example
```csharp
// Component interface
public interface IDatabase
{
    void Execute(string query);
}

// Concrete component
public class Database : IDatabase
{
    public void Execute(string query)
        => Console.WriteLine($"Executing: {query}");
}

// Decorators add behavior
public class LoggingDecorator : IDatabase
{
    private readonly IDatabase _innerDb;

    public LoggingDecorator(IDatabase innerDb)
        => _innerDb = innerDb;

    public void Execute(string query)
    {
        Console.WriteLine($"[LOG] Starting query: {query}");
        _innerDb.Execute(query);
        Console.WriteLine($"[LOG] Query completed");
    }
}

public class CachingDecorator : IDatabase
{
    private readonly IDatabase _innerDb;
    private readonly Dictionary<string, object> _cache = new();

    public CachingDecorator(IDatabase innerDb)
        => _innerDb = innerDb;

    public void Execute(string query)
    {
        if (_cache.ContainsKey(query))
        {
            Console.WriteLine($"[CACHE] Returning cached result");
            return;
        }

        _innerDb.Execute(query);
        _cache[query] = new object();  // Store result
    }
}

public class EncryptionDecorator : IDatabase
{
    private readonly IDatabase _innerDb;

    public EncryptionDecorator(IDatabase innerDb)
        => _innerDb = innerDb;

    public void Execute(string query)
    {
        string encrypted = Encrypt(query);
        Console.WriteLine($"[ENCRYPT] Running encrypted query");
        _innerDb.Execute(encrypted);
    }

    private string Encrypt(string query)
        => Convert.ToBase64String(System.Text.Encoding.UTF8.GetBytes(query));
}

// Usage: stack decorators to combine behaviors
var db = new Database();
var logged = new LoggingDecorator(db);
var cached = new CachingDecorator(logged);
var encrypted = new EncryptionDecorator(cached);

encrypted.Execute("SELECT * FROM Users");
// Output:
// [ENCRYPT] Running encrypted query
// [CACHE] Returning cached result
// [LOG] Starting query: ...
// [LOG] Query completed
// Executing: U0VMRUN...
```

## Why it's useful
- **Single Responsibility**: Each decorator adds one concern (logging, caching, encryption)
- **Flexible composition**: Combine decorators in any order and quantity
- **No subclass explosion**: Avoids creating `LoggedCachedEncryptedDatabase`
- **Open/Closed Principle**: Add new decorators without modifying existing code
- **Runtime configuration**: Decide which decorators to apply dynamically

## Decorator vs Strategy
- **Decorator**: Wraps to *add* behavior; decorators can stack
- **Strategy**: Replaces the entire algorithm; only one strategy at a time

## Decorator vs Inheritance
- **Inheritance**: Create subclass for each variation; "is-a" relationship
- **Decorator**: Wrap to add behavior; "has-a" relationship; more flexible

## Common use cases in .NET
- `StreamWriter` wrapping `FileStream` with encoding
- Compression decorators wrapping streams
- Logging interceptors in dependency injection
- Security/authentication decorators in middleware

## Related terms
- [Strategy pattern](/glossary/strategy-pattern) (similar structure, different intent)
- [Design pattern](/glossary/design-pattern) (broader category)
- [Composition](/glossary/composition) (Decorator relies on composition)

## Learn more
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – Comparison
