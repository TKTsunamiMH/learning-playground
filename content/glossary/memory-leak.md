---
term: Memory leak
fullName: Unintended retention of memory that should have been freed
category: Performance & Debugging
tags: [csharp, memory, gc, performance, event, observer]
date: 2026-12-04
---

## In short
A memory leak occurs when an object can no longer be used but is not garbage collected because something still holds a reference to it. The most common cause in C# is subscribers that don't unsubscribe from events, keeping them alive in the publisher's invocation list forever.

## What it means for a C# developer
Unlike languages without garbage collection, C# memory leaks aren't about dereferencing memory—they're about references that aren't cleaned up. If you forget to unsubscribe from an event, the subscriber lives forever, consuming memory and potentially causing unexpected behavior.

```csharp
// ❌ MEMORY LEAK: forgot to unsubscribe
public class MyView
{
    private readonly EventSource _source;

    public MyView(EventSource source)
    {
        _source = source;
        _source.OnChange += (sender, e) => UpdateUI();  // Subscribed
    }

    private void UpdateUI() => Console.WriteLine("UI updated");
}

// Usage:
var source = new EventSource();
{
    var view = new MyView(source);
}  // view goes out of scope, but _source still holds a reference
   // view is NOT garbage collected; it lives forever

source.RaiseEvent();  // UpdateUI() is called (but view is "dead")
Console.WriteLine(GC.GetTotalMemory(false));  // Memory usage keeps growing
```

## The lapsed listener problem

The **publisher holds a strong reference** to every subscriber through the event's invocation list. If the subscriber doesn't unsubscribe, the publisher keeps it alive:

```
source (long-lived)
  └─> OnChange event
      └─> invocation list (holds strong references)
          └─> view.UpdateUI (can't be garbage collected)
              └─> (view's resources: UI objects, connections, etc.)
```

## How to prevent memory leaks

### 1. Always unsubscribe with `-=`

```csharp
// ✅ CORRECT: unsubscribe when done
public class MyView : IDisposable
{
    private readonly EventSource _source;
    private EventHandler _handler;

    public MyView(EventSource source)
    {
        _source = source;
        _handler = (sender, e) => UpdateUI();
        _source.OnChange += _handler;
    }

    public void Dispose()
    {
        _source.OnChange -= _handler;  // Unsubscribe
    }

    private void UpdateUI() => Console.WriteLine("UI updated");
}

// Usage:
using (var view = new MyView(source))
{
    // view is subscribed
    source.RaiseEvent();
}  // view.Dispose() called; unsubscribed
   // view CAN be garbage collected

source.RaiseEvent();  // UpdateUI not called
```

### 2. Store the handler if using lambdas

Each lambda is unique. If you try to unsubscribe with a "matching" new lambda, it won't work:

```csharp
// ❌ MEMORY LEAK: can't unsubscribe with a new identical lambda
source.OnChange += (sender, e) => Console.WriteLine("Event!");

source.OnChange -= (sender, e) => Console.WriteLine("Event!");  // Different lambda!
// The original is still subscribed
```

**Solution: Store the lambda**

```csharp
// ✅ CORRECT: store and unsubscribe with the same reference
EventHandler handler = (sender, e) => Console.WriteLine("Event!");
source.OnChange += handler;
source.OnChange -= handler;  // Now it works
```

### 3. Implement IDisposable

If your subscriber is long-lived (a window, page, or service), implement `IDisposable` to clean up:

```csharp
public class ServiceWithEvent : IDisposable
{
    private readonly EventSource _source;

    public ServiceWithEvent(EventSource source)
    {
        _source = source;
        _source.OnChange += HandleChange;
    }

    private void HandleChange(object sender, EventArgs e)
    {
        // ... handle ...
    }

    public void Dispose()
    {
        _source.OnChange -= HandleChange;
    }
}
```

## Detecting memory leaks

### 1. Monitor memory usage

```csharp
Console.WriteLine($"Before: {GC.GetTotalMemory(false) / 1024 / 1024} MB");

for (int i = 0; i < 1000; i++)
{
    var view = new MyView(source);  // Forgot to unsubscribe
}

GC.Collect();
Console.WriteLine($"After: {GC.GetTotalMemory(false) / 1024 / 1024} MB");
// Memory grows if there's a leak
```

### 2. Use a profiler

Tools like JetBrains DotMemory, dotTrace, or the Visual Studio Profiler can show:
- Which objects are retained in memory.
- Why they're retained (reference chain).
- When they were created.

### 3. Check unsubscriptions in tests

```csharp
[Fact]
public void View_Dispose_UnsubscribesFromEvent()
{
    var source = new EventSource();
    var view = new MyView(source);
    
    // Check that the event was raised before Dispose
    bool eventRaised = false;
    view.OnUpdate = () => eventRaised = true;
    source.RaiseEvent();
    Assert.True(eventRaised);
    
    // Dispose and check that the event no longer fires
    view.Dispose();
    eventRaised = false;
    source.RaiseEvent();
    Assert.False(eventRaised);
}
```

## Weak references (older patterns)

In WPF and old frameworks, **weak events** avoid leaks by using `WeakReference`:

```csharp
// (Educational example; not guaranteed to match current API)
public class WeakEventManager
{
    private readonly List<WeakReference<EventHandler>> _handlers = new();

    public void Subscribe(EventHandler handler)
    {
        _handlers.Add(new WeakReference<EventHandler>(handler));
    }

    public void RaiseEvent(object sender, EventArgs e)
    {
        for (int i = _handlers.Count - 1; i >= 0; i--)
        {
            if (_handlers[i].TryGetTarget(out var handler))
            {
                handler(sender, e);
            }
            else
            {
                _handlers.RemoveAt(i);  // Handler was garbage collected
            }
        }
    }
}
```

**Modern C#**: Prefer explicit unsubscription with `IDisposable` over weak references.

## Other memory leak causes

- **Collections holding references**: A cache that never evicts old items.
- **Static fields**: Global state that holds references to objects.
- **Circular references**: A and B reference each other, so the GC can't collect either (rare in modern .NET; the GC handles cycles).
- **Timers and connections**: Active timers or open connections prevent garbage collection.

## Common mistakes

- **Forgetting to unsubscribe** from events.
- **Using lambdas without storing them** (can't unsubscribe later).
- **Not implementing `IDisposable`** in long-lived subscribers.
- **Assuming the GC will clean up**: The GC can only collect unreferenced objects.

## Related terms
- [Observer pattern](/glossary/observer-pattern) (common source)
- [Event](/glossary/event) (where leaks happen)
- [Reference type](/glossary/reference-type) (how references work)

## Learn more
- [Observer Pitfalls and Memory Leaks](/content/notes/csharp-observer-pitfalls-and-memory-leaks.md)
- [Events and Delegates in C#](/content/notes/csharp-events-and-delegates.md)
- Microsoft: [Memory management and garbage collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/)
