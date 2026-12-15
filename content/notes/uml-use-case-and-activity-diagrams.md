---
title: UML Use Case and Activity Diagrams
topic: Software Design
tags: [uml, use-case, activity-diagram, requirements]
date: 2026-12-15
---

# UML Use Case and Activity Diagrams

Use case diagrams describe goals actors have with a system. Activity diagrams describe how a process moves through actions, decisions, and parallel paths. Both are useful for requirements and workflows, but neither replaces a detailed class or sequence design.

## Use case diagrams

Traditional UML use cases include:

- Actors: users or external systems.
- Use cases: goals the system supports.
- System boundary: what is inside and outside the system.
- Association: an actor participates in a use case.
- Include: one use case always calls a required sub-behavior.
- Extend: an optional or exceptional behavior extends a use case.
- Generalization: an actor or use case specializes another.

Mermaid has no dedicated use case diagram. The flowchart below is a clear approximation, not real UML use-case notation.

```mermaid
flowchart LR
    Customer([Customer])
    Admin([Admin])
    Payment([Payment Provider])

    subgraph Shop["Online shop system"]
        Browse([Browse products])
        Place([Place order])
        Pay([Make payment])
        Manage([Manage catalog])
    end

    Customer --> Browse
    Customer --> Place
    Place --> Pay
    Payment --> Pay
    Admin --> Manage
```

Use PlantUML or draw.io for native use-case oval and actor notation.

## Use case descriptions

A diagram only names a goal. A text description supplies the behavior:

| Field | Example |
|---|---|
| Name | Place order |
| Primary actor | Customer |
| Preconditions | Customer is signed in and has items in the cart |
| Main flow | Review cart, enter delivery details, pay, receive confirmation |
| Alternative flows | Payment fails; inventory is unavailable |
| Postconditions | Order is recorded and the customer can track it |

Use [user stories](/glossary/user-story) for a lighter, backlog-oriented alternative. A use case is more useful for a complete goal or system boundary discussion.

## Activity diagrams

An activity diagram shows a process:

- Initial node: the starting point.
- Final node: the end.
- Action: a step in the process.
- Decision/merge: choose or reunite paths.
- Fork/join: split or synchronize parallel paths.
- Swimlane: responsibility for a part of the process.

The Mermaid approximation below uses a subgraph for swimlanes:

```mermaid
flowchart TD
    Start([Start]) --> Register[Enter registration details]

    subgraph UserLane["User"]
        Register
        Confirm[Confirm email]
    end

    subgraph SystemLane["System"]
        Validate{Valid details?}
        Create[Create account]
        Reject[Show validation errors]
    end

    Register --> Validate
    Validate -->|Yes| Create
    Validate -->|No| Reject
    Reject --> Register
    Create --> Confirm
    Confirm --> End([End])
```

This is a richer process view than a simple flowchart. Mermaid flowchart syntax is the practical way to render it on this site.

## Worked registration example

```mermaid
flowchart TD
    Start([Start]) --> Submit[Submit registration]
    Submit --> Validate{Details valid?}
    Validate -->|No| Message[Return validation errors]
    Message --> Submit
    Validate -->|Yes| Fork{Fork}
    Fork --> Create[Create account]
    Fork --> Send[Send confirmation email]
    Create --> Join([Join])
    Send --> Join
    Join --> Finish([End])
```

## Common mistakes

- Turning every button click into a use case.
- Putting detailed class interactions into a use-case diagram.
- Using an activity diagram for object structure; use a class or component diagram there.

## Quick recap

- Use cases describe user or external-system goals.
- Use case descriptions define the main and alternative flows.
- Activity diagrams describe process flow.
- Mermaid cannot render native use-case notation; its flowchart view is an approximation.
- Swimlanes show responsibility; decisions show alternatives.
