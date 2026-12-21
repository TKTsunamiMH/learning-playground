---
title: Mermaid Cheatsheet
topic: Markdown & Mermaid
tags: [mermaid, cheatsheet, diagrams, reference]
date: 2026-10-26
---

# Mermaid Cheatsheet

Quick reference for Mermaid diagram syntax and common examples.

## Basic syntax

All Mermaid diagrams start with a diagram type in a code block:

```markdown
\`\`\`mermaid
graph TD
    A[Node]
\`\`\`
```

## Flowcharts

| Syntax | Node shape |
|--------|-----------|
| `[text]` | Rectangle |
| `(text)` | Rounded |
| `{text}` | Diamond |
| `([text])` | Stadium |
| `[[text]]` | Subroutine |
| `[/text/]` | Parallelogram |

Directions: `TD` (top-down), `LR` (left-right), `BT`, `RL`

Example:

```mermaid
graph LR
    A[Start] -->|Yes| B[Process]
    A -->|No| C[Skip]
    B --> D{Done?}
    D -->|Yes| E[End]
    D -->|No| B
```

## Sequence diagrams

```mermaid
sequenceDiagram
    participant A as User
    participant B as Server
    A->>B: Request
    activate B
    B-->>A: Response
    deactivate B
```

| Element | Purpose |
|---------|---------|
| `participant Name` | Define actor |
| `->` | Solid arrow (call) |
| `-->` | Dashed arrow (return) |
| `activate` / `deactivate` | Show processing |
| `Note over X,Y: text` | Add note |

## Class diagrams

```mermaid
classDiagram
    class Animal {
        +name: String
        +makeSound()
    }
    class Dog {
        +breed: String
    }
    Animal <|-- Dog
```

| Symbol | Meaning |
|--------|---------|
| `<\|--` | Inheritance |
| `*--` | Composition |
| `o--` | Aggregation |
| `-->` | Association |
| `+` | Public |
| `-` | Private |
| `#` | Protected |

## State diagrams

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Paused: pause
    Paused --> Active: resume
    Active --> [*]: end
```

## ER diagrams (databases)

```mermaid
erDiagram
    USERS ||--o{ POSTS : creates
    USERS {
        int id PK
        string name
    }
    POSTS {
        int id PK
        int user_id FK
    }
```

| Symbol | Meaning |
|--------|---------|
| `\|\|` | One (required) |
| `o\|` | One (optional) |
| `\|\{` | Many (required) |
| `o{` | Many (optional) |
| `PK` | Primary key |
| `FK` | Foreign key |

## Gantt charts

```mermaid
gantt
    title Timeline
    dateFormat YYYY-MM-DD
    section Phase
    Task1 :t1, 2026-10-01, 7d
    Task2 :t2, after t1, 10d
```

## Pie charts

```mermaid
pie title Distribution
    "A" : 30
    "B" : 25
    "C" : 45
```

## Common connection types

| Syntax | Result |
|--------|--------|
| `A --> B` | Arrow |
| `A --- B` | Line |
| `A -.-> B` | Dotted |
| `A ==> B` | Thick |
| `A --|text\| B` | With label |

## Tips

- Keep node IDs short and use underscores (no spaces)
- Use `subgraph` to group related nodes
- Add `style nodeId fill:#color` to customize appearance
- Test complex diagrams incrementally

## Flowcharts in depth

### Directions

| Direction | Syntax | Best use |
|---|---|---|
| Top to bottom | `flowchart TD` or `TB` | Hierarchies and vertical decisions |
| Bottom to top | `flowchart BT` | Reverse or bottom-up diagrams |
| Left to right | `flowchart LR` | Pipelines, timelines, and request flows |
| Right to left | `flowchart RL` | Deliberate reverse reading |

Use `flowchart` for new diagrams; `graph` is equivalent in practice.

### Complete shape set

| Shape | Syntax | Common meaning |
|---|---|---|
| Rectangle | `A[Process]` | Process or action |
| Rounded | `A(Process)` | Generic step |
| Stadium | `A([Start])` | Start/end |
| Subroutine | `A[[Subroutine]]` | Reusable procedure |
| Cylinder/database | `A[(Database)]` | Stored data |
| Circle | `A((Circle))` | Connection or state |
| Double circle | `A(((End)))` | Final state |
| Asymmetric | `A>Input]` | Input/output |
| Diamond | `A{Decision}` | Decision |
| Hexagon | `A{{Prepare}}` | Prepare/wait |
| Parallelogram | `A[/Input/]` | Input/output |
| Parallelogram, alt | `A[\Input\]` | Input/output |
| Trapezoid | `A[/Manual/]` | Manual input |
| Trapezoid, alt | `A[\Manual\]` | Manual input |

Mermaid 12.2.0 also supports named expanded shapes such as `A@{ shape: database, label: "Database" }`.

### Link types

| Syntax | Meaning |
|---|---|
| `A --> B` | Directed arrow |
| `A --- B` | Open line |
| `A -.-> B` | Dotted link |
| `A ==> B` | Thick link |
| `A -->\|Yes\| B` | Arrow with pipe label |
| `A -- Yes --> B` | Arrow with inline label |
| `A ~~~ B` | Invisible layout link |
| `A --o B` | Circle end |
| `A --x B` | Cross end |
| `A <--> B` | Bidirectional arrow |

Chaining:

```text
A --> B --> C
A --> B & C
A & B --> C
```

### Text and special characters

- Quote labels containing parentheses, brackets, colons, slashes, or `#`: `A["Save (draft): status/complete"]`
- Use `<br/>` for a line break.
- Mermaid 12.2.0 supports Markdown strings: `` A["`**Bold** *italic*`"] ``.
- Use `#quot;` for `"`, `#35;` for `#`, and other entity codes only when needed.
- Avoid lowercase `end` as an ID.
- Avoid an ID beginning with `o` or `x` directly after an edge.

### Subgraphs

```text
subgraph App["Application"]
    direction LR
    API[Controller] --> Data[(Database)]
end

Client --> App
App --> Response
```

- Subgraphs can be nested.
- Set `direction LR` inside a subgraph.
- Outer links or nodes can override or ignore an inner subgraph direction.
- Link subgraphs to nodes or other subgraphs.
- Use subgraphs as swimlanes for responsibility.

### Styling templates

Reusable classes:

```text
classDef start fill:#7c2d12,stroke:#451a03,color:#ffffff
classDef process fill:#b45309,stroke:#7c2d12,color:#111827
classDef decision fill:#d97706,stroke:#92400e,color:#111827
classDef error fill:#991b1b,stroke:#7f1d1d,color:#ffffff

A([Start]):::start --> B[Process]:::process
B --> C{Valid?}:::decision
C -->|No| D[Error]:::error
```

Single-link styling:

```text
linkStyle 2 stroke:#991b1b,stroke-width:3px,stroke-dasharray:5 5
```

Supported properties include `fill`, `stroke`, `stroke-width`, `color`, and `stroke-dasharray`. Link indexes are zero-based and fragile after link reordering.

Theme and spacing:

```text
%%{init: {"theme": "base", "flowchart": {
  "curve": "linear",
  "nodeSpacing": 35,
  "rankSpacing": 45
}}}%%
```

Built-in themes: `default`, `neutral`, `dark`, `forest`, `base`. This site chooses `default` in light mode and `dark` in dark mode.

### Five common errors

| Error | One-line fix |
|---|---|
| `Syntax error in text` | Test the nearest line separately and close every bracket/quote |
| Plain code instead of a diagram | Use a ```mermaid fence and a Mermaid-enabled renderer |
| Reserved or ambiguous ID | Rename `end`, or avoid IDs beginning with `o`/`x` beside arrows |
| Special characters changed or dropped | Quote the label |
| Dark-mode colors unreadable | Use mid-tone fills or rely on the site theme |

### Go deeper

- [Flowchart layout and direction](/content/notes/mermaid-flowchart-layout-and-direction.md)
- [Flowchart nodes, links and text](/content/notes/mermaid-flowchart-nodes-links-and-text.md)
- [Flowchart styling and themes](/content/notes/mermaid-flowchart-styling-and-themes.md)
- [Flowchart patterns for developers](/content/notes/mermaid-flowchart-patterns-for-developers.md)
- [Flowcharts in practice and troubleshooting](/content/notes/mermaid-flowcharts-in-practice-and-troubleshooting.md)

## UML links

For UML notation and relationship semantics, see the [UML Cheatsheet](/content/cheatsheets/uml-cheatsheet.md) and the [UML notes](/content/notes/uml-what-and-why.md).
