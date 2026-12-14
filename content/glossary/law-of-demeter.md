---
term: Law of Demeter
fullName: Principle of Least Knowledge
category: Software Design
tags: [csharp, demeter, coupling, encapsulation, principle]
date: 2026-12-14
---

## In short
The **Law of Demeter** encourages an object to talk only to nearby collaborators, not to objects reached through a long chain. This reduces hidden coupling and makes changes easier to control.

## What it means for a C# developer
Avoid long navigation chains that expose implementation structure:

```csharp
// Coupled to an object chain
var zip = customer.Account.Address.ZipCode;
```

Expose the operation at the appropriate boundary instead:

```csharp
var zip = customer.CurrentShippingZipCode();
```

A facade also helps a client avoid knowing about several subsystem objects, but a facade should not exist solely to add a long forwarding wrapper.

## Related terms
- [Facade pattern](/glossary/facade-pattern)
- [Composition](/glossary/composition)
- Single Responsibility Principle
