---
term: Native AOT
fullName: Native Ahead-Of-Time Compilation
category: Backend & .NET
tags: [compilation, deployment, performance, dotnet]
date: 2026-12-07
---

## In short
Native AOT is a compilation mode that converts .NET IL to a standalone native executable *before* deployment, eliminating the need for the runtime.

## What it means for a .NET Full Stack developer
Normally, .NET code is compiled to IL, then the runtime's JIT compiler converts it to machine code at startup.  
Native AOT skips the runtime: everything is compiled upfront to a single native `.exe` or binary.  
This gives instant startup and low memory usage—ideal for serverless functions, containers, and resource-constrained environments.  
The tradeoff: build time is longer, and runtime reflection (dynamic code) is very limited.

## Example
```bash
# Publish with Native AOT
dotnet publish --configuration Release \
    -p:PublishAot=true \
    -r linux-x64

# Output: A single native executable (e.g., MyApp)
# No .NET runtime needed on the server
```

**Pros:**
- Instant startup (no JIT warmup).
- Lower memory footprint.
- Single, self-contained executable.
- Ideal for Azure Functions, serverless, and containers.

**Cons:**
- Build time is longer (minutes, not seconds).
- Reflection is very limited (use attributes to inform trimmer what to keep).
- Dynamic code generation doesn't work (Expressions, IL emission).
- Requires careful testing and profiling.

## Related terms
- [JIT](/glossary/jit)
- [CLR](/glossary/clr)
- [.NET](/glossary/dotnet)
- [Trimming](/glossary/index) (reducing app size by removing unused code)
