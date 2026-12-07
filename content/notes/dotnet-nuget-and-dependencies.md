---
title: NuGet and Dependencies
topic: .NET
tags: [nuget, packages, dependencies, versioning, csproj]
date: 2026-12-07
---

## Overview

NuGet is the package manager for .NET. Libraries and tools are shared as packages on [nuget.org](https://nuget.org), specified in your `.csproj` file, and restored into a local cache before compilation. Understanding package management, versioning, and security is essential for building reliable applications.

## What is NuGet?

NuGet is a package repository and ecosystem:

- **Package**: A compressed file containing compiled code (`.dll`), metadata, and optional tools.
- **nuget.org**: The official public package feed (like npm for Node.js or PyPI for Python).
- **PackageReference**: The modern way to declare dependencies in the `.csproj` file (replaces the old `packages.config`).

A typical package:

```
MyLibrary.1.2.3.nupkg
├── lib/
│   ├── net10.0/
│   │   └── MyLibrary.dll
│   └── net8.0/
│       └── MyLibrary.dll
├── MyLibrary.nuspec (metadata)
└── ...
```

Packages support multiple `.NET` versions; NuGet picks the best match for your project.

## Essential NuGet commands

| Command | Purpose |
| --- | --- |
| `dotnet add package Serilog` | Add a package to the current project |
| `dotnet remove package Serilog` | Remove a package |
| `dotnet restore` | Download all packages listed in `.csproj` |
| `dotnet list package` | List installed packages |
| `dotnet list package --outdated` | Show outdated packages |
| `dotnet nuget push MyPkg.nupkg` | Publish to nuget.org (needs API key) |

**Example:**

```bash
cd MyApp.Api
dotnet add package Microsoft.EntityFrameworkCore
# Adds <PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.0" />
# to MyApp.Api.csproj

dotnet restore
# Downloads and caches Microsoft.EntityFrameworkCore and its dependencies
```

**Using Rider or Visual Studio**: Both IDEs have graphical NuGet managers (see the Tools section in the [.NET ecosystem note](/notes/dotnet-ecosystem-and-learning-path)).

## Semantic versioning basics

Packages follow semantic versioning: `Major.Minor.Patch`.

```
1.2.3
│ │ │
│ │ └─ Patch: bug fixes (backward compatible)
│ └──── Minor: new features (backward compatible)
└────── Major: breaking changes
```

**Version ranges** (in `.csproj`):

```xml
<PackageReference Include="Serilog" Version="3.0.0" />           <!-- Exact version -->
<PackageReference Include="Serilog" Version="3.*" />             <!-- Any 3.x.x -->
<PackageReference Include="Serilog" Version="[3.0, 4.0)" />      <!-- 3.0 up to (not including) 4.0 -->
```

**Pre-release packages** (alpha, beta, rc):

```xml
<PackageReference Include="Serilog" Version="4.0.0-beta.1" />
```

Pre-release versions require `--prerelease` flag or manual version change. Avoid them in production unless necessary.

## Transitive dependencies

When you add a package, it may depend on other packages. These are **transitive dependencies** and are automatically downloaded and included.

Example: You add `Microsoft.EntityFrameworkCore.SqlServer`, which depends on `Microsoft.EntityFrameworkCore`, which depends on `System.ComponentModel.Annotations`. All three are restored.

The file `obj/project.assets.json` (generated during restore) contains the full dependency tree and resolved versions. It's used by the build process and should not be manually edited.

## Package management best practices

1. **Check before adding**: Visit [nuget.org](https://nuget.org), check:
   - **Popularity**: How many weekly downloads?
   - **Maintenance**: When was the last update?
   - **License**: MIT, Apache 2.0, GPL, etc. Compatible with your project?
   - **Source code**: Is it on GitHub? Can you review it?

2. **Keep packages updated**: Run `dotnet list package --outdated` regularly and update minor/patch versions. Test before merging.

3. **Never commit secrets**: Do not put API keys, connection strings, or passwords in `appsettings.json` or any committed file. Use `dotnet user-secrets` for local dev or environment variables in production (see the [configuration note](/notes/dotnet-configuration-and-logging)).

## Typical .NET packages you'll meet

As a full stack developer, you'll encounter:

- **Microsoft.EntityFrameworkCore**: ORM for database access (see [EF Core glossary](/glossary/ef-core)).
- **Microsoft.AspNetCore.Mvc**: Core ASP.NET Core MVC features.
- **Swashbuckle.AspNetCore**: Generates OpenAPI/Swagger documentation for Web APIs.
- **xUnit** or **NUnit**: Unit testing frameworks (see [unit testing](/glossary/unit-test)).
- **Serilog**: Structured logging library (see [logging note](/notes/dotnet-configuration-and-logging)).
- **AutoMapper**: Object-to-object mapping (DTO → Entity, etc.).
- **FluentValidation**: Fluent API for validation rules.
- **Newtonsoft.Json** (Json.NET) or **System.Text.Json**: JSON serialization (the latter is built-in; Json.NET is a popular alternative).

None of these are "latest versions"—check [nuget.org](https://nuget.org) for current versions.

## The package cache and restore process

When you run `dotnet restore` or `dotnet build`:

1. NuGet reads your `.csproj` for `<PackageReference>` entries.
2. It downloads packages to the **global package cache** (default: `~/.nuget/packages/` on Linux/Mac, `%USERPROFILE%\.nuget\packages\` on Windows).
3. The cache is shared across all projects on your machine, saving disk space.
4. Each project's `obj/` folder gets a symlink or copy of needed assemblies.

You rarely need to interact with the cache directly, but it's useful to know it exists when troubleshooting.

## Mermaid flowchart: NuGet restore and build

```mermaid
flowchart LR
    A[".csproj file"] --> B["NuGet reads<br/>PackageReferences"]
    B --> C["Check global<br/>package cache"]
    C -->|Not cached| D["Download from<br/>nuget.org"]
    D --> E["Cache locally"]
    C -->|Cached| E
    E --> F["obj/ folder<br/>gets assemblies"]
    F --> G["Build succeeds"]
    
    style A fill:#e1f5ff
    style B fill:#b3e5fc
    style E fill:#81d4fa
    style G fill:#4fc3f7
```

## Common mistakes

1. **Version conflicts**: Two packages depend on incompatible versions of a third package. Run `dotnet list package` to spot this, then update packages or use a version range that satisfies both.
2. **Forgetting to restore**: If you manually edit `.csproj`, run `dotnet restore` before building.
3. **Adding the wrong package to the wrong project**: A test helper library should go in the `Tests.csproj`, not `Api.csproj`. Keeps API surface clean.
4. **Not checking package compatibility**: Adding a package that only targets `net8.0` to a `net6.0` project causes build failure. Check TFM compatibility on [nuget.org](https://nuget.org).

## Quick recap

- NuGet is .NET's package manager; packages are hosted on [nuget.org](https://nuget.org).
- Add packages with `dotnet add package`, remove with `dotnet remove package`, restore with `dotnet restore`.
- Packages are versioned semantically: Major.Minor.Patch.
- Transitive dependencies are automatically resolved and downloaded.
- Check package quality, maintenance, and license before adding.
- Never commit secrets in configuration files; use user-secrets or environment variables.
