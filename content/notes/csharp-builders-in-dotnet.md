---
title: Builders Already in .NET
topic: C#
tags: [csharp, builder, dotnet, builtin, api]
date: 2026-12-01
---

# Builders Already in .NET

The Builder pattern is so useful that it appears throughout the .NET framework and ASP.NET Core. If you've used `StringBuilder`, configured ASP.NET Core in `Program.cs`, or set up Entity Framework Core, you've already used builders. Understanding these real examples helps you recognize and use the pattern effectively.

## StringBuilder: building strings efficiently

The [`StringBuilder`](https://learn.microsoft.com/dotnet/api/system.text.stringbuilder) class is a classic builder. Instead of concatenating strings with `+` (which creates many temporary string objects), `StringBuilder` accumulates characters in a buffer and builds the final string once:

```csharp
// ❌ Inefficient: creates many intermediate strings
string result = "";
for (int i = 0; i < 1000; i++)
{
    result += $"Item {i}, ";  // Each += creates a new string
}

// ✓ Efficient: StringBuilder accumulates and builds once
var builder = new StringBuilder();
for (int i = 0; i < 1000; i++)
{
    builder.Append($"Item {i}, ");
}
string result = builder.ToString();  // Build the final string once

Console.WriteLine(result);
// Output: Item 0, Item 1, Item 2, ... Item 999,
```

**Key points:**
- `Append()`, `AppendLine()`, `Insert()`, `Replace()` modify the internal buffer.
- `ToString()` is the "Build" method; it returns the final string.
- Much faster than string concatenation in loops.

For details on strings and character handling, see [Char and String in C#](/content/notes/csharp-char-and-string.md).

## ASP.NET Core: WebApplication.CreateBuilder() and Program.cs

ASP.NET Core uses builders extensively in the startup pipeline. The pattern is:

1. **CreateBuilder()** – Create the builder
2. **Configure services** – Register services (dependency injection)
3. **Build()** – Create the final immutable app
4. **Configure middleware** – Set up the request pipeline
5. **Run()** – Start the application

```csharp
// Program.cs in ASP.NET Core 6+
var builder = WebApplication.CreateBuilder(args);

// Add services to the DI container
builder.Services.AddScoped<MyService>();
builder.Services.AddSingleton<CacheService>();

// Build the app (now it's fixed; can't add more services)
var app = builder.Build();

// Configure the middleware pipeline (request handling)
app.UseRouting();
app.UseAuthorization();

// Map endpoints
app.MapGet("/hello", () => "Hello!");

// Run the app
app.Run();
```

**Why this pattern?**
- **Immutability after Build()**: Once `app.Build()` is called, services are registered and locked down. You cannot add more services afterward; the middleware pipeline comes next.
- **Clear phases**: Builder phase (services), then app phase (middleware and routes).
- **Fluent configuration**: Each `AddXxx()` and `UseXxx()` method returns the builder, enabling chaining.

For more details on ASP.NET Core, see [ASP.NET Core in .NET](/content/notes) or the [official ASP.NET Core documentation](https://learn.microsoft.com/aspnet/core).

## Other .NET builders

| Builder | Purpose | Build method |
|---------|---------|--------------|
| **UriBuilder** | Construct URIs (URLs) with parts | `Uri Build()` |
| **DbContextOptionsBuilder** | Configure Entity Framework Core options | `DbContextOptions Build()` |
| **HostBuilder** | Build the host (console apps, services) | `IHost Build()` |
| **ConfigurationBuilder** | Build configuration from files, env vars, etc. | `IConfigurationRoot Build()` |
| **LoggerFactory** (implicit) | Configure logging | `ILoggerFactory Build()` |
| **ServiceCollection** | Register DI services | (services are registered into the container) |

### UriBuilder example

```csharp
var uriBuilder = new UriBuilder("https://api.example.com");
uriBuilder.Path = "/users/123";
uriBuilder.Query = "details=true&format=json";

Uri uri = uriBuilder.Uri;
Console.WriteLine(uri.ToString());
// Output: https://api.example.com/users/123?details=true&format=json
```

### DbContextOptionsBuilder example (Entity Framework Core)

```csharp
// Configuring the DbContext options
var optionsBuilder = new DbContextOptionsBuilder<AppDbContext>();
optionsBuilder.UseSqlServer("Server=localhost;Database=MyApp;Trusted_Connection=true");

using var context = new AppDbContext(optionsBuilder.Options);
var users = context.Users.ToList();
```

For more on Entity Framework Core, see [EF Core and databases](/content/glossary/ef-core.md).

## Extension methods and fluent configuration

Builders often use **extension methods** to provide fluent configuration. See [Extension Methods in C#](/content/notes/csharp-extension-methods-basics.md) for details. A common pattern is an **options lambda** where you pass a callback to configure settings:

```csharp
// ASP.NET Core: registering a service with configuration
builder.Services.AddHttpClient<MyApiClient>()
    .ConfigureHttpClient(client =>
    {
        client.BaseAddress = new Uri("https://api.example.com");
        client.Timeout = TimeSpan.FromSeconds(30);
    });

// Behind the scenes, ConfigureHttpClient takes an Action<HttpClient>
// and passes your lambda to configure the client.
```

**Another example:** Configuring options with a lambda:

```csharp
// Registering a service with custom options
builder.Services.Configure<MyServiceOptions>(options =>
{
    options.Timeout = 5000;
    options.MaxRetries = 3;
});

// The pattern:
// - Extension method: Configure<T>(this IServiceCollection, Action<T>)
// - You pass a lambda that modifies the options object
// - The lambda is an Action that returns void (a "configuration callback")
```

For more on extension methods, see [Writing Extension Methods in C#](/content/notes/csharp-writing-extension-methods.md).

## Why the builder pattern fits ASP.NET Core

ASP.NET Core's startup relies heavily on builders because:

1. **Many interdependent options** – Logging, database, identity, caching, middleware all interact.
2. **Phase separation** – Services are fixed after `Build()`; middleware configuration follows.
3. **Validation at the right time** – The app is validated when `Build()` is called, before the app runs.
4. **Extensibility** – Extension methods on the builder allow libraries (like Entity Framework, authentication, etc.) to register their own services and configuration.

This would be awkward with a single large constructor:

```csharp
// ❌ Not feasible with many constructor parameters
var app = new WebApplication(
    loggerFactory: logger,
    database: dbContext,
    authentication: authService,
    // ... 20 more parameters
);
```

## Common mistakes

- **Calling Build() too early**: If you call `app.Build()` before registering all services, services added after `Build()` are ignored.
  ```csharp
  // ❌ Builder methods called after Build() have no effect
  var app = builder.Build();
  builder.Services.AddScoped<MyService>();  // ← Too late! Ignored
  
  // ✓ Register services before Build()
  builder.Services.AddScoped<MyService>();
  var app = builder.Build();
  ```

- **Using StringBuilder for simple concatenations**: `StringBuilder` has overhead; for one or two concatenations, plain `+` or string interpolation is simpler and faster.
  ```csharp
  // ✓ Fine for simple cases
  string result = "Hello, " + name + "!";
  string result2 = $"Hello, {name}!";
  
  // ❌ Overkill
  var sb = new StringBuilder();
  sb.Append("Hello, ");
  sb.Append(name);
  sb.Append("!");
  string result = sb.ToString();
  ```

- **Modifying ASP.NET Core app after Build()**: The built app is locked down. Trying to add middleware before `Build()` causes errors.
  ```csharp
  // ❌ Error: app is already built, can't add middleware to builder
  var app = builder.Build();
  app.UseAuthentication();  // ✓ OK: app middleware
  builder.UseAuthentication();  // ❌ Error: builder is finished
  ```

## Quick recap

- `StringBuilder` builds strings efficiently in loops by accumulating characters instead of creating intermediate strings.
- ASP.NET Core's startup uses builders: `CreateBuilder()` → register services → `Build()` → configure middleware → `Run()`.
- Once an ASP.NET Core app is built, services are fixed; you configure the middleware pipeline after.
- .NET provides many builders: `UriBuilder`, `DbContextOptionsBuilder`, `HostBuilder`, `ConfigurationBuilder`, etc.
- Builders often use extension methods and options lambdas for fluent configuration.
- The pattern fits .NET well because of many interdependent options and clear construction phases.
