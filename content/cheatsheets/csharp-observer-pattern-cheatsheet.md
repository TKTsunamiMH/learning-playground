---
title: Observer Pattern Cheatsheet
topic: C#
tags: [csharp, observer, cheatsheet, reference, event, delegate]
date: 2026-12-04
---

# Observer Pattern Cheatsheet

Quick reference for the Observer pattern and event handling in C#.

## Roles table

| Role | Responsibility | C# Example |
|------|---|---|
| **Subject / Publisher** | Maintains observers; notifies them on change | `Player` with `HealthChanged` event |
| **Observer / Subscriber** | Reacts to notifications | `HealthBar`, `SoundEffect` |
| **IObserver interface** | Defines what observers must implement | `IHealthObserver` with `OnHealthChanged()` |
| **Event** | Declares notifications; only subject can raise | `public event EventHandler<EventArgs> HealthChanged` |
| **EventArgs** | Data sent to observers | Custom `HealthChangedEventArgs` with properties |

## Event template (idiomatic C#)

```csharp
// 1. Define EventArgs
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

// 2. Declare event in subject
public class Player
{
    private int _health = 100;
    
    public event EventHandler<HealthChangedEventArgs> HealthChanged;
    
    public void TakeDamage(int damage)
    {
        _health -= damage;
        OnHealthChanged(damage);
    }
    
    // 3. Protected virtual method for subclasses
    protected virtual void OnHealthChanged(int damageAmount)
    {
        // 4. Raise with null-safe invocation
        HealthChanged?.Invoke(this, new HealthChangedEventArgs(_health, damageAmount));
    }
}

// 5. Subscribe with += (method group or lambda)
var player = new Player();
player.HealthChanged += (sender, e) => Console.WriteLine($"Health: {e.NewHealth}");

// 6. Unsubscribe with -= (store handler if using lambda)
EventHandler<HealthChangedEventArgs> handler = (sender, e) => Console.WriteLine($"Health: {e.NewHealth}");
player.HealthChanged += handler;
player.HealthChanged -= handler;
```

## Standard EventHandler<T> signature

```csharp
// Built-in delegate: (object? sender, EventArgs e)
// EventHandler<TEventArgs> is defined as:
public delegate void EventHandler<TEventArgs>(object? sender, TEventArgs e)
    where TEventArgs : EventArgs;

// Use with any EventArgs subclass:
public event EventHandler<HealthChangedEventArgs> HealthChanged;
public event EventHandler<FileSystemEventArgs> FileChanged;
```

## Classic Observer vs Events vs IObservable<T>

| Aspect | Classic Observer | Events (Delegates) | IObservable<T> |
|--------|---|---|---|
| **Interfaces** | `ISubject`, `IObserver` | `EventHandler` or custom delegate | `IObservable<T>`, `IObserver<T>` |
| **Setup** | Manual list, Attach/Detach | `+=` / `-=` on event field | `Subscribe()` returns `IDisposable` |
| **Idiomatic** | General, educational | .NET standard | Advanced, Rx.NET |
| **Completion signal** | Custom (you decide) | No built-in | Yes (`OnCompleted`) |
| **Error signal** | Custom (you decide) | No built-in | Yes (`OnError`) |
| **Code** | More verbose | Concise | Most concise for reactive streams |
| **Example** | Link to [Observer Basics](/content/notes/csharp-observer-pattern-basics.md) | Link to [Events and Delegates](/content/notes/csharp-events-and-delegates.md) | Link to [IObservable](/content/notes/csharp-iobservable-and-reactive-basics.md) |

## Where Observer is used in .NET

| Use Case | Type | Example |
|----------|------|---------|
| **Data binding** | Events | `INotifyPropertyChanged.PropertyChanged` (WPF, MAUI) |
| **Collections** | Events | `ObservableCollection<T>.CollectionChanged` |
| **UI events** | Events | `Button.Click`, `TextBox.TextChanged` |
| **File monitoring** | Events | `FileSystemWatcher.Changed`, `FileSystemWatcher.Created` |
| **Timers** | Events | `Timer.Elapsed` |
| **Processes** | Events | `Process.Exited` |
| **Networking** | Events | `TcpListener.ClientConnected` (custom) |
| **Real-time** | Events + Pub/Sub | SignalR hubs |
| **Reactive** | IObservable<T> | Rx.NET operators (Where, Select, Throttle) |
| **Domain events** | Custom + Mediator | MediatR `INotificationHandler<T>` |

## Memory-leak checklist

- [ ] **Store handlers** if using lambdas: `EventHandler h = (sender, e) => { ... }; Subscribe(h);` so you can unsubscribe with `h`.
- [ ] **Always unsubscribe** with `-=` when done or in `Dispose()`.
- [ ] **Implement `IDisposable`** on long-lived subscribers that subscribe to publishers.
- [ ] **Test cleanup**: In unit tests, unsubscribe from static publishers to avoid cross-test pollution.
- [ ] **Weak references**: Only in WPF/old frameworks; modern C# uses explicit unsubscribe.

**See [Observer Pitfalls and Memory Leaks](/content/notes/csharp-observer-pitfalls-and-memory-leaks.md) for details.**

## Pub/Sub vs Observer

| Aspect | Observer | Pub/Sub |
|--------|----------|---------|
| **Coupling** | Loose (via interface) | Very loose (broker is intermediary) |
| **Scope** | In-process only | Across network/processes |
| **Synchronization** | Synchronous | Asynchronous |
| **Parties** | Publisher directly knows subscribers (via invocation list) | Publisher and subscribers don't know about each other |
| **Tools** | C# events, delegates | Message brokers (RabbitMQ, Azure Service Bus), SignalR |

## "Do I need Observer?" checklist

- [ ] Do I have **one-to-many notification**? (Yes → Observer)
- [ ] Do I want **loose coupling** via an interface? (Yes → Observer)
- [ ] Is the **number of observers unknown or varies** at runtime? (Yes → Observer)
- [ ] Is this **event-driven** ("notify when X happens")? (Yes → Observer)

If all are "Yes", use Observer. Otherwise, consider:
- **Direct call**: Single, known receiver.
- **Strategy**: Choosing one algorithm.
- **Mediator**: Complex, many-to-many coordination.
- **Polling**: Only if events are unavailable.

## Common mistakes with one-line fixes

| Mistake | Fix |
|---------|-----|
| **Calling event from outside** | Compile error prevents this; only subject should raise. |
| **Forgetting null check** | Use `event?.Invoke()` instead of `event.Invoke()`. |
| **Public delegate instead of event** | Declare `public event EventHandler OnX` not `public EventHandler OnX`. |
| **Unsubscribing with new lambda** | Store the lambda: `var h = (s, e) => {}; Subscribe(h); Unsubscribe(h);` |
| **Memory leak from missing unsubscribe** | Store handler; unsubscribe in `Dispose()` or when done. |
| **Infinite loop** | Observer changes subject which fires again; add a flag to prevent re-entrancy. |
| **Exceptions stop remaining observers** | If order matters, raise safely or implement exception handling. |

## Quick reference

| Task | Code |
|------|------|
| **Declare an event** | `public event EventHandler<MyEventArgs> OnX;` |
| **Raise an event** | `OnX?.Invoke(this, new MyEventArgs(...));` |
| **Subscribe (method)** | `source.OnX += MyHandler;` |
| **Subscribe (lambda)** | `source.OnX += (s, e) => { ... };` |
| **Unsubscribe** | `source.OnX -= MyHandler;` |
| **Store handler for cleanup** | `EventHandler h = ...; source.OnX += h; ... source.OnX -= h;` |
| **Implement INotifyPropertyChanged** | `public event PropertyChangedEventHandler PropertyChanged;` |
| **IObservable<T>** | `Subscribe()` returns `IDisposable` for unsubscribe; supports `OnNext`, `OnError`, `OnCompleted`. |
| **Test event raised** | `bool eventRaised = false; source.OnX += (...) => eventRaised = true; Assert.True(eventRaised);` |

## Related notes

- [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md) – Full explanation with examples.
- [Events and Delegates](/content/notes/csharp-events-and-delegates.md) – C#'s native event and delegate support.
- [IObservable and Reactive Basics](/content/notes/csharp-iobservable-and-reactive-basics.md) – Advanced reactive streams.
- [Observer Pitfalls and Memory Leaks](/content/notes/csharp-observer-pitfalls-and-memory-leaks.md) – Lifetime issues and fixes.
- [Observer in .NET Applications](/content/notes/csharp-observer-in-dotnet-applications.md) – Where you encounter it.
- [Observer vs Other Patterns and Unit Tests](/content/notes/csharp-observer-vs-other-patterns-and-unit-tests.md) – Comparisons and testing.
- [Strategy Pattern](/content/notes/csharp-strategy-pattern-basics.md) – One-to-one algorithm selection.
- [Test Doubles and Mocking](/content/notes/csharp-test-doubles-and-mocking.md) – Testing with fake observers.
- [Delegates](/content/glossary/delegate.md) – Type-safe function references.
