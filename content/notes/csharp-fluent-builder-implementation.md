---
title: Fluent Builder Implementation in C#
topic: C#
tags: [csharp, builder, fluent, chaining, implementation]
date: 2026-12-01
---

# Fluent Builder Implementation in C#

This note covers the step-by-step mechanics of writing a fluent builder: private fields, methods that return `this`, immutable products, validation in `Build()`, handling collections, and common patterns.

## Basic fluent builder structure

A fluent builder has these components:

1. **Private fields** – Store configuration as the builder is called
2. **With...() / Add...() methods** – Return `this` to enable method chaining
3. **Build() method** – Creates the final immutable product, with validation

```csharp
public class PizzaBuilder
{
    // 1. Private fields to hold configuration
    private string _size;
    private bool _hasCheese;
    private List<string> _toppings = new();

    // 2. Configuration methods return "this" for chaining
    public PizzaBuilder WithSize(string size)
    {
        _size = size;
        return this;  // ← key: return this, not void or Pizza
    }

    public PizzaBuilder AddCheese()
    {
        _hasCheese = true;
        return this;
    }

    public PizzaBuilder AddTopping(string topping)
    {
        _toppings.Add(topping);
        return this;
    }

    // 3. Build() creates the product, validates, and returns
    public Pizza Build()
    {
        if (string.IsNullOrEmpty(_size))
            throw new InvalidOperationException("Size is required");

        return new Pizza(_size, _hasCheese, _toppings);
    }
}

// Usage: fluent, readable method chaining
var pizza = new PizzaBuilder()
    .WithSize("large")
    .AddCheese()
    .AddTopping("pepperoni")
    .AddTopping("mushrooms")
    .Build();

Console.WriteLine($"Size: {pizza.Size}, Cheese: {pizza.HasCheese}, Toppings: {string.Join(", ", pizza.Toppings)}");
// Output: Size: large, Cheese: True, Toppings: pepperoni, mushrooms
```

## Immutable products with private or internal constructors

The product class should have a private or internal constructor so only the builder can create instances:

```csharp
public class Pizza
{
    public string Size { get; }
    public bool HasCheese { get; }
    public IReadOnlyList<string> Toppings { get; }

    // Private constructor: only the builder (or static factory) can call this
    internal Pizza(string size, bool hasCheese, List<string> toppings)
    {
        Size = size;
        HasCheese = hasCheese;
        Toppings = toppings.AsReadOnly();  // Expose as read-only to prevent external modification
    }
}
```

**Why immutable products?**
- Once built, the pizza is fixed and cannot be modified.
- The builder is the only valid way to create a Pizza.
- Tests and callers can't accidentally break the invariants.

For more details on access control, see [Access Modifiers in C#](/content/notes/csharp-access-modifiers.md).

## Validation inside Build()

The `Build()` method is where you enforce business rules. Required fields and constraints are checked here:

```csharp
public class OrderBuilder
{
    private string _customerName;
    private string _email;
    private decimal _totalPrice;
    private List<OrderItem> _items = new();

    public OrderBuilder WithCustomerName(string name)
    {
        _customerName = name;
        return this;
    }

    public OrderBuilder WithEmail(string email)
    {
        _email = email;
        return this;
    }

    public OrderBuilder AddItem(OrderItem item)
    {
        _items.Add(item);
        return this;
    }

    public Order Build()
    {
        // Required field checks
        if (string.IsNullOrEmpty(_customerName))
            throw new InvalidOperationException("Customer name is required");
        if (string.IsNullOrEmpty(_email))
            throw new ArgumentException("Email is required", nameof(_email));

        // Business rule checks
        if (_items.Count == 0)
            throw new InvalidOperationException("Order must have at least one item");

        return new Order(_customerName, _email, _items);
    }
}

// Usage:
try
{
    var order = new OrderBuilder()
        .WithCustomerName("Bob")
        // Forgot to add email and items!
        .Build();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
    // Output: Error: Email is required
}
```

**When to throw exceptions:** Use `InvalidOperationException` for missing required fields or violated business logic. For invalid parameters (e.g., negative price), use `ArgumentException`. See [Exception Handling Best Practices](/content/notes/csharp-exception-handling-best-practices.md).

## Default values and builder reuse

Builders can be reused or given defaults:

```csharp
public class PlayerBuilder
{
    private string _name = "Unknown Player";
    private int _level = 1;
    private int _health = 100;

    public PlayerBuilder WithName(string name)
    {
        _name = name;
        return this;
    }

    public PlayerBuilder WithLevel(int level)
    {
        _level = level;
        return this;
    }

    public PlayerBuilder WithHealth(int health)
    {
        _health = health;
        return this;
    }

    public Player Build()
    {
        return new Player(_name, _level, _health);
    }
}

// First build
var hero = new PlayerBuilder()
    .WithName("Hero")
    .WithLevel(10)
    .Build();

// Second build: reuse the same builder instance (creates a new Player each time)
var novice = new PlayerBuilder()
    .WithName("Novice")
    .Build();

Console.WriteLine($"{hero.Name} level {hero.Level}");
// Output: Hero level 10
Console.WriteLine($"{novice.Name} level {novice.Level}");
// Output: Novice level 1
```

**Warning:** If the builder holds a **mutable list** and you call `Build()` twice without resetting, both products will share the same list:

```csharp
// ❌ Bad: products share the list
var builder = new PizzaBuilder().AddTopping("pepperoni");
var pizza1 = builder.Build();
builder.AddTopping("mushroom");  // This affects pizza1 too!
var pizza2 = builder.Build();

Console.WriteLine(pizza1.Toppings.Count);  // 2 (both pizzas share the list!)
```

**Solution:** Create a fresh list in `Build()` or reset the builder:

```csharp
// ✓ Good: clone the list in Build()
public Pizza Build()
{
    return new Pizza(_size, _hasCheese, new List<string>(_toppings));
}

// Or reset the builder after each build
public Pizza Build()
{
    var pizza = new Pizza(_size, _hasCheese, _toppings);
    _toppings = new();  // Reset for next build
    return pizza;
}
```

## Handling optional and collection parameters

Use separate methods for different kinds of configuration:

```csharp
public class ReportBuilder
{
    private string _title = "";
    private List<string> _sections = new();
    private string _footer = "";

    public ReportBuilder WithTitle(string title)
    {
        _title = title;
        return this;
    }

    // Add individual items to a collection
    public ReportBuilder AddSection(string section)
    {
        _sections.Add(section);
        return this;
    }

    // Replace entire collection
    public ReportBuilder WithSections(List<string> sections)
    {
        _sections = new List<string>(sections);
        return this;
    }

    public ReportBuilder WithFooter(string footer)
    {
        _footer = footer;
        return this;
    }

    public Report Build()
    {
        return new Report(_title, _sections, _footer);
    }
}

// Usage: mix of single values and multiple additions
var report = new ReportBuilder()
    .WithTitle("Annual Report")
    .AddSection("Introduction")
    .AddSection("Financials")
    .AddSection("Conclusion")
    .WithFooter("© 2026")
    .Build();

Console.WriteLine(report.Title);
// Output: Annual Report
```

## Nested builder (Product.Builder)

A common pattern is to nest the builder inside the product class:

```csharp
public class Car
{
    public string Brand { get; }
    public string Model { get; }
    public string Color { get; }

    private Car(CarBuilder builder)
    {
        Brand = builder.Brand;
        Model = builder.Model;
        Color = builder.Color;
    }

    // Nested builder class
    public class CarBuilder
    {
        public string Brand { get; set; }
        public string Model { get; set; }
        public string Color { get; set; } = "Black";  // Default

        public CarBuilder WithBrand(string brand)
        {
            Brand = brand;
            return this;
        }

        public CarBuilder WithModel(string model)
        {
            Model = model;
            return this;
        }

        public CarBuilder WithColor(string color)
        {
            Color = color;
            return this;
        }

        public Car Build()
        {
            if (string.IsNullOrEmpty(Brand))
                throw new InvalidOperationException("Brand is required");
            if (string.IsNullOrEmpty(Model))
                throw new InvalidOperationException("Model is required");

            return new Car(this);
        }
    }
}

// Usage: Product.Builder pattern
var myCar = new Car.CarBuilder()
    .WithBrand("Toyota")
    .WithModel("Camry")
    .WithColor("Blue")
    .Build();

Console.WriteLine($"{myCar.Brand} {myCar.Model}, {myCar.Color}");
// Output: Toyota Camry, Blue
```

**Benefit:** The builder is closely associated with the product; they're in the same namespace and grouped logically.

## Naming conventions

| Method prefix | Use when | Example |
|---|---|---|
| **With...** | Setting a single value | `WithName()`, `WithSize()`, `WithColor()` |
| **Add...** | Adding to a collection | `AddTopping()`, `AddSection()`, `AddTag()` |
| **Set...** | Explicit setting (less common in fluent APIs) | `SetTimeout()` (but `WithTimeout()` is preferred) |
| **Build()** / **Create()** | Final method to create the product | `Build()` is standard for builders |

**Tip:** Be consistent. Use `With...` for the same builder, not mixing `With...` and `Set...`.

## Mermaid sequence diagram

```mermaid
sequenceDiagram
    participant Client
    participant Builder
    participant Product

    Client->>+Builder: new PizzaBuilder()
    Builder-->>-Client: builder
    
    Client->>+Builder: WithSize("large")
    Builder-->>-Client: this
    
    Client->>+Builder: AddTopping("pepperoni")
    Builder-->>-Client: this
    
    Client->>+Builder: Build()
    Builder->>Builder: Validate required fields
    Builder->>+Product: new Pizza(config)
    Product-->>-Builder: instance
    Builder-->>-Client: pizza
```

## Common mistakes

- **Forgetting to return `this`**: If a configuration method returns `void`, chaining breaks immediately.
  ```csharp
  // ❌ Breaks chaining
  public void WithSize(string size) { _size = size; }
  
  // ✓ Enables chaining
  public PizzaBuilder WithSize(string size) { _size = size; return this; }
  ```

- **Build() returning invalid objects**: If `Build()` doesn't validate, half-built objects escape to callers.
  ```csharp
  // ❌ No validation
  public Pizza Build() => new Pizza(_size, _hasCheese, _toppings);
  
  // ✓ Validates before returning
  public Pizza Build()
  {
      if (string.IsNullOrEmpty(_size))
          throw new InvalidOperationException("Size is required");
      return new Pizza(_size, _hasCheese, _toppings);
  }
  ```

- **Mutable products**: Public setters on the product undermine the builder's immutability guarantee.
  ```csharp
  // ❌ Mutable product defeats the purpose
  public class Pizza { public string Size { get; set; } }
  
  // ✓ Immutable product
  public class Pizza { public string Size { get; } }
  ```

## Quick recap

- Fluent builders use private fields, `With.../Add...` methods that return `this`, and a `Build()` method.
- Each method returns `this` to enable method chaining.
- Products are immutable with init-only or private/read-only properties.
- Validation happens in `Build()` before creating the product.
- Use defaults for optional fields; collect multiple items in lists.
- Nest the builder inside the product as a common pattern.
- Naming: `With...` for single values, `Add...` for collections, `Build()` to finalize.
