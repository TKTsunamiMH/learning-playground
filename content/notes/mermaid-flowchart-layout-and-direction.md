---
title: Mermaid Flowchart Layout and Direction
topic: Markdown & Mermaid
tags: [mermaid, flowcharts, layout, subgraphs]
date: 2026-12-21
---

# Mermaid Flowchart Layout and Direction

Flowchart layout is automatic. Mermaid chooses ranks and positions from the declared nodes and links, while the direction setting controls the overall reading path. Small, consistently structured diagrams are usually clearer than trying to position every node manually.

Use [Mermaid Flowcharts](/content/notes/mermaid-flowcharts.md) for the basic syntax and shapes.

## Direction

Use `TD` or `TB` for top-to-bottom hierarchies and decisions, `LR` for a pipeline or timeline, and `RL` or `BT` only when a reverse reading path is meaningful. `TD` and `TB` are equivalent in practice.

```text
flowchart LR
    Start([Login]) --> Request[Send request] --> Result{Success?}
```

```mermaid
flowchart LR
    Start([Login]) --> Request[Send request] --> Result{Success?}
    Result -->|Yes| End([Done])
    Result -->|No| Retry[Try again]
```

The same information can read vertically:

```mermaid
flowchart TD
    Start([Login]) --> Request[Send request] --> Result{Success?}
    Result -->|Yes| End([Done])
    Result -->|No| Retry[Try again]
```

## `flowchart` and `graph`

`flowchart` and `graph` select the same practical flowchart renderer. `flowchart` makes the diagram type explicit, so it is the clearer choice in new notes:

```text
flowchart LR
graph LR
```

## Automatic layout

Mermaid:

- orders nodes according to declarations and links;
- creates ranks so related nodes appear on the same level;
- widens a node to fit long labels;
- can add crossings and uneven spacing in dense diagrams.

Declare nodes and links in reading order. Keep labels short, split large diagrams, and use subgraphs for logical groups rather than relying on exact coordinates.

## Subgraphs

A subgraph needs an ID and may have a title:

```text
subgraph App["Application"]
    API[Controller]
    DB[(Database)]
end
```

```mermaid
flowchart LR
    User[User] --> API[Controller]

    subgraph App["Application"]
        API
        Service[Business service]
    end

    API --> Service
    Service --> DB[(Database)]
```

Subgraphs can be nested:

```mermaid
flowchart TD
    subgraph Backend["Backend"]
        subgraph API["API layer"]
            Controller[Controller]
            Middleware[Middleware]
        end
        Database[(Database)]
    end

    Request[HTTP request] --> Middleware --> Controller --> Database
```

Set a subgraph direction with `direction LR`:

```text
subgraph Pipeline["Order pipeline"]
    direction LR
    Validate --> Save --> Notify
end
```

This direction can be ignored when a node inside the subgraph links to a node outside it. If external links affect the layout, move the direction-sensitive group to a smaller diagram or set the overall direction explicitly.

Subgraphs can link to nodes and other subgraphs:

```mermaid
flowchart LR
    Client[Client]
    subgraph API["API"]
        Request[Receive]
        Validate[Validate]
        Request --> Validate
    end
    subgraph Data["Data"]
        Database[(Database)]
    end

    Client --> API
    API --> Data
    Data --> Response[Response]
```

Use subgraphs as [swimlanes](/glossary/swimlane) where responsibility matters. See [UML use cases and activity diagrams](/content/notes/uml-use-case-and-activity-diagrams.md).

## Invisible links and link length

Invisible links (`~~~`) can separate nodes in layout experiments, but behavior depends on the Mermaid renderer and is not a precise positioning tool. Prefer logical links and subgraphs first.

Extra dashes or dots can make a link span more ranks:

```mermaid
flowchart TD
    A[Start] --> B[Step]
    B --> C[Step]
    C --> D[End]
```

The extra arrows below are longer than `-->` and `-.->` in a rank layout:

```mermaid
flowchart TD
    A[Start] ---> B[Step]
    B -.-> C[Longer step]
    C ----> D[End]
```

Test link length because graph layout can change around it.

## Practical recipes

### Vertical decision tree

```mermaid
flowchart TD
    Input[Receive input] --> Valid{Valid?}
    Valid -->|Yes| Process[Process]
    Valid -->|No| Error[Return error]
    Process --> End([End])
    Error --> End
```

### Horizontal pipeline

```mermaid
flowchart LR
    Commit[Commit] --> Build[Build] --> Test[Test] --> Deploy[Deploy]
```

### Layered architecture

```mermaid
flowchart TB
    subgraph UI["Presentation"]
        Browser[Web app]
    end
    subgraph Domain["Application"]
        API[Controller]
        Service[Service]
    end
    subgraph Data["Data"]
        Database[(Database)]
    end
    Browser --> API --> Service --> Database
```

## Common mistakes

- Expecting exact pixel positioning; Mermaid uses automatic layout.
- Using 20 or more nodes in one diagram instead of splitting the process.
- Letting subgraph direction conflict with external links.
- Making one arrow label or node name carry too much information.

## Quick recap

- Prefer `flowchart` in new diagrams.
- Use `TD` for hierarchies, `LR` for pipelines, and `RL`/`BT` only deliberately.
- Declaration order and labels influence automatic layout.
- Subgraphs organize nodes and can act as swimlanes.
- Invisible links are less predictable than subgraphs.
- Split large flows into diagrams of roughly 5 to 12 nodes.
