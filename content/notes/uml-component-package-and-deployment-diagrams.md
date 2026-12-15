---
title: UML Component, Package, and Deployment Diagrams
topic: Software Design
tags: [uml, component, package, deployment, architecture]
date: 2026-12-15
---

# UML Component, Package, and Deployment Diagrams

Component, package, and deployment diagrams describe different scales of architecture. A component diagram shows reusable building blocks, a package diagram shows grouping and dependencies, and a deployment diagram shows runtime placement.

## Component diagrams

Components expose **provided interfaces** and consume **required interfaces**. Traditional UML shows this with lollipop and socket notation. Mermaid has no native component diagram, so a flowchart is an approximation:

```mermaid
flowchart LR
    UI[Web UI]
    API[ASP.NET Core API]
    DB[(Database)]
    Broker[Message Broker]

    UI -->|HTTP| API
    API -->|SQL| DB
    API -->|Publish| Broker
```

The component boxes are practical, but Mermaid does not render lollipop/socket UML notation natively.

## Package diagram

A package groups related types or projects. A .NET solution might be viewed as:

```mermaid
flowchart BT
    Api[Api]
    Application[Application]
    Domain[Domain]
    Infrastructure[Infrastructure]
    Tests[Tests]

    Api --> Application
    Infrastructure --> Application
    Infrastructure --> Domain
    Application --> Domain
    Tests --> Api
    Tests --> Application
    Tests --> Domain
```

The arrows show dependencies. The dependency rule usually points inward toward `Domain`, as explained in [the .NET project structure note](/content/notes/dotnet-project-structure.md).

## Deployment diagram

A deployment diagram shows nodes, containers, devices, artifacts, and communication paths. Mermaid's flowchart is an approximation:

```mermaid
flowchart TB
    subgraph Client["Client device"]
        Browser[React frontend]
    end

    subgraph Cloud["Cloud"]
        Container[API container]
        Database[(SQL database)]
    end

    Browser -->|HTTPS| Container
    Container -->|SQL connection| Database
```

This communicates runtime placement. For build and publish details, see [dotnet build, run, and publish](/content/notes/dotnet-build-run-and-publish.md).

## C4 model

The C4 model is a popular architecture approach with four levels:

1. **Context:** the system and external people/software.
2. **Containers:** deployable applications and stores.
3. **Components:** major parts inside a container.
4. **Code:** implementation details such as classes.

It is simpler than a universal UML architecture view. It is useful to link C4 context/container/component diagrams to focused UML or Mermaid diagrams. Official reference: https://c4model.com/

## Common mistakes

- Mixing source code detail with cloud deployment in one diagram.
- Using architecture arrows to imply every API call or data relationship.
- Rotating dependency arrows against the real dependency rule.

## Quick recap

- Components show building blocks and provided/required contracts.
- Packages show namespaces or project boundaries.
- Deployment diagrams show runtime nodes and communication paths.
- Mermaid is an approximation for component and deployment notation.
- C4 offers a simpler, consistent alternative for architecture views.
