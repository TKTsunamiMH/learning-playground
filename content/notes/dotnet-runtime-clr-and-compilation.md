---
title: .NET Runtime, CLR, and Compilation
topic: .NET
tags: [runtime, clr, compilation, jit, il, assembly]
date: 2026-12-07
---

## Overview

Your C# source code doesn't run directly on the CPU. Instead, it is compiled to an intermediate language (IL), packaged in an assembly, and then compiled again at runtime by the CLR's JIT compiler into machine code specific to the operating system. This two-step process is what makes .NET code portable across Windows, Linux, and macOS.

## How C# code becomes a running program

```
Source code (.cs)
    ↓
Compiler (Roslyn)
    ↓
Intermediate Language (IL) in an Assembly (.dll or .exe)
    ↓
CLR at Runtime
    ↓
JIT Compiler
    ↓
Machine Code
    ↓
CPU Execution
```

**Step by step:**

1. **Roslyn** (the C# compiler) reads your `.cs` files and produces **IL** (Intermediate Language), a CPU-independent bytecode.
2. The IL and metadata are packaged in an **assembly** (a `.dll` or `.exe` file).
3. When you run the app, the **CLR** (Common Language Runtime) loads the assembly and uses the **JIT compiler** to convert IL to native machine code, one method at a time.
4. The operating system executes the machine code.

## The CLR (Common Language Runtime)

The CLR is the .NET runtime—the engine that runs your code. It provides:

- **Loading assemblies**: Finding and loading `.dll` and `.exe` files.
- **JIT compilation**: Converting IL to machine code as methods are called.
- **Garbage collection**: Finding objects no longer referenced and freeing their memory (see the [garbage collection note](/notes/dotnet-memory-and-garbage-collection)).
- **Type safety**: Enforcing type rules and preventing unsafe casts.
- **Exception handling**: Running `try-catch-finally` blocks and stack unwinding (see the [exception note](/glossary/exception)).
- **Threading**: Managing multiple threads and thread safety.

### Managed vs unmanaged code

- **Managed code**: Code running under the CLR, with automatic garbage collection and memory safety.
- **Unmanaged code**: Native C/C++ code that directly manages memory. .NET can call unmanaged code via **P/Invoke**, but it's outside the CLR's protections.

Most .NET code is managed. You only use unmanaged code when calling platform-specific libraries or for very performance-critical code.

## Assemblies: The unit of deployment

An assembly is a file (`.dll` or `.exe`) that contains:

- **IL code**: The compiled program.
- **Metadata**: Information about types, methods, fields, and dependencies.
- **Manifest**: Version info, public key (for signed assemblies), and what other assemblies this one depends on.

**Identity and versioning:**
Assemblies have a name, version, culture, and public key token. The version follows semantic versioning: `Major.Minor.Patch.Build` (e.g., `1.2.3.0`). The CLR uses this to load the correct version.

**Link to access modifiers**: The `internal` keyword (see [access modifiers note](/glossary/access-and-static)) makes a type visible only within one assembly, creating a logical boundary.

## Compilation models: When compilation happens

| Model | When IL → Machine Code | Startup | File size | Limitations |
| --- | --- | --- | --- | --- |
| **JIT** | At runtime, as methods are called | Slower first-run | Smaller | Requires .NET runtime |
| **Tiered JIT** | Layer 0 (fast, non-opt) first, then Layer 1 (slow, opt) | Balanced | Smaller | Still requires runtime |
| **ReadyToRun (R2R)** | Ahead-of-time, stored in the assembly | Faster | Slightly larger | IL still included; still needs runtime |
| **Native AOT** | Fully ahead-of-time, produces a standalone executable | Fastest | Larger | No runtime; limited reflection; requires C++ build tools |

**ReadyToRun** is the default for published self-contained apps. **Native AOT** is for extreme startup constraints (like Azure Functions) but has restrictions on reflection and dynamic features.

## Why the same .dll runs on Windows, Linux, and macOS

The key: **IL is platform-independent, the runtime is platform-specific.**

- The Roslyn compiler produces IL that doesn't know about Windows, Linux, or macOS.
- The CLR, however, is compiled separately for each OS (Windows, Linux, macOS, and others).
- When the JIT compiler converts IL to machine code at runtime, it generates code for the *current* OS.

This is different from languages like C/C++, where the compiler directly generates Windows *or* Linux code, not both.

## Mermaid flowchart: Compilation and execution

```mermaid
flowchart LR
    A["C# Source<br/>(.cs files)"] -->|Roslyn| B["IL + Metadata<br/>(Assembly .dll/.exe)"]
    B -->|Copy to server| C["CLR on<br/>Windows/Linux/macOS"]
    C -->|JIT Compiler| D["Machine Code<br/>(x64/ARM)"]
    D -->|OS Execution| E["Running App"]
    
    style A fill:#e1f5ff
    style B fill:#b3e5fc
    style C fill:#81d4fa
    style D fill:#4fc3f7
    style E fill:#29b6f6
```

## Common mistakes

1. **Thinking .NET code is slower because it's interpreted**: JIT-compiled .NET code is not interpreted; it's compiled to machine code at runtime, often as fast as or faster than statically compiled C++.
2. **Assuming you can't call native libraries**: You can use P/Invoke to call unmanaged C/C++ code, but it's outside the CLR's safety guarantees.
3. **Forgetting that the server needs the runtime**: You can ship an IL assembly, but the target machine must have a compatible .NET runtime installed (unless you use self-contained deployment).

## Quick recap

- C# is compiled twice: first by Roslyn to IL, then by the JIT compiler to machine code at runtime.
- The CLR handles memory, exceptions, type safety, and threading.
- Assemblies (.dll, .exe) contain IL, metadata, and a manifest.
- IL is platform-independent; the CLR is platform-specific, allowing the same .dll to run everywhere.
- JIT compilation enables fast startup with reasonable performance; AOT options exist for extreme constraints.
