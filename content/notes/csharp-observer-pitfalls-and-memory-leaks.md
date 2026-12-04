---
title: Observer Pitfalls and Memory Leaks in C#
topic: C#
tags: [csharp, observer, memory-leak, event, weak-reference, pitfall]
date: 2026-12-04
---

# Observer Pitfalls and Memory Leaks in C#

The Observer pattern can introduce subtle bugs, the most dangerous being **memory leaks**. This note covers the lifetime problem, weak references, and common pitfalls when using events and observers.

## The lapsed listener memory leak: THE important issue

The **publisher holds a strong reference** to every subscriber through the invocation list. If a subscriber never unsubscribes, the publisher keeps it alive in memory even after the subscriber is "done" or should be garbage collected.

### The lifetime problem illustrated

```csharp
public class EventSource
{
    public event EventHandler OnEvent;

    public void RaiseEvent()
    {
        OnEvent?.Invoke(this, EventArgs.Empty);
    }
}

public class Subscriber : IDisposable
{
    private readonly EventSource _source;
    public string Name { get; }

    public Subscriber(EventSource source, string name)
    {
        _source = source;
        Name = name;
        
        // Subscribe to the event
        _source.OnEvent += (sender, e) => Console.WriteLine($"[{Name}] Event received");
    }

    public void Dispose()
    {
        Console.WriteLine($"[{Name}] Disposing");
        // ❌ FORGOT TO UNSUBSCRIBE!
    }
}

// Usage:
var source = new EventSource();
{
    var subscriber = new Subscriber(source, "Observer1");
    // subscriber goes out of scope here...
}  // But subscriber is NOT garbage collected!
   // It's still referenced by source.OnEvent's invocation list

source.RaiseEvent();
// Output:
// [Observer1] Event received  <-- Observer1 is still alive, using memory!

// Memory leak: source holds a reference to subscriber forever
```

**Diagram: the reference chain**

```
source (long-lived)
  └─> OnEvent delegate
      └─> invocation list
          └─> subscriber (should be garbage collected)
              └─> (holds other resources)
```

The publisher keeps the subscriber alive indefinitely—the "lapsed listener" problem.

## How to avoid it: always unsubscribe

### 1. Unsubscribe with `-=`

```csharp
public class Subscriber : IDisposable
{
    private readonly EventSource _source;
    private EventHandler _handler;

    public Subscriber(EventSource source, string name)
    {
        _source = source;
        
        // Store the handler so we can unsubscribe with the same delegate
        _handler = (sender, e) => Console.WriteLine($"[{name}] Event received");
        _source.OnEvent += _handler;
    }

    public void Dispose()
    {
        // ✅ Unsubscribe
        _source.OnEvent -= _handler;
    }
}

// Usage:
var source = new EventSource();
Subscriber subscriber;
{
    subscriber = new Subscriber(source, "Observer1");
    subscriber.Dispose();  // Unsubscribe
}  // Now subscriber CAN be garbage collected

source.RaiseEvent();
// Output: (nothing; subscriber was unsubscribed)
```

### 2. Implement `IDisposable` on long-living subscribers

If your subscriber is long-lived (a window, page, or service) but subscribes to a long-lived publisher, use `IDisposable` to clean up:

```csharp
public class UIView : IDisposable
{
    private readonly EventSource _source;
    private EventHandler _handler;

    public UIView(EventSource source)
    {
        _source = source;
        _handler = (sender, e) => UpdateUI();
        _source.OnEvent += _handler;
    }

    private void UpdateUI()
    {
        Console.WriteLine("UI updated");
    }

    public void Dispose()
    {
        _source.OnEvent -= _handler;
    }
}

// Usage in a UI framework:
using (var view = new UIView(source))
{
    // view is subscribed
}  // view.Dispose() called; unsubscribed

source.RaiseEvent();
// Output: (nothing)
```

### 3. The lambda pitfall: you cannot unsubscribe with an identical new lambda

```csharp
// ❌ MEMORY LEAK: cannot unsubscribe
var source = new EventSource();
var subscriber = new Subscriber(source, "Observer1");

// Lambda subscribed
source.OnEvent += (sender, e) => Console.WriteLine("Reacting to event");

// Later, try to unsubscribe with an identical lambda:
source.OnEvent -= (sender, e) => Console.WriteLine("Reacting to event");
// ERROR: This is a NEW lambda, not the same one! Unsubscribe fails.
// The old lambda is still in the invocation list.
```

**Solution: Store the handler**

```csharp
// ✅ Correct: store the handler
EventHandler handler = (sender, e) => Console.WriteLine("Reacting to event");
source.OnEvent += handler;
source.OnEvent -= handler;  // Now it works
```

## Weak events and WeakReference

For scenarios where you cannot control unsubscription (e.g., WPF bindings), **weak events** avoid the memory leak by using `WeakReference`:

```csharp
// (Pseudocode example; not guaranteed to match exact current API)
public class WeakEventManager
{
    private readonly List<WeakReference<EventHandler>> _weakHandlers = new();

    public void Subscribe(EventHandler handler)
    {
        _weakHandlers.Add(new WeakReference<EventHandler>(handler));
    }

    public void RaiseEvent(object sender, EventArgs e)
    {
        // Remove dead references and invoke live ones
        for (int i = _weakHandlers.Count - 1; i >= 0; i--)
        {
            if (_weakHandlers[i].TryGetTarget(out var handler))
            {
                handler(sender, e);
            }
            else
            {
                _weakHandlers.RemoveAt(i);  // Handler was garbage collected
            }
        }
    }
}
```

**When weak events are used:**
- WPF (PropertyChanged notifications, bound collections).
- Older .NET UI frameworks.
- **Modern C#**: Usually prefer explicit unsubscription or disposing.

## Other pitfalls

### Modifying the subscriber list while notifying

If you remove a subscriber from the list *while* the publisher is notifying, you can corrupt iteration:

```csharp
public class PlayerWithList
{
    private List<IHealthObserver> _observers = new();

    public void Attach(IHealthObserver observer)
        => _observers.Add(observer);

    public void Detach(IHealthObserver observer)
        => _observers.Remove(observer);

    public void TakeDamage(int damage)
    {
        // ❌ UNSAFE: if an observer calls Detach during this loop
        // the list is modified and iteration is corrupted
        foreach (var observer in _observers)
        {
            observer.OnHealthChanged(-10);
        }
    }
}

// If an observer calls player.Detach(this) inside OnHealthChanged,
// the foreach loop will throw "Collection was modified"
```

**Solutions:**
1. **For events**: The delegate invocation list is a snapshot at invoke time, so this is usually safe.
2. **For manual lists**: Make a copy before iterating:
   ```csharp
   foreach (var observer in _observers.ToList())
   {
       observer.OnHealthChanged(-10);
   }
   ```

### Notification order should not matter

Do not rely on observers being notified in a specific order:

```csharp
// ❌ Bad: assumes order
source.OnEvent += Observer1;
source.OnEvent += Observer2;
// Assumes Observer1 always runs first

// If the order changes, bugs appear
```

**Better**: Keep each observer independent; they should work regardless of order.

### Exceptions in handlers stop remaining notifications

If one handler throws an exception, later handlers don't run:

```csharp
source.OnEvent += (sender, e) => throw new Exception("Oops!");
source.OnEvent += (sender, e) => Console.WriteLine("I never run");

source.RaiseEvent();
// Exception thrown; second handler never runs
```

**See [Event exception handling](/content/notes/csharp-events-and-delegates.md)** for solutions.

### Handlers that do slow work block the publisher

If an observer does I/O, computation, or long work in an event handler, the publisher is blocked:

```csharp
source.OnEvent += (sender, e) =>
{
    // ❌ BLOCKS: 10 seconds of I/O holds up the publisher
    var data = FetchDataFromDatabase();
    Process(data);
};
```

**Solutions:**
- Move long work to `async` / `Task`.
- Queue work for a background thread.
- Document that handlers must be quick.

### Infinite loops: observer changes subject which fires again

```csharp
public class ObserverWithBug : IObserver<int>
{
    private readonly Subject _subject;

    public ObserverWithBug(Subject subject)
        => _subject = subject;

    public void OnNext(int value)
    {
        // ❌ INFINITE LOOP: changing the subject triggers OnNext again
        _subject.PublishValue(value + 1);
    }
}

// This will recursively call OnNext until a stack overflow
```

**Prevention:**
- Use a flag to prevent re-entrancy.
- Document that observers should not modify the subject.

### Thread-safety: raising events from other threads

If you raise an event from a background thread while subscribers modify it on the UI thread, you can get race conditions:

```csharp
// (Unsafe pseudocode)
public event EventHandler OnUpdate;

// Background thread raises
Task.Run(() => OnUpdate?.Invoke(this, EventArgs.Empty));

// UI thread unsubscribes
OnUpdate -= uiHandler;

// Race condition: invocation list is modified while being iterated
```

**For UI frameworks**: Raise events on the UI thread using `Dispatcher` (WPF), `SynchronizationContext`, or async patterns.

## Async void event handlers

Async void methods are acceptable **only for event handlers**:

```csharp
// ✅ OK: async void event handler (exception handling limitations, but acceptable)
source.OnEvent += async (sender, e) =>
{
    await SomeAsyncWork();
};
```

**Important**: Exceptions in async void methods cannot be caught by the publisher:

```csharp
// ❌ Exception in async void handler is not caught
source.OnEvent += async (sender, e) =>
{
    await Task.Delay(100);
    throw new Exception("Oops!");  // Cannot be caught by source.RaiseEvent()
};

try
{
    source.RaiseEvent();  // Returns immediately; exception happens later
}
catch (Exception ex)
{
    // Will NOT catch the async exception
}
```

**Better for non-event code**: Use `async Task` and await the call, so exceptions propagate.

## Sequence diagram: memory leak and cleanup

```mermaid
sequenceDiagram
    participant Publisher
    participant Subscriber
    participant Garbage as GC

    Publisher->>Subscriber: Subscribe (holds reference)
    Subscriber-->>Publisher: (in invocation list)
    Note over Publisher: Subscriber should die now
    Publisher->>Subscriber: Unsubscribe (remove reference)
    Subscriber-->>Publisher: (not in list anymore)
    Publisher->>Garbage: Release reference
    Garbage->>Subscriber: Collect memory
    Note over Garbage: ✅ No leak
```

## Common mistakes

- **Forgetting to unsubscribe** (or not storing the handler): The subscriber lives forever.
- **Using lambdas without storing them**: Each lambda is unique; you cannot unsubscribe with a "matching" new lambda.
- **Assuming notification order**: Handlers can run in any order; don't rely on sequence.

## Quick recap

- **The leak**: Publisher holds a reference to subscribers via the invocation list; unsubscribed subscribers live forever.
- **Prevention**: Store the handler; unsubscribe with `-=`; use `IDisposable`.
- **Lambda pitfall**: Each lambda is unique; store it to unsubscribe.
- **Weak references**: For WPF and old frameworks; modern C# uses explicit cleanup.
- **Other pitfalls**: Collection modifications during iteration, exception propagation, blocking work, re-entrancy, thread-safety.
- **Related**: [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md), [Events and Delegates](/content/notes/csharp-events-and-delegates.md), [Exception Handling](/content/notes/csharp-exception-handling-best-practices.md).
