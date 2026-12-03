---
term: State pattern
fullName: Behavioral design pattern for objects that change behavior based on internal state
category: Design Pattern
tags: [csharp, state, design-pattern, behavioral, pattern]
date: 2026-12-03
---

## In short
The State pattern is a behavioral design pattern that allows an object to change its behavior when its internal state changes. The object appears to change its class, but actually it delegates to different state implementations that handle the behavior for each state.

## What it means for a C# developer
Instead of an object having many if/else branches checking its current state, you encapsulate each state's behavior in a separate class. The object delegates to whichever state class matches its current state:

```csharp
// Without State: messy if/else based on internal state
public class Character
{
    public string CurrentState { get; set; }

    public void Act()
    {
        if (CurrentState == "idle")
            Console.WriteLine("Standing still");
        else if (CurrentState == "running")
            Console.WriteLine("Moving forward");
        else if (CurrentState == "jumping")
            Console.WriteLine("In the air");
    }
}

// With State: each state is a separate class
var character = new Character();
character.Jump();  // Character changes its own state
character.Act();   // Behavior depends on internal state
```

## Example
```csharp
// State interface
public interface ICharacterState
{
    void Act(Character character);
}

// Concrete states
public class IdleState : ICharacterState
{
    public void Act(Character character)
        => Console.WriteLine("Character is idle");
}

public class RunningState : ICharacterState
{
    public void Act(Character character)
        => Console.WriteLine("Character is running");
}

public class JumpingState : ICharacterState
{
    public void Act(Character character)
        => Console.WriteLine("Character is jumping");
}

// Context: manages its own state
public class Character
{
    public ICharacterState CurrentState { get; set; }

    public Character()
        => CurrentState = new IdleState();

    public void Run()
    {
        CurrentState = new RunningState();
    }

    public void Jump()
    {
        CurrentState = new JumpingState();
    }

    public void Act()
        => CurrentState.Act(this);
}

// Usage: object manages its own state changes
var character = new Character();
character.Act();     // Output: Character is idle
character.Run();     // State changes to running
character.Act();     // Output: Character is running
character.Jump();    // State changes to jumping
character.Act();     // Output: Character is jumping
```

## Why it's useful
- **Clear behavior per state**: Each state's logic is in its own class, not scattered in if/else
- **Easy to add states**: Create a new state class without modifying existing code
- **State transitions are explicit**: Calling `Run()` or `Jump()` clearly shows state changes
- **Polymorphism**: Avoids type checks; delegates to the current state's implementation
- **Testable**: Each state can be tested independently

## Key difference from Strategy
- **State**: The *object* decides when to change state based on events or its own logic
- **Strategy**: The *caller* chooses which algorithm to use
- **State transitions**: States often know about each other ("Running → Jump is valid; Idle → Jump is not")
- **Strategy replacement**: Caller can swap strategies anytime without constraints

## Common use cases
- **Game characters**: Idle → Running → Jumping states
- **UI controls**: Button (Normal, Hovered, Pressed) states
- **Workflow engines**: Pending → Approved → Completed → Archived states
- **Connection managers**: Disconnected → Connecting → Connected → Disconnecting states

## Related terms
- [Strategy pattern](/glossary/strategy-pattern) (similar structure, different purpose)
- [Design pattern](/glossary/design-pattern) (broader category)
- [Polymorphism](/glossary/oop) (State relies on interface-based polymorphism)

## Learn more
- [Strategy vs Other Patterns](/content/notes/csharp-strategy-vs-other-patterns.md) – Detailed comparison with State
