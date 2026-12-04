---
title: Observer vs Other Patterns and Unit Tests
topic: C#
tags: [csharp, observer, strategy, mediator, unit-test, design-pattern]
date: 2026-12-04
---

# Observer vs Other Patterns and Unit Tests in C#

This note compares the Observer pattern with similar patterns and shows how to test code that uses events and observers.

## Comparison table: Observer vs other patterns

| Aspect | Observer | Strategy | Mediator | Callback/Delegate | Polling |
|--------|----------|----------|----------|---|---|
| **Who knows whom** | Observer knows Subject via interface; Subject knows nothing about Observer | Context knows all strategies; they don't know about Context or each other | Mediator knows all; participants know only Mediator | Caller knows callee; callee knows callback signature | Pollee knows nothing; poller checks repeatedly |
| **One-to-many** | Yes (one subject, many observers) | No (one context, many strategies, but client picks one) | No (many participants, but one mediator) | No (usually one callback) | No (one-to-one polling) |
| **Direction** | Subject → Observers (notification) | Context ← Client (strategy choice) | Participant ↔ Mediator (request/response) | Caller → Callback (direct call) | Poller → Pollee (polling) |
| **Coupling** | Loose (via interface) | Loose (via interface) | Loose (via Mediator interface) | Tight (caller knows callback) | Tight (poller checks concrete state) |
| **Timing** | Event-driven (immediate notification) | One-time (at usage or strategy swap) | Triggered by participant action | On-demand (caller decides) | Polling loop (wasteful) |
| **Typical use** | UI updates, side effects, event handling | Multiple algorithms, encryption methods, sorting | Coordinating complex interactions between objects | Simple callback for a known function | Fallback when events unavailable |
| **Relationships** | Subject + IObserver + ConcreteObservers | Context + IStrategy + ConcreteStrategies | Colleagues + IMediator + ConcreteMediator | Caller + callback function | Poller + Pollee |
| **Example** | Button.Click, FileSystemWatcher | OrderCalculator with IDiscountStrategy | Chess game with pieces coordinating via GameMediator | File processor with onComplete callback | Timer checking IsReady every 100ms |

## Detailed comparisons

### Observer vs Strategy

**Observer**: The subject notifies many observers when something changes.

```csharp
// Subject notifies all observers
var player = new Player();
player.HealthChanged += (health) => Console.WriteLine("UI updated");
player.HealthChanged += (health) => Console.WriteLine("Sound played");
player.TakeDamage(10);  // Both observers notified
```

**Strategy**: The client chooses one algorithm at a time.

```csharp
// Client chooses one strategy
var calculator = new OrderCalculator(new LoyaltyDiscount());
var price = calculator.CalculatePrice(order);  // Uses chosen strategy

// Switch strategy if needed
calculator = new OrderCalculator(new VipDiscount());
```

**Key difference:**
- Observer: "Many things react to this change."
- Strategy: "Pick one way to do this task."

See [Strategy Pattern Basics](/content/notes/csharp-strategy-pattern-basics.md) for details.

### Observer vs Mediator

**Observer**: Objects notify each other directly (via loose coupling).

```csharp
var source = new DataSource();
var display = new Display();
var logger = new Logger();

source.DataChanged += display.Update;
source.DataChanged += logger.Log;

source.ChangeData();  // Both display and logger react
```

**Mediator**: Objects communicate through a central mediator, which routes messages.

```csharp
// (Pseudocode example)
var mediator = new ChatMediator();
var user1 = new User("Alice", mediator);
var user2 = new User("Bob", mediator);

user1.SendMessage("Hello");  // Goes to mediator
// Mediator decides to route it to user2
```

**Key difference:**
- Observer: "Tell everyone who cares."
- Mediator: "Route this through a central coordinator."

Observer is simpler and more direct; Mediator is better for complex, many-to-many interactions.

### Observer vs Polling

**Observer**: The subject notifies observers when something changes (event-driven).

```csharp
// ✅ Event-driven: notify only when needed
file.FileChanged += (sender, e) => ProcessFile();
```

**Polling**: The consumer repeatedly checks for changes (wasteful).

```csharp
// ❌ Polling: checking 1000 times per second when nothing changed
while (true)
{
    if (file.IsModified)
    {
        ProcessFile();
    }
    Thread.Sleep(1);  // 1 millisecond
}
```

**Observer wins**: Less CPU, more responsive, cleaner code.

## Decision guide: when to use Observer

**Use Observer when:**
- One object changes and multiple others need to react (UI updates, side effects).
- You want loose coupling: observers don't know about each other.
- The number of observers is unknown or varies at runtime.
- Event-driven architecture: "Let me know when X happens."

**Example:**
```csharp
var game = new Game();
game.PlayerDied += HighScoreTracker.Update;
game.PlayerDied += AchievementSystem.Check;
game.PlayerDied += UI.ShowGameOverScreen;
```

**Do NOT use Observer when:**
- A single, known object receives the result: call it directly or pass a callback.
  ```csharp
  // Not Observer, just a direct call
  var calculator = new Calculator();
  var result = calculator.Add(5, 3);
  ```

- Complex event chains where you need to track "who fired what" and "what happens next": you'll hide business logic in handlers (hard to test and debug).
  ```csharp
  // ❌ Tangled: handler1 fires event2, handler2 fires event3, ...
  // Control flow is implicit and hard to follow
  ```

- The order of reactions is critical: Observer doesn't guarantee order.
  ```csharp
  // ❌ Bad: assumes order
  event1 += Handler1;  // Assumes runs before Handler2
  event1 += Handler2;
  ```

- The side effects are heavy business logic, not UI/logging: hide it in a service instead.
  ```csharp
  // ✅ Better: business logic in service, not event handler
  var service = new OrderService();
  service.CompleteOrder(order);  // Contains all logic
  
  // If you need side effects, fine, but keep them simple
  _ui.UpdateOrderList();  // Simple UI update OK
  ```

## Mermaid flowchart: "Do I need Observer?"

```mermaid
flowchart TD
    A["Does one object change and<br/>multiple others need to react?"]
    B["Yes: Observer"]
    C["No"]
    D["Do I want loose coupling<br/>via an interface?"]
    E["Yes: Observer"]
    F["Is the number of observers<br/>unknown or varies?"]
    G["Yes: Observer"]
    H["No"]
    I["Use direct call,<br/>Strategy, or Callback"]

    A -->|Yes| B
    A -->|No| C
    C --> D
    D -->|Yes| E
    D -->|No| F
    F -->|Yes| G
    F -->|No| H
    H --> I

    style B fill:#c8e6c9
    style E fill:#c8e6c9
    style G fill:#c8e6c9
    style I fill:#ffccbc
```

## Testing code with events

### Manual testing: subscribe to verify an event was raised

```csharp
[Fact]
public void TakeDamage_RaisesHealthChangedEvent()
{
    var player = new Player();
    bool eventRaised = false;
    int capturedHealth = -1;

    // Subscribe: flag event and capture data
    player.HealthChanged += (health) =>
    {
        eventRaised = true;
        capturedHealth = health;
    };

    player.TakeDamage(10);

    // Assert
    Assert.True(eventRaised, "HealthChanged event was not raised");
    Assert.Equal(90, capturedHealth);
}
```

### Testing that nothing was raised

```csharp
[Fact]
public void TakeDamage_DoesNotRaiseEventWhenAlreadyDead()
{
    var player = new Player();
    player._health = 0;  // Already dead
    bool eventRaised = false;

    player.HealthChanged += (_) => eventRaised = true;

    player.TakeDamage(10);  // Should not raise because already dead

    Assert.False(eventRaised);
}
```

### xUnit's Assert.Raises (if available)

```csharp
// (Check xUnit version; not all versions have Assert.Raises)
[Fact]
public void TakeDamage_RaisesHealthChangedEvent()
{
    var player = new Player();

    // Assert.Raises captures the event
    var e = Assert.Raises<HealthChangedEventArgs>(
        handler => player.HealthChanged += handler,
        handler => player.HealthChanged -= handler,
        () => player.TakeDamage(10)
    );

    Assert.Equal(90, e.Arguments.NewHealth);
}
```

**Note**: The exact API depends on your xUnit version. Verify against [xUnit documentation](https://xunit.net/).

### Testing PropertyChanged (INotifyPropertyChanged)

```csharp
[Fact]
public void Age_PropertyChanged_RaisesPropertyChangedEvent()
{
    var user = new UserViewModel();
    bool eventRaised = false;
    string capturedProperty = null;

    user.PropertyChanged += (sender, e) =>
    {
        eventRaised = true;
        capturedProperty = e.PropertyName;
    };

    user.Age = 30;

    Assert.True(eventRaised);
    Assert.Equal(nameof(UserViewModel.Age), capturedProperty);
}
```

**xUnit helper** (if available):
```csharp
[Fact]
public void Age_PropertyChanged()
{
    var user = new UserViewModel();
    Assert.PropertyChanged(user, nameof(UserViewModel.Age), () => user.Age = 30);
}
```

### Using test doubles (fake observers)

For more complex scenarios, create a fake observer:

```csharp
public class FakeHealthObserver : IHealthObserver
{
    public List<int> CapturedHealthValues { get; } = new();

    public void OnHealthChanged(int newHealth)
    {
        CapturedHealthValues.Add(newHealth);
    }
}

[Fact]
public void TakeDamage_MultipleObservers()
{
    var player = new Player();
    var fakeObserver = new FakeHealthObserver();

    player.Attach(fakeObserver);

    player.TakeDamage(10);
    player.TakeDamage(5);

    Assert.Equal(new[] { 90, 85 }, fakeObserver.CapturedHealthValues);
}
```

See [Test Doubles and Mocking](/content/notes/csharp-test-doubles-and-mocking.md) for more patterns.

## Common mistakes

- **Testing implementation details**: Don't test that "observers are attached" or "handlers are stored"; test behavior.
  ```csharp
  // ❌ Testing implementation
  Assert.Single(player._observers);
  
  // ✅ Testing behavior
  bool eventRaised = false;
  player.HealthChanged += (_) => eventRaised = true;
  player.TakeDamage(10);
  Assert.True(eventRaised);
  ```

- **Forgetting to unsubscribe in tests** that share a static publisher: If a test modifies global state or static events, clean up:
  ```csharp
  [Fact]
  public void Test1()
  {
      EventSource.OnEvent += Handler;
      // ...
      EventSource.OnEvent -= Handler;  // Clean up
  }
  ```

- **Not testing error cases**: What happens if an observer throws an exception? (See [Observer Pitfalls](/content/notes/csharp-observer-pitfalls-and-memory-leaks.md).)

## Quick recap

- **Observer vs Strategy**: Observer is one-to-many notification; Strategy is one algorithm choice.
- **Observer vs Mediator**: Observer is direct loose coupling; Mediator is centralized routing.
- **Observer vs Polling**: Observer is event-driven and efficient; polling is wasteful.
- **When to use**: Multiple reactions, loose coupling, unknown number of observers, event-driven.
- **When NOT to use**: Single receiver, complex chains, order-dependent, heavy business logic.
- **Testing**: Subscribe and check a flag, use `Assert.Raises` if available, create fake observers (test doubles).
- **Related**: [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md), [Events and Delegates](/content/notes/csharp-events-and-delegates.md), [Strategy Pattern](/content/notes/csharp-strategy-pattern-basics.md), [Test Doubles](/content/notes/csharp-test-doubles-and-mocking.md).
