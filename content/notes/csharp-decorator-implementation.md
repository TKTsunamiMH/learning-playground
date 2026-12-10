---
title: Decorator Implementation in C#
topic: C#
tags: [csharp, decorator, design-pattern, structural, implementation]
date: 2026-12-10
---

# Decorator Implementation in C#

A decorator implementation starts with a small shared interface, then adds an optional base decorator that forwards calls. Concrete decorators override only the behavior they change.

This note builds on [Interfaces in C#](/content/notes/csharp-interfaces-basics.md), [Programming to an Interface](/content/notes/csharp-programming-to-an-interface.md), and [Polymorphism](/content/notes/csharp-polymorphism-explained.md).

## Implementation steps

```csharp
public interface ICoffee
{
    decimal Cost();
    string Description();
}

public sealed class Espresso : ICoffee
{
    public decimal Cost() => 2.00m;
    public string Description() => "Espresso";
}

public sealed class MilkDecorator : Decorator
{
    public MilkDecorator(ICoffee inner) : base(inner) { }

    public override decimal Cost() => Inner.Cost() + 0.50m;
    public override string Description() => $"{Inner.Description()}, milk";
}

public abstract class Decorator : ICoffee
{
    protected ICoffee Inner { get; }

    protected Decorator(ICoffee inner) => Inner = inner;

    public virtual decimal Cost() => Inner.Cost();
    public virtual string Description() => Inner.Description();
}
```

Without an abstract base decorator, each concrete decorator must forward every unchanged member. The base decorator reduces boilerplate and gives every decorator a consistent place to hold the wrapped component.

## How a call travels

A decorator can run code before or after delegation. It may change input or output, skip the call, or perform a side effect such as logging.

```mermaid
sequenceDiagram
    participant Client
    participant Sugar as SugarDecorator
    participant Milk as MilkDecorator
    participant Espresso

    Client->>Sugar: Cost()
    Sugar->>Milk: Cost()
    Milk->>Espresso: Cost()
    Espresso-->>Milk: 2.00
    Milk-->>Sugar: 2.50
    Sugar-->>Client: 2.70
```

## Decorator order matters

```csharp
public interface IAmountCalculator
{
    decimal Apply(decimal amount);
}

public sealed class BaseAmount : IAmountCalculator
{
    public decimal Apply(decimal amount) => amount;
}

public sealed class DiscountDecorator : IAmountCalculator
{
    private readonly IAmountCalculator _inner;
    public DiscountDecorator(IAmountCalculator inner) => _inner = inner;
    public decimal Apply(decimal amount) =>
        decimal.Round(_inner.Apply(amount) * 0.90m, 2);
}

public sealed class TaxDecorator : IAmountCalculator
{
    private readonly IAmountCalculator _inner;
    public TaxDecorator(IAmountCalculator inner) => _inner = inner;
    public decimal Apply(decimal amount) =>
        decimal.Round(_inner.Apply(amount) * 1.20m, 2);
}

IAmountCalculator discountThenTax =
    new TaxDecorator(new DiscountDecorator(new BaseAmount()));
IAmountCalculator taxThenDiscount =
    new DiscountDecorator(new TaxDecorator(new BaseAmount()));

Console.WriteLine(discountThenTax.Apply(101m)); // 109.08
Console.WriteLine(taxThenDiscount.Apply(101m)); // 108.90
```

The example includes an order-sensitive tax rounding step. Compare the whole composition rather than assuming equivalent percentages will always commute. Real rounding, fees, caps, and currency conversion can make decorator order observable.

Decorators can be added or removed at runtime by constructing the wrapper chain again or by composing from configuration.

## Keep implementations safe

- Keep the component interface small to avoid forwarding many members.
- Make each decorator focused on one responsibility.
- Be careful when a decorator stores mutable state or shared instances.
- Consider the wrapped object's lifetime and thread-safety in runtime stacks.

## Common mistakes

- Forgetting to delegate to the wrapped component.
- Changing the interface meaning instead of extending behavior, which can break substitutability.
- Casting to or depending on the concrete wrapped type, which makes stacking brittle.

## Quick recap

- Implement the same interface on concrete components and decorators.
- An abstract base decorator forwards unchanged calls.
- Calls can execute behavior before, after, around, or instead of delegation.
- Order and state are important in decorator chains.
