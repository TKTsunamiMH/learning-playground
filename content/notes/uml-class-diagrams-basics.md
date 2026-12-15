---
title: UML Class Diagram Basics
topic: Software Design
tags: [uml, class-diagram, csharp, mermaid]
date: 2026-12-15
---

# UML Class Diagram Basics

A class diagram describes the static structure of a system: classes, their attributes and operations, and relationships between types. It is useful for understanding a domain or design, but it does not show execution order.

## Anatomy of a class box

A class box can contain a name, attributes (fields/properties), and operations (methods):

```text
+ public
- private
# protected
~ internal/package
name: Type
+method(param: Type): ReturnType
```

In C#:

| UML | C# |
|---|---|
| `+` | `public` |
| `-` | `private` |
| `#` | `protected` |
| `~` | `internal` |

Static members are commonly underlined in UML. Abstract classes and methods are shown in italics in traditional UML; Mermaid can use `<<abstract>>` annotation. Interfaces use `<<interface>>`.

## C# to UML to Mermaid

```csharp
public class Player
{
    public string Name { get; init; } = "Unknown";
    private int health = 100;

    public void TakeDamage(int amount)
    {
        health -= amount;
    }
}
```

```mermaid
classDiagram
    class Player {
        +string Name
        -int health
        +TakeDamage(amount: int) void
    }
```

For [access modifiers](/content/notes/csharp-access-modifiers.md), private fields are less often worth drawing than public behavior.

## Abstraction, interfaces, and types

```mermaid
classDiagram
    class IWeapon {
        <<interface>>
        +Attack()* void
    }
    class Enemy {
        <<abstract>>
        +TakeDamage(amount: int)* void
    }
    class Sword
    class Orc

    Enemy <|-- Orc
    IWeapon <|.. Sword
```

In UML, `<<enumeration>>` marks an enum. A C# record or struct can be labeled carefully as `<<record>>` or `<<struct>>` rather than assumed to be a class.

## Multiplicity and navigability

```mermaid
classDiagram
    Team "1" --> "0..*" Player : contains
    Player "1" --> "1..*" Weapon : can use
```

- `1`: exactly one
- `0..1`: zero or one
- `*` or `0..*`: zero or more
- `1..*`: one or more
- An arrow suggests navigability: the source can reach the target.
- A role name appears beside an endpoint, such as `Player` or `Weapon`.

## Generics

Mermaid uses `~` for generic type parameters:

```mermaid
classDiagram
    class Player
    class Inventory~Player~ {
        +Add(item: Player) void
    }
    Inventory~Player~ --> Player : stores
```

## Notes and stereotypes

Use a short UML note for a constraint or assumption:

```mermaid
classDiagram
    class Player {
        +string Name
    }
    note for Player "Health may be added when the game loop is implemented."
```

Stereotypes such as `<<interface>>`, `<<abstract>>`, and `<<enumeration>>` describe a special role for a type.

## Common mistakes

- Mixing UML and C# syntax inside every member.
- Listing every getter, setter, private field, and helper.
- Drawing an arrow in the wrong direction; start from the child for inheritance.

## Quick recap

- Class diagrams show static structure.
- Visibility markers map to C# access modifiers.
- Member signatures use `name: Type` and `method(param: Type): ReturnType`.
- Multiplicity describes how many objects participate.
- Keep class diagrams focused on one design question.
