---
title: Facade vs Other Patterns
topic: C#
tags: [csharp, facade, adapter, decorator, proxy, mediator, service-layer, comparison]
date: 2026-12-14
---

# Facade vs Other Patterns

A facade creates a simpler interface over a whole subsystem. Adapter translates one incompatible interface, Decorator adds behavior without changing its interface, Proxy controls access, and Mediator coordinates communication among peers. Service Layer and Facade can overlap, but their architectural roles are different.

## Pattern comparison

| Pattern | Intent | Interface change | Classes hidden | Who calls whom |
|---|---|---|---|---|
| Facade | New, simpler entry point for a whole subsystem | Yes | Several | Client -> facade -> subsystem |
| Adapter | Make one existing interface fit another | Yes | One adaptee | Client -> target adapter -> adaptee |
| Decorator | Add behavior around a component | No | One wrapped component | Client -> outer decorator -> inner component |
| Proxy | Control access to a subject | Usually no | One subject | Client -> proxy -> subject |
| Mediator | Coordinate communication among peers | Often introduces peer-to-mediator contract | Many peers communicate indirectly | Peers <-> mediator |
| Service Layer | Define application use cases and transaction boundaries | Defines application API | Domain and repository operations | Controller -> application service -> domain/repositories |
| Builder | Construct a complex object step by step | Adds construction API | Construction details, not subsystem calls | Client -> builder -> product |
| Singleton | Restrict one instance | No inherent interface change | Instance/creation rule | Client -> global or injected instance |

## Core distinctions

- **Facade:** one-way convenience entry point to a subsystem that does not know the facade.
- **Adapter:** translates an existing interface.
- **Decorator:** preserves an interface and adds behavior.
- **Proxy:** preserves or closely mimics an interface and controls access.
- **Mediator:** peer objects communicate through a central mediator instead of directly.
- **Service Layer:** application-specific use-case boundary, often implemented like a facade.
- **Builder:** creates a configured object.
- **Singleton:** controls instance creation; it does not itself simplify a subsystem.

See [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md), [Decorator vs Other Patterns](/content/notes/csharp-decorator-vs-other-patterns.md), and [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md).

## Facade vs application or service layer

An application service and a facade can have almost the same structure: inject dependencies, expose use cases, coordinate operations. The difference is role.

- A **facade** emphasizes simplifying an external or complex subsystem.
- A **service layer** emphasizes application use cases and boundaries across domain, repositories, and infrastructure.

A controller should normally translate HTTP, validate request shape, and delegate. It should not coordinate inventory, payment, shipment, and notification itself.

## Facade vs controller

Both are entry points, but the controller belongs to the web or UI boundary. Its dependencies are HTTP concerns and application use cases. The application service or facade belongs behind that boundary and should not depend on `HttpRequest`, route values, or view models.

## Design principles

A facade follows the **Law of Demeter** by keeping clients from chaining calls across many subsystem objects. It also supports the **Single Responsibility Principle** when it coordinates one workflow, although a large multi-use-case facade can violate it.

## Decision guide

Use a facade when:

- Several classes must be used in the same order in many places.
- A third-party SDK or legacy subsystem is complex.
- A team needs a stable application-facing entry point.
- A layering boundary needs to hide implementation details.

Do not use a facade when:

- The subsystem already has a small, clear interface.
- It would only forward calls one-to-one.
- Clients need fine-grained control of every subsystem operation.
- It would become a "god facade" containing every service and rule.
- It adds a layer "just in case."

```mermaid
flowchart TD
    A[Need a wrapper?] -->|Translate one interface| B[Adapter]
    A -->|Add behavior, same interface| C[Decorator]
    A -->|Control access, same interface| D[Proxy]
    A -->|Coordinate many peer objects| E[Mediator]
    A -->|Simplify one complex subsystem| F[Facade]
    A -->|Construct a complex object| G[Builder]
```

## Common mistakes

- Calling every wrapper a facade.
- Building a god class that hides all subsystem operations and business rules.
- Adding a pass-through facade with no coordination or stability benefit.

## Quick recap

- Facade simplifies several classes behind a use-case interface.
- Adapter translates, Decorator extends, Proxy controls, and Mediator coordinates peers.
- A service layer can implement the same composition role with an application boundary.
- Add a facade only where it reduces real coupling or repeated coordination.
