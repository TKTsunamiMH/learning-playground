---
title: Observer Pattern Basics in C#
topic: C#
tags: [csharp, observer, design-pattern, behavioral, pattern, pub-sub]
date: 2026-12-04
---

# Observer Pattern Basics in C#

The **Observer pattern** is a behavioral design pattern where one object (the subject, also called publisher) maintains a list of dependent objects (observers, also called subscribers) and notifies them automatically when something changes. The subject does not need to know who the observers are or what they do—they're loosely coupled through an interface.

## The problem: tight coupling with direct calls

Imagine a `Player` that must react to health changes by updating the UI, playing a sound, checking achievements, and logging. Without the Observer pattern, the `Player` directly calls all these:

```csharp
// ❌ Without Observer: Player is tightly coupled to everything
public class Player
{
    private int _health;
    private HealthBar _ui;
    private SoundEffect _sound;
    private AchievementChecker _achievements;
    private Logger _logger;

    public Player(HealthBar ui, SoundEffect sound, AchievementChecker achievements, Logger logger)
    {
        _ui = ui;
        _sound = sound;
        _achievements = achievements;
        _logger = logger;
    }

    public void TakeDamage(int damage)
    {
        _health -= damage;
        
        // Player directly calls every observer
        _ui.UpdateHealth(_health);
        _sound.PlayDamageSound();
        _achievements.CheckHealthMilestone(_health);
        _logger.LogDamage(damage, _health);
        
        // If we add a new reaction (e.g., save progress), we must edit Player
    }
}
```

**Problems:**
- **Tight coupling**: Player depends on `HealthBar`, `SoundEffect`, `AchievementChecker`, `Logger`.
- **Hard to extend**: Adding a new reaction requires editing `Player`.
- **Violation of Open/Closed Principle**: Player should be closed for modification but open for extension.
- **Alternative wasted CPU**: Polling (checking `IsHealthChanged` repeatedly) is wasteful instead of event-driven notification.

## The solution: Observer pattern

Create an interface for observers, let the Player maintain a list, and notify all observers automatically:

```csharp
// Observer interface: what every observer must implement
public interface IHealthObserver
{
    void OnHealthChanged(int newHealth);
}

// Concrete observers: each handles its own reaction
public class HealthBar : IHealthObserver
{
    public void OnHealthChanged(int newHealth)
    {
        Console.WriteLine($"[UI] Health bar updated to {newHealth}");
    }
}

public class SoundEffect : IHealthObserver
{
    public void OnHealthChanged(int newHealth)
    {
        Console.WriteLine($"[Sound] Playing damage sound");
    }
}

public class AchievementChecker : IHealthObserver
{
    public void OnHealthChanged(int newHealth)
    {
        if (newHealth == 0)
            Console.WriteLine($"[Achievement] Unlocked 'Survivor' achievement");
    }
}

// Subject: maintains observers and notifies them
public class Player
{
    private int _health;
    private List<IHealthObserver> _observers = new();

    public int Health => _health;

    public void Attach(IHealthObserver observer)
    {
        _observers.Add(observer);
    }

    public void Detach(IHealthObserver observer)
    {
        _observers.Remove(observer);
    }

    public void TakeDamage(int damage)
    {
        _health -= damage;
        NotifyObservers();
    }

    private void NotifyObservers()
    {
        foreach (var observer in _observers)
        {
            observer.OnHealthChanged(_health);
        }
    }
}

// Usage:
var player = new Player();
player.Attach(new HealthBar());
player.Attach(new SoundEffect());
player.Attach(new AchievementChecker());

player.TakeDamage(10);
// Output:
// [UI] Health bar updated to -10
// [Sound] Playing damage sound
// [Achievement] Unlocked 'Survivor' achievement
```

**Advantages:**
- **Loose coupling**: Player doesn't know who observes it; observers know about Player through an interface.
- **Easy to extend**: Add a new observer without touching `Player`.
- **Dynamic subscriptions**: Observers can attach/detach at runtime.
- **Single Responsibility**: Each observer handles one reaction.

## The roles in the Observer pattern

| Role | Responsibility | Example |
|------|---|---|
| **Subject / Publisher** | Maintains list of observers, notifies them when state changes | `Player` |
| **IObserver / Subscriber** | Interface that all observers must implement | `IHealthObserver` |
| **ConcreteObserver** | Implements the observer interface and reacts to notifications | `HealthBar`, `SoundEffect`, `AchievementChecker` |
| **Notification data** | Information sent to observers; can be pushed (data included) or pulled (observer asks for data) | `int newHealth` (push) |

## Everyday analogies

- **Newsletter**: The publisher maintains a list of subscribers. When a new issue is published, all subscribers get notified automatically without the publisher knowing what they'll do with it.
- **YouTube channel subscriptions**: Subscribers get notified (without polling) when the creator uploads a new video.

## Class diagram

```mermaid
classDiagram
    class Subject {
        +List~IObserver~ observers
        +Attach(IObserver)
        +Detach(IObserver)
        +NotifyObservers()
    }

    class IObserver {
        <<interface>>
        +Update()
    }

    class ConcreteObserver {
        +Update()
    }

    Subject o-- IObserver: notifies
    ConcreteObserver ..|> IObserver: implements
```

## Sequence diagram

```mermaid
sequenceDiagram
    participant Client
    participant Subject
    participant Observer1
    participant Observer2

    Client->>Subject: Attach(observer1)
    Client->>Subject: Attach(observer2)
    Client->>Subject: DoSomething()
    Subject->>Observer1: Update()
    Subject->>Observer2: Update()
```

## Common mistakes

- **Missing unsubscribe**: Observers that never detach stay in memory ("lapsed listener" memory leak; see [Observer Pitfalls and Memory Leaks](/content/notes/csharp-observer-pitfalls-and-memory-leaks.md)).
- **Calling observers directly**: If client code calls observers instead of letting the subject notify, you've lost the benefits of loose coupling and are back to tight coupling.
- **Assuming a specific notification order**: Don't rely on observers being notified in a particular order; keep reactions independent.

## Quick recap

- **What**: A behavioral pattern for one-to-many notification without tight coupling.
- **Why**: Loose coupling, dynamic subscriptions, easy to extend.
- **When**: One object changes and multiple others need to react (UI updates, side effects, event handling).
- **How**: Subject maintains a list of observers; notifies all when state changes.
- **C# native support**: The `event` keyword and delegates (see [Events and Delegates](/content/notes/csharp-events-and-delegates.md)).
- **Related**: [Strategy pattern](/content/notes/csharp-strategy-pattern-basics.md) (one-to-one decision), [Mediator pattern](https://refactoring.guru/design-patterns/mediator) (centralized communication).
