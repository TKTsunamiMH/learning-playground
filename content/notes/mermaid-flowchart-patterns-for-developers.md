---
title: Mermaid Flowchart Patterns for Developers
topic: Markdown & Mermaid
tags: [mermaid, flowcharts, algorithms, workflows, patterns]
date: 2026-12-21
---

# Mermaid Flowchart Patterns for Developers

Flowcharts are useful for algorithms, decisions, request paths, releases, and game loops. Keep one level of detail per diagram and start or end the process explicitly.

Use [Mermaid Flowcharts](/content/notes/mermaid-flowcharts.md) for syntax and [Layout and direction](/content/notes/mermaid-flowchart-layout-and-direction.md) for readability.

## Algorithms

### Linear search

```mermaid
flowchart TD
    Start([Start]) --> Index[Index = 0]
    Index --> Check{Index in range?}
    Check -->|No| Missing[Not found]
    Check -->|Yes| Compare{Item matches?}
    Compare -->|Yes| Found[Return index]
    Compare -->|No| Next[Index = index + 1]
    Next --> Check
    Missing --> End([End])
    Found --> End
```

### Loop with counter

```mermaid
flowchart TD
    Start([Start]) --> Init[Set counter to 0]
    Init --> Check{Counter < limit?}
    Check -->|Yes| Work[Process item]
    Work --> Inc[Increment counter]
    Inc --> Check
    Check -->|No| End([End])
```

This pattern is closely related to [C# loops](/content/notes/csharp-loops-overview.md).

### Validating user input

```mermaid
flowchart TD
    Start([Prompt]) --> Read[Read input]
    Read --> Validate{Valid input?}
    Validate -->|No| Message[Show validation error]
    Message --> Read
    Validate -->|Yes| Save[Continue with value]
    Save --> End([End])
```

## Decision trees

### Which loop

```mermaid
flowchart TD
    Start([Choose a loop]) --> Known{Number of iterations known?}
    Known -->|Yes| Index{Need an index?}
    Known -->|No| Condition{Run at least once?}
    Index -->|Yes| For[Use for]
    Index -->|No| Foreach[Use foreach]
    Condition -->|Yes| DoWhile[Use do-while]
    Condition -->|No| While[Use while]
```

### Which collection

```mermaid
flowchart TD
    Start([Choose a collection]) --> Lookup{Need key lookup?}
    Lookup -->|Yes| Dict[Dictionary]
    Lookup -->|No| Order{Need stable order?}
    Order -->|Yes| List[List]
    Order -->|No| Unique{Items must be unique?}
    Unique -->|Yes| Set[HashSet]
    Unique -->|No| Array[Array or List]
```

## Request and processing flows

### HTTP request through middleware

```mermaid
flowchart LR
    Client[Client] --> Middleware[Middleware]
    Middleware --> Controller[Controller]
    Controller --> Service[Application service]
    Service --> Database[(Database)]
    Database --> Service
    Service --> Controller
    Controller --> Response[HTTP response]
    Response --> Client
```

This complements [ASP.NET Core](/content/glossary/aspnet-core) and [dependency injection](/content/glossary/dependency-injection).

### Login

```mermaid
flowchart TD
    Start([Login]) --> Submit[Submit credentials]
    Submit --> Validate{Valid?}
    Validate -->|Yes| Create[Create session]
    Create --> Success([Go to dashboard])
    Validate -->|No| Error[Show error]
    Error --> Submit
```

### Retry with backoff

```mermaid
flowchart TD
    Start([Try request]) --> Attempt[Send request]
    Attempt --> Result{Succeeded?}
    Result -->|Yes| End([Return result])
    Result -->|No| Retry{Retries left?}
    Retry -->|No| Fail[Return failure]
    Retry -->|Yes| Wait[Wait and increase delay]
    Wait --> Attempt
    Fail --> End
```

## Error handling

```mermaid
flowchart TD
    Start([Try operation]) --> Try[Execute]
    Try --> Error{Exception?}
    Error -->|Yes| Catch{Expected exception?}
    Catch -->|Yes| Handle[Handle and recover]
    Catch -->|No| Rethrow[Preserve or rethrow]
    Error -->|No| Success[Return result]
    Handle --> Finally[Finally cleanup]
    Rethrow --> Finally
    Success --> Finally
    Finally --> End([End])
```

See [Try-Catch-Finally](/content/notes/csharp-try-catch-finally.md).

## Git and release flow

```mermaid
flowchart LR
    Feature[Feature branch] --> PR[Pull request]
    PR --> Review{Approved?}
    Review -->|No| Update[Update branch]
    Update --> PR
    Review -->|Yes| Merge[Merge]
    Merge --> Deploy[Deploy]
    Deploy --> End([Release complete])
```

See [Git remotes and sync](/content/notes/git-remotes-and-sync.md) and [CI/CD](/glossary/ci-cd).

## State and lifecycle

Use a flowchart for a small work process, but use `stateDiagram-v2` for real state machines:

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Paid: pay
    Paid --> Shipped: ship
    Shipped --> Delivered: deliver
    Delivered --> [*]
    Created --> Cancelled: cancel
    Cancelled --> [*]
```

See [UML state diagrams](/content/notes/uml-state-diagrams.md).

## Game flows

```mermaid
flowchart TD
    Start([Game loop]) --> Input[Read input]
    Input --> Update[Update game]
    Update --> Render[Render frame]
    Render --> Quit{Quit requested?}
    Quit -->|No| Start
    Quit -->|Yes| End([Exit])
```

## Diagram selection

| Need | Prefer |
|---|---|
| Process or decision flow | Flowchart |
| Messages over time | Sequence diagram |
| Object structure or relationships | Class or component diagram |
| Life-cycle states | State diagram |
| Human or system responsibility | Activity diagram with swimlanes |

See [Mermaid Sequence and Class Diagrams](/content/notes/mermaid-sequence-and-class-diagrams.md) and [UML use cases and activity diagrams](/content/notes/uml-use-case-and-activity-diagrams.md).

## Common mistakes

- Naming every class or object in a process flow.
- Mixing high-level and implementation-level steps in one diagram.
- Adding decisions with no label or only one exit.

## Quick recap

- Use one start and clear end states.
- Label every decision outcome.
- Name actions with verbs.
- Keep shapes consistent.
- Choose sequence, state, or activity notation when the question changes.
