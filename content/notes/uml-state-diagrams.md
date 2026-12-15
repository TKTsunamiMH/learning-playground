---
title: UML State Diagrams
topic: Software Design
tags: [uml, state-diagram, state-machine, csharp]
date: 2026-12-15
---

# UML State Diagrams

A state diagram shows the states an object can be in and the events that move it between states. It is useful for orders, UI controls, workflow objects, connections, and game characters.

## Elements

- Initial state: `[*] --> State`.
- Final state: `State --> [*]`.
- Transition: `State --> Next: event [guard] / action`.
- Entry/exit actions: use state descriptions only when Mermaid supports the needed detail clearly.
- Composite states and choices depend on the tool; this site uses Mermaid state syntax that can be tested directly.

## Order life cycle

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Paid: pay [amount valid]
    Created --> Cancelled: cancel
    Paid --> Shipped: ship
    Paid --> Cancelled: cancel [not shipped]
    Shipped --> Delivered: deliver
    Shipped --> Cancelled: cancel [exception allowed]
    Delivered --> [*]
    Cancelled --> [*]
```

An invalid transition should be rejected, not silently ignored.

## Game character

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: start movement
    Idle --> Jumping: jump
    Idle --> Attacking: attack
    Running --> Idle: stop
    Running --> Jumping: jump
    Jumping --> Idle: land
    Attacking --> Idle: finish attack
    Idle --> Dead: health reaches zero
    Running --> Dead: health reaches zero
    Jumping --> Dead: health reaches zero
    Attacking --> Dead: health reaches zero
    Dead --> [*]
```

## Traffic light

```mermaid
stateDiagram-v2
    [*] --> Red
    Red --> Green: timer
    Green --> Yellow: timer
    Yellow --> Red: timer
```

## C# state machine

For a small machine, an enum plus a switch can be enough:

```csharp
public enum OrderState
{
    Created,
    Paid,
    Shipped,
    Delivered,
    Cancelled
}

public sealed class Order
{
    public OrderState State { get; private set; } = OrderState.Created;

    public void Pay()
    {
        if (State != OrderState.Created)
            throw new InvalidOperationException($"Cannot pay an order in {State} state.");

        State = OrderState.Paid;
    }

    public void Ship()
    {
        if (State != OrderState.Paid)
            throw new InvalidOperationException($"Cannot ship an order in {State} state.");

        State = OrderState.Shipped;
    }

    public void Cancel()
    {
        if (State is OrderState.Delivered or OrderState.Cancelled)
            throw new InvalidOperationException($"Cannot cancel an order in {State} state.");

        State = OrderState.Cancelled;
    }
}

var order = new Order();
order.Pay();
order.Ship();

try
{
    order.Pay();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}
```

See [exceptions](/content/notes/csharp-exceptions-basics.md) for error handling.

The [State pattern](/glossary/state-pattern) separates behavior into state classes. A small enum and switch is simpler; the State pattern is useful when behavior per state becomes large. It is structurally similar to [Strategy](/glossary/strategy-pattern), but State is driven by life-cycle transitions.

## Common mistakes

- Creating too many states for one small decision.
- Missing transitions out of a state.
- Using a state for something that is really an ordinary property.

## Quick recap

- State diagrams show states, events, guards, and transitions.
- `[*]` marks initial and final states.
- Invalid transitions should be rejected explicitly.
- Small machines can use an enum and switch.
- Add the State pattern when behavior becomes large or polymorphic.
