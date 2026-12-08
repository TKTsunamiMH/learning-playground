---
term: Service lifetime
fullName: Dependency Injection Service Lifetime
category: Backend & .NET
tags: [dependency-injection, transient, scoped, singleton]
date: 2026-12-08
---

## In short
A service lifetime defines how long the container reuses an instance: transient, scoped, or singleton.

## What it means for a .NET developer
Transient creates a new instance per resolution, scoped creates one per scope (one HTTP request in ASP.NET Core), and singleton creates one for the application lifetime.

See [service lifetimes](/content/notes/di-service-lifetimes.md).

## Related terms
- [Transient service](/glossary/transient-service)
- [Scoped service](/glossary/scoped-service)
- [Singleton](/glossary/singleton)
