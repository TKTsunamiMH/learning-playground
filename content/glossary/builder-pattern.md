---
term: Builder pattern
fullName: Creational design pattern for constructing complex objects step by step
category: Design Pattern
tags: [csharp, builder, design-pattern, creational, pattern]
date: 2026-12-01
---

## In short
The Builder pattern is a creational design pattern that separates object construction from representation, allowing you to build complex objects step by step using a fluent, chainable API instead of large constructors.

## What it means for a C# developer
Instead of calling a constructor with many parameters (the "telescoping constructor" problem), you use a builder that offers readable methods to configure each part, then call `Build()` to create the final object:

```csharp
// Without Builder: confusing, error-prone
var order = new Order("Alice", "alice@example.com", "123 Main St", true, false, null, 42);

// With Builder: clear, readable, fluent
var order = new Order.OrderBuilder()
    .WithCustomerName("Alice")
    .WithEmail("alice@example.com")
    .WithAddress("123 Main St")
    .ExpressShipping()
    .WithTaxId(42)
    .Build();
```

## Example
```csharp
public class Pizza
{
    public string Size { get; }
    public List<string> Toppings { get; }

    private Pizza(PizzaBuilder builder)
    {
        Size = builder.Size;
        Toppings = builder.Toppings;
    }

    public class PizzaBuilder
    {
        public string Size { get; set; }
        public List<string> Toppings { get; set; } = new();

        public PizzaBuilder WithSize(string size) { Size = size; return this; }
        public PizzaBuilder AddTopping(string topping) { Toppings.Add(topping); return this; }
        public Pizza Build() => new Pizza(this);
    }
}

// Usage:
var pizza = new Pizza.PizzaBuilder()
    .WithSize("large")
    .AddTopping("pepperoni")
    .AddTopping("mushrooms")
    .Build();
```

## Why it's useful
- **Readable**: Each step is explicit and self-documenting.
- **Flexible**: Skip optional steps or configure them in any order.
- **Safe**: Validation in `Build()` ensures only valid objects are created.
- **Maintainable**: Constructor changes affect only the builder, not every call site.
- **Immutable products**: The final object is typically read-only, preventing accidental changes.

## Related terms
- [Fluent interface](/glossary/fluent-interface) (the fluent API style used by builders)
- [Design pattern](/glossary/design-pattern) (broader category)
- [Factory method](/glossary/factory-method) (alternative for simpler creation scenarios)

## Learn more
- [Builder Pattern Basics](/content/notes/csharp-builder-pattern-basics.md) – Full explanation with examples
- [Builder Pattern Cheatsheet](/content/cheatsheets/csharp-builder-pattern-cheatsheet.md) – Quick reference
