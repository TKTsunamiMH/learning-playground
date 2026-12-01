---
title: Builder Alternatives and When to Use Builder in C#
topic: C#
tags: [csharp, builder, alternatives, pattern, design]
date: 2026-12-01
---

# Builder Alternatives and When to Use Builder in C#

Modern C# offers several ways to construct objects: named arguments, object initializers, records with `with` expressions, factory methods, and builders. Each has different trade-offs. This note helps you choose the right tool.

## Constructor with named arguments and optional parameters

Named arguments make it clear what each parameter means:

```csharp
public class Order
{
    public string CustomerName { get; }
    public string Email { get; }
    public string Address { get; }
    public bool IsExpressed { get; }
    public decimal? Discount { get; }

    public Order(string customerName, string email, string address, 
                 bool isExpressed = false, decimal? discount = null)
    {
        CustomerName = customerName;
        Email = email;
        Address = address;
        IsExpressed = isExpressed;
        Discount = discount;
    }
}

// Usage: named arguments make it readable
var order = new Order(
    customerName: "Alice",
    email: "alice@example.com",
    address: "123 Main St",
    isExpressed: true,
    discount: 0.1m
);

Console.WriteLine(order.CustomerName);
// Output: Alice
```

**Trade-offs:**
- ✓ Simple, no extra class needed
- ✓ Direct constructor call; no extra steps
- ✗ No validation until the constructor runs
- ✗ Can create invalid intermediate objects
- ✗ Limited to constructor parameters; not flexible for adding steps
- ✗ Optional parameters can mask complexity

**When it fits:** Small objects with 2–4 parameters, all validated easily in the constructor.

## Object initializers with init and required

Object initializers let you set properties after construction. Combined with `init` (init-only properties) and `required` (C# 11+), they provide immutability with flexibility:

```csharp
public class Order
{
    public required string CustomerName { get; init; }
    public required string Email { get; init; }
    public required string Address { get; init; }
    public bool IsExpressed { get; init; }
    public decimal? Discount { get; init; }
}

// Usage: object initializer syntax
var order = new Order
{
    CustomerName = "Alice",
    Email = "alice@example.com",
    Address = "123 Main St",
    IsExpressed = true,
    Discount = 0.1m
};

Console.WriteLine(order.CustomerName);
// Output: Alice
```

**Trade-offs:**
- ✓ Clear property assignment; each field is explicit
- ✓ No validation logic needed if defaults work
- ✓ Immutable with `init` and `required` keywords
- ✗ No complex validation (required fields are checked by the compiler, but no custom rules)
- ✗ Less fluent than a builder
- ✗ Requires C# 11+ for `required` keyword

**When it fits:** Simple data containers with optional fields, where validation is minimal. For details on `init` and `required`, see [C# Records](/content/notes/csharp-records.md).

## Records with `with` expressions

Records are designed for immutable data. The `with` expression creates a copy with some fields changed:

```csharp
public record Order(
    string CustomerName,
    string Email,
    string Address,
    bool IsExpressed = false,
    decimal? Discount = null
);

// Create an order
var order1 = new Order(
    CustomerName: "Alice",
    Email: "alice@example.com",
    Address: "123 Main St",
    IsExpressed: true
);

// Clone with one field changed
var order2 = order1 with { Discount = 0.1m };

Console.WriteLine($"{order1.CustomerName}, discount: {order1.Discount}");
// Output: Alice, discount:
Console.WriteLine($"{order2.CustomerName}, discount: {order2.Discount}");
// Output: Alice, discount: 0.1
```

**Trade-offs:**
- ✓ Immutable by default
- ✓ Records compare by value
- ✓ `with` expression makes copying easy
- ✗ Limited to positional parameters; less flexible than builders
- ✗ No complex, multi-step construction
- ✗ No validation at construction time

**When it fits:** Immutable data types where you occasionally clone with changes. For details, see [C# Records](/content/notes/csharp-records.md) and [Where Records Are Preferred](/content/notes/csharp-where-records-are-preferred.md).

## Factory methods (static Create)

Factory methods are static methods that create and return an instance, often with a more readable name than a constructor:

```csharp
public class Order
{
    public string CustomerName { get; }
    public string Email { get; }
    public string Address { get; }
    public bool IsExpressed { get; }

    private Order(string customerName, string email, string address, bool isExpressed)
    {
        CustomerName = customerName;
        Email = email;
        Address = address;
        IsExpressed = isExpressed;
    }

    // Factory methods: static methods with descriptive names
    public static Order CreateStandardOrder(string customerName, string email, string address)
    {
        return new Order(customerName, email, address, isExpressed: false);
    }

    public static Order CreateExpressOrder(string customerName, string email, string address)
    {
        return new Order(customerName, email, address, isExpressed: true);
    }
}

// Usage: descriptive method names
var standardOrder = Order.CreateStandardOrder("Alice", "alice@example.com", "123 Main St");
var expressOrder = Order.CreateExpressOrder("Bob", "bob@example.com", "456 Oak Ave");

Console.WriteLine(standardOrder.IsExpressed);  // false
Console.WriteLine(expressOrder.IsExpressed);   // true
```

**Trade-offs:**
- ✓ Descriptive method names; self-documenting
- ✓ Can encapsulate complex creation logic
- ✓ Simple to understand and use
- ✗ Limited to predefined configurations
- ✗ Not flexible; changing requirements means new factory methods
- ✗ Less readable for many optional parameters

**When it fits:** Predefined "standard" configurations. See [Builder Pattern Basics](/content/notes/csharp-builder-pattern-basics.md) for the difference between Factory and Builder patterns.

## Comparison table: Constructor vs Initializer vs Record vs Factory vs Builder

| Aspect | Constructor | Object Initializer | Record | Factory Method | Builder |
|--------|---|---|---|---|---|
| **Code to create object** | `new Order(a, b, c)` | `new Order { A = a, B = b }` | `new Order(a, b, c)` | `Order.Create(a, b, c)` | `new OrderBuilder().With(a).With(b).Build()` |
| **Validation possible** | ✓ In constructor | ✗ Limited (compiler for required) | ✗ No | ✓ In factory method | ✓ In Build() |
| **Readability with many params** | ✗ Hard to read | ✓ Clear property names | ✓ Clear if positional params named | ✓ Descriptive method name | ✓ Very fluent |
| **Immutability** | Manual (private set) | ✓ With init keyword | ✓ Default | Manual | ✓ Common |
| **Flexibility** | Low; fixed constructor sig | Moderate; set any properties | Low; fixed params | Low; predefined configs | ✓ Very high |
| **Multi-step construction** | ✗ No | ✗ No | ✗ No | ✗ No | ✓ Yes |
| **Different representations** | ✗ No | ✗ No | ✗ No | Moderate | ✓ Yes (Director pattern) |
| **Effort to implement** | Minimal | Minimal | Minimal | Low | High |
| **C# version** | All | C# 3+ | C# 9+ | All | All |

## When to use a Builder

A builder is a good choice when:

- **Many optional parameters** – 5+ optional or configuration options become hard to track in a constructor.
- **Objects need multiple steps** – Configuration requires validation and intermediate state management.
- **Different representations** – You need to build the same product in different formats (text, HTML, JSON) using a Director.
- **Immutable with complex setup** – The product must be immutable, but the setup is complex.
- **Readable configuration code** – Fluent, chainable methods read like a DSL (domain-specific language).
- **Test data builders** – Test setup is cleaner with a builder that provides sensible defaults. See [Builder in Unit Tests](/content/notes/csharp-builder-in-unit-tests.md).

**Example where Builder shines:**
```csharp
// Many optional parameters, complex setup → Builder is perfect
var request = new HttpRequestBuilder()
    .WithUrl("https://api.example.com/users")
    .WithMethod("POST")
    .WithHeader("Authorization", "Bearer token")
    .WithHeader("Content-Type", "application/json")
    .WithBody(jsonBody)
    .WithTimeout(TimeSpan.FromSeconds(30))
    .WithRetries(3)
    .Build();
```

## When NOT to use a Builder

Builders are overkill when:

- **Small objects with 2–4 parameters** – A constructor or object initializer is simpler.
- **Simple data containers** – Records or POCOs (plain old C# objects) need no builder.
- **Validation is trivial** – A constructor with simple checks is enough.
- **Only one standard configuration** – A factory method is clearer.
- **Builders only add boilerplate** – If the builder is just wrapping constructor parameters with no logic, skip it.

**Example where Builder is overkill:**
```csharp
// ❌ Builder is unnecessary here
public class Person
{
    public string Name { get; }
    public int Age { get; }
}

var personBuilder = new PersonBuilder().WithName("Alice").WithAge(30).Build();

// ✓ Much simpler: just use a constructor or record
public record Person(string Name, int Age);
var person = new Person("Alice", 30);
```

## Decision flowchart

```mermaid
flowchart TD
    A["Do I need to create an object?"] -->|Yes| B["How many parameters?"]
    B -->|2-3, simple| C["Use constructor or<br/>object initializer"]
    B -->|5+, optional| D["Immutable<br/>required?"]
    D -->|No| E["Many optional<br/>parameters?"]
    E -->|No| F["Use constructor with<br/>named arguments"]
    E -->|Yes| G["Use Builder"]
    D -->|Yes| H["Different<br/>representations?"]
    H -->|No| I["Use record with<br/>with expression"]
    H -->|Yes| J["Use Builder +<br/>Director pattern"]
    B -->|Any, predefined| K["Use Factory<br/>Method"]
```

## Common mistakes

- **Builder for everything** – Not every object needs a builder. If a constructor works, use it.
  ```csharp
  // ❌ Overkill
  public class Point
  {
      public int X { get; }
      public int Y { get; }
      public Point(PointBuilder builder) { X = builder.X; Y = builder.Y; }
  }
  
  // ✓ Just use a constructor or record
  public record Point(int X, int Y);
  var p = new Point(10, 20);
  ```

- **Confusing Builder with Factory** – A factory method creates instances using predefined configurations; a builder lets the caller configure step by step.
  ```csharp
  // Factory: predefined configuration
  Order.CreateStandardOrder();
  
  // Builder: caller configures
  new OrderBuilder().WithCustomerName(...).Build();
  ```

- **Builder without validation** – A builder that doesn't validate in `Build()` can produce invalid objects, defeating the purpose.
  ```csharp
  // ❌ No validation
  public Pizza Build() => new Pizza(_size, _hasCheese, _toppings);
  
  // ✓ Validate before returning
  public Pizza Build()
  {
      if (string.IsNullOrEmpty(_size))
          throw new InvalidOperationException("Size required");
      return new Pizza(_size, _hasCheese, _toppings);
  }
  ```

## Quick recap

- **Constructor + named arguments**: Simple, direct; use for small objects.
- **Object initializer**: Clear property assignment; use with `init` and `required` for simple data.
- **Record with `with`**: Immutable data with copying; use for value types.
- **Factory method**: Predefined configurations; use for standard variants.
- **Builder**: Flexible, fluent, multi-step construction; use for complex, optional-heavy objects.
- Choose based on complexity, readability, and validation needs.
- Builders shine with 5+ optional parameters, multi-step setup, or multiple representations.
- Don't over-engineer simple objects.
