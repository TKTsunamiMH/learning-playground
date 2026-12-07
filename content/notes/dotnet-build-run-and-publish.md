---
title: .NET Build, Run, and Publish
topic: .NET
tags: [build, run, publish, debug, release, deployment]
date: 2026-12-07
---

## Overview

The `.NET build lifecycle` has distinct stages: compile your code, optionally test it, then publish it for deployment. Each stage uses different commands and configurations. Understanding the difference between `build`, `run`, `publish`, and `watch` helps you work efficiently and avoid deployment surprises.

## dotnet build, run, publish, and watch

| Command | What it does | Output location | Use case |
| --- | --- | --- | --- |
| `dotnet build` | Compiles and links; produces `.dll` and `.exe` | `bin/Debug` or `bin/Release` | Local development; CI |
| `dotnet run` | `build` + runs the app immediately | Streams to console | Quick testing |
| `dotnet publish` | Optimized build; produces deployable files | `bin/Release/net10.0/publish/` | Server deployment, docker images |
| `dotnet watch run` | Watches files, auto-rebuilds and runs on change | `bin/Debug/` | Development with hot reload |

**Examples:**

```bash
dotnet build
# Compiles to bin/Debug/net10.0/

dotnet run
# Equivalent to: dotnet build && dotnet bin/Debug/net10.0/MyApp.dll

dotnet publish --configuration Release
# Optimizes and packages for deployment

dotnet watch run
# Monitors *.cs files; rebuilds and re-runs on save (live development)
```

(See the [.NET CLI cheatsheet](/cheatsheets/dotnet-cli) for the complete command reference.)

## Debug vs Release configurations

| Setting | Debug | Release |
| --- | --- | --- |
| **Optimizations** | Minimal (slow code, easy to debug) | Aggressive (fast code, hard to debug) |
| **Debug symbols** | Included; maps IL back to source lines | Stripped by default |
| **Conditional compilation** | `#if DEBUG` sections included | `#if DEBUG` sections excluded |
| **Performance** | Slower | Faster (sometimes 10–100x) |

**Usage:**

```bash
dotnet build                                  # Debug (default)
dotnet build --configuration Release          # Release
dotnet publish --configuration Release -o ./publish/  # Publish Release to ./publish/
```

**Conditional code:**

```csharp
#if DEBUG
    Console.WriteLine("Debug: Breaking into debugger");
    Debugger.Break();
#endif
```

## What `publish` produces

Publishing creates a deployment package:

```bash
dotnet publish --configuration Release -o ./publish/
# Output:
# ./publish/
# ├── MyApp.dll
# ├── MyApp.deps.json       (dependency manifest)
# ├── MyApp.runtimeconfig.json
# ├── appsettings.json
# └── (other assemblies and assets)
```

### Framework-dependent vs self-contained

| Type | Includes runtime | File size | Server needs |
| --- | --- | --- | --- |
| **Framework-dependent** (default) | No | Smaller (~10 MB) | .NET runtime installed |
| **Self-contained** | Yes (entire runtime) | Larger (~100+ MB) | Nothing; app is standalone |

**Publish framework-dependent:**

```bash
dotnet publish --configuration Release
# Server must have .NET 10.0 runtime
```

**Publish self-contained for Linux x64:**

```bash
dotnet publish --configuration Release -r linux-x64 --self-contained
# Includes runtime; server needs only the OS, not .NET
```

**Runtime identifiers (RID):** Specifies the target OS and architecture:
- `win-x64` – Windows 64-bit
- `linux-x64` – Linux 64-bit
- `osx-arm64` – macOS Apple Silicon
- See [docs.microsoft.com](https://docs.microsoft.com/en-us/dotnet/core/rid-catalog) for the complete list.

## Trimming and Native AOT (advanced)

### Single-file and trimming

Publish a single executable with unused code removed:

```bash
dotnet publish --configuration Release \
    -p:PublishSingleFile=true \
    -p:PublishTrimmed=true \
    -r linux-x64 --self-contained
# Produces a single MyApp executable (no separate .dll files)
# Trimmed: unused code removed (smaller file, faster startup)
```

**Trimming limitations**: Reflection breaks trimming. If your code uses `Type.GetType()` or loads plugins dynamically, you must tell the trimmer what to keep. This is why trimming is used mostly in production, not development.

### Native AOT (Ahead-of-Time)

Compile the entire app to native machine code *before* deployment:

```bash
dotnet publish --configuration Release \
    -p:PublishAot=true \
    -r linux-x64
# Produces a native executable (no runtime needed)
```

**Pros**: Instant startup, no JIT warmup, smaller memory footprint, can run in constrained environments (Azure Functions, containers).

**Cons**: Build time is longer, reflection is very limited, C# features like dynamic code generation don't work, requires careful testing.

Native AOT is an advanced feature; use it only when startup and resource usage are critical.

## Environments: Development vs Production

ASP.NET Core supports environment configuration:

| Environment | Use for | ASPNETCORE_ENVIRONMENT |
| --- | --- | --- |
| **Development** | Local machine; debug symbols on; verbose logging | `Development` |
| **Production** | Live server; minimal logging; optimized code | `Production` |
| **Staging** | Pre-production testing | `Staging` |

**Set the environment:**

```bash
# Windows
set ASPNETCORE_ENVIRONMENT=Production
dotnet MyApp.dll

# Linux/macOS
export ASPNETCORE_ENVIRONMENT=Production
./MyApp
```

**Code that respects the environment:**

```csharp
var env = builder.Environment;
if (env.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/error");
}
```

**Configuration files** (`appsettings.json` and `appsettings.{Environment}.json`):
- `appsettings.json` – Default settings for all environments.
- `appsettings.Development.json` – Dev overrides (verbose logging, localhost).
- `appsettings.Production.json` – Prod overrides (minimal logging, error reporting service).

(See the [configuration note](/notes/dotnet-configuration-and-logging) for details.)

`launchSettings.json` is **for local development only** and should never be deployed.

## Deployment targets (brief overview)

After publishing, your app can run:

- **IIS (Internet Information Services)**: Windows web server; older but widely used in enterprise.
- **Linux with reverse proxy**: Host the .exe / `dotnet app.dll` behind nginx or Apache.
- **Docker containers**: Package the published app in a container; deploy to Kubernetes, Docker Swarm, or container orchestrators.
- **Azure App Service**: Microsoft's managed web app hosting; handles scaling, SSL, and updates.
- **Azure Functions**: Serverless functions; pay per execution.

(See [deployment](/glossary/index) and [CI/CD](/glossary/ci-cd) glossary terms for context.)

## Minimal CI/CD pipeline

A typical GitHub Actions workflow (YAML, simplified):

```yaml
name: Build and Deploy
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-dotnet@v3
        with:
          dotnet-version: "10.0"
      - run: dotnet restore
      - run: dotnet build --configuration Release
      - run: dotnet test
      - run: dotnet publish --configuration Release -o ./publish
      # Deploy step (e.g., push to Azure, copy to server, etc.)
```

(See [GitHub Actions](/glossary/github-actions) for more details; this is a template only.)

## Mermaid flowchart: Build → Test → Publish → Deploy

```mermaid
flowchart LR
    A["dotnet build"] -->|Success| B["dotnet test"]
    B -->|All pass| C["dotnet publish"]
    B -->|Failures| D["Stop; fix tests"]
    C -->|Success| E["Deploy to server"]
    C -->|Size too large| F["Trim or AOT"]
    E --> G["Running app"]
    
    style A fill:#e1f5ff
    style B fill:#b3e5fc
    style C fill:#81d4fa
    style E fill:#4fc3f7
    style G fill:#c8e6c9
```

## Common mistakes

1. **Publishing a Debug build to production**: It's slow and bloated. Always use `--configuration Release`.
2. **Forgetting the runtime on the server**: Publishing framework-dependent, then deploying to a server without .NET installed. Publish self-contained or install the runtime.
3. **Storing secrets in `appsettings.json`** that is committed to Git: Use environment variables or Azure Key Vault in production.
4. **Testing only in Debug**: Debug optimizations are off; your code may behave differently in Release. Test Release builds before production.
5. **Using Native AOT without understanding its restrictions**: Limited reflection, no dynamic code generation. Test thoroughly.

## Quick recap

- `dotnet build` compiles; `dotnet run` compiles and runs; `dotnet publish` creates a deployment package.
- Debug config is for development (slow, debuggable); Release is for production (fast, optimized).
- `dotnet watch run` monitors files and auto-rebuilds, great for development.
- Publish framework-dependent (smaller, needs runtime) or self-contained (larger, standalone).
- Use `--self-contained` and `-r <RID>` to target a specific OS and architecture.
- Native AOT and trimming reduce file size and startup time but have restrictions.
- Set `ASPNETCORE_ENVIRONMENT` to control logging, error handling, and configuration.
- Always test Release builds before shipping to production.
