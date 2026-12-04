---
title: Events and Delegates in C#
topic: C#
tags: [csharp, event, delegate, observer, action, eventhandler]
date: 2026-12-04
---

# Events and Delegates in C#

C# provides native support for the Observer pattern through **delegates** and the **event** keyword. Instead of implementing `ISubject` and `IObserver` interfaces, you can use a delegate (a type-safe reference to a method) and declare an event (which wraps a delegate with restrictions). This is more concise and idiomatic in C#.

## Delegates: a quick refresher

A **delegate** is a type that represents a method with a specific signature. It's like a type-safe function pointer:

```csharp
// Define a delegate: "a method that takes two ints and returns nothing"
public delegate void MathOperation(int a, int b);

// Use it: a variable of type MathOperation can hold any method with that signature
MathOperation operation = Add;
operation(5, 3);  // Calls Add(5, 3)

public void Add(int a, int b)
    => Console.WriteLine($"Sum: {a + b}");
```

**Multicast delegates**: You can combine multiple methods with `+=` and `-=`:

```csharp
MathOperation operation = Add;
operation += Subtract;  // Now operation holds both Add and Subtract

operation(10, 3);
// Output:
// Sum: 13
// Difference: 7
```

**Built-in delegate types**: Instead of declaring custom delegates, use `Action<T>` (returns nothing) and `Func<T, TResult>` (returns a value):

```csharp
// Action<T>: does something, returns void
public Action<string> LogMessage = msg => Console.WriteLine($"[LOG] {msg}");
LogMessage("Hello");

// Func<T, TResult>: takes T, returns TResult
public Func<int, int> Double = x => x * 2;
var result = Double(5);  // Returns 10
```

For more details, see [Delegates](/content/glossary/delegate.md) and [Lambda expressions](/content/notes/csharp-lambda-expressions-basics.md).

## The event keyword: encapsulation and safety

A delegate field can be modified by anyone. This breaks encapsulation:

```csharp
// ❌ Public delegate: anyone can assign, overwrite, or invoke
public delegate void HealthChangedDelegate(int newHealth);

public class Player
{
    public HealthChangedDelegate HealthChanged;
}

var player = new Player();
player.HealthChanged = () => Console.WriteLine("Observer 1");

// PROBLEM: someone else can overwrite all observers!
player.HealthChanged = () => Console.WriteLine("Observer 2");  // Observer 1 is gone!

// PROBLEM: someone else can invoke the delegate
player.HealthChanged?.Invoke(50);  // Unexpected invocation from outside
```

The **event** keyword restricts this:

```csharp
// ✅ Event: only the declaring class can invoke or assign
public delegate void HealthChangedDelegate(int newHealth);

public class Player
{
    public event HealthChangedDelegate HealthChanged;
}

var player = new Player();
player.HealthChanged += () => Console.WriteLine("Observer 1");
player.HealthChanged += () => Console.WriteLine("Observer 2");

// COMPILE ERROR: "Cannot assign to event 'HealthChanged'"
player.HealthChanged = () => Console.WriteLine("Observer 3");

// COMPILE ERROR: "Cannot invoke event 'HealthChanged'"
player.HealthChanged?.Invoke(50);
```

**What `event` adds:**
- Only the declaring class can invoke the event (or assign directly).
- Outside code can only use `+=` to subscribe and `-=` to unsubscribe.
- Encapsulation: the publisher controls the invocation list.

## The standard .NET event pattern

By convention, .NET uses the `EventHandler` and `EventHandler<TEventArgs>` delegates:

```csharp
// Standard signature: (object? sender, EventArgs e)
// EventHandler is defined as:
// public delegate void EventHandler(object? sender, EventArgs e);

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

    // Event using the standard pattern
    public event EventHandler<HealthChangedEventArgs> HealthChanged;

    public int Health => _health;

    public void TakeDamage(int damage)
    {
        _health -= damage;
        OnHealthChanged(_health, damage);
    }

    // Protected virtual method: allows subclasses to override or extend the notification
    protected virtual void OnHealthChanged(int newHealth, int damageAmount)
    {
        // Raise the event safely: null-conditional operator prevents NullReferenceException
        HealthChanged?.Invoke(this, new HealthChangedEventArgs(newHealth, damageAmount));
    }
}
```

**Why this pattern?**
- **Consistency**: All .NET events follow this convention, making code predictable.
- **Sender parameter**: Observers know which object raised the event.
- **EventArgs**: Provides structured, extensible data (avoid passing too many parameters).
- **Protected virtual On***: Allows subclasses to intercept or extend the notification.

## Raising events safely

Always use the null-conditional operator (`?.`) when invoking an event:

```csharp
// ✅ Safe: nothing happens if no one is subscribed
HealthChanged?.Invoke(this, args);

// ❌ Unsafe: NullReferenceException if HealthChanged is null
HealthChanged.Invoke(this, args);  // Crashes if no subscribers
```

**Thread-safe copy** (if needed in multi-threaded code):

```csharp
// Make a copy to avoid a race condition between checking null and invoking
var healthChanged = HealthChanged;
healthChanged?.Invoke(this, args);
```

## Complete example: Player with events

```csharp
// Event args: data sent to observers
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

// Subject: publishes the event
public class Player
{
    private int _health = 100;

    public event EventHandler<HealthChangedEventArgs> HealthChanged;

    public int Health => _health;

    public void TakeDamage(int damage)
    {
        _health -= damage;
        OnHealthChanged(damage);
    }

    protected virtual void OnHealthChanged(int damageAmount)
    {
        HealthChanged?.Invoke(this, new HealthChangedEventArgs(_health, damageAmount));
    }
}

// Observers: subscribe to the event
public class HealthBar
{
    public void OnHealthChanged(object sender, HealthChangedEventArgs e)
    {
        Console.WriteLine($"[UI] Health: {e.NewHealth}");
    }
}

public class SoundEffect
{
    public void OnHealthChanged(object sender, HealthChangedEventArgs e)
    {
        Console.WriteLine($"[Sound] Ouch! Took {e.DamageAmount} damage");
    }
}

public class AchievementChecker
{
    public void OnHealthChanged(object sender, HealthChangedEventArgs e)
    {
        if (e.NewHealth <= 0)
            Console.WriteLine($"[Achievement] You are defeated!");
    }
}

// Usage: subscribe with += (method group or lambda)
var player = new Player();
var healthBar = new HealthBar();
var sound = new SoundEffect();
var achievements = new AchievementChecker();

player.HealthChanged += healthBar.OnHealthChanged;
player.HealthChanged += sound.OnHealthChanged;
player.HealthChanged += achievements.OnHealthChanged;

player.TakeDamage(30);
// Output:
// [UI] Health: 70
// [Sound] Ouch! Took 30 damage
// [Achievement] You are defeated!

// Unsubscribe with -=
player.HealthChanged -= healthBar.OnHealthChanged;
player.TakeDamage(20);
// Output:
// [Sound] Ouch! Took 20 damage
// [Achievement] You are defeated!
```

**Subscribe with method group or lambda:**

```csharp
// Method group (clean, requires a matching method signature)
player.HealthChanged += healthBar.OnHealthChanged;

// Lambda (flexible, can do inline logic)
player.HealthChanged += (sender, e) => Console.WriteLine($"Health: {e.NewHealth}");

// Both are valid; use whichever is clearer
```

## Multiple subscribers and exception handling

If one handler throws an exception, the remaining handlers in the invocation list do not run:

```csharp
public class FirstObserver
{
    public void OnHealthChanged(object sender, HealthChangedEventArgs e)
    {
        Console.WriteLine("First observer running");
        throw new InvalidOperationException("Oops!");
    }
}

public class SecondObserver
{
    public void OnHealthChanged(object sender, HealthChangedEventArgs e)
    {
        Console.WriteLine("Second observer running");  // This won't execute
    }
}

var player = new Player();
player.HealthChanged += new FirstObserver().OnHealthChanged;
player.HealthChanged += new SecondObserver().OnHealthChanged;

try
{
    player.TakeDamage(10);
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Exception: {ex.Message}");
}
// Output:
// First observer running
// Exception: Oops!
// (SecondObserver never runs)
```

**To handle exceptions safely**, wrap the invocation:

```csharp
protected virtual void OnHealthChanged(int damageAmount)
{
    if (HealthChanged != null)
    {
        foreach (var handler in HealthChanged.GetInvocationList().Cast<EventHandler<HealthChangedEventArgs>>())
        {
            try
            {
                handler(this, new HealthChangedEventArgs(_health, damageAmount));
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Handler error: {ex.Message}");
            }
        }
    }
}
```

See [Exception Handling](/content/notes/csharp-exception-handling-best-practices.md) for more details.

## Classic Observer vs Events comparison

| Aspect | Classic Observer (`IObserver`) | Events (delegates) |
|--------|---|---|
| **Code** | Interface + concrete classes | Delegates, `event` keyword, `EventArgs` |
| **Setup** | More verbose; requires interfaces | Concise, idiomatic in C# |
| **Flexibility** | Strong contract (all methods required) | Any method with matching signature |
| **Discoverability** | Interface is the contract | Event signature and `EventArgs` show what's sent |
| **Built-in .NET types** | Less common in framework | Standard across .NET (Button.Click, etc.) |
| **When to use** | Multiple behaviors per observer | Single notification with structured data |

## Sequence diagram

```mermaid
sequenceDiagram
    participant Code as Client Code
    participant Player
    participant HealthBar
    participant Sound

    Code->>HealthBar: Create instance
    Code->>Sound: Create instance
    Code->>Player: Create instance
    Code->>Player: HealthChanged += healthBar.OnHealthChanged
    Code->>Player: HealthChanged += sound.OnHealthChanged
    Code->>Player: TakeDamage(30)
    Player->>HealthBar: OnHealthChanged(this, args)
    Player->>Sound: OnHealthChanged(this, args)
    HealthBar->>HealthBar: Update UI
    Sound->>Sound: Play sound
```

## Common mistakes

- **Calling an event from outside**: The compiler prevents this, but it's a mental model error. Only the publisher should raise its own events.
- **Forgetting the null check** (`?.`): If no one is subscribed, `Invoke()` throws `NullReferenceException`.
- **Using a public delegate field instead of an event**: Allows outsiders to overwrite the invocation list (`delegate = new...()`), breaking loose coupling.
- **Infinite loops**: An event handler changes the subject, which raises the event again (see [Observer Pitfalls](/content/notes/csharp-observer-pitfalls-and-memory-leaks.md)).

## Quick recap

- **Delegate**: A type-safe reference to a method; can be combined with `+=` and `-=`.
- **Event**: A delegate wrapped with restrictions; only the declaring class can invoke.
- **Standard pattern**: `EventHandler<TEventArgs>`, custom `EventArgs`, `protected virtual On*` method.
- **Null-safe**: Use `?.Invoke()` or `delegate?.Invoke()` to avoid crashes.
- **Idiomatic**: This is how .NET handles Observer; prefer events over manual `List<IObserver>`.
- **Related**: [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md), [Delegates](/content/glossary/delegate.md), [Lambda expressions](/content/notes/csharp-lambda-expressions-basics.md).
