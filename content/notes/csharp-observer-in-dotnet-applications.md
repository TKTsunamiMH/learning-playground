---
title: Observer in .NET Applications
topic: C#
tags: [csharp, observer, event, wpf, blazor, mvvm, inotifypropertychanged]
date: 2026-12-04
---

# Observer in .NET Applications

The Observer pattern is woven throughout .NET and .NET applications. This note shows where you encounter it in practice—from data binding and UI frameworks to real-time messaging and games.

## Data binding: INotifyPropertyChanged and ObservableCollection<T>

**Data binding** (connecting UI elements to data properties) relies on Observer. When a property changes, the UI automatically updates.

### INotifyPropertyChanged

```csharp
// (System.ComponentModel)
public class UserViewModel : INotifyPropertyChanged
{
    private string _name;
    private int _age;

    public string Name
    {
        get => _name;
        set
        {
            if (_name != value)
            {
                _name = value;
                // Notify all bound UI elements
                OnPropertyChanged(nameof(Name));
            }
        }
    }

    public int Age
    {
        get => _age;
        set
        {
            if (_age != value)
            {
                _age = value;
                OnPropertyChanged(nameof(Age));
            }
        }
    }

    // The event: UI framework subscribes to this
    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged(string propertyName)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}

// Usage in WPF/MAUI/XAML:
// <TextBox Text="{Binding Name}" />  <!-- Automatically updated -->
// <TextBlock Text="{Binding Age}" /> <!-- Automatically updated -->
```

**CallerMemberName** attribute (simplifies the name passing):

```csharp
using System.Runtime.CompilerServices;

public class UserViewModel : INotifyPropertyChanged
{
    private string _name;

    public string Name
    {
        get => _name;
        set
        {
            if (_name != value)
            {
                _name = value;
                // No need to pass nameof(Name); attribute infers it
                OnPropertyChanged();
            }
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;

    protected void OnPropertyChanged([CallerMemberName] string propertyName = "")
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

**Used in:**
- WPF (Windows Presentation Foundation)
- MAUI (Multi-platform App UI)
- Blazor (server-side data binding)
- MVVM pattern (see [MVVM](/content/glossary/mvvm.md))

### ObservableCollection<T>

Similar to `INotifyPropertyChanged`, but for collections:

```csharp
// When items are added/removed/cleared, UI automatically updates
var items = new ObservableCollection<string> { "Apple", "Banana" };

// Bind in XAML:
// <ListBox ItemsSource="{Binding Items}" />

// Add an item: UI list updates automatically
items.Add("Cherry");
```

## Blazor: component state changes and EventCallback

In Blazor (C# running in the browser via WebAssembly or server), components notify parent components of state changes:

```csharp
@page "/counter"

<p>Count: @Count</p>
<button @onclick="IncrementCount">Increment</button>

@code {
    [Parameter]
    public int Count { get; set; }

    [Parameter]
    public EventCallback<int> CountChanged { get; set; }

    private async Task IncrementCount()
    {
        Count++;
        // Notify parent (observer) of the change
        await CountChanged.InvokeAsync(Count);
    }
}
```

**Shared state service with an event** for cross-component notification:

```csharp
public class StateService
{
    private int _count;

    public int Count
    {
        get => _count;
        set
        {
            if (_count != value)
            {
                _count = value;
                OnCountChanged?.Invoke(_count);
            }
        }
    }

    public event Action<int> OnCountChanged;
}

// In a Blazor component:
[Inject]
public StateService State { get; set; }

protected override void OnInitialized()
{
    State.OnCountChanged += (newCount) => StateHasChanged();
}
```

## C# events in the .NET Framework

Events are everywhere:

```csharp
// UI events
var button = new Button();
button.Click += (sender, e) => Console.WriteLine("Clicked");

// File system events
var watcher = new FileSystemWatcher(@"C:\MyFolder");
watcher.Changed += (sender, e) => Console.WriteLine($"File changed: {e.Name}");

// Process events
var process = new Process();
process.Exited += (sender, e) => Console.WriteLine("Process ended");

// Timer events
var timer = new Timer();
timer.Elapsed += (sender, e) => Console.WriteLine("Tick");

// Application lifecycle
AppDomain.CurrentDomain.ProcessExit += (sender, e) => CleanUp();
```

## SignalR, message brokers, and webhooks

**Observer across the network**: Instead of direct calls, use a message intermediary.

### SignalR (real-time communication)

```csharp
// Server: pushes messages to connected clients
public class ChatHub : Hub
{
    public async Task SendMessage(string user, string message)
    {
        // Notify all connected clients (observers)
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }
}

// Client: subscribes to messages
connection.On("ReceiveMessage", (user, message) =>
{
    Console.WriteLine($"{user}: {message}");
});
```

### Message brokers (RabbitMQ, Azure Service Bus, Kafka)

Producer publishes a message; multiple consumers (observers) receive it without knowing about each other.

### Webhooks

A server notifies a client's endpoint when an event occurs:

```csharp
// When an order is placed, POST to the webhook URL
[HttpPost("/orders")]
public async Task CreateOrder([FromBody] Order order)
{
    // ... save order ...
    
    // Notify all subscribed webhooks (observers)
    foreach (var webhook in _webhooks)
    {
        await _httpClient.PostAsync(webhook.Url, new StringContent(...));
    }
}
```

## Domain events and in-process mediators

For structured, testable event handling in domain-driven design:

```csharp
// (Pseudocode example; not guaranteed to match exact current API)

// Domain event
public class OrderCreatedEvent : DomainEvent
{
    public int OrderId { get; set; }
}

// Handler (observer)
public class SendConfirmationEmailHandler : INotificationHandler<OrderCreatedEvent>
{
    public async Task Handle(OrderCreatedEvent @event, CancellationToken cancellationToken)
    {
        await _emailService.SendConfirmationEmail(@event.OrderId);
    }
}

// Raise the event (using MediatR or similar)
await _mediator.Publish(new OrderCreatedEvent { OrderId = 123 });
// All handlers (observers) are automatically invoked
```

**Benefits:**
- Decoupled: Domain logic does not know who listens.
- Testable: Mock the mediator.
- Extensible: Add handlers without modifying domain logic.

## Games: event-driven interactions

Observer is central to game development:

```csharp
public class PlayerCharacter
{
    public event Action<int> OnHealthChanged;
    public event Action OnLevelCompleted;
    public event Action OnAchievementUnlocked;

    private int _health = 100;

    public void TakeDamage(int damage)
    {
        _health -= damage;
        OnHealthChanged?.Invoke(_health);  // Notify UI, sound, effects
        
        if (_health <= 0)
            OnAchievementUnlocked?.Invoke();  // Notify achievement system
    }

    public void CompleteLevel()
    {
        OnLevelCompleted?.Invoke();  // Notify score, progression, UI
    }
}

// Comparison with Unity's C# events (similar pattern, different API):
// In Unity: UnityEvent is a serializable observer-like class
// You can wire up callbacks in the Inspector without code
```

**Common game events:**
- Damage taken / health changed.
- Level completed.
- Achievement unlocked.
- Enemy defeated.
- Item picked up.
- UI state changes.

## Publish/Subscribe vs Observer

| Aspect | Observer | Publish/Subscribe |
|--------|----------|---|
| **Relationship** | Direct: subject -> observers | Indirect: publisher -> broker -> subscribers |
| **Coupling** | Loose (via interface) | Very loose (broker is intermediary) |
| **Synchronization** | Synchronous (direct call) | Usually asynchronous (via broker) |
| **Scope** | In-process | Often across network or processes |
| **Ordering** | Deterministic (defined in code) | May be undefined (broker manages order) |
| **Example** | Events, `INotifyPropertyChanged` | Message bus, SignalR, webhooks |

**When to use each:**
- **Observer**: UI updates, in-process events, tight notification control.
- **Pub/Sub**: Microservices, loosely coupled systems, cross-network communication.

## Flowchart: Observer in .NET

```mermaid
flowchart TD
    A["Observer pattern<br/>(in-process)"]
    B["Events &<br/>Delegates"]
    C["INotifyPropertyChanged<br/>(data binding)"]
    D["IObservable<br/>(Rx.NET)"]
    E["Pub/Sub (network)<br/>(SignalR, brokers)"]
    
    A -->|Native to C#| B
    A -->|UI frameworks| C
    A -->|Reactive| D
    A -->|Across network| E
    
    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
    style E fill:#fce4ec
```

## Common mistakes

- **Forgetting to unsubscribe** in long-running applications (memory leak).
- **Assuming observers are notified in a specific order** when that order is implementation-defined.
- **Doing slow work in an observer** (I/O, computation) blocks the subject.
- **Modifying collections or the subject from within an observer** can cause re-entrancy or iteration issues (see [Observer Pitfalls](/content/notes/csharp-observer-pitfalls-and-memory-leaks.md)).
- **Not using the right tool**: Observer is for in-process notifications; for cross-service communication, use Pub/Sub or message brokers.

## Quick recap

- **Data binding**: `INotifyPropertyChanged`, `ObservableCollection<T>` (WPF, MAUI, Blazor).
- **Blazor**: `EventCallback<T>`, component state services.
- **Framework events**: Button.Click, FileSystemWatcher, Timer.Elapsed.
- **Network**: SignalR (real-time), webhooks, message brokers (pub/sub).
- **Domain events**: Mediators like MediatR for structured, testable event handling.
- **Games**: Health changes, achievements, level completion (event-driven).
- **Observer vs Pub/Sub**: Observer is local; Pub/Sub is distributed.
- **Related**: [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md), [Events and Delegates](/content/notes/csharp-events-and-delegates.md), [Observer Pitfalls](/content/notes/csharp-observer-pitfalls-and-memory-leaks.md).
