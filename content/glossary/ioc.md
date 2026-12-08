---
term: IoC
fullName: Inversion of Control
category: Backend & .NET
tags: [architecture, patterns, di]
date: 2026-10-29
---

## In short
Inversion of Control (IoC) is the principle that moves control of object creation or flow to a framework or caller instead of the class itself.

## What it means for a .NET Full Stack developer
DI in ASP.NET Core is one concrete way to apply IoC. The container creates services and resolves constructor dependencies, while application classes consume them. IoC is broader than DI; frameworks, callbacks, and event systems can also apply it.

## Example
Scenario: Controller dependencies are created by the DI container, not by `new` calls in the controller.

## Related terms
- [Dependency Injection (DI)](/glossary/dependency-injection-di)
- [ASP.NET Core](/glossary/aspnet-core)
- [SOLID](/glossary/solid)

