---
title: Extension Members in C# 14 and Beyond
topic: C#
tags: [csharp, extension, csharp14, dotnet10, language-feature]
date: 2026-11-30
---

# Extension Members in C# 14 and Beyond

**C# 14** (released with .NET 10) introduces extension members with an `extension` block syntax, extending the capabilities beyond the classic `this` parameter syntax. This note explains the idea and shows the latest additions.

## A short history

The classic extension method syntax (a static class with a `static` method using `this` on the first parameter) has been the standard since C# 3.0:

```csharp
// Classic syntax (C# 3.0+, still the standard)
public static class StringExtensions
{
    public static string Shorten(this string text, int length)
        => text.Length > length ? text.Substring(0, length) + "..." : text;
}

var result = "Hello".Shorten(3);  // "Hel..."
```

This syntax is **still fully supported** and **the most widely used** approach. Everything in [Extension Methods Basics](/notes/csharp-extension-methods-basics) and [Writing Extension Methods](/notes/csharp-writing-extension-methods) applies to all current .NET versions.

## Extension members: the new block syntax (C# 14+)

C# 14 adds an `extension` block syntax that allows extension properties, extension methods, and even static-style extensions in addition to classic instance extensions:

```csharp
// New syntax (C# 14+, requires .NET 10)
// Define extensions in an extension block
extension StringExtensions
{
    public static string Shorten(this string text, int length)
        => text.Length > length ? text.Substring(0, length) + "..." : text;

    // Extension property (new in C# 14)
    public static string ShortenedTo10(this string text)
        => text.Shorten(10);

    // Static extension (without "this")
    public static string DefaultSeparator { get; } = " | ";
}

var result = "Hello, World!".Shorten(5);  // "Hello..."
var prop = "Hello, World!".ShortenedTo10;  // "Hello, Wor..."
var sep = StringExtensions.DefaultSeparator;  // " | "
```

## Why extension members matter

The `extension` block syntax allows:
- **Extension properties** – Add computed properties to existing types.
- **Static extensions** – Add static members to existing types (no `this` parameter).
- **Cleaner organization** – Group all extensions for a type in one block.

However, **the classic `this` syntax remains the standard** because it works with all .NET versions (.NET Framework 3.5+, .NET Core, .NET 5+, etc.). Most codebases and libraries still use it.

## Important: Check your project's target framework

If your project targets **older .NET versions**, the new syntax won't work. Check your `.csproj` file:

```xml
<!-- .NET 10 (supports C# 14 extensions) -->
<TargetFramework>net10.0</TargetFramework>

<!-- .NET 9 and earlier: use classic syntax -->
<TargetFramework>net9.0</TargetFramework>
<TargetFramework>net8.0</TargetFramework>
<TargetFramework>net6.0</TargetFramework>
```

If you must support .NET 8 or earlier, **use the classic `this` syntax**. It's compatible everywhere and is what the vast majority of .NET projects use.

## Official documentation

For the latest details on C# 14 extension members, refer to the [official Microsoft C# 14 release notes](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14) and the [extension members proposal](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-14).

**Note:** The exact syntax and capabilities may evolve. When in doubt, check the official documentation rather than relying on examples.

## Classic syntax is still preferred

**Most production code** uses the classic `static class` with `this` syntax because:
- It works with **every .NET version** (Framework 3.5+, Core, 5+, etc.).
- It's **well-understood** and familiar to C# developers.
- It's **interoperable** with older projects and libraries.
- Many **third-party libraries** use it.

```csharp
// Classic syntax: works everywhere
public static class StringExtensions
{
    public static string Shorten(this string text, int length)
        => text.Length > length ? text.Substring(0, length) + "..." : text;
}

var result = "Hello".Shorten(3);  // "Hel..." (works on all .NET versions)
```

**When upgrading to C# 14 and .NET 10**, you can use the new syntax for new code if your team is ready, but there's no requirement to do so. Mixing both syntaxes is fine.

## Example: comparing classic and new syntax (C# 14+)

```csharp
// Classic syntax (C# 3.0+)
public static class StringExtensionsClassic
{
    public static string Shorten(this string text, int length)
        => text.Length > length ? text.Substring(0, length) + "..." : text;
}

// New syntax (C# 14+, .NET 10+)
extension StringExtensionsNew
{
    public static string Shorten(this string text, int length)
        => text.Length > length ? text.Substring(0, length) + "..." : text;
}

// Usage: identical
var result1 = "Hello".Shorten(3);  // Both work the same way
```

## Common mistakes

1. **Assuming the new syntax works everywhere** – It only works with C# 14 and .NET 10+. If you need to support older versions, stick with the classic `this` syntax.

2. **Forgetting the classic syntax still works** – You don't need to migrate to the new syntax. The classic approach is still fully supported and is the standard in most projects.

3. **Mixing syntaxes without documentation** – If you use both classic and new syntax in the same codebase, document which is used where so other developers aren't confused.

## Quick recap

- C# 14 (with .NET 10) introduces the `extension` block syntax for cleaner organization.
- The classic `static class` with `this` parameter syntax remains fully supported.
- Extension members can include properties and static members (C# 14+).
- **For compatibility**, use the classic `this` syntax unless you require .NET 10+.
- **Most production code** still uses the classic syntax; it's the established standard.
- Official documentation is the best source for the latest C# 14 features.

## Quick comparison

| Feature | Classic `this` (C# 3+) | Extension block (C# 14+) |
|---------|-------------------------|--------------------------|
| Works with .NET Framework 3.5+ | ✓ | ✗ |
| Works with .NET Core 1.0+ | ✓ | ✗ |
| Works with .NET 5+ | ✓ | ✓ |
| Requires .NET 10 | ✗ | ✓ |
| Extension methods | ✓ | ✓ |
| Extension properties | ✗ | ✓ |
| Static extensions | ✗ | ✓ |
| Widely used in production | ✓ | Not yet |

