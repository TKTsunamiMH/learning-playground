---
term: Chain of Responsibility
fullName: Behavioral pattern for passing a request along a chain of handlers
category: Design Pattern
tags: [csharp, chain-of-responsibility, behavioral, middleware]
date: 2026-12-10
---

## In short
Chain of Responsibility passes a request through a chain of handlers. Each handler can process the request, stop the chain, or pass it to the next handler.

## What it means for a C# developer
Use a chain when several possible handlers can decide whether they own a request. The sender does not need to know which handler will handle it.

```csharp
public abstract class RequestHandler
{
    private readonly RequestHandler? _next;

    protected RequestHandler(RequestHandler? next) => _next = next;

    public abstract bool TryHandle(Request request);

    protected bool HandleNext(Request request) =>
        _next?.TryHandle(request) ?? false;
}
```

## Example
Validation, authentication, and routing middleware can inspect an HTTP request and either handle or pass it along.

## Related terms
- [Middleware](/glossary/middleware)
- [Decorator pattern](/glossary/decorator-pattern)
- [Design pattern](/glossary/design-pattern)
