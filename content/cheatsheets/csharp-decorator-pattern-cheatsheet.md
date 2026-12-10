---
title: Decorator Pattern Cheatsheet
tags: [csharp, decorator, design-pattern, structural, cheatsheet]
date: 2026-12-10
---

# Decorator Pattern Cheatsheet

## Roles

| Role | Responsibility | Example |
|---|---|---|
| Component | Interface the client uses | `ICoffee` |
| ConcreteComponent | Original implementation | `Espresso` |
| Decorator | Implements Component and wraps another Component | `Decorator` |
| ConcreteDecorator | Adds behavior | `MilkDecorator`, `SugarDecorator` |

## Template

```csharp
public interface ICoffee
{
    decimal Cost();
    string Description();
}

public abstract class Decorator : ICoffee
{
    protected ICoffee Inner { get; }
    protected Decorator(ICoffee inner) => Inner = inner;

    public virtual decimal Cost() => Inner.Cost();
    public virtual string Description() => Inner.Description();
}

public sealed class MilkDecorator : Decorator
{
    public MilkDecorator(ICoffee inner) : base(inner) { }
    public override decimal Cost() => Inner.Cost() + 0.50m;
    public override string Description() => $"{Inner.Description()}, milk";
}

ICoffee coffee = new MilkDecorator(new Espresso());
// Expected behavior: espresso description and cost plus milk
```

## How calls flow

An outer decorator can run code before delegation, then delegate inward, then run code after delegation:

```mermaid
sequenceDiagram
    participant Client
    participant Outer
    participant Inner

    Client->>Outer: Call()
    Outer->>Inner: ForwardCall()
    Inner-->>Outer: Result
    Outer-->>Client: ModifiedResult
```

A decorator can change input or output, skip the call, or add a side effect.

## Order matters

```csharp
var coffee = new SugarDecorator(new MilkDecorator(new Espresso()));
var reversed = new MilkDecorator(new SugarDecorator(new Espresso()));
```

Different operations or formatting rules may produce different results depending on the wrapping order. Document and test the intended stack.

## Cross-cutting examples

- Logging: measure duration and record calls.
- Caching: return a stored result before delegation.
- Retry: repeat suitable transient failures.
- Validation: reject invalid input before delegation.
- Authorization: enforce permission before delegation.

See [Practical Decorator Examples](/content/notes/csharp-decorator-practical-examples.md).

## .NET examples

- `BufferedStream`, `GZipStream`, `CryptoStream`: wrap streams.
- `StreamReader`/`StreamWriter`: text processing around streams.
- `DelegatingHandler`: HTTP handlers that wrap the next handler.
- ASP.NET Core middleware: pipeline with a close structural relationship.
- LINQ chains: loosely related sequence composition.

See [Decorators in the .NET Platform](/content/notes/csharp-decorators-in-dotnet.md).

## Manual DI decoration

```csharp
builder.Services.AddScoped<SqlProductRepository>();
builder.Services.AddScoped<IProductRepository>(sp =>
    new CachingRepositoryDecorator(
        sp.GetRequiredService<SqlProductRepository>(),
        sp.GetRequiredService<IMemoryCache>()));
```

The built-in container has no decorator feature; a library such as Scrutor can add one.

## Pattern comparison

| Pattern | Key difference |
|---|---|
| Decorator | Same interface; adds behavior; stackable |
| Adapter | Changes an incompatible interface |
| Proxy | Same interface; controls access |
| Facade | Simple interface over a subsystem |
| Strategy | Replaces or swaps an algorithm |

See [Decorator vs Other Patterns](/content/notes/csharp-decorator-vs-other-patterns.md).

## Do I need a decorator?

- [ ] Is behavior optional or combinable?
- [ ] Should the component keep the same interface?
- [ ] Can the behavior be isolated into one responsibility?
- [ ] Is runtime composition useful?
- [ ] Would a normal method or strategy be simpler?

If most answers favor optional, composable behavior, use a decorator.

## Common mistakes

- Forgetting to delegate: no inner call is made.
- Making the decorator change the interface meaning: fix the contract.
- Depending on the concrete wrapped type: depend on the component interface.
- Creating unreadable chains: name and test the composition.
- Decorating hot paths with expensive work: move expensive behavior elsewhere.
