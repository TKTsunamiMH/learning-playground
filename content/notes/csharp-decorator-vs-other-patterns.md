---
title: Decorator vs Other Patterns in C#
topic: C#
tags: [csharp, decorator, design-pattern, structural, comparison]
date: 2026-12-10
---

# Decorator vs Other Patterns in C#

The **Decorator** pattern adds behavior around an object while preserving its interface. It is most easily confused with Adapter and Proxy because all three wrap another object.

## Pattern comparison

| Pattern | Intent | Interface changed? | What it wraps | Stackable? | Typical use |
|---|---|---|---|---|---|
| Decorator | Add behavior | No | One component | Yes | Logging, caching, validation |
| Adapter | Translate to a different interface | Yes | One incompatible object | Usually no | Legacy or third-party integration |
| Proxy | Control access | No | One subject | Sometimes | Lazy loading, security, remote access |
| Facade | Simplify a subsystem | Yes | Several objects | Usually no | Coordinating libraries or services |
| Strategy | Swap an algorithm | No | Usually no wrapped object | No | Replacing discount, sorting, or payment algorithms |
| Chain of Responsibility | Pass or handle a request | Often no | A chain of handlers | Yes | Middleware, validation pipelines |
| Inheritance | Add or specialize behavior through a type | Can change or extend | Base type | Subclass variants | Fixed, carefully designed is-a relationships |
| Extension method | Add convenience calls to an existing type | No existing method behavior change | The receiver | N/A | Framework-friendly helper methods |

## Core distinctions

- **Decorator:** same interface, adds behavior, can be stacked.
- **Adapter:** translates an incompatible interface. See [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md).
- **Proxy:** same interface and controls access, often with lazy creation or authorization.
- **Facade:** gives a subsystem a simpler interface.
- **Strategy:** selects or replaces an algorithm inside a context. See [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md).
- **Chain of Responsibility:** one handler may handle a request or pass it onward.

Decorator and Proxy have almost the same structure. The intent is the difference: Decorator extends behavior; Proxy controls access.

## Decorator vs inheritance and extension methods

Inheritance is fixed at compile time and can create a class explosion for feature combinations. Decorators compose behavior at runtime.

Extension methods are static convenience methods. They cannot change the behavior of an existing instance method implementation or change the interface at runtime. See [Extension Methods Basics](/content/notes/csharp-extension-methods-basics.md).

## Decision guide

```mermaid
flowchart TD
    A[Need wrapper behavior?] -->|Interface is wrong| B[Adapter]
    A -->|Simplify several classes| C[Facade]
    A -->|Control access| D[Proxy]
    A -->|Add optional stacked behavior| E[Decorator]
    A -->|Swap one algorithm| F[Strategy]
```

Use a decorator when:

- Optional behavior can be combined.
- The component is sealed or from a third party.
- Behavior should be selected or changed at runtime.
- The concern belongs around an existing interface.

Do not use decorators when:

- The interface has many members, creating forwarding boilerplate.
- A stack's order becomes difficult to understand.
- One fixed behavior is clearer as a normal method.
- Hidden behavior would surprise readers.
- Application-wide HTTP or process concerns are better modeled by middleware or AOP.

## Common mistakes

- Calling every wrapper a Decorator even when it only translates or controls access.
- Building long chains that hide the effective behavior and order.
- Forgetting that wrapping order can change results.

## Quick recap

- Decorator adds behavior around the same interface.
- Adapter translates, Proxy controls, Facade simplifies, and Strategy swaps algorithms.
- Chain of Responsibility passes work through handlers.
- Extension methods add static helper methods; they do not add runtime wrappers.
