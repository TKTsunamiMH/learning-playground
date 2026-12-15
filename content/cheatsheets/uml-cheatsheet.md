---
title: UML Cheatsheet
topic: Software Design
tags: [uml, diagrams, cheatsheet, reference]
date: 2026-12-15
---

# UML Cheatsheet

Quick reference for reading and drawing common UML diagrams. Mermaid can render many UML ideas; use a dedicated UML tool for full UML notation.

## Diagram types

| Family | Diagram | Use it when |
|---|---|---|
| Structure | [Class](/content/notes/uml-class-diagrams-basics.md) | Showing classes, members, and static relationships |
| Structure | Object | Showing a snapshot of object instances |
| Structure | Component | Showing large building blocks and interfaces |
| Structure | Package | Showing namespaces or project boundaries |
| Structure | Deployment | Showing servers, containers, devices, and artifacts |
| Behavior | [Use case](/content/notes/uml-use-case-and-activity-diagrams.md) | Showing system scope and user goals |
| Behavior | [Activity](/content/notes/uml-use-case-and-activity-diagrams.md) | Showing process flow, decisions, and parallel work |
| Behavior | [State machine](/content/notes/uml-state-diagrams.md) | Showing states and transitions in an object's life cycle |
| Behavior | [Sequence](/content/notes/uml-sequence-diagrams.md) | Showing interactions in time order |
| Behavior | Communication, timing, interaction overview | Rare; use another tool or a clearer alternative |

## Class box notation

```text
+ public
- private
# protected
~ internal/package
name: Type
+method(param: Type): ReturnType
<<interface>>, <<abstract>>, <<enumeration>>
```

| C# | UML/C# mapping |
|---|---|
| `public` | `+` |
| `private` | `-` |
| `protected` | `#` |
| `internal` | `~` |

Example:

```mermaid
classDiagram
    class Player {
        <<abstract>>
        +string Name
        -int health
        +TakeDamage(amount: int) void
    }
```

## Six class relationships

| Relationship | UML/meaning | Mermaid syntax | C# clue |
|---|---|---|---|
| Association | Knows/uses | `A --> B` | Field or reference |
| Dependency | Temporary use | `A ..> B` | Method parameter or local variable |
| Aggregation | Open diamond; shared part | `A o-- B` | Collection whose items can outlive owner |
| Composition | Filled diamond; owned part | `A *-- B` | Owner creates and controls lifetime |
| Inheritance | Hollow triangle; is-a | `A <\|-- B` | `class B : A` |
| Realization | Dashed hollow triangle; implements | `A <\|.. B` | `class B : IContract` |

For a full explanation, see [Class Relationships](/content/notes/uml-class-relationships.md).

## Multiplicity

| Notation | Meaning |
|---|---|
| `1` | Exactly one |
| `0..1` | Zero or one |
| `*` | Zero or more |
| `1..*` | One or more |
| `m..n` | From m to n |

```mermaid
classDiagram
    Customer "1" --> "0..*" Order : places
    Student "0..*" -- "0..*" Course : enrolls
```

## Sequence diagrams

```mermaid
sequenceDiagram
    actor User
    participant API
    participant Auth as AuthService
    participant DB
    User->>API: POST /login
    activate API
    API->>Auth: Authenticate
    activate Auth
    Auth->>DB: Find user
    DB-->>Auth: User
    deactivate Auth
    Auth-->>API: Result
    deactivate API
    API-->>User: Response
```

| Element | Mermaid |
|---|---|
| Participant | `participant API` |
| Actor | `actor User` |
| Solid call | `A->>B: message` |
| Dashed return | `B-->>A: result` |
| Activation | `activate B` / `deactivate B` |
| Note | `Note over A,B: text` |
| Alternative | `alt condition` / `else condition` / `end` |
| Optional | `opt condition` / `end` |
| Loop | `loop text` / `end` |
| Parallel | `par text` / `and text` / `end` |

## State and activity diagrams

State example:

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Paid: pay [amount valid]
    Paid --> Shipped: ship
    Shipped --> Delivered: deliver
    Created --> Cancelled: cancel
    Delivered --> [*]
    Cancelled --> [*]
```

Activity example:

```mermaid
flowchart TD
    Start([Start]) --> Check{Valid?}
    Check -->|Yes| Process[Process order]
    Check -->|No| Reject[Reject order]
    Process --> End([End])
    Reject --> End
```

Mermaid approximates UML activity diagrams with flowcharts.

## ER cardinalities

| Mermaid | Cardinality |
|---|---|
| `\|\|` | Exactly one |
| `o\|` | Zero or one |
| `}\|` | One or more |
| `o{` | Zero or more |

Example:

```mermaid
erDiagram
    CUSTOMER ||--o{ "ORDER" : places
    "ORDER" ||--|{ ORDER_LINE : contains
    PRODUCT ||--o{ ORDER_LINE : listed_in
```

## Choose a diagram

| Question | Diagram |
|---|---|
| What are the parts and relationships? | Class or component |
| What happens in what order? | Sequence |
| How does this process flow? | Activity |
| What states can an object have? | State machine |
| What goals can users achieve? | Use case |
| How is the system deployed? | Deployment |
| What does the data look like? | ER |

## Common mistakes and fixes

| Mistake | Fix |
|---|---|
| Listing every private field | Show only members needed for the diagram's purpose |
| Confusing `o--` and `*--` | `o--` aggregation; `*--` composition |
| Pointing inheritance at the child | Draw parent `<\|--` child |
| Using dashed arrows for inheritance | Use solid `<\|--`; dashed is realization |
| Making one diagram explain everything | Split structure, interaction, process, and deployment |
| Never updating diagrams | Keep text diagrams beside code and update them together |
