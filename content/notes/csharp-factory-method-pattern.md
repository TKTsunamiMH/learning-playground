---
title: Factory Method Pattern in C#
topic: C#
tags: [csharp, factory-method, design-pattern, creational, inheritance]
date: 2026-12-02
---

# Factory Method Pattern in C#

The **Factory Method** (a classic Gang of Four pattern) is a creational design pattern where an abstract base class (or interface) declares an abstract (or virtual) method for creating objects, and concrete subclasses override that method to decide which product to create. Unlike the simple factory, the Factory Method uses *inheritance*—the base class defines the template, and subclasses customize it. This is useful when you have a family of creators, each deciding which product to instantiate.

## The classic example: Logistics and Transportation

Imagine a logistics company with different transportation methods for different regions:

```csharp
// Abstract creator: declares the factory method
public abstract class Logistics
{
    // Template method: uses the factory method but doesn't know the concrete type
    public void PlanDelivery()
    {
        var transport = CreateTransport();  // Factory method (abstract)
        Console.WriteLine("Planning delivery...");
        transport.Deliver();
    }

    // Factory method: abstract, to be implemented by subclasses
    protected abstract ITransport CreateTransport();
}

// Concrete creator: decides which transport to create
public class RoadLogistics : Logistics
{
    protected override ITransport CreateTransport()
        => new Truck();
}

public class SeaLogistics : Logistics
{
    protected override ITransport CreateTransport()
        => new Ship();
}

// Product interface: what all transports must implement
public interface ITransport
{
    void Deliver();
}

// Concrete products
public class Truck : ITransport
{
    public void Deliver()
        => Console.WriteLine("Delivering by truck on road");
}

public class Ship : ITransport
{
    public void Deliver()
        => Console.WriteLine("Delivering by ship on sea");
}

// Usage:
Logistics roadLogistics = new RoadLogistics();
roadLogistics.PlanDelivery();
// Output:
// Planning delivery...
// Delivering by truck on road

Logistics seaLogistics = new SeaLogistics();
seaLogistics.PlanDelivery();
// Output:
// Planning delivery...
// Delivering by ship on sea
```

**Key insight:** The base class `Logistics` doesn't know whether it's working with a `Truck` or a `Ship`. Each subclass decides which concrete transport to create by implementing `CreateTransport()`.

## Another example: Document creators

```csharp
// Abstract creator
public abstract class DocumentCreator
{
    public void OpenDocument()
    {
        var page = CreatePage();  // Factory method
        Console.WriteLine("Opening document with a new page...");
        page.Display();
    }

    protected abstract IPage CreatePage();
}

// Concrete creators
public class PdfDocumentCreator : DocumentCreator
{
    protected override IPage CreatePage()
        => new PdfPage();
}

public class WordDocumentCreator : DocumentCreator
{
    protected override IPage CreatePage()
        => new WordPage();
}

// Product interface
public interface IPage
{
    void Display();
}

// Concrete products
public class PdfPage : IPage
{
    public void Display()
        => Console.WriteLine("Displaying PDF page");
}

public class WordPage : IPage
{
    public void Display()
        => Console.WriteLine("Displaying Word page");
}

// Usage:
DocumentCreator pdfCreator = new PdfDocumentCreator();
pdfCreator.OpenDocument();
// Output:
// Opening document with a new page...
// Displaying PDF page

DocumentCreator wordCreator = new WordDocumentCreator();
wordCreator.OpenDocument();
// Output:
// Opening document with a new page...
// Displaying Word page
```

## How it differs from Simple Factory

| Aspect | Simple Factory | Factory Method |
|--------|---|---|
| **Decision maker** | A single method (static or instance) with a parameter (enum, string, type) | Each subclass decides |
| **Extension** | Edit the switch/if-else; risk breaking existing code | Add a new subclass; existing code unchanged (Open/Closed Principle) |
| **Inheritance** | Usually none; just a utility class | Required; creator subclasses override factory method |
| **Variability** | "Which type do I need based on this parameter?" | "Which type does *this* subclass of creator need?" |
| **Complexity** | Simple, one class | More involved, requires a class hierarchy |
| **When to use** | A few fixed types, decision based on simple input | A family of related creators, each with its own product type |

## Diagram: Factory Method structure

```mermaid
classDiagram
    class Creator {
        +PlanDelivery()*
        #CreateTransport()*
    }
    class RoadLogistics {
        #CreateTransport() ITransport
    }
    class SeaLogistics {
        #CreateTransport() ITransport
    }
    class ITransport {
        <<interface>>
        +Deliver()
    }
    class Truck {
        +Deliver()
    }
    class Ship {
        +Deliver()
    }

    Creator <|-- RoadLogistics
    Creator <|-- SeaLogistics
    ITransport <|-- Truck
    ITransport <|-- Ship
    Creator --> ITransport
```

## When Factory Method fits

1. **A framework or base class that needs creation hooks**
   - The base class `Logistics` doesn't know about road vs. sea, but it orchestrates the workflow. Subclasses provide the concrete products.

2. **A family of related creators**
   - Each creator (Truck, Ship) has its own way of doing something. Using inheritance makes sense.

3. **New types arrive often**
   - Instead of editing the factory's switch, add a new subclass.

4. **Tight integration between creator and product**
   - The creator knows not just *which* product to create, but also how to use it in a specific way (see the `PlanDelivery()` method).

## When Factory Method is overkill

- **Only one or two types**: Simple Factory is simpler.
- **Decision is based on external configuration, not the creator's nature**: Simple Factory or Dependency Injection is better.
- **Creators are themselves short-lived or stateless**: Static factory methods are simpler.

## Common mistakes

1. **Making the factory method non-abstract (but never actually overriding it)**
   ```csharp
   // ❌ Virtual but subclasses forget to override
   protected virtual ITransport CreateTransport()
       => new Truck();  // Default, but subclasses can forget to override

   // ✓ Abstract forces subclasses to decide
   protected abstract ITransport CreateTransport();
   ```

2. **Tight coupling between creator and product in the base class**
   - The base class `Logistics` should work with the *interface* `ITransport`, not concrete classes. See [Interfaces Basics](/content/notes/csharp-interfaces-basics.md).

   ```csharp
   // ❌ Base class knows too much
   public abstract class Logistics
   {
       public void PlanDelivery()
       {
           Truck t = CreateTransport() as Truck;  // Knows Truck!
           t.LoadCargo();
       }
   }

   // ✓ Work with the interface
   public abstract class Logistics
   {
       public void PlanDelivery()
       {
           var transport = CreateTransport();
           transport.Deliver();  // Generic operation
       }
   }
   ```

3. **Overcomplicating with too many subclasses**
   - If you need 20 subclasses, reconsider: maybe Simple Factory with a registry, or Dependency Injection, is simpler.

## Quick recap

- **What it does**: Base class declares an abstract factory method; subclasses override it to create their own products.
- **Key benefit**: Respects Open/Closed Principle—extend by subclassing, not by editing the factory's switch.
- **Main difference from Simple Factory**: Uses inheritance; decision is per subclass, not per parameter.
- **When to use**: Family of related creators, or a framework that needs extension hooks.
- **Trade-off**: More complex than Simple Factory; use when inheritance adds clarity.

## Learn more

- [Factory Pattern Basics](/content/notes/csharp-factory-pattern-basics.md) – Overview of all factory forms.
- [Simple Factory and Static Factory Methods](/content/notes/csharp-simple-factory-and-static-factory-methods.md) – The simpler factory form.
- [Abstract Factory Pattern](/content/notes/csharp-abstract-factory-pattern.md) – For families of related products.
- [Inheritance](/content/notes/csharp-interfaces-basics.md) – Understanding base classes and virtual/override.
- [Abstract Classes](/content/notes/csharp-interfaces-vs-abstract-class.md) – When to use abstract instead of interface.
- [Polymorphism Explained](/content/notes/csharp-polymorphism-explained.md) – How subtype polymorphism enables this pattern.
