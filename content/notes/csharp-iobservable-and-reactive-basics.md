---
title: IObservable and Reactive Basics in C#
topic: C#
tags: [csharp, observer, reactive, iobservable, streams, async]
date: 2026-12-04
---

# IObservable and Reactive Basics in C#

The .NET Framework provides built-in interfaces for a push-based observer pattern: **`IObservable<T>`** and **`IObserver<T>`**. These are more sophisticated than events, supporting error handling, completion, and streams of data. They form the foundation of **Reactive Extensions (Rx.NET)**, a powerful library for composing asynchronous and event-driven programs.

## The built-in observer interfaces

```csharp
// What IObservable<T> must implement:
public interface IObservable<out T>
{
    // Returns an IDisposable that the subscriber can dispose to unsubscribe
    IDisposable Subscribe(IObserver<T> observer);
}

// What IObserver<T> must implement:
public interface IObserver<in T>
{
    // Called when new data arrives
    void OnNext(T value);

    // Called when an error occurs
    void OnError(Exception error);

    // Called when the stream completes successfully
    void OnCompleted();
}
```

**Three methods for different scenarios:**
- `OnNext(value)`: Pushes the next item in the stream.
- `OnError(error)`: Signals an error; no more items will arrive.
- `OnCompleted()`: Signals that the stream ended successfully; no more items will arrive.

## A minimal, correct example

```csharp
// Implement IObservable<T>: a temperature sensor
public class TemperatureSensor : IObservable<double>
{
    private List<IObserver<double>> _observers = new();

    public IDisposable Subscribe(IObserver<double> observer)
    {
        _observers.Add(observer);
        
        // Return an IDisposable so the observer can unsubscribe
        return new Subscription(_observers, observer);
    }

    // Raise a temperature reading
    public void ReportTemperature(double temperature)
    {
        foreach (var observer in _observers)
        {
            observer.OnNext(temperature);
        }
    }

    // Signal an error
    public void ReportError(Exception error)
    {
        foreach (var observer in _observers)
        {
            observer.OnError(error);
        }
    }

    // Signal completion
    public void Complete()
    {
        foreach (var observer in _observers)
        {
            observer.OnCompleted();
        }
    }

    // Helper: handles unsubscription
    private class Subscription : IDisposable
    {
        private readonly List<IObserver<double>> _observers;
        private readonly IObserver<double> _observer;

        public Subscription(List<IObserver<double>> observers, IObserver<double> observer)
        {
            _observers = observers;
            _observer = observer;
        }

        public void Dispose()
        {
            _observers.Remove(_observer);
        }
    }
}

// Implement IObserver<T>: a simple observer that prints temperatures
public class TemperatureLogger : IObserver<double>
{
    private readonly string _name;

    public TemperatureLogger(string name)
        => _name = name;

    public void OnNext(double value)
        => Console.WriteLine($"[{_name}] Temperature: {value}°C");

    public void OnError(Exception error)
        => Console.WriteLine($"[{_name}] Error: {error.Message}");

    public void OnCompleted()
        => Console.WriteLine($"[{_name}] Measurement complete");
}

// Usage:
var sensor = new TemperatureSensor();
var logger1 = new TemperatureLogger("Logger1");
var logger2 = new TemperatureLogger("Logger2");

// Subscribe
using var sub1 = sensor.Subscribe(logger1);
using var sub2 = sensor.Subscribe(logger2);

sensor.ReportTemperature(20.5);
sensor.ReportTemperature(21.0);

// Unsubscribe by disposing
sub1.Dispose();

sensor.ReportTemperature(21.5);  // Only logger2 receives this

sensor.Complete();
// Output:
// [Logger1] Temperature: 20.5°C
// [Logger2] Temperature: 20.5°C
// [Logger1] Temperature: 21.0°C
// [Logger2] Temperature: 21.0°C
// [Logger2] Temperature: 21.5°C
// [Logger1] Measurement complete
// [Logger2] Measurement complete
```

**Key point**: Dispose the returned `IDisposable` to unsubscribe cleanly.

## Push-based streams vs pull-based IEnumerable<T>

| Aspect | IObservable<T> (push) | IEnumerable<T> (pull) |
|--------|---|---|
| **Flow control** | Producer (observable) decides when to send data | Consumer (enumerator) decides when to request data |
| **Arrival** | Data arrives asynchronously; observer waits | Consumer pulls in a loop; blocking until data ready |
| **Typical use** | UI events, sensor readings, real-time streams | Queryable collections, in-memory lists |
| **Backpressure** | Harder to implement (producer may overwhelm observer) | Natural (consumer only pulls what it needs) |
| **Completion signal** | Yes (`OnCompleted`) | Implicit (enumeration ends) |
| **Error signal** | Yes (`OnError`) | Exceptions thrown |

For more details, see [LINQ Basics](/content/notes/csharp-linq-basics.md).

## Reactive Extensions (Rx.NET)

**Rx.NET** (`System.Reactive` NuGet package) provides a rich library of operators over `IObservable<T>`, similar to LINQ for `IEnumerable<T>`:

```csharp
// (Pseudocode example; not guaranteed to match exact current API)

// Apply Where, Select, Throttle, etc.
var subscription = sensor
    .Where(temp => temp > 20)      // Filter: only temps above 20
    .Select(temp => temp * 1.8 + 32)  // Transform: Celsius to Fahrenheit
    .Throttle(TimeSpan.FromSeconds(1))  // Rate limit: at most 1 per second
    .Subscribe(
        onNext: temp => Console.WriteLine($"Filtered: {temp}°F"),
        onError: err => Console.WriteLine($"Error: {err}"),
        onCompleted: () => Console.WriteLine("Done")
    );
```

**When Rx.NET is useful:**
- UI input streams (mouse events, keyboard, search boxes).
- Sensor or IoT data streams.
- Real-time dashboards or monitoring.
- Complex event chains with timing, filtering, and aggregation.

**When it may be overkill:**
- Simple one-off subscriptions; use events instead.
- Already-simple, non-reactive code.
- Team unfamiliar with functional reactive concepts.

**For current API details, see the [Rx.NET documentation](https://github.com/ReactiveX/RxDotNet).**

## Channels and async streams

Modern .NET alternatives for producer/consumer scenarios:

- **`System.Threading.Channels`** (`Channel<T>`): Fast, low-allocation channel for passing data between threads.
- **`IAsyncEnumerable<T>`**: Asynchronous pull-based iterator (like `IEnumerable<T>` but awaitable).

```csharp
// IAsyncEnumerable<T> example (pulling data asynchronously)
public async IAsyncEnumerable<int> GenerateNumbers()
{
    for (int i = 0; i < 5; i++)
    {
        await Task.Delay(100);
        yield return i;
    }
}

// Usage: await foreach
await foreach (var num in GenerateNumbers())
{
    Console.WriteLine(num);
}
```

These are lighter-weight alternatives when you don't need the full power of Rx.NET.

## Flowchart

```mermaid
flowchart LR
    A["IObservable&lt;T&gt;"] -->|OnNext| B["IObserver&lt;T&gt;"]
    A -->|OnError| B
    A -->|OnCompleted| B
    B --> C["Observer reacts"]
    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#f3e5f5
```

## Common mistakes

- **Forgetting to dispose the subscription**: The returned `IDisposable` holds the observer in the subject's list. If you don't dispose, the observer lives longer than expected (memory leak).
  ```csharp
  // ❌ Subscription is never disposed
  sensor.Subscribe(logger);
  
  // ✅ Dispose when done
  using var sub = sensor.Subscribe(logger);
  ```

- **Ignoring `OnError`**: If the observable sends an error and no `OnError` handler is defined, exceptions may be silently swallowed or surface unexpectedly. Always implement `OnError` or handle it in Rx.NET:
  ```csharp
  // ❌ Error ignored
  observable.Subscribe(onNext: x => Console.WriteLine(x));
  
  // ✅ Handle errors
  observable.Subscribe(
      onNext: x => Console.WriteLine(x),
      onError: err => Console.WriteLine($"Error: {err}")
  );
  ```

- **Not completing**: If an observable never calls `OnCompleted`, observers may wait indefinitely. Always signal completion for finite streams.

## Quick recap

- **IObservable<T> and IObserver<T>**: Built-in interfaces for push-based observation with three signals: `OnNext`, `OnError`, `OnCompleted`.
- **IDisposable subscription**: Returned by `Subscribe()`; dispose to unsubscribe.
- **Rx.NET**: Powerful library for composing observables with LINQ-like operators (Where, Select, Throttle, Merge, etc.).
- **When to use**: Real-time streams, complex event chains, asynchronous data flows.
- **Alternatives**: Events (simpler), Channels, async/await (modern, simpler).
- **Related**: [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md), [Events and Delegates](/content/notes/csharp-events-and-delegates.md), [LINQ Basics](/content/notes/csharp-linq-basics.md).
