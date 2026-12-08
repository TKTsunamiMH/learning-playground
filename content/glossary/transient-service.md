---
term: Transient service
fullName: Transient Dependency Injection Lifetime
category: Backend & .NET
tags: [dependency-injection, lifetime, transient]
date: 2026-12-08
---

## In short
A transient service gets a new instance every time the container resolves it.

## What it means for a .NET developer
Transient is useful for lightweight, stateless services and operations that do not need to be shared.

```csharp
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
```

## Related terms
- [Service lifetime](/glossary/service-lifetime)
- [Scoped service](/glossary/scoped-service)
