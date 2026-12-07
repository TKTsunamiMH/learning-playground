---
title: .NET Configuration and Logging
topic: .NET
tags: [configuration, appsettings, logging, ilogger, structured-logging]
date: 2026-12-07
---

## Overview

ASP.NET Core applications need configuration (database connection strings, API keys, feature flags) and logging (debugging, monitoring). Both are managed through a configuration system that merges settings from multiple sources (files, environment variables, command-line args) and an injection-friendly logging API. Understanding how they work prevents common mistakes like committing secrets to Git.

## Configuration sources and precedence

Configuration can come from multiple places, listed in order of precedence (later sources override earlier ones):

1. **appsettings.json** – Default settings, committed to Git.
2. **appsettings.{Environment}.json** – Environment-specific overrides (e.g., `appsettings.Development.json`).
3. **User secrets** – Local dev only; `dotnet user-secrets` command.
4. **Environment variables** – OS or container env vars; override files.
5. **Command-line arguments** – Highest priority; used in scripts or when overriding on-the-fly.

**Example:**

```json
{
  "Database": {
    "Host": "localhost",
    "Port": 5432
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
```

**appsettings.Development.json** (overrides):

```json
{
  "Database": {
    "Host": "dev-db.internal"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Debug"
    }
  }
}
```

**Result when `ASPNETCORE_ENVIRONMENT=Development`**: Host is `dev-db.internal`, log level is `Debug`.

## Reading configuration

### Direct access via IConfiguration

```csharp
public class MyService
{
    private readonly IConfiguration _config;

    public MyService(IConfiguration config)
    {
        _config = config;
    }

    public void Run()
    {
        string dbHost = _config["Database:Host"];
        string logLevel = _config["Logging:LogLevel:Default"];
    }
}
```

Colon (`:`) denotes nesting in JSON.

### Options pattern with IOptions<T>

Recommended approach for type-safe, validated settings:

**appsettings.json:**

```json
{
  "DatabaseOptions": {
    "Host": "localhost",
    "Port": 5432,
    "Database": "myapp"
  }
}
```

**Settings class:**

```csharp
public class DatabaseOptions
{
    public string Host { get; set; } = string.Empty;
    public int Port { get; set; }
    public string Database { get; set; } = string.Empty;
}
```

**Register in Program.cs:**

```csharp
builder.Services.Configure<DatabaseOptions>(
    builder.Configuration.GetSection("DatabaseOptions")
);
```

**Use in a service:**

```csharp
public class DatabaseService
{
    private readonly DatabaseOptions _options;

    public DatabaseService(IOptions<DatabaseOptions> options)
    {
        _options = options.Value;
    }

    public void Connect()
    {
        var connStr = $"Server={_options.Host};Port={_options.Port};Database={_options.Database}";
        // Connect...
    }
}
```

This pattern provides type safety, validation, and dependency injection integration (see [DI note](/glossary/dependency-injection-di) and [interfaces note](/glossary/interfaces)).

## User secrets for local development

For sensitive values in development (API keys, passwords), use `dotnet user-secrets`:

```bash
# Set a secret
dotnet user-secrets set "ApiKey" "my-secret-key"

# Remove a secret
dotnet user-secrets remove "ApiKey"

# List all secrets
dotnet user-secrets list
```

Secrets are stored outside the project (usually `~/.microsoft/usersecrets/<project-id>/secrets.json` on Linux/Mac) and are merged into configuration at runtime. They are **never** committed to Git.

## Logging: ILogger<T>

ASP.NET Core provides built-in logging. Inject `ILogger<T>` where `T` is the class being logged:

```csharp
public class OrderService
{
    private readonly ILogger<OrderService> _logger;

    public OrderService(ILogger<OrderService> logger)
    {
        _logger = logger;
    }

    public void CreateOrder(Order order)
    {
        _logger.LogInformation("Creating order {OrderId} for customer {CustomerId}",
            order.Id, order.CustomerId);
        // Create order...
        _logger.LogInformation("Order {OrderId} created successfully", order.Id);
    }
}
```

**Log levels** (from lowest to highest severity):

| Level | Purpose | Example |
| --- | --- | --- |
| **Trace** | Very detailed diagnostic info (rarely used) | Loop iteration details |
| **Debug** | Development debugging | Variable values, method entry/exit |
| **Information** | Normal application events | "Order created", "API called" |
| **Warning** | Unexpected situations (not errors) | "Cache miss", "Deprecation notice" |
| **Error** | Errors that don't stop the app | Database connection failed, API timeout |
| **Critical** | Severe errors; app may crash | Out of memory, unrecoverable state |
| **None** | Disables logging | (rarely used) |

**Configuration in appsettings.json:**

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "MyApp.Services": "Debug"
    }
  }
}
```

## Structured logging

Always use **structured logging**: parameterized placeholders instead of string interpolation.

**❌ Bad:**

```csharp
_logger.LogInformation($"User {userId} logged in at {DateTime.UtcNow}");
// String interpolation loses structure; hard to query logs
```

**✓ Good:**

```csharp
_logger.LogInformation("User {UserId} logged in at {Timestamp}",
    userId, DateTime.UtcNow);
// Structured; logging system can parse {UserId} and {Timestamp} separately
```

Structured logging allows you to query logs: "Show all logins for UserId=42" instead of parsing text.

## Logging exceptions

Log the full exception (stack trace, inner exceptions, all details):

```csharp
try
{
    await _db.SaveChangesAsync();
}
catch (DbUpdateException ex)
{
    _logger.LogError(ex, "Failed to save changes for order {OrderId}", orderId);
    throw;
}
```

The `ex` parameter captures the full exception details. Never lose the exception object.

(See the [exception best practices note](/glossary/exception) for more on exception handling and logging.)

## Common logging providers

Logs can be written to multiple destinations:

- **Console**: Built-in; logs to stdout (useful for Docker and cloud).
- **Files**: Via third-party provider (e.g., Serilog with file sink).
- **Application Insights**: Azure's monitoring service (see [Azure](/glossary/azure)).
- **Serilog**: Popular structured logging library with many sinks (email, Slack, files, databases).

Configure providers in Program.cs:

```csharp
builder.Logging.AddConsole();
builder.Logging.AddDebug();
// Optionally: AddSerilog, AddApplicationInsights, etc.
```

## Secret management: DO's and DON'Ts

**🔴 NEVER:**
- Store API keys, passwords, or connection strings in `appsettings.json` committed to Git.
- Log secrets (passwords, tokens, credit card numbers).
- Hardcode secrets in source code.

**✓ DO:**
- Use `dotnet user-secrets` for local development.
- Use environment variables or Azure Key Vault in production.
- Use configuration sections for structure; external sources for secrets.
- Sanitize logs: mask sensitive data before logging.

**Example: Mask a token in logs:**

```csharp
string token = "super-secret-token-12345";
string masked = token.Length > 4 ? $"****{token.Substring(token.Length - 4)}" : "****";
_logger.LogInformation("Token ending with {MaskedToken}", masked);
```

## Mermaid flowchart: Configuration and logging setup

```mermaid
flowchart LR
    A["appsettings.json"] --> C["IConfiguration"]
    B["Environment variables"] --> C
    D["User secrets"] --> C
    
    C --> E["IOptions&lt;T&gt;"] 
    C --> F["Direct access"]
    
    E --> G["Type-safe services"]
    F --> H["Flexible access"]
    
    I["ILogger&lt;T&gt;"] --> J["Console"]
    I --> K["Files / Application Insights"]
    
    J --> L["Logs"]
    K --> L
    
    style A fill:#e1f5ff
    style B fill:#e1f5ff
    style D fill:#e1f5ff
    style C fill:#b3e5fc
    style E fill:#81d4fa
    style I fill:#81d4fa
    style L fill:#c8e6c9
```

## Common mistakes

1. **Secrets in appsettings.json**: Committed to Git; visible to everyone. Use `dotnet user-secrets` locally, environment variables in production.
2. **Wrong log level in production**: Too verbose (Debug) wastes storage and slows performance. Too silent (Critical only) misses important events. Use Information in production.
3. **String interpolation in log messages**: Loses structure. Use parameterized placeholders: `LogInformation("User {UserId}...", id)` not `$"User {id}..."`.
4. **Logging secrets**: Passwords and tokens in logs are visible to anyone with log access. Sanitize or avoid logging them.
5. **Not capturing the exception object**: `LogError("Error occurred")` loses details. Always pass the exception: `LogError(ex, "Error occurred")`.

## Quick recap

- Configuration comes from multiple sources: `appsettings.json`, environment variables, user secrets, command-line args.
- Use `IOptions<T>` for type-safe, validated settings; use `IConfiguration` for direct access.
- `dotnet user-secrets` stores local dev secrets outside Git.
- `ILogger<T>` is built-in; logs to console by default; configure log levels per namespace.
- Use structured logging (parameterized placeholders), not string interpolation.
- Never store or log secrets; use environment variables or key vaults in production.
