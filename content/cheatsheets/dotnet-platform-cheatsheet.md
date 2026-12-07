---
title: .NET Platform Cheatsheet
topic: .NET
tags: [.net, platform, cheatsheet, quick-reference]
date: 2026-12-07
---

# .NET Platform Cheatsheet

Quick reference for .NET platform components, build workflow, and common tasks.

## Platform architecture

| Component | Purpose | Runs where |
| --- | --- | --- |
| **SDK** | Build tools: compiler (Roslyn), MSBuild, dotnet CLI | Dev machine only |
| **CLR (Runtime)** | Executes code: JIT, GC, type safety, exceptions | Dev and servers |
| **BCL** (Base Class Library) | Built-in namespaces: `System.*`, collections, LINQ, IO | With runtime |
| **App Frameworks** | High-level building blocks: ASP.NET Core, EF Core, Blazor, MAUI | With runtime |

## Compilation flow

```
Source (.cs) → Roslyn Compiler → IL + Metadata (.dll/.exe) → JIT → Machine Code → CPU
```

## .NET Framework vs .NET (5+)

| Aspect | .NET Framework | .NET 5+ |
| --- | --- | --- |
| Platforms | Windows only | Windows, Linux, macOS, etc. |
| Open source | No | Yes |
| New features | Ended | Yes, yearly releases |
| Legacy code | Still used | Modern standard |

## Target Framework Monikers (TFM)

```
net10.0            → .NET 10 (latest LTS)
net8.0             → .NET 8 (LTS)
net6.0             → .NET 6 (LTS)
net48              → .NET Framework 4.8 (old)
netstandard2.0     → .NET Standard 2.0 (libraries)
net10.0-windows    → .NET 10, Windows-specific features
```

Set in `.csproj`: `<TargetFramework>net10.0</TargetFramework>`

## Minimal .csproj example

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <OutputType>Exe</OutputType>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="../Core/Core.csproj" />
  </ItemGroup>
</Project>
```

**Key settings:**
- `<Sdk>`: Project template (`Microsoft.NET.Sdk`, `.Web`, `.WindowsDesktop`).
- `<TargetFramework>`: .NET version.
- `<OutputType>`: `Exe` (app) or `Lib` (library).
- `<Nullable>`: `enable` for null-safety checking.
- `<ImplicitUsings>`: Auto-include common namespaces.

## Project structure

```
MyApp.Api/
├── MyApp.Api.csproj         ← Project file
├── Program.cs               ← Entry point
├── appsettings.json         ← Config
├── appsettings.Development.json  ← Dev overrides
├── Properties/launchSettings.json ← Local run config
├── bin/                     ← Build output (Git: ignore)
├── obj/                     ← Intermediates (Git: ignore)
└── Controllers/
```

Add to `.gitignore`: `bin/`, `obj/`, `*.user`, `.vs/`, `.vscode/`

## Application types (dotnet new templates)

| Type | Template | Purpose |
| --- | --- | --- |
| Console app | `console` | Scripts, CLI tools |
| Class library | `classlib` | Reusable code |
| Web API | `webapi` | REST backend |
| MVC | `mvc` | Server-rendered HTML |
| Razor Pages | `razorpages` | Lightweight web app |
| Blazor Web App | `blazor` | Interactive UI (C# in browser) |
| Worker Service | `worker` | Background service |
| xUnit Test | `xunit` | Unit tests |

```bash
dotnet new list              # List all templates
dotnet new webapi -n MyApi   # Create Web API
```

## Build & Run commands

| Command | What it does | Output |
| --- | --- | --- |
| `dotnet build` | Compile and link | `bin/Debug/net10.0/` |
| `dotnet run` | Build + execute | Console output |
| `dotnet test` | Run test projects | Test results |
| `dotnet publish` | Optimized package for deployment | `bin/Release/net10.0/publish/` |
| `dotnet watch run` | Auto-rebuild on file changes | Live reload |
| `dotnet --version` | Show SDK version | Version string |

**Examples:**

```bash
dotnet build
dotnet run
dotnet build --configuration Release
dotnet publish --configuration Release -o ./publish
dotnet watch run                 # Hot reload during dev
```

## Publish options

| Option | Produces | Server needs | File size |
| --- | --- | --- | --- |
| **Framework-dependent** (default) | App only | .NET runtime | Small (~10 MB) |
| **Self-contained** (`--self-contained`) | App + runtime | Nothing | Larger (~100+ MB) |
| **Single-file** (`-p:PublishSingleFile=true`) | One .exe/.dll | Runtime (if FDD) | Varies |
| **Trimmed** (`-p:PublishTrimmed=true`) | Unused code removed | Same as option above | Smaller |
| **Native AOT** (`-p:PublishAot=true`) | Native executable | Nothing | Larger, instant startup |

**Publish self-contained for Linux x64:**

```bash
dotnet publish --configuration Release \
    --self-contained \
    --runtime linux-x64 \
    -o ./publish
```

**Common runtime identifiers:** `win-x64`, `linux-x64`, `osx-arm64`, etc.

## NuGet package management

| Command | Purpose |
| --- | --- |
| `dotnet add package Serilog` | Add a package |
| `dotnet remove package Serilog` | Remove a package |
| `dotnet restore` | Download packages |
| `dotnet list package` | List installed packages |
| `dotnet list package --outdated` | Show outdated packages |

`.csproj` entry for packages:

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.EntityFrameworkCore" Version="8.0.0" />
</ItemGroup>
```

## Configuration sources (priority order)

1. `appsettings.json` (default, committed to Git)
2. `appsettings.{Environment}.json` (overrides, e.g., Development, Production)
3. User secrets (`dotnet user-secrets`)
4. Environment variables
5. Command-line args (highest priority)

**Example reading config:**

```csharp
// Inject IConfiguration
var connStr = config["Database:ConnectionString"];

// Or use IOptions<T> for type safety
var dbOptions = options.Value; // from IOptions<DatabaseOptions>
```

## Log levels

| Level | Use for | Config |
| --- | --- | --- |
| **Trace** | Detailed diagnostic | Rarely used |
| **Debug** | Development info | Development only |
| **Information** | Normal events | Default; "Order created" |
| **Warning** | Unexpected situations | Cache miss, deprecated API |
| **Error** | Errors (app continues) | DB timeout, API error |
| **Critical** | Severe errors | Out of memory |
| **None** | Disable logging | Rarely used |

**Structured logging (use parameterized placeholders):**

```csharp
// ✓ Good
_logger.LogInformation("User {UserId} logged in", userId);

// ❌ Bad (string interpolation, loses structure)
_logger.LogInformation($"User {userId} logged in");
```

## Common problems and fixes

| Problem | Cause | Fix |
| --- | --- | --- |
| `Command not found: dotnet` | .NET SDK not installed | Install from dotnet.microsoft.com |
| `TargetFramework version not installed` | SDK for TFM missing | Install matching SDK version |
| `Package X not found` | Needs `dotnet restore` | Run `dotnet restore` before build |
| `Circular project reference` | A → B → A | Refactor shared code into C |
| `Secrets in repo` | Committed `appsettings.json` with keys | Use `dotnet user-secrets` locally |
| `Build fails on CI` | Different SDK versions | Ensure CI has matching SDK; use global.json |
| `App runs slow` | Debug build in production | Always publish Release: `--configuration Release` |
| `Missing runtime on server** | Deployed FDD app to server without .NET | Use `--self-contained` or install .NET on server |

## Useful global.json (pins SDK version)

```json
{
  "sdk": {
    "version": "10.0.0",
    "rollForward": "latestFeature"
  }
}
```

Place in repo root; ensures all dev machines use the same SDK version.

## User secrets for local dev

```bash
dotnet user-secrets init                      # First time
dotnet user-secrets set "ApiKey" "my-secret"  # Store secret
dotnet user-secrets list                      # View all
dotnet user-secrets remove "ApiKey"           # Remove
```

Secrets stored outside repo; never committed. Configuration merges them at runtime.

## Quick CLI reference

| Task | Command |
| --- | --- |
| Check versions | `dotnet --info` |
| List SDKs | `dotnet --list-sdks` |
| List runtimes | `dotnet --list-runtimes` |
| Create solution | `dotnet new sln -n MyApp` |
| Create project | `dotnet new webapi -n MyApi` |
| Add to solution | `dotnet sln add MyApi/MyApi.csproj` |
| Reference another project | `dotnet add reference ../Core/Core.csproj` |
| View help | `dotnet build --help` |

---

**Link to .NET CLI Cheatsheet** for the complete command list: [.NET CLI Cheatsheet](/cheatsheets/dotnet-cli.md)

**Link to .NET notes** for deeper explanations:
- [What is .NET?](/notes/dotnet-what-is-dotnet)
- [Versions and history](/notes/dotnet-versions-and-history)
- [Project structure](/notes/dotnet-project-structure)
- [Build, run, and publish](/notes/dotnet-build-run-and-publish)
