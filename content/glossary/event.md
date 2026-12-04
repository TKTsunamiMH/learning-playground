---
term: Event
fullName: A notification mechanism where subscribers react to something that happens
category: C# Fundamentals
tags: [csharp, event, observer, delegate, pub-sub]
date: 2026-12-04
---

## In short
An event in C# is a wrapper around a delegate that allows objects to notify multiple subscribers when something happens. It's the idiomatic way to implement the Observer pattern in .NET. Events restrict access: only the declaring class can invoke the event; outside code can only subscribe (`+=`) or unsubscribe (`-=`).

## What it means for a C# developer
Events are how you signal "something changed" or "something happened" to unknown observers. Instead of directly calling methods, you raise an event, and all subscribers are notified automatically.

```csharp
// Define an event
public class Button
{
    public event EventHandler Click;  // EventHandler is a delegate type

    public void OnClick()
    {
        // Only Button can raise this event
        Click?.Invoke(this, EventArgs.Empty);
    }
}

// Subscribe to the event
var button = new Button();
button.Click += (sender, e) => Console.WriteLine("Button clicked!");
button.OnClick();  // Output: Button clicked!

// Unsubscribe
button.Click -= (sender, e) => Console.WriteLine("Button clicked!");
```

## Standard .NET event pattern

By convention, .NET events follow a standard signature:

```csharp
// EventHandler<TEventArgs> signature: (object? sender, TEventArgs e)
public event EventHandler<HealthChangedEventArgs> HealthChanged;

public class HealthChangedEventArgs : EventArgs
{
    public int NewHealth { get; }
    public int DamageAmount { get; }

    public HealthChangedEventArgs(int newHealth, int damageAmount)
    {
        NewHealth = newHealth;
        DamageAmount = damageAmount;
    }
}

public class Player
{
    private int _health = 100;

    public void TakeDamage(int damage)
    {
        _health -= damage;
        // Raise the event safely
        HealthChanged?.Invoke(this, new HealthChangedEventArgs(_health, damage));
    }
}
```

## Events vs Delegates

| Aspect | Delegate | Event |
|--------|----------|-------|
| **What** | A type-safe reference to a method | A delegate wrapped with restrictions |
| **Who can invoke** | Anyone | Only the declaring class |
| **Who can assign** | Anyone (can overwrite others) | Only the declaring class |
| **Subscribe** | `delegate +=` | `event +=` |
| **Unsubscribe** | `delegate -=` | `event -=` |
| **Encapsulation** | Low (public delegate allows overwrites) | High (only += and -= allowed) |

```csharp
// ❌ Public delegate: anyone can overwrite or invoke
public delegate void OnChange();
public OnChange PublicChange;

// Someone else overwrites all subscribers!
PublicChange = () => Console.WriteLine("Overwritten!");

// ✅ Event: restricted to the declaring class
public event EventHandler OnChange;

// Someone else can only subscribe/unsubscribe
PublicChange += ...  // OK
PublicChange -= ...  // OK
PublicChange = ...   // COMPILE ERROR
PublicChange?.Invoke(...);  // COMPILE ERROR
```

## Why events matter
- **Encapsulation**: Only the publisher controls the event; subscribers can't interfere.
- **Clear intent**: Events signal "notify subscribers"; delegates are more general.
- **Safety**: Can't accidentally invoke or overwrite the invocation list.
- **Idiomatic**: This is how .NET handles Observer; developers expect events.

## Events in .NET Framework

Events are everywhere in .NET:

```csharp
var button = new Button();
button.Click += (s, e) => Console.WriteLine("Clicked");

var watcher = new FileSystemWatcher();
watcher.Changed += (s, e) => Console.WriteLine("File changed");

var timer = new Timer();
timer.Elapsed += (s, e) => Console.WriteLine("Tick");

var process = new Process();
process.Exited += (s, e) => Console.WriteLine("Process ended");
```

## Common mistakes
- **Forgetting to unsubscribe** (see [Memory leak](/glossary/memory-leak)).
- **Forgetting the null check** (`?.Invoke()` instead of `.Invoke()`).
- **Using a public delegate instead of an event** (allows overwrites; use `event` instead).
- **Storing a lambda without reference** (can't unsubscribe; store it first).

## Related terms
- [Observer pattern](/glossary/observer-pattern) (conceptual pattern)
- [Delegate](/glossary/delegate) (underlying mechanism)
- [Publish/Subscribe](/glossary/publish-subscribe) (distributed events)
- [Memory leak](/glossary/memory-leak) (common pitfall)

## Learn more
- [Events and Delegates in C#](/content/notes/csharp-events-and-delegates.md)
- [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md)
- [Observer Pattern Cheatsheet](/content/cheatsheets/csharp-observer-pattern-cheatsheet.md)
