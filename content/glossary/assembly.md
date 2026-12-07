---
term: Assembly
fullName: .NET Assembly
category: Backend & .NET
tags: [compilation, deployment, dotnet, dll]
date: 2026-12-07
---

## In short
An assembly is a `.dll` or `.exe` file containing compiled IL code, metadata, and manifest—the unit of deployment in .NET.

## What it means for a .NET Full Stack developer
When you build a project, you get one or more assemblies (usually a `.dll` for libraries, `.exe` for apps).  
An assembly contains everything the runtime needs: the compiled code (IL), type metadata, and version info.  
Assemblies can be deployed independently, and projects reference each other via assembly references.  
The `internal` access modifier makes types visible only within one assembly, creating logical boundaries.

## Example
```bash
# Build your project
dotnet build
# Output: bin/Debug/net10.0/MyApp.dll (the assembly)

# Reference another assembly
dotnet add reference ../Core/Core.csproj
# Creates a reference to Core.dll in the .csproj
```

**Inside an assembly:**
- **IL**: The compiled code (what runs on the CLR).
- **Metadata**: Type names, method signatures, field types, attributes.
- **Manifest**: Version, name, public key (for signed assemblies), dependencies.

## Related terms
- [IL (Intermediate Language)](/glossary/il)
- [CLR](/glossary/clr)
- [.NET](/glossary/dotnet)
- [Internal access modifier](/glossary/access-and-static) (single-assembly visibility)
