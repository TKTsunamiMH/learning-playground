---
title: Extension Methods Basics in C#
topic: C#
tags: [csharp, extension-method, static, syntactic-sugar]
date: 2026-11-30
---

# Extension Methods Basics in C#

An **extension method** lets you add a method to an existing type (a class, struct, interface, or even a built-in type like `string` or `int`) without changing its source code, without inheriting from it, and without recompiling it. When you call an extension method, it looks and feels like a normal instance method on that type, but behind the scenes the compiler transforms it into a static method call.

## The problem extension methods solve

Imagine you want to add a helper method to `string`:

```csharp
// ❌ Without extension methods: awkward static helper
public static class StringHelper
{
    public static string Shorten(string text, int maxLength)
    {
        return text.Length > maxLength 
            ? text.Substring(0, maxLength) + "..." 
            : text;
    }
}

// Usage: reads like a helper function
var result = StringHelper.Shorten("Hello, World!", 5);
Console.WriteLine(result);  // "Hello..."

// ✓ With extension methods: reads like a method on string
public static class StringExtensions
{
    public static string Shorten(this string text, int maxLength)
    {
        return text.Length > maxLength 
            ? text.Substring(0, maxLength) + "..." 
            : text;
    }
}

// Usage: reads like a normal method call
var result = "Hello, World!".Shorten(5);
Console.WriteLine(result);  // "Hello..."
```

## First complete example: IsPalindrome

```csharp
public static class StringExtensions
{
    public static bool IsPalindrome(this string text)
    {
        var cleaned = text.ToLower().Replace(" ", "");
        var reversed = new string(cleaned.Reverse().ToArray());
        return cleaned == reversed;
    }
}

// Usage:
Console.WriteLine("racecar".IsPalindrome());          // true
Console.WriteLine("hello world".IsPalindrome());      // false
Console.WriteLine("A man a plan a canal Panama".IsPalindrome());  // true
```

## The syntax: static class, static method, and "this"

```csharp
public static class StringExtensions  // ← Static class
{
    public static string Repeat(this string text, int times)
    //                    ^^^^
    //                    "this" keyword on FIRST parameter
    {
        var result = "";
        for (int i = 0; i < times; i++)
            result += text;
        return result;
    }
}

// Called as an instance method:
var repeated = "Ha".Repeat(3);  // "HaHaHa"
```

**Key parts:**
1. The containing class must be `static`
2. The method itself must be `static`
3. The first parameter uses the `this` keyword before the type: `this string text`
4. The type after `this` determines what type this method extends

## Behind the scenes: syntactic sugar

The compiler automatically converts extension method calls into static method calls. These are equivalent:

```csharp
// What you write:
var text = "Hello";
var shortened = text.Shorten(5);

// What the compiler does:
var text = "Hello";
var shortened = StringExtensions.Shorten(text, 5);  // Static call
```

**Important:** An extension method cannot access `private` members of the type it extends. See [Access Modifiers in C#](/notes/csharp-access-modifiers) for details.

## What can be extended

You can extend almost any type with extension methods:

| Type | Example |
|------|---------|
| Built-in types | `string`, `int`, `double`, `DateTime` |
| Collections | `List<T>`, `IEnumerable<T>`, `Dictionary<K, V>` |
| Interfaces | `IDisposable`, any custom interface |
| Your own classes | Your own classes and structs |
| Enums | Custom enums |

```csharp
// Extend int
public static class IntExtensions
{
    public static bool IsEven(this int number) => number % 2 == 0;
}

Console.WriteLine(5.IsEven());  // false
Console.WriteLine(4.IsEven());  // true

// Extend IEnumerable<T>
public static class EnumerableExtensions
{
    public static int CountEven<T>(this IEnumerable<int> numbers)
        => numbers.Count(n => n % 2 == 0);
}

var nums = new[] { 1, 2, 3, 4, 5, 6 };
Console.WriteLine(nums.CountEven());  // 3
```

## Extension methods are only syntactic sugar

The compiler treats `text.Shorten(10)` as if you wrote `StringExtensions.Shorten(text, 10)`. This means:
- An extension method has the same access as the static class: if it's `public`, anyone can use it (if they import the namespace).
- An extension method **cannot access private members** of the type it extends (it's not inside the type).
- IntelliSense shows extension methods alongside instance methods, so they feel native.

```csharp
public class Person
{
    private int _age;  // Private
}

public static class PersonExtensions
{
    public static void PrintAge(this Person person)
    {
        // ❌ Cannot access private _age
        // Console.WriteLine(person._age);  // Compiler error CS0122
        
        // Can only use public members or properties
    }
}
```

## Mermaid: How the compiler sees it

```mermaid
flowchart LR
    A["text.Shorten(10)<br/>extension call"] -->|Compiler transforms| B["StringExtensions.Shorten(text, 10)<br/>static call"]
    style A fill:#e1f5ff
    style B fill:#fff3e0
```

## Common mistakes

1. **Forgetting the `static` keyword** on the class or method: `public class StringExtensions { ... }` → Compiler error CS1109.

2. **Forgetting the `this` keyword** on the first parameter: `public static string Shorten(string text, int max)` → The method won't be treated as an extension method.

3. **Putting multiple `this` parameters** or `this` on a parameter that isn't first: Only the first parameter can have `this`.

## Quick recap

- Extension methods add methods to existing types without changing their source code.
- They are always static methods in a static class, with the first parameter using `this`.
- The compiler converts `text.Shorten(10)` to `StringExtensions.Shorten(text, 10)`.
- Extension methods cannot access private members; use public properties instead.
- You can extend any type: built-in types, your classes, interfaces, enums, generics.
- They are purely syntactic sugar—no magic, just a convenient syntax for static method calls.
