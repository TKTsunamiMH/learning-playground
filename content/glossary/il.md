---
term: IL (Intermediate Language)
fullName: Intermediate Language
category: Backend & .NET
tags: [compilation, runtime, dotnet, bytecode]
date: 2026-12-07
---

## In short
IL (Intermediate Language) is the CPU-independent bytecode that C# code is compiled into before running on the .NET runtime.

## What it means for a .NET Full Stack developer
Your C# source is compiled to IL first, then the CLR's JIT compiler converts IL to machine code at runtime.  
This two-step process is why .NET code runs on Windows, Linux, and macOS—the IL is platform-independent, the JIT is platform-specific.  
You rarely look at IL directly, but understanding it helps when debugging performance or understanding the runtime.

## Example
```csharp
int x = 42;
Console.WriteLine(x);
```

Becomes IL bytecode (simplified):
```
ldc.i4.s    42        // Load 42 onto the stack
stloc.0               // Store in local variable x
ldloc.0               // Load x from locals
call        Console.WriteLine  // Call method
ret                   // Return
```

The JIT compiler at runtime converts this IL to x86-64, ARM, or other machine code.

## Related terms
- [CLR](/glossary/clr)
- [JIT](/glossary/jit)
- [.NET](/glossary/dotnet)
- [Assembly](/glossary/assembly)
