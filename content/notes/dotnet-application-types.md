---
title: .NET Application Types
topic: .NET
tags: [application-types, templates, dotnet-new, blazor, aspnet-core]
date: 2026-12-07
---

## Overview

.NET supports many application types, each with its own template, entry point, and runtime model. Choosing the right type for your project is the first step. As a full stack developer, you'll work with Web APIs, Blazor, and test projects most often, but understanding all options helps you make informed decisions.

## Common .NET application types

| Type | Purpose | Template | Runs where | Entry point |
| --- | --- | --- | --- | --- |
| **Console app** | Command-line tools, scripts, batch jobs | `console` | Windows, Linux, macOS | `Program.cs` with top-level statements or `Main` |
| **Class library** | Reusable code packaged as a `.dll` | `classlib` | Loaded by other apps | No entry point; called by other code |
| **ASP.NET Core Web API** | REST API backend | `webapi` | Windows, Linux, macOS | `Program.cs` with `WebApplication` host |
| **ASP.NET Core MVC** | Full web app (server renders HTML) | `mvc` | Windows, Linux, macOS | `Program.cs` with `WebApplication` host |
| **ASP.NET Core Razor Pages** | Lightweight web app (HTML + code-behind) | `razorpages` | Windows, Linux, macOS | `Program.cs` with `WebApplication` host |
| **Blazor Web App** | Interactive web UI (server and/or WebAssembly) | `blazor` | Server: Windows, Linux, macOS; Browser: WebAssembly | `Program.cs` or `.razor` files |
| **Blazor Server** | Server-side UI (deprecated, see Blazor Web App) | `blazorserver` | Windows, Linux, macOS | `Program.cs` |
| **Blazor WebAssembly** | Browser-based UI (runs as WebAssembly) | `blazorwasm` | Browser | Runs in browser; .NET in WebAssembly |
| **Worker Service** | Long-running background service | `worker` | Windows (via `BackgroundService`), Linux (systemd) | `Program.cs` with `HostApplicationBuilder` |
| **Windows Desktop (WPF)** | Desktop app for Windows | `wpf` | Windows only | `Program.cs` or `App.xaml` |
| **Windows Desktop (WinForms)** | Legacy Windows desktop UI | `winforms` | Windows only | `Program.cs` or `Program.cs` with `Application.Run()` |
| **MAUI** | Mobile and desktop cross-platform | `maui` | Windows, macOS, iOS, Android | `MauiProgram.cs` |
| **Azure Function** | Serverless function (event-driven) | `func` | Azure Cloud | Method with `[Function]` attribute |
| **gRPC service** | High-performance RPC framework | `grpc` | Windows, Linux, macOS | `Program.cs` with gRPC host |
| **xUnit Test Project** | Unit tests | `xunit` | Same as app under test | `[Fact]` or `[Theory]` methods |

**Find the full list:**

```bash
dotnet new list
```

## How each type starts

**Web API (most common for backend):**

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

**Console app:**

```csharp
Console.WriteLine("Hello, World!");
```

**Worker Service (background process):**

```csharp
builder.Services.AddHostedService<MyBackgroundWorker>();
var host = builder.Build();
host.Run();
```

**Blazor Web App:**

```csharp
builder.Services.AddRazorComponents();
var app = builder.Build();
app.MapRazorComponents<App>();
app.Run();
```

The pattern is consistent: create a host builder, configure services and middleware, then run.

## Kestrel (the web server)

ASP.NET Core apps run on **Kestrel**, a high-performance, cross-platform web server built into .NET. It listens on a port (default: `http://localhost:5000` or `https://localhost:5001` in development) and handles HTTP requests.

For production, Kestrel usually sits behind a reverse proxy like nginx or runs in a container. See the [build and deployment note](/notes/dotnet-build-run-and-publish).

## Choosing an application type for a full stack project

**Scenario 1: React/TypeScript frontend + .NET backend**
- Backend: Web API (`dotnet new webapi`)
- Frontend: React with Vite or similar (see [this site's stack](/notes/dotnet-ecosystem-and-learning-path))
- Communication: REST (or gRPC for high-performance RPC)
- Pros: Loose coupling, flexible frontend framework choice, easy to deploy separately.
- Cons: Two separate build processes, CORS configuration needed.

**Scenario 2: Unified .NET full-stack app with Blazor**
- Backend: Integrated into Blazor Web App
- Frontend: Blazor components (C# in the browser via WebAssembly or server-side rendering)
- Pros: One language (C#) for backend and frontend, integrated auth, shared models.
- Cons: Locked into the Blazor ecosystem, WebAssembly still has limitations (startup time, library support).

**Scenario 3: Server-rendered HTML (MVC or Razor Pages)**
- Use ASP.NET Core MVC or Razor Pages
- Pros: Simple, integrated, good for traditional server-rendered websites.
- Cons: Less interactive than a modern SPA; each page click refreshes (unless you add JavaScript for interactivity).

**This learning site's stack**: React + TypeScript frontend (via Vite) + a hypothetical C# backend (would be a Web API).

## Mermaid flowchart: "What kind of .NET project do I need?"

```mermaid
flowchart TD
    Start["What am I building?"] -->|Scripts, tools| Console["Console app<br/>dotnet new console"]
    Start -->|Reusable code| Lib["Class library<br/>dotnet new classlib"]
    Start -->|Web app| WebQ{"How should it render?"}
    
    WebQ -->|REST API backend| API["Web API<br/>dotnet new webapi"]
    WebQ -->|HTML from server| ServerHTML["MVC/Razor Pages<br/>dotnet new mvc or razorpages"]
    WebQ -->|Interactive with C#| Blazor["Blazor Web App<br/>dotnet new blazor"]
    
    Start -->|Background job| Worker["Worker Service<br/>dotnet new worker"]
    Start -->|Automated test| Test["xUnit Test<br/>dotnet new xunit"]
    Start -->|Mobile/Desktop| MAUI["MAUI<br/>dotnet new maui"]
    Start -->|Windows Desktop| Desktop["WPF/WinForms<br/>dotnet new wpf"]
    
    style Console fill:#e1f5ff
    style Lib fill:#e1f5ff
    style API fill:#b3e5fc
    style ServerHTML fill:#b3e5fc
    style Blazor fill:#b3e5fc
    style Worker fill:#81d4fa
    style Test fill:#ffe0b2
    style MAUI fill:#4fc3f7
    style Desktop fill:#4fc3f7
```

## Common mistakes

1. **Choosing the wrong template**: Using a console app to build a web service instead of `dotnet new webapi`. You'll reinvent the routing and middleware.
2. **Using ASP.NET Core MVC for a single-page app (SPA)**: Renders HTML on every request; use a Web API + JavaScript frontend instead.
3. **Picking Blazor without evaluating alternatives**: Blazor is great, but if you want maximum frontend flexibility, a React/TypeScript + Web API split is often better.
4. **Not understanding where each type runs**: WPF only runs on Windows. MAUI is new and still maturing. For server work, use Web API or Worker Service.

## Quick recap

- .NET supports many application types: console, library, Web API, MVC, Razor Pages, Blazor, Worker Service, desktop, mobile, cloud functions, and test projects.
- Choose based on what you're building: APIs, web apps, background jobs, desktop software, or tests.
- Web APIs are the backbone of modern full stack projects.
- Blazor unifies frontend and backend in C#, but adds complexity; evaluate against a JavaScript frontend.
- The entry point varies by type: `Program.cs` for most, with different host builders and middleware.
