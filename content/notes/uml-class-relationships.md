---
title: UML Class Relationships
topic: Software Design
tags: [uml, class-diagram, relationships, aggregation, composition]
date: 2026-12-15
---

# UML Class Relationships

Relationships describe how types are connected. The important first step is recognizing the C# construct that produces the relationship, then choosing the smallest accurate UML notation.

| Relationship | UML idea | Mermaid syntax | Typical C# |
|---|---|---|---|
| Association | Knows or refers to another type | `A --> B` | Field or property |
| Dependency | Temporarily uses another type | `A ..> B` | Parameter or local variable |
| Aggregation | A shared or independent part | `A o-- B` | Collection of externally owned objects |
| Composition | An owned part that cannot outlive the whole | `A *-- B` | Owned child created or controlled by the whole |
| Inheritance | Is-a specialization | `A <\|-- B` | `class B : A` |
| Realization | Implements a contract | `A <\|.. B` | `class B : IContract` |

## Association

A `Player` keeps a reference to a `Weapon`:

```csharp
public class Player
{
    public Weapon? Weapon { get; set; }
}
```

```mermaid
classDiagram
    Player "1" --> "0..1" Weapon : equipped
```

## Dependency

`OrderService` temporarily uses `ILogger` through a method parameter:

```csharp
public interface ILogger
{
    void Log(string message);
}

public class OrderService
{
    public void CreateOrder(ILogger logger)
    {
        logger.Log("Creating order");
    }
}
```

```mermaid
classDiagram
    OrderService ..> ILogger : passes / uses
```

## Aggregation

A team may contain players, but the players can exist outside the team:

```csharp
public class Team
{
    public List<Player> Players { get; } = new();
}
```

```mermaid
classDiagram
    Team "1" o-- "0..*" Player : aggregation
```

Aggregation and composition are frequently debated. In practice, when lifetime is unclear, a plain association is often more honest than a diamond.

## Composition

A house owns rooms, and an order owns order lines:

```csharp
public class Order
{
    private readonly List<OrderLine> lines = new();

    public IReadOnlyList<OrderLine> Lines => lines;
}
```

```mermaid
classDiagram
    Order "1" *-- "1..*" OrderLine : contains
```

The filled diamond (`*--`) is Mermaid composition. The open diamond (`o--`) is aggregation.

## Inheritance

The arrow points from the child to the parent:

```csharp
public abstract class Enemy
{
    public abstract void Attack();
}

public sealed class Orc : Enemy
{
    public override void Attack() { }
}
```

```mermaid
classDiagram
    Enemy <|-- Orc
```

This is the same arrow used in the [polymorphism notes](/content/notes/csharp-polymorphism-explained.md).

## Realization

An implementation arrow is dashed and points to the interface:

```csharp
public interface IWeapon
{
    void Attack();
}

public sealed class Sword : IWeapon
{
    public void Attack() { }
}
```

```mermaid
classDiagram
    IWeapon <|.. Sword
```

See [interfaces basics](/content/notes/csharp-interfaces-basics.md) for C# syntax.

## Multiplicity

```mermaid
classDiagram
    Customer "1" --> "0..*" Order : places
    Student "0..*" -- "0..*" Course : enrolls
```

Many-to-many relationships are often implemented with a join entity or join table in real applications.

## Domain model using several relationships

```mermaid
classDiagram
    Customer "1" --> "0..*" Order : places
    Order "1" *-- "1..*" OrderLine : contains
    OrderLine "1" --> "1" Product : refers to
    Player "1" o-- "0..*" Weapon : carries
    IWeapon <|.. Sword
```

## Common mistakes

- Using inheritance for a “has-a” relationship.
- Turning every method parameter into a dependency before deciding whether it is temporary.
- Debating aggregation and composition for hours; when lifetime is unclear, use association.

## Quick recap

- Association is an object reference.
- Dependency is a temporary use.
- Aggregation and composition differ mainly by lifetime and ownership.
- Inheritance points child to parent.
- Realization is dashed and connects a class to an interface.
