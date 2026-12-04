---
term: Observer pattern
fullName: Behavioral design pattern for one-to-many notification
category: Design Pattern
tags: [csharp, observer, design-pattern, behavioral, event]
date: 2026-12-04
---

## In short
The Observer pattern is a behavioral design pattern where one object (the subject or publisher) maintains a list of dependent objects (observers or subscribers) and notifies them automatically when something changes. The subject doesn't need to know who the observers are or what they do—they're loosely coupled through an interface.

## What it means for a C# developer
Instead of an object directly calling other objects after every change (tight coupling), use Observer for loose coupling: the object notifies an abstract interface, and multiple observers can react independently.

```csharp
// Without Observer: Player calls everything directly (tight coupling)
public class Player
{
    public void TakeDamage(int damage)
    {
        health -= damage;
        ui.UpdateHealth(health);        // Depends on UI
        sound.PlayDamageSound();        // Depends on sound
        achievements.CheckMilestone();  // Depends on achievements
    }
}

// With Observer: Player notifies observers only
public interface IHealthObserver
{
    void OnHealthChanged(int newHealth);
}

public class Player
{
    private List<IHealthObserver> _observers = new();

    public void Attach(IHealthObserver observer) => _observers.Add(observer);
    public void Detach(IHealthObserver observer) => _observers.Remove(observer);

    public void TakeDamage(int damage)
    {
        health -= damage;
        foreach (var observer in _observers)
            observer.OnHealthChanged(health);
    }
}

// Observers react independently
public class HealthBar : IHealthObserver
{
    public void OnHealthChanged(int newHealth) => Console.WriteLine($"Health: {newHealth}");
}

public class SoundEffect : IHealthObserver
{
    public void OnHealthChanged(int newHealth) => Console.WriteLine("Ouch!");
}
```

## In .NET: Events and Delegates

C# provides native support for Observer via the `event` keyword:

```csharp
public class Player
{
    public event EventHandler<HealthChangedEventArgs> HealthChanged;

    public void TakeDamage(int damage)
    {
        health -= damage;
        HealthChanged?.Invoke(this, new HealthChangedEventArgs(health, damage));
    }
}

// Subscribe
var player = new Player();
player.HealthChanged += (sender, e) => Console.WriteLine($"Health: {e.NewHealth}");
player.TakeDamage(10);
```

## Why patterns matter
- **Loose coupling**: Observers don't know about each other; subject doesn't know what observers do.
- **Easy to extend**: Add a new observer without touching the subject.
- **Dynamic subscriptions**: Observers can attach/detach at runtime.
- **Event-driven**: Natural for "notify when X happens" scenarios.

## Related terms
- [Event](/glossary/event) (C# native implementation)
- [Delegate](/glossary/delegate) (type-safe function reference)
- [Publish/Subscribe](/glossary/publish-subscribe) (distributed version)
- [Strategy pattern](/glossary/strategy-pattern) (one-to-one decision)
- [Design pattern](/glossary/design-pattern) (general concept)

## Learn more
- [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md)
- [Events and Delegates in C#](/content/notes/csharp-events-and-delegates.md)
- [Observer Pattern Cheatsheet](/content/cheatsheets/csharp-observer-pattern-cheatsheet.md)
