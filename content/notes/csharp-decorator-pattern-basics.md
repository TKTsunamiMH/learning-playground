---
title: Decorator Pattern Basics in C#
topic: C#
tags: [csharp, decorator, design-pattern, structural, pattern, composition]
date: 2026-12-10
---

# Decorator Pattern Basics in C#

The **Decorator pattern** is a structural pattern that adds behavior to an object by wrapping it in another object that implements the same interface. It uses composition instead of changing or subclassing the original class.

Coffee is a familiar analogy: espresso is the basic component, while milk and sugar are optional additions. The result is still coffee, but it has added behavior. See [Inheritance vs Composition](/content/notes/csharp-interface-vs-abstract-class.md).

## The problem: inheritance-based combinations

Using inheritance for every combination creates many classes:

```csharp
public class Coffee { }
public class CoffeeWithMilk : Coffee { }
public class CoffeeWithSugar : Coffee { }
public class CoffeeWithMilkAndSugar : Coffee { }
```

This is fixed at compile time and grows rapidly as features are added. Decorators add features around a component at runtime instead.

## The solution: wrap a shared interface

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

public sealed class SugarDecorator : Decorator
{
    public SugarDecorator(ICoffee inner) : base(inner) { }

    public override decimal Cost() => Inner.Cost() + 0.20m;
    public override string Description() => $"{Inner.Description()}, sugar";
}

ICoffee coffee = new SugarDecorator(new MilkDecorator(new Espresso()));
Console.WriteLine($"{coffee.Description()} - ${coffee.Cost():0.00}");
// Output: Espresso, milk, sugar - $2.70
```

## Roles

| Role | Responsibility | Example |
|---|---|---|
| Component | Defines the interface used by the client | `ICoffee` |
| ConcreteComponent | Implements the original behavior | `Espresso` |
| Decorator | Wraps a Component and implements the same interface | `Decorator` |
| ConcreteDecorator | Adds behavior before or after delegation | `MilkDecorator`, `SugarDecorator` |

## Class diagram

```mermaid
classDiagram
    class ICoffee {
        <<interface>>
        +Cost() decimal
        +Description() string
    }
    class Espresso
    class Decorator {
        -Inner: ICoffee
    }
    class MilkDecorator
    class SugarDecorator

    ICoffee <|.. Espresso
    ICoffee <|.. Decorator
    Decorator <|-- MilkDecorator
    Decorator <|-- SugarDecorator
    Decorator --> ICoffee
```

## Common mistakes

- Making decorators inherit from the concrete component instead of implementing the component interface.
- Adding several unrelated responsibilities to one decorator.
- Hiding an interface change: the decorated object should remain substitutable for the original component.

## Quick recap

- A decorator wraps a component and implements the same interface.
- Decorators add behavior through composition, not inheritance.
- Decorators can be combined and arranged at runtime.
- The order of decorators can affect the result.
