---
title: Builder Pattern Basics in C#
topic: C#
tags: [csharp, builder, design-pattern, creational, pattern]
date: 2026-12-01
---

# Builder Pattern Basics in C#

The **Builder pattern** is a creational design pattern that separates how a complex object is constructed from the finished object itself. Instead of calling a constructor with many parameters (or multiple overloads), you use a builder that offers step-by-step methods to configure and finally create the object. This solves the "telescoping constructor" problem and makes invalid intermediate states impossible.

## The problem: telescoping constructor

Imagine a class with many optional parameters:

```csharp
public class Order
{
    public string CustomerName { get; set; }
    public string Email { get; set; }
    public string Address { get; set; }
    public bool IsExpressed { get; set; }
    public bool IsInsured { get; set; }
    public decimal? Discount { get; set; }
    public int? TaxId { get; set; }

    // ❌ The telescoping constructor problem
    public Order(string customerName, string email, string address, 
                 bool isExpressed, bool isInsured, decimal? discount, int? taxId)
    {
        CustomerName = customerName;
        Email = email;
        Address = address;
        IsExpressed = isExpressed;
        IsInsured = isInsured;
        Discount = discount;
        TaxId = taxId;
    }
}

// Usage: What does each boolean mean? Hard to read and error-prone
var order = new Order("Alice", "alice@example.com", "123 Main St", true, false, null, 42);
```

**Problems:**
- Too many parameters make the code hard to read.
- Easy to pass arguments in the wrong order.
- Many overloads needed to support different combinations.
- Nothing prevents half-built, invalid objects.

## The solution: Builder pattern

```csharp
public class Order
{
    public string CustomerName { get; }
    public string Email { get; }
    public string Address { get; }
    public bool IsExpressed { get; }
    public bool IsInsured { get; }
    public decimal? Discount { get; }
    public int? TaxId { get; }

    // Private constructor: only the builder can create instances
    private Order(OrderBuilder builder)
    {
        CustomerName = builder.CustomerName;
        Email = builder.Email;
        Address = builder.Address;
        IsExpressed = builder.IsExpressed;
        IsInsured = builder.IsInsured;
        Discount = builder.Discount;
        TaxId = builder.TaxId;
    }

    // Builder nested class
    public class OrderBuilder
    {
        public string CustomerName { get; set; }
        public string Email { get; set; }
        public string Address { get; set; }
        public bool IsExpressed { get; set; }
        public bool IsInsured { get; set; }
        public decimal? Discount { get; set; }
        public int? TaxId { get; set; }

        public OrderBuilder WithCustomerName(string name)
        {
            CustomerName = name;
            return this;
        }

        public OrderBuilder WithEmail(string email)
        {
            Email = email;
            return this;
        }

        public OrderBuilder WithAddress(string address)
        {
            Address = address;
            return this;
        }

        public OrderBuilder ExpressShipping()
        {
            IsExpressed = true;
            return this;
        }

        public OrderBuilder WithInsurance()
        {
            IsInsured = true;
            return this;
        }

        public OrderBuilder WithDiscount(decimal discount)
        {
            Discount = discount;
            return this;
        }

        public OrderBuilder WithTaxId(int taxId)
        {
            TaxId = taxId;
            return this;
        }

        public Order Build()
        {
            if (string.IsNullOrEmpty(CustomerName))
                throw new InvalidOperationException("Customer name is required");
            if (string.IsNullOrEmpty(Email))
                throw new InvalidOperationException("Email is required");
            if (string.IsNullOrEmpty(Address))
                throw new InvalidOperationException("Address is required");

            return new Order(this);
        }
    }
}

// ✓ Usage: clear, readable, fluent
var order = new Order.OrderBuilder()
    .WithCustomerName("Alice")
    .WithEmail("alice@example.com")
    .WithAddress("123 Main St")
    .ExpressShipping()
    .WithTaxId(42)
    .Build();

Console.WriteLine($"{order.CustomerName} at {order.Address}");
// Output: Alice at 123 Main St
```

## Roles in the Builder pattern

| Role | Purpose | Example |
|------|---------|---------|
| **Product** | The complex object being constructed | `Order` class with many properties |
| **Builder** | Offers methods to configure each step and a `Build()` method | `OrderBuilder` with `With...()` methods |
| **Director** | (Optional) Knows a fixed recipe of steps; calls the builder in a standard order | A class with methods like `BuildStandardOrder()` |
| **Client** | Uses the builder to create the product | Code calling `new Order.OrderBuilder()...Build()` |

## Key characteristics

- **Immutability**: The product is typically immutable (read-only properties); only the builder can create it.
- **Fluent interface**: Methods return `this`, allowing method chaining.
- **Validation**: The `Build()` method checks required fields and rules before creating the product.
- **Step-by-step construction**: Call as many or as few methods as needed.

## Class diagram

```mermaid
classDiagram
    class Client
    class OrderBuilder {
        +string CustomerName
        +string Email
        +string Address
        +WithCustomerName(string): OrderBuilder
        +WithEmail(string): OrderBuilder
        +Build(): Order
    }
    class Order {
        +string CustomerName
        +string Email
        +string Address
        -Order(OrderBuilder)
    }
    
    Client --> OrderBuilder: creates
    OrderBuilder --> Order: builds
```

## Common mistakes

- **Builder returns inconsistent types**: Each fluent method must return `this` or the builder type, not `void` or the product type. This breaks method chaining.
- **Validation too late**: Waiting to validate in `Build()` is correct, but forgetting validation entirely can produce invalid objects silently.
- **Making the product mutable**: If you use public setters on the product, the builder's work can be undone. Use `private set` or init-only properties. See [Access Modifiers in C#](/content/notes/csharp-access-modifiers.md).

## Quick recap

- The Builder pattern separates object construction from its representation.
- It solves the "telescoping constructor" problem by offering fluent configuration methods.
- Use `private` constructor on the product to enforce going through the builder.
- The builder collects configuration, then `Build()` validates and creates the final immutable product.
- Fluent methods return `this`, enabling readable, chainable calls.
- Validation happens in `Build()` to prevent invalid objects.
