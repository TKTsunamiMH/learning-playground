---
title: Practical Decorator Examples in C#
topic: C#
tags: [csharp, decorator, design-pattern, logging, caching, retry]
date: 2026-12-10
---

# Practical Decorator Examples in C#

Decorators are useful for cross-cutting concerns: behavior that surrounds application operations but is not the operation's core business responsibility. They keep concerns in one place instead of repeating logging, caching, validation, retry, or authorization code.

The examples below use `IProductRepository` and are deliberately small. Link to [Exceptions in C#](/content/notes/csharp-exceptions-basics.md) and [Interfaces in C#](/content/notes/csharp-interfaces-basics.md).

## Shared repository interface

```csharp
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id, CancellationToken cancellationToken = default);
}

public sealed class Product
{
    public int Id { get; init; }
}
```

## Logging decorator

```csharp
public sealed class LoggingRepositoryDecorator : IProductRepository
{
    private readonly IProductRepository _inner;
    private readonly ILogger<LoggingRepositoryDecorator> _logger;

    public LoggingRepositoryDecorator(
        IProductRepository inner,
        ILogger<LoggingRepositoryDecorator> logger)
    {
        _inner = inner;
        _logger = logger;
    }

    public async Task<Product?> GetByIdAsync(
        int id,
        CancellationToken cancellationToken = default)
    {
        var stopwatch = Stopwatch.StartNew();
        _logger.LogInformation("Getting product {ProductId}", id);

        var result = await _inner.GetByIdAsync(id, cancellationToken);

        stopwatch.Stop();
        _logger.LogInformation(
            "Getting product {ProductId} completed in {ElapsedMilliseconds} ms",
            id,
            stopwatch.ElapsedMilliseconds);
        return result;
    }
}
```

## Caching decorator

```csharp
public sealed class CachingRepositoryDecorator : IProductRepository
{
    private readonly IProductRepository _inner;
    private readonly IMemoryCache _cache;

    public CachingRepositoryDecorator(IProductRepository inner, IMemoryCache cache)
    {
        _inner = inner;
        _cache = cache;
    }

    public Task<Product?> GetByIdAsync(
        int id,
        CancellationToken cancellationToken = default)
    {
        var key = $"product:{id}";

        if (_cache.TryGetValue(key, out Product? cached))
            return Task.FromResult(cached);

        return LoadAndCacheAsync(id, key, cancellationToken);
    }

    private async Task<Product?> LoadAndCacheAsync(
        int id,
        string key,
        CancellationToken cancellationToken)
    {
        var product = await _inner.GetByIdAsync(id, cancellationToken);
        if (product is not null)
            _cache.Set(key, product);
        return product;
    }
}
```

## Retry, validation, and authorization

Retry should only cover suitable transient failures. For production retry policies, use a library such as Polly rather than inventing a policy.

```csharp
public sealed class ValidationRepositoryDecorator : IProductRepository
{
    private readonly IProductRepository _inner;

    public ValidationRepositoryDecorator(IProductRepository inner) => _inner = inner;

    public Task<Product?> GetByIdAsync(
        int id,
        CancellationToken cancellationToken = default)
    {
        if (id <= 0)
            throw new ArgumentOutOfRangeException(nameof(id));

        return _inner.GetByIdAsync(id, cancellationToken);
    }
}
```

An authorization decorator can check a permission before delegation and throw `UnauthorizedAccessException` when the condition is not met.

## Game example

```csharp
public interface IWeapon
{
    int Damage();
}

public sealed class Sword : IWeapon
{
    public int Damage() => 10;
}

public sealed class FireDamageDecorator : WeaponDecorator
{
    public FireDamageDecorator(IWeapon inner) : base(inner) { }
    public override int Damage() => Inner.Damage() + 5;
}

public sealed class CriticalHitDecorator : WeaponDecorator
{
    public CriticalHitDecorator(IWeapon inner) : base(inner) { }
    public override int Damage() => Inner.Damage() * 2;
}

public abstract class WeaponDecorator : IWeapon
{
    protected IWeapon Inner { get; }
    protected WeaponDecorator(IWeapon inner) => Inner = inner;
    public virtual int Damage() => Inner.Damage();
}

IWeapon weapon = new CriticalHitDecorator(new FireDamageDecorator(new Sword()));
Console.WriteLine(weapon.Damage());
// Output: 30
```

## Combined repository stack

```mermaid
flowchart LR
    Client --> Caching
    Caching --> Logging
    Logging --> Repository
```

```csharp
IProductRepository repository = new SqlProductRepository();
IProductRepository logging = new LoggingRepositoryDecorator(repository, logger);
IProductRepository caching = new CachingRepositoryDecorator(logging, memoryCache);

await caching.GetByIdAsync(42);
```

The client depends only on `IProductRepository`. This follows [Programming to an Interface](/content/notes/csharp-programming-to-an-interface.md). Cross-cutting concerns should not silently contain business rules.

## Common mistakes

- Adding business policy, such as calculating a domain price, to a logging or caching decorator.
- Decorating hot paths with expensive logging or synchronous work.
- Caching exceptions or mutable objects without a clear lifetime and invalidation policy.

## Quick recap

- Decorators keep cross-cutting behavior separate.
- Logging, caching, retry, validation, and authorization can be stacked.
- The client should see only the shared interface.
- Keep decorator behavior transparent and domain-independent.
