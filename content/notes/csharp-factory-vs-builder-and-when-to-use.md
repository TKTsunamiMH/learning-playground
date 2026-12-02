---
title: Factory vs. Builder and When to Use in C#
topic: C#
tags: [csharp, factory, builder, design-pattern, comparison]
date: 2026-12-02
---

# Factory vs. Builder and When to Use in C#

The **Factory** and **Builder** patterns both create objects, but they solve different problems. A factory decides *which* object to create (and hides the concrete type); a builder controls *how* a complex object is assembled step by step. Understanding the difference helps you choose the right tool. Often, they can even be combined.

## The core difference in one table

| Aspect | Factory | Builder | Constructor | Object Initializer | Record |
|--------|---------|---------|-------------|-------------------|--------|
| **Main job** | Decide WHICH object to create (hides concrete type) | Decide HOW to assemble one object step by step | Create an object with fixed parameters | Create an object with optional parameters | Create an object (data class) with required fields |
| **Number of steps** | One call | Many calls, then `Build()` | One call | One call | One call |
| **Return type** | Interface or base class | The concrete class (or build result) | The concrete class | The concrete class | The concrete class |
| **Number of products** | One per factory method | One | One | One | One |
| **When to use** | Choose between types (payment methods, database providers) | Complex object with many optional/validated fields | Simple object with few parameters | Optional parameters and readable setup | Data-only class, records as return types |
| **Example** | `PaymentFactory.Create("paypal")` returns `IPayment` | `new OrderBuilder().WithName("Alice").WithEmail(...).Build()` | `new Person("Alice", 30)` | `new Person { FirstName = "Alice", Age = 30 }` | `record Person(string Name, int Age)` |

## Decision guide: which pattern to use?

**Question 1:** How many parameters does the object need?

- **Few (1–3)**: Constructor.
- **Many optional or validated**: Builder.
- **Decision between multiple types**: Factory.

**Question 2:** How many different types might you create?

- **One type**: Constructor, initializer, or builder.
- **Multiple types at runtime**: Factory.

**Question 3:** Is the object simple or complex?

- **Simple data class**: Constructor or record.
- **Complex assembly with validation**: Builder.
- **Choosing implementations**: Factory.

**Decision flowchart:**

```mermaid
flowchart TD
    A["Do I need to create an object?"] -->|Yes| B["How many different types?"]
    B -->|One type| C["How many parameters?"]
    B -->|Multiple types| D["Use Factory"]
    C -->|1-3| E["Use Constructor"]
    C -->|Many, optional| F["Use Builder"]
    C -->|Data class| G["Use Record or Initializer"]
    D --> H["Factory determines WHICH type to create"]
    E --> I["Constructor creates THE object"]
    F --> J["Builder assembles THE object step by step"]
    G --> K["Record or initializer creates THE object"]
```

## Detailed comparison: Factory vs. Builder

### Factory: choosing which payment type

```csharp
// Factory: I want to create AN object, but I don't know which concrete type until runtime.
// The factory hides the concrete type behind an interface.

public interface IPayment
{
    void Charge(decimal amount);
}

public class CreditCardPayment : IPayment
{
    public void Charge(decimal amount)
        => Console.WriteLine($"Charged ${amount} to card");
}

public class PayPalPayment : IPayment
{
    public void Charge(decimal amount)
        => Console.WriteLine($"Charged ${amount} via PayPal");
}

public class PaymentFactory
{
    public static IPayment Create(string method) => method switch
    {
        "creditcard" => new CreditCardPayment(),
        "paypal" => new PayPalPayment(),
        _ => throw new ArgumentException()
    };
}

// Usage: I don't care which concrete type; I just ask for "a payment"
var payment = PaymentFactory.Create("paypal");  // Returns IPayment
payment.Charge(100);
// Output: Charged $100 via PayPal
```

**Key point:** The caller never knows if it's a `CreditCardPayment` or `PayPalPayment`.

### Builder: assembling a complex order

```csharp
// Builder: I need to CREATE ONE complex object with many optional fields and validation.
// The builder guides me step by step.

public class Order
{
    public string CustomerName { get; }
    public string Email { get; }
    public string Address { get; }
    public bool IsExpressed { get; }
    public decimal? Discount { get; }
    public int? TaxId { get; }

    private Order(OrderBuilder builder)
    {
        CustomerName = builder.CustomerName;
        Email = builder.Email;
        Address = builder.Address;
        IsExpressed = builder.IsExpressed;
        Discount = builder.Discount;
        TaxId = builder.TaxId;
    }

    public class OrderBuilder
    {
        public string CustomerName { get; set; }
        public string Email { get; set; }
        public string Address { get; set; }
        public bool IsExpressed { get; set; }
        public decimal? Discount { get; set; }
        public int? TaxId { get; set; }

        public OrderBuilder WithCustomerName(string name)
        {
            if (string.IsNullOrEmpty(name))
                throw new ArgumentException("Name required");
            CustomerName = name;
            return this;
        }

        public OrderBuilder WithEmail(string email)
        {
            if (!email.Contains("@"))
                throw new ArgumentException("Valid email required");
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

// Usage: I'm building ONE order, step by step, with validation at each step.
var order = new Order.OrderBuilder()
    .WithCustomerName("Alice")
    .WithEmail("alice@example.com")
    .WithAddress("123 Main St")
    .ExpressShipping()
    .WithTaxId(42)
    .Build();
```

**Key point:** The builder assembles *one* `Order` through validated steps.

## Can they be combined?

Yes! A factory can return a builder, or a builder can use a factory:

### Factory returns a builder

```csharp
// A factory that provides a pre-configured builder
public class PaymentOrderBuilder
{
    public static Order.OrderBuilder CreateWithPayment(IPayment payment)
    {
        // The factory pre-configures the builder based on the payment type
        var builder = new Order.OrderBuilder();
        
        if (payment is CreditCardPayment)
            builder.WithAddress("Delivery required for credit card");
        else if (payment is PayPalPayment)
            builder.WithAddress("Delivery optional for PayPal");

        return builder;
    }
}

// Usage:
var payment = PaymentFactory.Create("paypal");
var order = PaymentOrderBuilder.CreateWithPayment(payment)
    .WithCustomerName("Bob")
    .WithEmail("bob@example.com")
    .Build();
```

### Builder uses a factory

```csharp
public class ComplexOrderBuilder
{
    private IPayment _payment;

    public ComplexOrderBuilder WithPayment(string paymentMethod)
    {
        // The builder uses a factory internally to create the payment
        _payment = PaymentFactory.Create(paymentMethod);
        return this;
    }

    public Order Build()
    {
        return new Order { PaymentMethod = _payment };
    }
}

// Usage:
var order = new ComplexOrderBuilder()
    .WithPayment("paypal")
    .Build();
```

## Factory and SOLID principles

The Factory pattern respects key SOLID principles:

| Principle | How Factory Helps |
|-----------|---|
| **Open/Closed** | Open for extension (add a new payment type), closed for modification (don't edit the factory's switch). |
| **Dependency Inversion** | Clients depend on `IPayment`, not concrete `CreditCardPayment`. |
| **Single Responsibility** | The factory's only job is to decide which type to create. |

See [Design Patterns](/content/glossary/design-pattern.md) and [SOLID Principles](/content/glossary/solid.md) for more.

## Other related patterns

| Pattern | Purpose | Link |
|---------|---------|------|
| **Strategy** | Choose an algorithm at runtime (similar structure to factory, but the product already exists, not created) | [Strategy pattern](/content/glossary/strategy.md) (if available) |
| **Prototype** | Create a copy of an existing object | [Prototype pattern](/content/glossary/prototype.md) (if available) |
| **Singleton** | Ensure only one instance exists | Usually replaced by DI container lifetimes (Singleton scope) |

## Common mistakes

1. **Using a factory when a constructor or builder is simpler**
   ```csharp
   // ❌ Overkill: only one type, so why hide it?
   public class PaymentFactory
   {
       public static IPayment Create()
           => new CreditCardPayment();
   }

   // ✓ Just use the constructor
   var payment = new CreditCardPayment();
   ```

2. **A factory that returns the concrete class**
   - Defeats the whole point; the caller is still tightly coupled to `CreditCardPayment`.

   ```csharp
   // ❌ No benefit
   public static CreditCardPayment Create()
       => new CreditCardPayment();

   // ✓ Return the interface
   public static IPayment Create()
       => new CreditCardPayment();
   ```

3. **Using a builder for a simple object**
   ```csharp
   // ❌ Builder for two parameters? Overkill.
   var person = new Person.PersonBuilder()
       .WithName("Alice")
       .WithAge(30)
       .Build();

   // ✓ Just use constructor or initializer
   var person = new Person { Name = "Alice", Age = 30 };
   ```

4. **Mixing up Factory (which type?) and Builder (how to assemble?)**
   - Factory decides the type; builder assembles the object. They answer different questions.

## Quick recap

- **Factory**: "Which object should I create?" Hides the concrete type behind an interface.
- **Builder**: "How do I assemble this complex object?" Step-by-step construction with validation.
- **Constructor**: Simple objects with few parameters.
- **Record**: Data-only classes; immutable by default.
- **Object initializer**: Optional properties, readable syntax.
- **Decision**: Lots of types at runtime → Factory; complex assembly → Builder; simple object → constructor.
- **Combo**: A factory can return a builder, or a builder can use a factory.

## Learn more

- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Detailed factory overview.
- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – The simplest factory form.
- [Factory Method Pattern](/content/notes/csharp-factory-method-pattern.md) – Inheritance-based factory.
- [Abstract Factory Pattern](/content/notes/csharp-abstract-factory-pattern.md) – Factories for families of objects.
- [Builder Pattern Basics](/content/notes/csharp-builder-pattern-basics.md) – Detailed builder overview.
- [Builder Alternatives and When to Use](/content/notes/csharp-builder-alternatives-and-when-to-use.md) – Builder vs. other approaches.
