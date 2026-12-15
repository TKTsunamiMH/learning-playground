---
title: UML ER Diagrams and Data Modeling
topic: Software Design
tags: [uml, er-diagram, data-modeling, ef-core]
date: 2026-12-15
---

# ER Diagrams and Data Modeling

Entity-Relationship (ER) diagrams model database entities, attributes, keys, and cardinalities. ER modeling comes from database design and is not a UML diagram family, but it is commonly used beside UML class diagrams.

## Mermaid ER syntax

```text
||  exactly one
o|  zero or one
|{  one or more
o{  zero or more
PK  primary key
FK  foreign key
```

```mermaid
erDiagram
    CUSTOMER ||--o{ "ORDER" : places
    "ORDER" ||--|{ ORDER_LINE : contains
    PRODUCT ||--o{ ORDER_LINE : listed_in

    CUSTOMER {
        int Id PK
        string Name
    }
    "ORDER" {
        int Id PK
        int CustomerId FK
        datetime OrderedAt
    }
    ORDER_LINE {
        int Id PK
        int OrderId FK
        int ProductId FK
        int Quantity
    }
    PRODUCT {
        int Id PK
        string Name
        decimal Price
    }
```

For many-to-many, add a join table:

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : has
    COURSE ||--o{ ENROLLMENT : has
    STUDENT {
        int Id PK
        string Name
    }
    COURSE {
        int Id PK
        string Title
    }
    ENROLLMENT {
        int StudentId PK,FK
        int CourseId PK,FK
    }
```

## Mapping to C#

An ER entity can be represented by C# classes and EF Core navigation properties:

```csharp
public sealed class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public List<Order> Orders { get; } = new();
}

public sealed class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public Customer Customer { get; set; } = null!;
    public List<OrderLine> Lines { get; } = new();
}

public sealed class OrderLine
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    public Order Order { get; set; } = null!;
    public Product Product { get; set; } = null!;
    public int Quantity { get; set; }
}

public sealed class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
}
```

Keep EF Core configuration separate when it becomes framework-specific. General mapping concepts are covered under [EF Core](/glossary/ef-core).

## Class diagram vs ER diagram

| Class diagram | ER diagram |
|---|---|
| Objects, classes, methods, behavior | Tables, entities, keys, columns |
| Domain and design concepts | Persistent storage structure |
| Uses inheritance and interface relationships | Uses foreign-key relationships |
| Navigability and multiplicity | Cardinality and join tables |

Both views can describe the same concept, but they should not be assumed to be identical.

## Normalization

Normalization reduces duplication and update anomalies by organizing attributes and keys. In practice, start with keys and clear responsibilities, then denormalize only when a measured requirement justifies it.

See [SQL](/glossary/sql) and [primary/foreign keys](/glossary/primary-key-foreign-key).

## Common mistakes

- Treating database tables and domain classes as exact copies.
- Missing a join entity for many-to-many relationships.
- Using behavior or methods in an ER schema where only persisted data belongs.

## Quick recap

- ER diagrams model tables, keys, attributes, and cardinalities.
- Mermaid uses crow's-foot symbols in `erDiagram`.
- Many-to-many relationships need a join table.
- C# and EF Core can model the same relationships, but not every domain detail belongs in storage.
- Class and ER diagrams answer different questions.
