---
term: Mediator pattern
fullName: Behavioral design pattern for centralizing communication among peer objects
category: Design Pattern
tags: [csharp, mediator, design-pattern, behavioral, communication]
date: 2026-12-14
---

## In short
The **Mediator pattern** makes peer objects communicate through a mediator instead of directly with every other peer. The mediator handles interactions in two directions and keeps peer classes less coupled to one another.

## What it means for a C# developer
Use a mediator when many peers coordinate and direct object-to-object connections become a dense mesh. It is different from a facade: a facade is a one-way convenience entry point to a subsystem, and the subsystem usually does not know the facade.

```csharp
public interface IChatRoom
{
    void Send(string from, string message);
}

public sealed class ChatRoom : IChatRoom
{
    public void Send(string from, string message)
        => Console.WriteLine($"{from}: {message}");
}
```

In a larger mediator, peers receive notifications or send commands through the central type, so each peer depends on the mediator contract instead of every peer.

## Related terms
- [Facade pattern](/glossary/facade-pattern)
- [Observer pattern](/glossary/observer-pattern)
- [Design pattern](/glossary/design-pattern)
- [Facade vs Other Patterns](/content/notes/csharp-facade-vs-other-patterns.md)
