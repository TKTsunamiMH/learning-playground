---
title: Adapters in .NET and Real-World Uses
topic: C#
tags: [csharp, adapter, design-pattern, structural, dotnet, infrastructure]
date: 2026-12-09
---

# Adapters in .NET and Real-World Uses

Adapters are common in .NET and in everyday code. You encounter them when wrapping third-party libraries, mapping data shapes, or adapting legacy APIs to modern interfaces. This note shows real-world examples where the Adapter pattern (or similar ideas) appears in .NET and typical application code.

## Wrapping third-party libraries behind your own interface

This is one of the most practical uses of adapters: isolate your domain code from external dependencies.

### Payment providers

```csharp
// Your domain interface
public interface IPaymentGateway
{
    void Charge(decimal amount, string customerId);
}

// Third-party Stripe SDK (you don't control this)
public class StripeClient
{
    public StripePaymentIntent CreatePaymentIntent(long amountInCents, string customerId)
    {
        Console.WriteLine($"Stripe: creating intent for {customerId}, {amountInCents} cents");
        return new StripePaymentIntent { Id = "pi_123" };
    }
}

public class StripePaymentIntent
{
    public string Id { get; set; }
}

// Your adapter
public class StripePaymentAdapter : IPaymentGateway
{
    private readonly StripeClient _stripe;

    public StripePaymentAdapter(StripeClient stripe)
        => _stripe = stripe;

    public void Charge(decimal amount, string customerId)
    {
        long cents = (long)(amount * 100);
        _stripe.CreatePaymentIntent(cents, customerId);
    }
}

// Usage in domain code: no knowledge of Stripe
public class OrderService
{
    private readonly IPaymentGateway _paymentGateway;

    public OrderService(IPaymentGateway paymentGateway)
        => _paymentGateway = paymentGateway;

    public void CompleteOrder(decimal amount, string customerId)
    {
        _paymentGateway.Charge(amount, customerId);
        Console.WriteLine("Order complete");
    }
}
```

### Logging libraries

```csharp
// Your domain interface
public interface ILogger
{
    void LogInfo(string message);
    void LogError(string message, Exception ex);
}

// Third-party Serilog (you don't control this)
public class SerilogAdapter : ILogger
{
    private readonly Serilog.ILogger _serilog;

    public SerilogAdapter(Serilog.ILogger serilog)
        => _serilog = serilog;

    public void LogInfo(string message)
        => _serilog.Information(message);

    public void LogError(string message, Exception ex)
        => _serilog.Error(ex, message);
}
```

### Cloud storage

```csharp
// Your domain interface
public interface IFileStorage
{
    void UploadFile(string key, byte[] data);
    byte[] DownloadFile(string key);
}

// Third-party Azure SDK (you don't control this)
public class AzureBlobClient
{
    public void PutBlob(string container, string blobName, byte[] data)
    {
        Console.WriteLine($"Azure: uploading {blobName} to {container}");
    }

    public byte[] GetBlob(string container, string blobName)
    {
        Console.WriteLine($"Azure: downloading {blobName} from {container}");
        return new byte[] { 1, 2, 3 };
    }
}

// Your adapter
public class AzureBlobAdapter : IFileStorage
{
    private readonly AzureBlobClient _azure;
    private readonly string _container = "my-app";

    public AzureBlobAdapter(AzureBlobClient azure)
        => _azure = azure;

    public void UploadFile(string key, byte[] data)
        => _azure.PutBlob(_container, key, data);

    public byte[] DownloadFile(string key)
        => _azure.GetBlob(_container, key);
}
```

## Adapting between data shapes: DTOs and mappers

Adapters bridge API responses, database records, and domain models:

```csharp
// Domain model
public class User
{
    public int Id { get; set; }
    public string FullName { get; set; }
    public string Email { get; set; }
}

// API response DTO (from an external API)
public class UserApiDto
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string EmailAddress { get; set; }
}

// Your interface
public interface IUserRepository
{
    User GetUserById(int id);
}

// Adapter that maps API DTO to domain model
public class ApiUserRepository : IUserRepository
{
    private readonly ApiClient _apiClient;

    public ApiUserRepository(ApiClient apiClient)
        => _apiClient = apiClient;

    public User GetUserById(int id)
    {
        // Call the API
        UserApiDto dto = _apiClient.FetchUser(id);

        // Map (adapt) DTO to domain model
        return new User
        {
            Id = dto.Id,
            FullName = $"{dto.FirstName} {dto.LastName}",
            Email = dto.EmailAddress
        };
    }
}

public class ApiClient
{
    public UserApiDto FetchUser(int id)
    {
        Console.WriteLine($"Fetching user {id} from API");
        return new UserApiDto { Id = id, FirstName = "John", LastName = "Doe", EmailAddress = "john@example.com" };
    }
}
```

**Note on mappers:** Libraries like [AutoMapper](https://automapper.org/) and [Mapperly](https://github.com/riok/mapperly) automate data mapping. They reduce boilerplate but still follow the adapter idea: translating from one shape to another. Mention them in general; the concept is the same—adapt one data shape to another.

## Stream wrappers: a familiar example

`StreamReader` and `StreamWriter` are similar in spirit to adapters—they wrap a byte stream to provide text reading/writing:

```csharp
// Low-level abstraction: byte stream
var fileStream = System.IO.File.OpenRead("data.txt");

// Adapter-like wrapper: adapts bytes to text
using var reader = new StreamReader(fileStream, Encoding.UTF8);
string line = reader.ReadLine();
Console.WriteLine(line);
// StreamReader translates bytes to strings
```

**Note:** `StreamReader`/`StreamWriter` are not textbook Adapter instances (they don't implement a separate Target interface), but they follow the same principle: wrap a low-level abstraction and provide a higher-level, more convenient interface.

## Adapting legacy code: anti-corruption layer

When integrating old code or COM objects into modern applications, an adapter acts as an **anti-corruption layer** (a Domain-Driven Design idea): it isolates your clean domain code from messy legacy details.

```csharp
// Legacy: static class with global state
public static class LegacyUserService
{
    private static List<string> users = new();

    public static bool AddUser(string name, string email)
    {
        // No validation, no error handling
        users.Add($"{name},{email}");
        return true;
    }

    public static string GetUser(int index)
    {
        // Returns CSV string, throws if out of bounds
        return users[index];
    }
}

// Modern: interface-based, testable
public interface IUserRepository
{
    void CreateUser(User user);
    User GetUser(int id);
}

// Anti-corruption layer: adapter
public class LegacyUserAdapter : IUserRepository
{
    public void CreateUser(User user)
    {
        // Adapt modern call to legacy static API
        LegacyUserService.AddUser(user.FullName, user.Email);
    }

    public User GetUser(int id)
    {
        // Adapt legacy string to domain model
        string csv = LegacyUserService.GetUser(id);
        var parts = csv.Split(',');
        return new User { FullName = parts[0], Email = parts[1] };
    }
}

// Domain code is clean and doesn't know about legacy
public class UserService
{
    private readonly IUserRepository _repository;

    public UserService(IUserRepository repository)
        => _repository = repository;

    public void RegisterUser(string name, string email)
    {
        _repository.CreateUser(new User { FullName = name, Email = email });
    }
}
```

**Anti-corruption layer**: An adapter that sits at the boundary between your clean domain and messy legacy/external code. It prevents the legacy concerns from spreading into your domain.

## Adapting external HTTP APIs: typed API clients

Instead of scattering `HttpClient` calls throughout your code, wrap the API in an adapter:

```csharp
// Your domain interface
public interface IGitHubApi
{
    Task<User> GetUserAsync(string username);
}

// External API response (JSON deserialized to this DTO)
public class GitHubUserDto
{
    [JsonPropertyName("login")]
    public string Login { get; set; }

    [JsonPropertyName("public_repos")]
    public int PublicRepos { get; set; }
}

// Your domain model
public class User
{
    public string Username { get; set; }
    public int RepositoryCount { get; set; }
}

// Adapter: hides HttpClient, URLs, JSON details
public class GitHubApiAdapter : IGitHubApi
{
    private readonly HttpClient _httpClient;

    public GitHubApiAdapter(HttpClient httpClient)
        => _httpClient = httpClient;

    public async Task<User> GetUserAsync(string username)
    {
        // All HTTP details hidden here
        var response = await _httpClient.GetAsync($"https://api.github.com/users/{username}");
        response.EnsureSuccessStatusCode();

        var json = await response.Content.ReadAsStringAsync();
        var dto = JsonSerializer.Deserialize<GitHubUserDto>(json);

        // Adapt DTO to domain model
        return new User
        {
            Username = dto.Login,
            RepositoryCount = dto.PublicRepos
        };
    }
}

// Domain code: simple, clean, testable
public class GitHubProfileService
{
    private readonly IGitHubApi _api;

    public GitHubProfileService(IGitHubApi api)
        => _api = api;

    public async Task PrintUserInfo(string username)
    {
        var user = await _api.GetUserAsync(username);
        Console.WriteLine($"{user.Username}: {user.RepositoryCount} repositories");
    }
}
```

## ADO.NET DataAdapter (not the Adapter pattern)

**Warning:** ADO.NET has a class called `DataAdapter` that fills a `DataSet` from a database. **This is NOT an example of the Adapter design pattern**—it's an unrelated class with a confusing name. Don't mix them up.

```csharp
// ADO.NET DataAdapter (different thing!)
using (var adapter = new SqlDataAdapter("SELECT * FROM Users", connectionString))
{
    var dataSet = new DataSet();
    adapter.Fill(dataSet);  // Fills DataSet from SQL query
}
```

This is a data-access utility, not a design pattern. The Adapter pattern wraps incompatible interfaces; `DataAdapter` reads data into a container.

## ILogger providers and the Provider pattern

ASP.NET Core's logging demonstrates the idea: `ILogger` and `ILoggerProvider` let different back ends (console, file, cloud, etc.) adapt to a common interface:

```csharp
// ASP.NET Core built-in
public interface ILoggerProvider
{
    ILogger CreateLogger(string categoryName);
}

// Serilog implements ILoggerProvider; it's an adapter
public class SerilogLoggerProvider : ILoggerProvider
{
    public ILogger CreateLogger(string categoryName)
        => new SerilogLogger(categoryName);
}

// Registration in Startup/Program.cs
services.AddLogging(builder =>
    builder.AddProvider(new SerilogLoggerProvider())
);

// Domain code uses ILogger, doesn't know which provider
public class OrderService
{
    private readonly ILogger<OrderService> _logger;

    public OrderService(ILogger<OrderService> logger)
        => _logger = logger;

    public void CreateOrder()
    {
        _logger.LogInformation("Order created");
    }
}
```

Each logger provider is an adapter that makes its back end (Serilog, NLog, etc.) look like `ILogger`.

## Flowchart: when you use an adapter

```mermaid
flowchart TD
    A["Your domain code needs<br/>a clean interface"] -->|Depends on| B["Your interface<br/>IPaymentGateway"]
    C["Third-party library<br/>or legacy code<br/>StripeClient, LegacyService"] -->|Has incompatible interface| D["Incompatible method names<br/>or signatures"]
    B -->|Implemented by| E["Adapter<br/>StripePaymentAdapter"]
    E -->|Internally uses| C
    E -->|Translates between| B
    E -->|and| C
```

## Common mistakes

1. **Wrapping external libraries but letting their exceptions leak out**
   - **Fix**: Catch external exceptions and throw your own domain exceptions. See [Exception Handling](/content/notes/csharp-exception-handling-best-practices.md).

2. **Adapter that calls the third-party library in multiple places**
   - **Fix**: Create the adapter instance once and inject it; don't create new instances all over.

3. **Making the adapter public so domain code accesses it directly**
   - **Fix**: Domain code should depend only on the Target interface (`IPaymentGateway`), not the adapter. The adapter is infrastructure; hide it in the DI container.

4. **Forgetting to validate/sanitize data in the adapter**
   - Input from external APIs can be malformed. While adapters don't add business logic, they should be defensive about data shape and types.

## Quick recap

- **Wrapping third-party libraries**: Isolate dependencies; swap providers without changing business code.
- **Data mapping**: Adapt DTOs, API responses, and database records to domain models.
- **Stream wrappers**: Similar spirit to adapters (wrapping bytes to text); common in .NET.
- **Anti-corruption layer**: Isolate legacy or messy code at a boundary.
- **HTTP API clients**: Hide URL, serialization, and error handling; expose a clean interface.
- **Provider patterns**: Each provider (Serilog, NLog) is an adapter for a back end.
- **ADO.NET DataAdapter**: Not the Adapter pattern; don't confuse them.

## Learn more

- [Adapter Pattern Basics](/content/notes/csharp-adapter-pattern-basics.md) – Overview and roles
- [Adapter Implementation](/content/notes/csharp-adapter-implementation.md) – Object vs class adapters, translation techniques
- [Adapter with Dependency Injection and Testing](/content/notes/csharp-adapter-with-dependency-injection-and-testing.md) – DI setup and testing
- [Adapter vs Other Patterns](/content/notes/csharp-adapter-vs-other-patterns.md) – Facade and other patterns compared
- [What Dependency Injection Is and Why](/content/notes/di-what-and-why.md) – Injecting adapters
- [Project Structure](/content/notes/dotnet-project-structure.md) – Infrastructure layer for adapters
- [Exception Handling](/content/notes/csharp-exception-handling-best-practices.md) – Handling exceptions in adapters
