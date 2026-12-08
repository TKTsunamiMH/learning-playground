---
title: Dependency Injection in ASP.NET Core
topic: .NET
tags: [dependency-injection, aspnet-core, middleware, logging, options, httpclient, ef-core]
date: 2026-12-08
---

ASP.NET Core injects services into controllers, minimal API handlers, middleware, hosted services, and framework components. The container is configured in `Program.cs`, while the composition root creates the final application object graph.

## Controllers and minimal APIs

Controller constructor injection is usual:

```csharp
public class ProductsController(IProductService products) : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult Get(int id) => Ok(products.GetById(id));
}
```

Minimal API services are injected into handler parameters:

```csharp
app.MapGet("/products/{id}", (
    int id,
    IProductService products) => Results.Ok(products.GetById(id)));
```

Use `[FromServices]` only when parameter-binding behavior needs to be explicit.

## Middleware

Constructor dependencies are created by the container when middleware is instantiated. Dependencies with scoped lifetimes must usually be injected into `InvokeAsync` or `Invoke`:

```csharp
public class RequestMiddleware
{
    private readonly RequestDelegate _next;

    public RequestMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(
        HttpContext context,
        IScopedRequestService requestService)
    {
        await requestService.ProcessAsync(context);
        await _next(context);
    }
}
```

## Logging and configuration

Inject `ILogger<T>` for structured logging and `IConfiguration` for direct configuration access.

```csharp
public class ProductService(
    IProductRepository repository,
    ILogger<ProductService> logger)
{
}
```

The options types differ by update behavior:

| Type | Behavior |
| --- | --- |
| `IOptions<T>` | Starts once and does not react to later changes. |
| `IOptionsSnapshot<T>` | Recomputed per scope/request. |
| `IOptionsMonitor<T>` | Live value and change notifications. |

See [.NET configuration and logging](/content/notes/dotnet-configuration-and-logging.md).

## HttpClientFactory and typed clients

```csharp
builder.Services.AddHttpClient<IProductCatalogClient, ProductCatalogClient>(
    client => client.BaseAddress = new Uri("https://api.example.com"));
```

Do not create and retain a raw `HttpClient` per request when `IHttpClientFactory` is available.

## EF Core

```csharp
builder.Services.AddDbContext<ProductDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Products")));
```

`AddDbContext` uses a scoped lifetime by default. Do not share a request's `DbContext` across unrelated background work.

## Background services

`IHostedService` and `BackgroundService` instances are hosted by the application. Resolve scoped dependencies inside a scope:

```csharp
builder.Services.AddHostedService<ProductSyncWorker>();
builder.Services.AddScoped<IProductRepository, EfProductRepository>();
```

See [creating scopes manually](/content/notes/di-service-lifetimes.md).

## Keyed services

Current .NET keyed DI lets a type be registered and requested by a key:

```csharp
builder.Services.AddKeyedScoped<IEmailSender, SmtpEmailSender>("smtp");
```

`[FromKeyedServices("smtp")]` can request a keyed service in ASP.NET Core components. Keyed services are useful when two implementations intentionally differ.

## Decorators

A decorator implements the same interface and wraps another implementation:

```csharp
public sealed class CachedProductService(
    IProductService inner) : IProductService
{
    public Product? GetById(int id)
    {
        // Cache lookup or fallback
        return inner.GetById(id);
    }
}
```

The built-in container has no decorator registration feature. Libraries such as Scrutor can automate decorator registration, but manual or explicit registration is enough for small applications.

## Complete Product API example

```csharp
public interface IProductRepository
{
    Product? GetById(int id);
}

public sealed class InMemoryProductRepository : IProductRepository
{
    private readonly Dictionary<int, Product> _products = new()
    {
        [1] = new(1, "Notebook")
    };

    public Product? GetById(int id) =>
        _products.GetValueOrDefault(id);
}

public interface IProductService
{
    Product? GetById(int id);
}

public sealed class ProductService(IProductRepository repository)
    : IProductService
{
    public Product? GetById(int id) => repository.GetById(id);
}

public sealed record Product(int Id, string Name);

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IProductRepository, InMemoryProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();

var app = builder.Build();

app.MapGet("/products/{id:int}", (
    int id,
    IProductService products) =>
{
    var product = products.GetById(id);
    return product is null
        ? Results.NotFound()
        : Results.Ok(product);
});

app.Run();

// GET /products/1 -> 200 {"id":1,"name":"Notebook"}
// GET /products/999 -> 404
```

```mermaid
sequenceDiagram
    participant Request as HTTP request
    participant Endpoint
    participant Container
    participant Service as IProductService
    participant Repository as IProductRepository

    Request->>Endpoint: GET /products/1
    Endpoint->>Container: Resolve IProductService
    Container->>Container: Create IProductRepository
    Container-->>Endpoint: ProductService object graph
    Endpoint->>Service: GetById(1)
    Service->>Repository: GetById(1)
    Repository-->>Service: Product
    Service-->>Endpoint: Product
    Endpoint-->>Request: 200 response
```

Third-party containers such as Autofac can add features not present by default, but the built-in container is sufficient for most ASP.NET Core applications.

## Common mistakes

- Injecting a scoped service into a singleton middleware constructor.
- Forgetting `AddHttpClient` or typed client registration.
- Calling `IServiceProvider.GetRequiredService` inside static code or business methods.

## Quick recap

- Controllers and endpoint handlers receive services as dependencies.
- Middleware constructor and method lifetimes require care.
- Register EF Core, HTTP clients, logging, and options with their intended lifetimes.
- Keep container resolution in the composition root.
