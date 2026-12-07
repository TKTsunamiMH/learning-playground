---
title: .NET Versions and History
topic: .NET
tags: [versions, dotnet-framework, dotnet-core, tfm, lts]
date: 2026-12-07
---

## Overview

The .NET ecosystem has a history. .NET Framework (2002–Windows-only) was the original platform. .NET Core (2016–cross-platform) modernized it. Today, the unified ".NET 5 and later" is the present and future. Understanding the evolution helps when you encounter legacy code or choose a version for a new project.

## Timeline: .NET evolution

- **2002**: .NET Framework 1.0 released (Windows-only).
- **2016**: .NET Core 1.0 released (cross-platform, open-source).
- **2019**: .NET Framework and .NET Core diverge; .NET Standard (a compatibility spec) bridges them.
- **2020**: .NET 5 released; rebranded as just ".NET" (no "Core" suffix).
- **2023 onwards**: Yearly releases in November; current and future versions are ".NET 6, 7, 8, 9, 10…"

**Side note**: Mono and Xamarin were alternative runtimes for .NET, historically used for iOS/Android. Today, Blazor and MAUI are the modern choices for web and mobile.

## .NET Framework vs .NET (5+): Comparison

| Aspect | .NET Framework | .NET 5+ |
| --- | --- | --- |
| **Platforms** | Windows only | Windows, Linux, macOS, and more |
| **Open source** | No | Yes (dotnet/runtime on GitHub) |
| **Performance** | Good | Excellent (continuous improvement) |
| **Side-by-side installs** | Difficult | Easy; multiple versions coexist |
| **New features** | Ended (~2024 lifecycle) | Yes, yearly releases |
| **Where you still see it** | Legacy enterprise apps (banks, insurance) | Rarely in new projects |

**Current status**: .NET Framework enters "maintenance mode" with no new features. If you are starting a new project, use .NET 5+.

## Version numbers and release rhythm

.NET follows a predictable cadence:

- **LTS (Long-Term Support)** versions: .NET 6, 8, 10… (every other year). Supported for 3 years.
- **STS (Standard-Term Support)** versions: .NET 5, 7, 9… (the in-between years). Supported for 18 months.
- **Release schedule**: New major version every November.

For your projects, prefer LTS versions for stability (fewer breaking changes within the support window). STS versions are fine if you're comfortable upgrading annually.

**Check official support dates**: Visit [Microsoft .NET Support Policy](https://dotnet.microsoft.com/platform/support/policy) for exact end dates—they change.

## Target Framework Moniker (TFM)

A TFM is a short string that specifies which .NET version your project targets. Set it in the `.csproj` file:

```xml
<TargetFramework>net10.0</TargetFramework>
```

**Common TFMs:**

- `net10.0` – .NET 10 (latest LTS as of this writing).
- `net9.0` – .NET 9.
- `net8.0` – .NET 8 (LTS).
- `net6.0` – .NET 6 (LTS).
- `net48` – .NET Framework 4.8 (old, Windows-only).
- `netstandard2.0` – .NET Standard 2.0 (rarely used now).
- `net10.0-windows` – .NET 10 on Windows only (for Windows-specific features like WPF).

**Why it matters**: The TFM determines which APIs are available and what runtime the app needs.

**Multi-targeting**: One project can target multiple frameworks. Set `<TargetFrameworks>` (plural) with semicolons:

```xml
<TargetFrameworks>net10.0;net8.0</TargetFrameworks>
```

The build produces `.dll` files for both versions. Used mainly for libraries that need broad compatibility.

## Upgrading projects to a newer .NET version

1. **Change the TFM** in the `.csproj` file: `net8.0` → `net10.0`.
2. **Update NuGet packages** to versions compatible with the new .NET.
3. **Check breaking changes** in the [official migration guide](https://learn.microsoft.com/en-us/dotnet/core/compatibility/).
4. **Test thoroughly**: Run your test suite (`dotnet test`).
5. **Use the .NET Upgrade Assistant** (in general terms): a tool that automates many steps, though manual review is still needed.

## Mermaid timeline of .NET evolution

```mermaid
timeline
    title .NET Platform Evolution
    2002 : .NET Framework 1.0 (Windows-only)
    2016 : .NET Core 1.0 (cross-platform)
    2019 : Framework vs Core split; .NET Standard
    2020 : .NET 5 (unified platform)
    2021 : .NET 6 (LTS)
    2022 : .NET 7
    2023 : .NET 8 (LTS)
    2024 : .NET 9
    2025 : .NET 10 (LTS expected)
```

## Common mistakes

1. **Mixing up .NET Framework and .NET**: "We're on .NET 4.7" (Framework, Windows-only) is not the same as ".NET 7" (modern, cross-platform). Always clarify the version and era.
2. **Installing only the runtime and expecting `dotnet build` to work**: Build requires the SDK (which includes the compiler). The runtime alone can only *run* pre-built apps.
3. **Targeting a TFM your CI server doesn't have**: If your CI only has .NET 8 installed and you target `net10.0`, the build fails. Ensure your CI has the right SDK.
4. **Assuming all packages work with your TFM**: Check [nuget.org](https://nuget.org) for package compatibility before adding it to an older project.

## Quick recap

- .NET Framework (2002, Windows-only) is old; .NET 5+ (2020, cross-platform) is modern.
- .NET follows a yearly release cycle with LTS (3-year support) and STS (18-month support) versions.
- Target Framework Moniker (TFM) specifies the .NET version: `net10.0`, `net8.0`, etc.
- Upgrade by changing the TFM, updating packages, and testing.
- For new projects, use an LTS version (.NET 6, 8, 10…).
