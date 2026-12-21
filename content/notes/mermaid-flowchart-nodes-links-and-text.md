---
title: Mermaid Flowchart Nodes, Links and Text
topic: Markdown & Mermaid
tags: [mermaid, flowcharts, nodes, links, labels]
date: 2026-12-21
---

# Mermaid Flowchart Nodes, Links and Text

Node shapes communicate meaning, links communicate flow, and labels carry the domain detail. Reuse node IDs and keep special-character rules in mind to produce diagrams that are easy to maintain.

Start with [Mermaid Flowcharts](/content/notes/mermaid-flowcharts.md).

## Node shapes

Mermaid 12.2.0 supports the classic shapes below.

| Shape | Syntax | Common meaning |
|---|---|---|
| Rectangle | `A[Process]` | Process or action |
| Rounded rectangle | `A(Process)` | Step or generic activity |
| Stadium | `A([Start])` | Start or end |
| Subroutine | `A[[Subroutine]]` | Reusable procedure |
| Cylinder/database | `A[(Database)]` | Stored data |
| Circle | `A((Circle))` | Connection or state |
| Double circle | `A(((End)))` | Final state or end |
| Asymmetric | `A>Input]` | Input/output signal |
| Diamond | `A{Decision}` | Branching decision |
| Hexagon | `A{{Prepare}}` | Prepare or wait step |
| Parallelogram | `A[/Input/]` | Input/output |
| Parallelogram, alt | `A[\Input\]` | Input/output |
| Trapezoid | `A[/Manual/]` | Manual input |
| Trapezoid, alt | `A[\Manual\]` | Manual input |

The complete rendered example below shows every shape:

```mermaid
flowchart LR
    A[Process]
    B(Rounded)
    C([Start / End])
    D[[Subroutine]]
    E[(Database)]
    F((Circle))
    G(((Double circle)))
    H>Asymmetric]
    I{Decision}
    J{{Hexagon}}
    K[/Parallelogram/]
    L[\Alt parallelogram\]
    M[/Trapezoid\]
    N[\Alt trapezoid/]
```

Conventions are not enforced by Mermaid. Use one meaning consistently.

Mermaid 12.2.0 also supports expanded node syntax:

```text
A@{ shape: rect, label: "Rectangle" }
B@{ shape: decision, label: "Decision" }
C@{ shape: database, label: "Database" }
```

```mermaid
flowchart LR
    A@{ shape: rect, label: "Rectangle" }
    B@{ shape: decision, label: "Decision" }
    C@{ shape: database, label: "Database" }
    A --> B --> C
```

Named shapes include aliases such as `rect`, `roundedRect`, `stadium`, `subroutine`, `database`, `circle`, `doublecircle`, `hexagon`, `lean-right`, `lean-left`, `trapezoid`, and `inv_trapezoid`. Use the expanded form when a named shape is clearer; prefer a basic shape for compatibility. For the shape catalog, see [Mermaid flowchart docs](https://mermaid.js.org/syntax/flowchart.html).

## IDs, text and reserved cases

Use short IDs and keep user-facing text inside brackets:

```text
flowchart LR
    Login[Login page] --> Auth{Credentials valid?}
```

Reuse an ID instead of declaring it again:

```mermaid
flowchart TD
    Login[Login page] --> Auth{Valid?}
    Auth -->|No| Login
    Auth -->|Yes| End([End])
```

Avoid lowercase `end` as a node ID, for example `end[Finished]`; it can terminate parsing unexpectedly. If the display text is “End”, use an ID such as `Finished`. Avoid ID names beginning with `o` or `x` directly after an edge such as `A -->o` or `A -->x`; this can be parsed as a circle or cross link.

## Text and special characters

Quote labels containing parentheses, brackets, colons, slashes, or `#`:

```mermaid
flowchart LR
    A["Save (draft): status/complete"]
    B["Value #35;35"]
    A --> B
```

Mermaid entity syntax can encode characters. For example, `#quot;` renders as `"`, `#35;` renders as `#`, and `#91;` may encode `[`. Use a quoted label first, then entity codes only if a parser conflict remains.

Use `<br/>` for explicit line breaks:

```mermaid
flowchart TD
    A["Validate request<br/>and permissions"] --> B["Continue"]
```

Mermaid 12.2.0 supports Markdown strings using backticks:

```mermaid
flowchart LR
    A["`**Login** *form*`"] --> B["Submit"]
```

This is useful for emphasis, but keep node text short and avoid adding icons or emoji unless their meaning is obvious.

## Link types

| Link | Syntax | Meaning |
|---|---|---|
| Arrow | `A --> B` | Normal directed flow |
| Open line | `A --- B` | Association without arrow |
| Dotted | `A -.-> B` | Optional or indirect flow |
| Thick | `A ==> B` | Emphasized flow |
| Text, pipe | `A -->\|Yes\| B` | Labeled arrow |
| Text, inline | `A -- Yes --> B` | Labeled arrow |
| Invisible | `A ~~~ B` | Layout-only separation |
| Circle end | `A --o B` | Circle terminator |
| Cross end | `A --x B` | Cross terminator |
| Bidirectional | `A <--> B` | Two-way relation |

```mermaid
flowchart LR
    A[Arrow] --> B[Done]
    C[Open] --- D[Other]
    E[Dotted] -.-> F[Optional]
    G[Thick] ==> H[Critical]
    I[Text] -->|Yes| J[Success]
    K[Inline] -- Retry --> L[Again]
    M[Invisible] ~~~ N[Separate]
    O[Circle] --o P[End]
    Q[Cross] --x R[Blocked]
    S[Left] <--> T[Right]
```

## Chaining and grouping

Chaining creates a sequence:

```mermaid
flowchart LR
    A[Start] --> B[Validate] --> C[Save]
```

`A --> B & C` fans out from A to B and C:

```mermaid
flowchart TD
    A[Submit] --> B[Validate] & C[Create audit]
```

`A & B --> C` joins A and B into C:

```mermaid
flowchart TD
    A[Payment accepted] & B[Stock reserved] --> C[Create order]
```

You can put several links on one line, but break large statements across lines:

```text
A --> B
B --> C
C --> D
```

## Comments and maintenance

Use `%%` for comments:

```text
%% Payment branches are intentional fallbacks.
A --> B
```

Comments do not appear in the rendered diagram. Group related declarations, name IDs consistently, and avoid one-line mega statements.

## Common mistakes

- Using an ID like `end` or an ID beginning with `o` or `x` beside an arrow in an ambiguous way.
- Leaving labels with parentheses or colons unquoted.
- Stacking many node definitions and links into one unreadable line.

## Quick recap

- Use short IDs and meaningful display text.
- Keep shape meanings consistent.
- Quote or escape labels with special characters.
- Use `<br/>` for line breaks and Markdown strings only for short emphasis.
- Link syntax can label arrows, split branches, or join results.
- Comments and line breaks improve maintainability.
