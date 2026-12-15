---
title: UML Class Diagrams in Practice
topic: Software Design
tags: [uml, class-diagram, domain-model, design-model]
date: 2026-12-15
---

# UML Class Diagrams in Practice

A useful class diagram is built from requirements, not from every line in the source. Start with candidate nouns and verbs, decide what belongs in the model, then simplify until one design question is clear.

## Drawing from requirements

For a small online shop:

> A customer places orders. Each order contains order lines, and every line refers to a product. A payment belongs to an order.

1. **Find nouns:** Customer, Order, OrderLine, Product, Payment.
2. **Find verbs:** places, contains, refers to, belongs to.
3. **Choose attributes:** Customer name, order date, quantity, product name, amount.
4. **Choose relationships and multiplicity:** A customer can place zero or more orders; an order owns one or more lines.
5. **Simplify:** Remove getters, framework types, and details not needed for this view.

```mermaid
classDiagram
    Customer "1" --> "0..*" Order : places
    Order "1" *-- "1..*" OrderLine : contains
    Order "1" *-- "1" Payment : has
    OrderLine "1" --> "1" Product : refers to

    class Customer {
        +string Name
    }
    class Order {
        +DateTime OrderedAt
        +decimal Total
    }
    class OrderLine {
        +int Quantity
    }
    class Product {
        +string Name
        +decimal Price
    }
    class Payment {
        +decimal Amount
    }
```

## Domain, design, and implementation models

| Level | Focus | Example |
|---|---|---|
| Domain | Business concepts and rules | `Customer`, `Order`, `Payment` |
| Design | Collaborating abstractions | `IOrderRepository`, `OrderService` |
| Implementation | C# classes and framework details | Constructor parameters, ASP.NET types |

Do not mix all three levels in a diagram unless the audience needs that view.

## C# from a diagram

The order and order-line classes might start like this:

```csharp
public sealed class Customer
{
    public string Name { get; init; } = "";
    public List<Order> Orders { get; } = new();
}

public sealed class Order
{
    private readonly List<OrderLine> lines = new();

    public DateTime OrderedAt { get; init; }
    public IReadOnlyList<OrderLine> Lines => lines;
}

public sealed class OrderLine
{
    public required Product Product { get; init; }
    public int Quantity { get; init; }
}

public sealed class Product
{
    public required string Name { get; init; }
    public decimal Price { get; init; }
}
```

Reverse engineering works in the opposite direction: start with fields and methods, group them into the main types, choose relationships, add multiplicity, and omit implementation noise.

## Patterns and layers

Class diagrams are also useful for pattern structure. Existing site examples include [Builder](/content/notes/csharp-builder-pattern-basics.md), [Factory](/content/notes/csharp-factory-pattern-basics.md), [Strategy](/content/notes/csharp-strategy-pattern-basics.md), [Observer](/content/notes/csharp-observer-pattern-basics.md), [Adapter](/content/notes/csharp-adapter-pattern-basics.md), [Decorator](/content/notes/csharp-decorator-pattern-basics.md), and [Facade](/content/notes/csharp-facade-pattern-basics.md).

For application layers, a small view might look like this:

```mermaid
classDiagram
    class Controller
    class OrderService
    class IOrderRepository
    class SqlOrderRepository
    Controller --> OrderService
    OrderService --> IOrderRepository
    IOrderRepository <|.. SqlOrderRepository
```

## Game example

```mermaid
classDiagram
    Player "1" o-- "0..*" Item : inventory
    Player "1" --> "0..1" Weapon : equips
    Enemy "1" --> "1" Weapon : attacks with
    Weapon <|-- Sword
    Weapon <|-- Bow
    Item <|-- Weapon
    class Weapon {
        <<abstract>>
        +Attack()* void
    }
```

## Common mistakes

- Drawing every getter and framework helper.
- Mixing domain and database implementation classes in one view.
- Producing a 30-box wall rather than several diagrams of 5 to 12 boxes.

## Quick recap

- Find nouns for candidates and verbs for behavior.
- Choose one level of detail and one purpose.
- Keep 5 to 12 important boxes in a focused diagram.
- Generate C# code from clear relationships and reverse engineer source selectively.
- Link pattern and layer diagrams to the detailed notes instead of repeating everything.
