---
term: Anti-corruption layer
fullName: Boundary or adapter that isolates clean domain code from messy or legacy concerns
category: Architecture
tags: [ddd, domain-driven-design, pattern, architecture, adapter]
date: 2026-12-09
---

## In short
An anti-corruption layer (ACL) is a boundary or set of adapters that isolates your clean domain code from messy external sources: legacy code, third-party APIs, or systems with poor design. It translates from the external system's model to your domain model, preventing corruption of your business logic.

## What it means for a C# developer
When integrating legacy code or third-party services, don't let their design spread into your domain. Instead, create adapters (the anti-corruption layer) that translate their messy interfaces into clean domain interfaces.

```csharp
// Legacy system with global state and poor design
public static class LegacyUserService
{
    public static bool AddUser(string fullCsv) { ... }  // Returns bool, takes CSV string
    public static string GetUser(int id) { ... }  // Returns CSV, throws on error
}

// Anti-corruption layer: adapter that translates to clean domain
public class LegacyUserAdapter : IUserRepository
{
    public void CreateUser(User user)
    {
        // Adapt domain model to legacy API
        string csv = $"{user.Name},{user.Email}";
        LegacyUserService.AddUser(csv);
    }

    public User GetUser(int id)
    {
        // Adapt legacy API to domain model
        string csv = LegacyUserService.GetUser(id);
        var parts = csv.Split(',');
        return new User { Name = parts[0], Email = parts[1] };
    }
}

// Domain code is clean; never sees the legacy mess
public class UserService
{
    private readonly IUserRepository _repository;  // Depends on clean interface

    public UserService(IUserRepository repository)
        => _repository = repository;

    public void RegisterUser(User user)
    {
        _repository.CreateUser(user);  // Clean, type-safe
    }
}
```

## Why it matters
- **Domain isolation**: Business logic stays clean and doesn't depend on legacy concerns.
- **Testability**: Domain code tests don't need the legacy system; inject a fake adapter.
- **Migration path**: When you're ready to replace the legacy system, only the ACL changes.
- **Communication**: Separates "this is how we want it" (domain) from "this is how the legacy system works" (ACL).

## From Domain-Driven Design (DDD)
In DDD terms, an anti-corruption layer is a **boundary adapter** that sits at the edge of your bounded context. It prevents external models from leaking into your domain model and corrupting your business logic.

## Relationship to design patterns
- **Anti-corruption layer**: The architectural concept (boundary, isolation).
- **Adapter pattern**: The technical implementation (class that translates interfaces).

An anti-corruption layer is usually implemented as one or more adapters.

## Examples
- Wrapping a legacy database with a modern ORM and repository interface
- Isolating calls to an external payment provider behind a clean gateway interface
- Creating typed API clients that hide REST/JSON details behind a domain interface
- Adapting a third-party search engine API to your domain's search interface

## Common locations in a solution
Anti-corruption layer typically lives in the **infrastructure layer**, separate from domain code:

```
Domain/           (business logic, clean interfaces)
  IUserRepository.cs
  User.cs

Infrastructure/   (adapters, the ACL)
  LegacyUserAdapter.cs
  LegacyUserService.cs  (reference to legacy, isolated here)

Application/      (business services; uses domain)
  UserService.cs
```

## Related terms
- [Adapter pattern](/glossary/adapter-pattern) (the implementation technique)
- [Bounded context](/glossary/design-pattern) (the domain it protects)
- [Design pattern](/glossary/design-pattern) (broader category)
- [Composition](/glossary/composition) (how adapters work)
- [Dependency injection](/glossary/dependency-injection-di) (how to inject adapters)

## Learn more
- [Adapters in .NET](/content/notes/csharp-adapters-in-dotnet.md) – Anti-corruption layer concept with examples
- [Adapter Pattern Basics](/content/notes/csharp-adapter-pattern-basics.md) – The technical implementation
- [Project Structure](/content/notes/dotnet-project-structure.md) – Where to place the ACL in a solution
- [What Dependency Injection Is and Why](/content/notes/di-what-and-why.md) – How to inject adapters
