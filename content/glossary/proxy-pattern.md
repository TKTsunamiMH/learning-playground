---
term: Proxy pattern
fullName: Structural design pattern for controlling access to another object
category: Design Pattern
tags: [csharp, proxy, design-pattern, structural, pattern]
date: 2026-12-09
---

## In short
The Proxy pattern provides a substitute or placeholder for another object to control access to it. A proxy keeps the same interface as the subject but adds extra control: lazy loading, caching, security checks, or logging.

## What it means for a C# developer
Instead of calling an expensive or sensitive object directly, use a proxy that controls when, how, or whether the real object is used.

```csharp
// Real subject: expensive or sensitive
public interface IDatabase
{
    void Execute(string query);
}

public class RealDatabase : IDatabase
{
    public void Execute(string query)
    {
        Console.WriteLine($"[DB] Executing: {query}");
    }
}

// Proxy: controls access with lazy loading and caching
public class DatabaseProxy : IDatabase
{
    private RealDatabase _real;

    public void Execute(string query)
    {
        // Lazy loading: create only when needed
        _real = _real ?? new RealDatabase();

        // Authorization: check permissions before executing
        if (!IsAuthorized())
            throw new UnauthorizedAccessException();

        // Logging: track accesses
        Console.WriteLine($"[PROXY] Executing query");

        // Delegate to the real object
        _real.Execute(query);
    }

    private bool IsAuthorized() => true;  // Placeholder
}

// Client: works with IDatabase; doesn't know it's a proxy
var db = new DatabaseProxy();
db.Execute("SELECT * FROM Users");
```

## Common proxy types

### Lazy Proxy
Defers expensive object creation until first use:
```csharp
private ExpensiveService _real;
public void DoWork()
{
    _real = _real ?? new ExpensiveService();  // Create on first call
    _real.DoWork();
}
```

### Cache Proxy
Caches results to avoid repeated expensive work:
```csharp
private Dictionary<string, object> _cache = new();
public object Query(string input)
{
    if (_cache.TryGetValue(input, out var result))
        return result;
    var result = _real.Query(input);
    _cache[input] = result;
    return result;
}
```

### Security Proxy
Checks permissions before allowing access:
```csharp
public void DeleteUser(int id)
{
    if (!CurrentUser.IsAdmin())
        throw new UnauthorizedAccessException();
    _real.DeleteUser(id);
}
```

### Logging Proxy
Logs accesses for auditing:
```csharp
public void Execute(string query)
{
    _logger.LogInformation($"Executing: {query}");
    _real.Execute(query);
    _logger.LogInformation("Execution complete");
}
```

## Why it's useful
- **Deferred initialization**: Expensive objects are created only when needed.
- **Performance**: Caching avoids repeated expensive computations.
- **Security**: Check permissions before allowing access.
- **Auditing**: Log all accesses to sensitive operations.
- **Same interface**: Client code doesn't change; proxy is transparent.

## Proxy vs Adapter
- **Proxy**: Keeps the same interface; controls *how* the subject is accessed.
- **Adapter**: Changes the interface; makes incompatible interfaces work together.

## Common use cases
- Lazy loading of large objects (databases, file systems, remote services)
- Caching expensive computations
- Security checks before accessing sensitive objects
- Logging/auditing access to objects
- Remote proxies (calling objects in another process or machine)

## Related terms
- [Adapter pattern](/glossary/adapter-pattern) (similar structure, different purpose)
- [Decorator pattern](/glossary/decorator-pattern) (adds behavior; Proxy controls access)
- [Design pattern](/glossary/design-pattern) (broader category)
- [Lazy initialization](/glossary/lazy-initialization) (Proxy often uses lazy loading)

## Learn more
- [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md) – Proxy compared to other patterns
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – More pattern comparisons
- [Decorator vs Other Patterns](/content/notes/csharp-decorator-vs-other-patterns.md) – Decorator and Proxy compared
