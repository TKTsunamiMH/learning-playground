---
title: C# Extension Methods Cheatsheet
topic: C#
tags: [csharp, cheatsheet, extension-method, reference]
date: 2026-11-30
---

# C# Extension Methods Cheatsheet

Quick reference for the syntax, rules, common patterns, and mistakes when writing and using extension methods.

## Syntax template

```csharp
public static class NameExtensions              // Static class
{
    public static ReturnType MethodName(        // Static method
        this TypeToExtend parameter,            // First param: "this" + type
        OtherType otherParam = default)         // Additional params (optional)
    {
        // Method body
        return result;
    }
}

// Called as an instance method:
var instance = new TypeToExtend();
var result = instance.MethodName(otherValue);

// Compiler transforms to:
// ReturnType result = NameExtensions.MethodName(instance, otherValue);
```

## Rules checklist

| Rule | Required? | Example |
|------|-----------|---------|
| Class is `static` | ✓ | `public static class StringExtensions` |
| Method is `static` | ✓ | `public static string Shorten(...)` |
| First parameter has `this` | ✓ | `this string text` |
| Only one `this` parameter | ✓ | Don't do `this string a, this int b` |
| Class is not `private` | ✓ | Make it `public` or `internal` |
| Class is not nested | Recommended | Put it at file top level |
| Namespace imported with `using` | ✓ | `using MyApp.Extensions;` |

## Examples: extend different types

| Extend | Syntax | Example |
|--------|--------|---------|
| **String** | `this string text` | `public static bool IsPalindrome(this string text)` |
| **Int** | `this int number` | `public static bool IsEven(this int n) => n % 2 == 0` |
| **IEnumerable<T>** | `this IEnumerable<T> source` | `public static T? Second<T>(this IEnumerable<T> s)` |
| **Interface** | `this IMyInterface i` | `public static void Log(this IDisposable d)` |
| **Custom class** | `this MyClass obj` | `public static string GetKey(this MyClass obj)` |
| **Enum** | `this MyEnum e` | `public static string GetLabel(this MyEnum e)` |

## Common patterns

| Pattern | Use case | Example |
|---------|----------|---------|
| **Convenience helper** | Small utility on framework types | `text.Truncate(10)` |
| **Fluent chaining** | Return same type, enable `.Method().Method()` | LINQ, configuration APIs |
| **On interface** | Same impl for all types implementing interface | `entity.GetKey()` for `IEntity` |
| **Generic** | Work with many types via generics | `IEnumerable<T>.Where()`, `IEnumerable<T>.First<T>()` |
| **Service registration** | ASP.NET Core: `AddMyServices(this IServiceCollection)` |
| **Null-safe** | Validate `this` parameter or handle `null` | `text?.IsNullOrEmpty()` |

## Priority rule: instance methods always win

If the type already has an **instance method** with the same name and signature, the instance method is called; the extension method is never used:

```csharp
public static class StringExtensions
{
    public static bool Contains(this string text, string value)
    {
        Console.WriteLine("Extension method");
        return false;
    }
}

var text = "Hello";
var result = text.Contains("ell");  // Calls instance method (true), not extension
// Output: "true" (no "Extension method" printed)
```

**Why?** The compiler prefers concrete methods, keeping existing behavior safe.

## Extension vs helper vs inheritance: comparison

| Feature | Extension method | Static helper | Instance method | Inheritance |
|---------|------------------|----------------|--------------------|-------------|
| **Access to private members** | ✗ | ✗ | ✓ | ✓ (via protected) |
| **Discoverable via IntelliSense** | ✓* | ✗ | ✓ | ✓ |
| **Overridable (virtual)** | ✗ | ✗ | ✓ | ✓ |
| **Works on framework types** | ✓ | ✓ | ✗ | ✗ |
| **Method chaining possible** | ✓ | ✓ | ✓ | ✓ |
| **Easy to test/mock** | ✗ (static) | ✗ (static) | ✓ | ✓ |
| **Best for** | Small helpers on existing types | Utilities (less discoverable) | Behavior with state | Type hierarchies |

\* Only if namespace is imported with `using`.

**Decision:**
- **Extension method** → Utility on framework type or third-party type
- **Static helper** → Utility when IntelliSense doesn't matter
- **Instance method** → Behavior tied to object state; your own class
- **Inheritance** → Type-specific behavior; "is-a" relationship

## Where you already use extension methods

| Place | Methods | Why `using` is needed |
|-------|---------|----------------------|
| **LINQ** | `Where()`, `Select()`, `OrderBy()`, `First()`, `Count()` | Defined in `System.Linq` namespace |
| **ASP.NET Core services** | `AddScoped()`, `AddSingleton()`, `UseRouting()` | Defined in `Microsoft.Extensions.DependencyInjection` |
| **IEnumerable<T>** | Most LINQ methods | Extension methods on the interface |
| **EF Core** | `Include()`, `Where()`, `FromSql()` | Defined in `Microsoft.EntityFrameworkCore` |
| **Testing libraries** | Fluent Assertions: `Should().Be()` | Defined in test-specific namespaces |

**Missing `using`?** You get **CS1061**: "Type 'X' does not contain a definition for 'Y'".

```csharp
// ❌ Without "using System.Linq"
var evens = numbers.Where(n => n % 2 == 0);  // CS1061

// ✓ With "using System.Linq"
using System.Linq;
var evens = numbers.Where(n => n % 2 == 0);  // ✓
```

## Common compiler errors and fixes

| Error | Cause | Fix |
|-------|-------|-----|
| **CS1109** | Missing `static` on class or method | Add `static static class` and `public static` method |
| **CS1061** | Namespace not imported | Add `using NamespaceName;` at the top |
| **CS0121** | Ambiguous extension method call (two extensions with same name) | Use fully qualified name or remove one import |
| **CS0737** | Extension method not declared `public` | Make it `public static` |
| **NullReferenceException** | Called on `null` and method uses the value | Validate with `ArgumentNullException.ThrowIfNull()` or return `null` safely |

## Best practices

1. **Name the class `TypeNameExtensions`** – Convention makes it easy to find. Example: `StringExtensions`, `EnumerableExtensions`.

2. **One extension class per extended type** – Keep related helpers together.

3. **Add XML documentation comments** – Help other developers understand what the method does.

   ```csharp
   /// <summary>Converts a string to a URL-friendly slug.</summary>
   /// <param name="text">The text to convert.</param>
   /// <returns>A URL-friendly slug, lowercase with hyphens.</returns>
   public static string ToSlug(this string text) => ...
   ```

4. **Place in a namespace that reflects purpose** – Example: `MyApp.Extensions`, `Helpers.StringExtensions`.

5. **Return `this` for fluent chaining** – If method modifies and returns the same type.

   ```csharp
   public static Cart AddItem(this Cart cart, Item item)
   {
       cart.Items.Add(item);
       return cart;  // Enable chaining: cart.AddItem(a).AddItem(b)
   }
   ```

6. **Validate `this` parameter** – Use `ArgumentNullException.ThrowIfNull()` or handle `null` gracefully.

   ```csharp
   public static string Truncate(this string text, int length)
   {
       ArgumentNullException.ThrowIfNull(text);
       return text.Length > length ? text.Substring(0, length) + "..." : text;
   }
   ```

## Mermaid: How extension methods compile

```mermaid
flowchart LR
    A["Extension method call<br/>text.Shorten(5)"] -->|Compiler| B["Static method call<br/>StringExtensions.Shorten(text, 5)"]
    C["Namespace imported?<br/>using StringExtensions"] -->|Yes| A
    D["Namespace imported?"] -->|No| E["CS1061: not found"]
    C --> D
    style A fill:#e1f5ff
    style B fill:#fff3e0
    style E fill:#ffcdd2
```

## Mermaid: When to use extension methods

```mermaid
flowchart TD
    A["Should this be<br/>an extension method?"]
    A -->|Can you change<br/>the type?| B{"No"}
    A -->|Can you change<br/>the type?| C{"Yes"}
    B -->|Use extension| D["✓ Extension method"]
    C -->|Add to class| E["✓ Instance method"]
    D --> F["Framework type or<br/>third-party library"]
    E --> G["Your own class"]
    style D fill:#c8e6c9
    style E fill:#c8e6c9
```

## Quick cheat: syntax at a glance

```csharp
// Template
public static class MyTypeExtensions
{
    public static ReturnType NewMethod(this MyType obj, int param1)
    {
        return result;
    }
}

// Called as:
MyType instance = ...;
var output = instance.NewMethod(42);

// Real example: string
public static class StringExtensions
{
    public static bool IsPalindrome(this string text)
    {
        var cleaned = text.ToLower().Replace(" ", "");
        return cleaned == new string(cleaned.Reverse().ToArray());
    }
}

Console.WriteLine("racecar".IsPalindrome());  // true
```

## Quick recap

- Extension methods are `static` methods in a `static` class, with the first parameter using `this`.
- Syntax: `public static class StringExtensions { public static string Shorten(this string text, int len) { ... } }`
- Import the namespace with `using` or the method won't be found (CS1061).
- Instance methods always win over extensions with the same signature.
- Use for framework types, small helpers, and fluent APIs.
- Don't use when you can add an instance method to your own class.
- LINQ, ASP.NET Core, and testing libraries are built on extension methods.
