---
title: .NET Project Structure
topic: .NET
tags: [project, csproj, solution, structure, namespaces]
date: 2026-12-07
---

## Overview

A .NET project is defined by a `.csproj` file (an XML descriptor). One or more projects are grouped in a solution (`.sln`). Understanding the project structure, file layout, and configuration helps you navigate codebases and configure projects correctly.

## Solution vs Project

- **Solution (`.sln`)**: A container that groups related projects. Contains a list of projects and build configurations, but no code itself.
- **Project (`.csproj`)**: An XML file that describes how to build a single component (a library, app, or test suite). It lists source files, dependencies, and compiler settings.

**Typical multi-project solution layout:**

```
MyCompany.ShoppingApp/
├── MyCompany.ShoppingApp.sln
├── src/
│   ├── MyCompany.ShoppingApp.Api/
│   │   └── MyCompany.ShoppingApp.Api.csproj
│   ├── MyCompany.ShoppingApp.Core/
│   │   └── MyCompany.ShoppingApp.Core.csproj
│   └── MyCompany.ShoppingApp.Infrastructure/
│       └── MyCompany.ShoppingApp.Infrastructure.csproj
└── tests/
    ├── MyCompany.ShoppingApp.Api.Tests/
    │   └── MyCompany.ShoppingApp.Api.Tests.csproj
    └── MyCompany.ShoppingApp.Core.Tests/
        └── MyCompany.ShoppingApp.Core.Tests.csproj
```

This layered structure separates API, business logic (Core/Domain), data access (Infrastructure), and tests.

## Anatomy of a .csproj file

A minimal modern (SDK-style) `.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <OutputType>Exe</OutputType>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="../MyApp.Core/MyApp.Core.csproj" />
  </ItemGroup>
</Project>
```

**Key elements:**

- **`<Sdk>`**: Which project template to use (`Microsoft.NET.Sdk` for libraries, `Microsoft.NET.Sdk.Web` for ASP.NET Core, `Microsoft.NET.Sdk.WindowsDesktop` for WPF/WinForms).
- **`<TargetFramework>`**: The .NET version this project targets (`net10.0`).
- **`<OutputType>`**: `Exe` for console apps, `Lib` for libraries (default if omitted).
- **`<Nullable>`**: `enable` turns on nullable reference type checking (see [null safety notes](/glossary/index) for details).
- **`<ImplicitUsings>`**: `enable` auto-includes common namespaces (like `System`, `System.Collections.Generic`) so you don't have to `using` them every file.
- **`<PackageReference>`**: External NuGet packages.
- **`<ProjectReference>`**: Other projects in the solution.

## Project files and folders

After you create a project, here's what you'll see:

```
MyApp.Api/
├── MyApp.Api.csproj         ← Project definition
├── Program.cs               ← Entry point (web apps) or Main method (console)
├── appsettings.json         ← Configuration (database, logging, etc.)
├── appsettings.Development.json  ← Dev-only overrides
├── Properties/
│   └── launchSettings.json  ← Local run configs (VS/Rider settings)
├── bin/                     ← Build output (ignored by Git)
├── obj/                     ← Build intermediates (ignored by Git)
├── Controllers/
│   └── OrdersController.cs
└── Models/
    └── Order.cs
```

- **`bin/` and `obj/`**: Build artifacts. Add to `.gitignore` (see the [Git note](/glossary/git)).
- **`Properties/launchSettings.json`**: Local development settings (port, environment variables). Never commit secrets here.
- **`appsettings.json`**: Runtime configuration (see the [configuration note](/notes/dotnet-configuration-and-logging)).

## Program.cs and entry points

Modern .NET uses **top-level statements** to simplify the entry point:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

This is equivalent to the old `Program` class with a `Main` method, but cleaner. The file is still named `Program.cs`.

## Namespaces

**File-scoped namespaces** (modern, recommended):

```csharp
namespace MyApp.Api.Controllers;

public class OrdersController { }
```

**Block-scoped namespaces** (older style, still valid):

```csharp
namespace MyApp.Api.Controllers
{
    public class OrdersController { }
}
```

Namespace hierarchy often mirrors the folder structure: a file in `Controllers/` uses `namespace MyApp.Api.Controllers;`.

## Nullable reference types

When you set `<Nullable>enable</Nullable>`, C# enforces null safety:

```csharp
string name = null; // ⚠️ Warning: null is not safe
string? nullable = null; // ✓ OK; explicitly nullable
```

The `?` after the type means "this can be null." Without it, the compiler warns you if you try to assign null. This prevents `NullReferenceException` at runtime (see [null safety notes](/glossary/index) for details).

## Project references and circular dependencies

Add a reference to another project:

```bash
cd MyApp.Api
dotnet add reference ../MyApp.Core/MyApp.Core.csproj
```

This creates a `<ProjectReference>` in the `.csproj`. Build order is automatic: if `Api` depends on `Core`, `Core` builds first.

**Circular references are forbidden**:
- `Api` → `Core` ✓
- `Core` → `Api` ✗ (error; breaks the dependency graph)

If you have circular logic, refactor into a third, shared project, or move shared types into one of the existing projects.

## Mermaid diagram: Layered project dependencies

```mermaid
graph TD
    subgraph "Presentation"
        API["MyApp.Api<br/>(Controllers, Models)"]
    end
    
    subgraph "Business Logic"
        CORE["MyApp.Core<br/>(Services, Entities)"]
    end
    
    subgraph "Data Access"
        INFRA["MyApp.Infrastructure<br/>(DbContext, Repositories)"]
    end
    
    subgraph "Tests"
        TESTS["MyApp.Core.Tests<br/>(Unit tests)"]
    end
    
    API -->|ProjectReference| CORE
    CORE -->|ProjectReference| INFRA
    TESTS -->|ProjectReference| CORE
    
    style API fill:#e1f5ff
    style CORE fill:#b3e5fc
    style INFRA fill:#81d4fa
    style TESTS fill:#ffe0b2
```

## Common mistakes

1. **Committing `bin/` and `obj/` to Git**: Add them to `.gitignore`. They are build artifacts, not source.
2. **Creating circular project references**: Breaks the build. Refactor shared logic into a third project if needed.
3. **Targeting different TFMs across projects**: If `Api` targets `net10.0` and `Core` targets `net8.0`, the build fails. Keep TFMs aligned in a solution.
4. **Storing secrets in `appsettings.json`**: Use `dotnet user-secrets` for local development or environment variables in production.

## Quick recap

- A solution (`.sln`) groups projects; each project (`.csproj`) describes how to build one component.
- The `.csproj` is XML with settings like `TargetFramework`, `Nullable`, dependencies, and references.
- `Program.cs` is the entry point; use top-level statements for cleaner code.
- `bin/` and `obj/` are build artifacts and should be ignored by Git.
- Project references define build order; circular references are forbidden.
- Namespaces typically mirror folder structure for clarity.
