---
term: JIT
fullName: Just-In-Time Compiler
category: Backend & .NET
tags: [compilation, runtime, performance, dotnet]
date: 2026-12-07
---

## In short
JIT (Just-In-Time) is the runtime compiler that converts IL bytecode into native machine code as methods are called.

## What it means for a .NET Full Stack developer
When your app starts, the CLR doesn't compile everything upfront.  
Instead, as each method is first called, the JIT compiler converts it from IL to machine code.  
This allows fast startup but means the first call to a method is slightly slower (JIT compilation overhead).  
Tiered compilation optimizes this: a fast compilation runs first, then a slower but more optimized version replaces it.

## Example
```csharp
public int Add(int a, int b) => a + b;

// First call: JIT compiles the method (fast → native code)
int result = Add(5, 3);  // ← Slight JIT overhead here

// Subsequent calls: Run the already-compiled machine code (fast)
int result2 = Add(10, 20);  // No JIT overhead
```

## Related terms
- [CLR](/glossary/clr)
- [IL (Intermediate Language)](/glossary/il)
- [.NET](/glossary/dotnet)
- [Native AOT](/glossary/native-aot) (alternative: compile everything ahead-of-time)
