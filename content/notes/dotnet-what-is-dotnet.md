---
title: What is .NET?
topic: .NET
tags: [dotnet, platform, overview, sdk, runtime]
date: 2026-12-07
---

## Overview

.NET is a free, open-source, cross-platform platform for building many kinds of applications with C#, F#, and Visual Basic. Whether you're building web APIs, desktop applications, mobile apps, cloud services, games, or IoT solutions, .NET provides a unified ecosystem with consistent tooling, libraries, and best practices.

## The main parts of .NET

| Part | Purpose | Runs where |
| --- | --- | --- |
| **SDK** (Software Development Kit) | Tools to build: compiler (Roslyn), dotnet CLI, MSBuild | Development machine only |
| **Runtime** (CLR) | Executes your app: garbage collector, JIT compiler, type safety | Development and servers |
| **Base Class Library (BCL)** | Built-in namespaces: `System.*`, collections, IO, LINQ, networking | Runs with the runtime |
| **App Frameworks** | High-level building blocks on top of BCL: ASP.NET Core, EF Core, Blazor, MAUI, WPF, WinForms | Varies by framework |

The layered model means your code uses frameworks, which use the BCL, which the runtime executes on the operating system.

## C# vs .NET: A common beginner confusion

- **C#** is a *programming language* (similar to Java or Python).
- **.NET** is the *platform* on which C# runs (the runtime, libraries, tools, and frameworks).

You can also use F# or Visual Basic on the .NET platform, but C# is by far the most common.

## SDK vs Runtime: What goes where

| Component | Dev machine | Server |
| --- | --- | --- |
| **SDK** | ✓ Needed to build and test | ✗ Not needed |
| **Runtime** | Usually included with SDK | ✓ Required to run your app |

**Check what you have installed:**

```bash
dotnet --info
# Shows installed SDKs and runtimes

dotnet --list-sdks
# Lists all SDKs

dotnet --list-runtimes
# Lists all runtimes
```

If you install only the runtime, `dotnet build` won't work because the compiler is part of the SDK.

## Why .NET for a full stack developer

- **One language for the whole stack**: C# for backend APIs, frontend (Blazor or React with TypeScript), unit tests, and automation tools.
- **Strong typing**: Errors caught at compile time, not runtime.
- **Performance**: JIT compilation and garbage collection tuned for real-world workloads; competitive with Java and Go.
- **Cloud integration**: Azure is built on .NET; native integrations with Azure services.
- **Rich tooling**: Visual Studio, Rider, or VS Code with the C# extension offer fast development.
- **Mature ecosystem**: Thousands of libraries, frameworks, and community examples.

## Mermaid diagram: Layered view of .NET

```mermaid
graph TD
    A["Your C# Code"] --> B["App Frameworks<br/>ASP.NET Core, EF Core, Blazor, MAUI"]
    B --> C["Base Class Library<br/>System.*, Collections, LINQ, IO"]
    C --> D["Runtime / CLR<br/>Garbage Collector, JIT, Type Safety"]
    D --> E["Operating System<br/>Windows, Linux, macOS"]
    
    style A fill:#e1f5ff
    style B fill:#b3e5fc
    style C fill:#81d4fa
    style D fill:#4fc3f7
    style E fill:#29b6f6
```

## Common mistakes

1. **Thinking the runtime includes build tools**: It doesn't. You need the SDK on your dev machine to run `dotnet build`.
2. **Confusing .NET Framework with .NET**: .NET Framework (Windows-only, old) is not the same as .NET 5+ (cross-platform, modern).
3. **Installing only the runtime on a server and expecting to build there**: Build on your dev machine, then deploy the published output.

## Quick recap

- .NET is a free, open-source, cross-platform platform.
- It includes an SDK (for development), a runtime (for execution), libraries (BCL), and frameworks (ASP.NET Core, EF Core, etc.).
- C# is the language; .NET is the platform where it runs.
- The SDK has the compiler and tools; the runtime executes your code.
- One language, many application types: web, desktop, mobile, cloud, games, IoT.
