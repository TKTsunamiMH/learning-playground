---
term: TFM
fullName: Target Framework Moniker
category: Backend & .NET
tags: [versioning, project, csproj, dotnet]
date: 2026-12-07
---

## In short
A TFM is a short string that specifies which .NET version a project targets (e.g., `net10.0`, `net8.0`).

## What it means for a .NET Full Stack developer
You set the TFM in your `.csproj` file to declare which .NET version your project is built for.  
The TFM determines what APIs are available to your code and what runtime the app needs on deployment.  
Mismatched TFMs between projects (one targets `net10.0`, another `net8.0`) cause build errors.  
Package libraries often support multiple TFMs; NuGet picks the best match for your project.

## Example
```xml
<TargetFramework>net10.0</TargetFramework>
```

**Common TFMs:**
- `net10.0` – .NET 10 (latest LTS as of 2026).
- `net8.0` – .NET 8 (LTS).
- `net6.0` – .NET 6 (LTS).
- `net48` – .NET Framework 4.8 (old, Windows-only).
- `netstandard2.0` – .NET Standard (for libraries; now mostly replaced by multi-targeting).
- `net10.0-windows` – .NET 10, Windows-only (for WPF/WinForms).

**Multi-targeting** (a library supporting multiple .NET versions):
```xml
<TargetFrameworks>net10.0;net8.0;netstandard2.0</TargetFrameworks>
```

## Related terms
- [.NET](/glossary/dotnet)
- [SDK](/glossary/sdk)
- [NuGet](/glossary/nuget)
