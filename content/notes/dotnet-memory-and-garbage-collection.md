---
title: .NET Memory and Garbage Collection
topic: .NET
tags: [memory, gc, garbage-collection, stack, heap, dispose]
date: 2026-12-07
---

## Overview

.NET is a managed language: the runtime cleans up memory for you via garbage collection (GC). You don't manually `free()` memory, but you do need to understand what lives on the stack vs. the heap, how the GC works, and how to properly dispose of unmanaged resources. Poor memory practices can still create leaks even in managed code.

## Stack and Heap

**Stack:**
- Stores value types (primitives, structs) and references to objects.
- Fast, automatic cleanup when variables go out of scope.
- Limited size; oversized allocations cause `StackOverflowException`.

**Heap:**
- Stores objects (classes, arrays, strings).
- Cleaned up by the garbage collector, not automatically.
- Much larger than the stack.

**Example:**

```csharp
int number = 42;              // Stack: value directly
string name = "Alice";        // Stack: reference; Heap: "Alice" string object
var person = new Person();    // Stack: reference; Heap: Person object
```

(See the [value vs reference types note](/glossary/value-type) for more detail.)

## Garbage collection: How it works

The garbage collector periodically:

1. **Marks**: Starts from known roots (local variables, static fields, GC handles) and marks every object they reference, recursively.
2. **Sweeps**: Objects not marked are dead; their memory is freed.
3. **Compacts**: Remaining objects are moved together to reduce fragmentation (most of the time).

**You do NOT have to free memory** because the GC does this automatically. This prevents use-after-free bugs common in C/C++.

## Generations: Why most objects die young

The GC uses a generational model: objects are divided into generations 0, 1, and 2 based on how long they've survived.

| Generation | Description |
| --- | --- |
| **Gen 0** | Newly created objects; garbage collected frequently (fast). |
| **Gen 1** | Survived one GC; collected less often. |
| **Gen 2** | Long-lived objects; collected rarely. |
| **Large Object Heap (LOH)** | Objects > 85 KB; special rules (no compaction by default). |

**Why this design**: Most objects are short-lived (like loop variables, temporary collections). Gen 0 is small and fast, so full GC runs are rare. This keeps the app responsive.

```
Heap:
┌─────────────────────────────────────────┐
│ Gen 0 (small, fast)                     │
├─────────────────────────────────────────┤
│ Gen 1 (medium)                          │
├─────────────────────────────────────────┤
│ Gen 2 (large, slow)                     │
├─────────────────────────────────────────┤
│ Large Object Heap (huge objects)        │
└─────────────────────────────────────────┘
```

## IDisposable and the `using` statement

Some resources are **unmanaged**: file handles, database connections, locks, timers. The GC doesn't know how to clean them up.

For these, implement `IDisposable` and call `Dispose()` to free resources immediately:

```csharp
public class DatabaseConnection : IDisposable
{
    private IntPtr _handle; // Unmanaged resource

    public void Dispose()
    {
        // Free the unmanaged resource NOW
        if (_handle != IntPtr.Zero)
        {
            NativeMethods.CloseHandle(_handle);
            _handle = IntPtr.Zero;
        }
        GC.SuppressFinalize(this);
    }
}
```

Use the `using` statement to ensure `Dispose()` is called even if an exception occurs:

```csharp
using (var connection = new DatabaseConnection())
{
    connection.Query("SELECT * FROM Users");
} // Dispose() called here, automatically
```

Or the modern `using` declaration (available in C# 8+):

```csharp
using var connection = new DatabaseConnection();
connection.Query("SELECT * FROM Users");
// Dispose() called at the end of the scope
```

(See the [interfaces note](/glossary/interfaces) and [exception note](/glossary/exception) for more on `IDisposable` and exception handling.)

## Finalizers and why to avoid them

A finalizer is a method (destructors in C#) that runs when an object is garbage collected:

```csharp
~MyClass() { /* cleanup */ }
```

**Avoid finalizers**: They run on a separate thread, can delay GC, and are hard to debug. Use `IDisposable` instead.

Finalizers exist for backward compatibility and rare edge cases where you can't control when resources are freed.

## Memory leaks in managed code

Even though the GC cleans up automatically, you can still leak memory by holding references to objects you no longer need:

**Long-living references:**
- Static collections that grow forever: `static List<Item> _cache = new();` without cleanup.
- Event handlers not unsubscribed: See the [Observer pattern memory leak note](/glossary/memory-leak).
- Cache objects with no eviction policy.

**Example memory leak:**

```csharp
static List<string> _log = new();

public void LogMessage(string msg)
{
    _log.Add(msg); // List grows forever; never cleared
}
// Memory leak: _log holds millions of strings
```

**Fix**: Clear the cache periodically or use a time-based eviction policy.

## Performance tips

1. **Don't call `GC.Collect()`** (almost never). It stops the app and pauses all threads. The GC knows when to collect better than you do.
2. **Avoid allocations in hot code**: In tight loops (game loop, rendering loop, millions of iterations), minimize `new` calls. Reuse objects or use object pools.
3. **Be aware of LINQ performance**: LINQ queries often create temporary collections. In hot paths, use a `for` loop instead (see [LINQ note](/glossary/linq)).
4. **Dispose resources promptly**: Don't wait for the GC to free file handles; `Dispose()` immediately so other processes can access the file.

## Common mistakes

1. **Calling `GC.Collect()`** because you think the app is "leaking memory": Removes the GC's ability to optimize and usually makes performance worse.
2. **Forgetting to `Dispose()` or use `using`**: File handles, database connections, and streams pile up; the app slows down or crashes.
3. **Storing references in static collections without cleanup**: Static fields persist for the app's lifetime. If they grow unbounded, real memory leaks happen.
4. **Subscribing to events without unsubscribing**: An event handler prevents an object from being garbage collected even if it's no longer used (see [event and observer pattern notes](/glossary/event) and [memory leak](/glossary/memory-leak)).

## Mermaid diagram: Generational heap and GC phases

```mermaid
graph TD
    A["Roots: Local vars,<br/>statics, handles"] -->|Mark| B["Gen 0 objects<br/>marked"]
    B -->|Mark| C["Gen 1 objects<br/>marked"]
    C -->|Mark| D["Gen 2 objects<br/>marked"]
    D -->|Sweep| E["Unmarked objects<br/>freed"]
    E -->|Compact| F["Remaining objects<br/>moved together"]
    F -->|Result| G["Clean heap;<br/>More free space"]
    
    style A fill:#ffe0b2
    style G fill:#c8e6c9
```

## Quick recap

- Stack holds value types and references; heap holds objects.
- The garbage collector automatically frees unreferenced objects.
- Generations (0, 1, 2) optimize GC: younger objects are collected more often.
- Use `IDisposable` and `using` for unmanaged resources (files, connections).
- Avoid finalizers; use `IDisposable` instead.
- Avoid `GC.Collect()` and long-living references that cause memory leaks.
- In hot code, minimize allocations and use `Dispose()` promptly.
