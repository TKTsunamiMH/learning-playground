---
term: Wrapper
fullName: Class that wraps another object to provide a different or enhanced interface
category: Software Design
tags: [pattern, wrapper, adapter, decorator, encapsulation]
date: 2026-12-09
---

## In short
A wrapper is a class that holds and delegates to another object, usually to provide a different interface, add behavior, or hide implementation details. It's a broad term that covers many design patterns: adapters, decorators, proxies, and facades are all types of wrappers.

## What it means for a C# developer
Wrapping is a fundamental technique: instead of using an object directly, you create a wrapper that provides a cleaner, safer, or different interface.

```csharp
// Raw usage: scattered, low-level calls
using var stream = System.IO.File.OpenRead("data.txt");
byte[] buffer = new byte[1024];
int bytesRead = stream.Read(buffer, 0, 1024);

// Wrapped usage: cleaner, type-safe
using var reader = new StreamReader(stream, Encoding.UTF8);
string line = reader.ReadLine();

// StreamReader is a wrapper; it wraps the low-level byte stream
// and provides a high-level text interface
```

## Common types of wrappers

### Adapter
Wraps to change interface (make incompatible interfaces work together):
```csharp
public class PaymentAdapter : IPaymentGateway
{
    private readonly LegacyPaymentService _service;
    public void Pay(decimal amount) { _service.MakeTransaction(...); }
}
```

### Decorator
Wraps to add behavior (keep interface, enhance it):
```csharp
public class EncryptingLogger : ILogger
{
    private readonly ILogger _inner;
    public void Log(string msg) { _inner.Log(Encrypt(msg)); }
}
```

### Proxy
Wraps to control access (lazy loading, caching, security):
```csharp
public class LazyDatabase : IDatabase
{
    private IDatabase _real;
    public void Query() { _real = _real ?? new RealDatabase(); _real.Query(); }
}
```

### Facade
Wraps to simplify complex subsystem:
```csharp
public class ReportFacade
{
    public void GenerateReport() { processor.Process(); formatter.Format(); }
}
```

## Examples in .NET
- `StreamReader` wraps `Stream` to provide text reading
- `StreamWriter` wraps `Stream` to provide text writing
- Logging adapters wrap third-party loggers (Serilog, NLog)
- API clients wrap `HttpClient` and JSON serialization
- Repository patterns wrap database access

## Wrapper vs direct use

| Aspect | Direct Use | Wrapper |
|--------|---|---|
| **Control** | None; use as-is | Complete; wrapper controls interaction |
| **Interface** | Whatever the class provides | Whatever the wrapper defines |
| **Behavior** | Only what class does | Class behavior plus wrapper logic |
| **Testing** | Need the real object | Can inject a fake wrapper |
| **Coupling** | Direct dependency | Depends on wrapper interface |

## Related terms
- [Adapter pattern](/glossary/adapter-pattern) (wraps to change interface)
- [Decorator pattern](/glossary/decorator-pattern) (wraps to add behavior)
- [Proxy pattern](/glossary/proxy-pattern) (wraps to control access)
- [Facade pattern](/glossary/facade-pattern) (wraps to simplify)
- [Composition](/glossary/composition) (how wrappers work)
- [Encapsulation](/glossary/composition) (wrappers hide implementation)

## Learn more
- [Adapter Pattern Basics](/content/notes/csharp-adapter-pattern-basics.md) – One type of wrapper
- [Adapter Implementation](/content/notes/csharp-adapter-implementation.md) – How to build a wrapper
- [Adapters in .NET](/content/notes/csharp-adapters-in-dotnet.md) – Real-world wrapper examples
