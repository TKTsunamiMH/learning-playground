---
title: Testing Decorators in C#
topic: C#
tags: [csharp, decorator, design-pattern, xunit, testing]
date: 2026-12-10
---

# Testing Decorators in C#

Decorators are easy to test because each wrapper can be tested independently with a fake inner object. This isolates the behavior the decorator adds and the expected delegation.

Use the Arrange-Act-Assert style in [xUnit Testing Basics](/content/notes/csharp-xunit-facts-theories-and-organization.md) and [Test Doubles and Mocking](/content/notes/csharp-test-doubles-and-mocking.md).

## Caching decorator test

```csharp
public sealed class FakeProductRepository : IProductRepository
{
    public int CallCount { get; private set; }

    public Task<Product?> GetByIdAsync(
        int id,
        CancellationToken cancellationToken = default)
    {
        CallCount++;
        return Task.FromResult<Product?>(
            new Product { Id = id });
    }
}

public sealed class CachingRepositoryDecoratorTests
{
    [Fact]
    public async Task RepeatedRequestUsesCacheAfterFirstCall()
    {
        // Arrange
        var inner = new FakeProductRepository();
        using var cache = new MemoryCache(new MemoryCacheOptions());
        IProductRepository repository =
            new CachingRepositoryDecorator(inner, cache);

        // Act
        var first = await repository.GetByIdAsync(42);
        var second = await repository.GetByIdAsync(42);

        // Assert
        Assert.NotNull(first);
        Assert.Same(first, second);
        Assert.Equal(1, inner.CallCount);
    }
}
```

## Logging decorator test

```csharp
public sealed class ListLogger<T> : ILogger<T>
{
    public List<string> Messages { get; } = new();

    public IDisposable? BeginScope<TState>(TState state)
        where TState : notnull => null;

    public bool IsEnabled(LogLevel logLevel) => true;

    public void Log<TState>(
        LogLevel logLevel,
        EventId eventId,
        TState state,
        Exception? exception,
        Func<TState, Exception?, string> formatter)
        => Messages.Add(formatter(state, exception));
}

[Fact]
public async Task LoggingDecoratorDelegatesAndWritesLogMessages()
{
    // Arrange
    var inner = new FakeProductRepository();
    var logger = new ListLogger<LoggingRepositoryDecorator>();
    IProductRepository repository =
        new LoggingRepositoryDecorator(inner, logger);

    // Act
    await repository.GetByIdAsync(7);

    // Assert
    Assert.Equal(1, inner.CallCount);
    Assert.Contains(logger.Messages, message =>
        message.Contains("Getting product 7"));
}
```

## Testing decorator order

Build and test the full composition instead of assuming an implementation detail.

```csharp
[Fact]
public async Task DecoratorStackCachesAndDelegatesOnce()
{
    var inner = new FakeProductRepository();
    using var cache = new MemoryCache(new MemoryCacheOptions());
    var logger = new ListLogger<LoggingRepositoryDecorator>();

    IProductRepository stack =
        new CachingRepositoryDecorator(
            new LoggingRepositoryDecorator(inner, logger),
            cache);

    await stack.GetByIdAsync(42);
    await stack.GetByIdAsync(42);

    Assert.Equal(1, inner.CallCount);
    Assert.Single(logger.Messages,
        message => message.Contains("Getting product 42"));
}
```

The second request may be cached, so only the first reaches the logging decorator in this composition.

## Testing with DI

Register the concrete repository and add decorators through a factory or decoration library. Test the resolved `IProductRepository` and verify the same behavior as the direct composition. See [DI and Unit Testing](/content/notes/di-and-unit-testing.md).

## Common mistakes

- Testing only the full stack and never isolating an individual decorator.
- Forgetting to assert that the decorator delegated to the inner component.
- Writing cache tests that depend on wall-clock expiration unless timing is deliberately controlled.

## Quick recap

- Test each decorator independently with a fake inner object.
- Verify both added behavior and delegation.
- Test order and the complete composition separately.
- For DI, test both registration and resolved behavior.
