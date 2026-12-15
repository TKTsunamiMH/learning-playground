---
title: UML Sequence Diagrams
topic: Software Design
tags: [uml, sequence-diagram, mermaid, interactions]
date: 2026-12-15
---

# UML Sequence Diagrams

A sequence diagram shows objects or participants interacting over time. It is especially good for explaining a login request, an API call, a notification, or a service flow.

## Elements

- `participant` or `actor`: an object or role.
- Lifeline: the vertical existence of the participant.
- Solid arrow: a synchronous call or message.
- Dashed arrow: a return or response.
- Activation: an area showing when a participant is processing.
- Note: extra context.

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant API
    User->>Browser: Submit login
    activate Browser
    Browser->>API: POST /login
    API-->>Browser: 200 OK
    Browser-->>User: Show account
    deactivate Browser
    Note over User,Browser: The browser handled the response
```

## Login flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant API
    participant Auth as AuthService
    participant DB

    User->>Browser: Enter credentials
    Browser->>API: POST /login
    activate API
    API->>Auth: Authenticate(name, password)
    activate Auth
    Auth->>DB: Find user
    DB-->>Auth: User record
    Auth-->>API: Authentication result
    deactivate Auth
    API-->>Browser: 200 or 401
    deactivate API
    Browser-->>User: Account or error
```

This adds useful detail to [dependency injection](/content/notes/di-what-and-why.md), [interfaces](/content/notes/csharp-interfaces-basics.md), and [ASP.NET Core DI](/content/notes/di-in-practice-aspnet-core.md).

## Control structures

```mermaid
sequenceDiagram
    participant API
    participant Auth
    participant DB

    API->>Auth: Authenticate
    alt Valid credentials
        Auth->>DB: Load profile
        DB-->>Auth: Profile
        Auth-->>API: Success
    else Invalid credentials
        Auth-->>API: Failure
    end
    opt Audit logging enabled
        API->>DB: Write audit event
    end
```

```mermaid
sequenceDiagram
    participant API
    participant WorkerA
    participant WorkerB

    par Send tasks
        API->>WorkerA: Process
    and
        API->>WorkerB: Process
    end
    loop Retry failed task
        API->>WorkerA: Retry
    end
```

Mermaid supports `alt`, `else`, `opt`, `loop`, `par`, and `and`. Use `break` only when it adds clarity to an interrupted flow.

## ASP.NET Core request

```mermaid
sequenceDiagram
    actor Client
    participant Middleware
    participant Controller
    participant Service
    participant Repository
    participant DB

    Client->>Middleware: HTTP request
    Middleware->>Controller: Invoke endpoint
    Controller->>Service: Handle request
    Service->>Repository: Load or save
    Repository->>DB: Execute query
    DB-->>Repository: Result
    Repository-->>Service: Entity
    Service-->>Controller: Result
    Controller-->>Client: HTTP response
```

## Observer notification

```mermaid
sequenceDiagram
    participant Subject
    participant ObserverA
    participant ObserverB

    Subject->>ObserverA: Notify
    Subject->>ObserverB: Notify
    ObserverA-->>Subject: Updated
    ObserverB-->>Subject: Updated
```

See [Observer pattern basics](/content/notes/csharp-observer-pattern-basics.md).

## Sync, async, and lifetimes

Use `->>` for a call and `-->>` for a response. Async behavior can be indicated by a label such as "publish event" or "enqueue", but Mermaid sequence arrows are not a complete async protocol. Creating a participant can be shown at the first message that creates it; destruction can be labeled or shown with a dashed lifeline where needed.

## Reading code

One method call in C# is usually one arrow. Constructor calls, DI resolution, or a framework callback should appear only if they matter to the question.

## Common mistakes

- Drawing every tiny call, property access, and framework callback.
- Mixing one-way async arrows with ordinary synchronous calls.
- Adding more participants than the audience can track.

## Quick recap

- Sequence diagrams show interactions in time order.
- Solid arrows call; dashed arrows return.
- Activation bars show processing time.
- `alt`, `opt`, `loop`, `par`, and `break` express control flow.
- Keep one request or process flow visible in one diagram.
