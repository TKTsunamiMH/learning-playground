---
term: LTS
fullName: Long-Term Support
category: Backend & .NET
tags: [versioning, releases, support, dotnet]
date: 2026-12-07
---

## In short
LTS (Long-Term Support) is a .NET release version that receives bug fixes and security updates for an extended period (typically 3 years).

## What it means for a .NET Full Stack developer
.NET releases alternate between LTS (even years: .NET 6, 8, 10…) and STS (odd years: .NET 7, 9…).  
LTS versions are stable, well-tested, and have predictable support windows—ideal for production apps.  
STS versions get new features faster but require annual upgrades if you want to stay supported.  
For new projects, prefer LTS unless you're comfortable upgrading yearly.

## Example
```
LTS Releases:
- .NET 6 (Nov 2021): LTS, supported until Nov 2024
- .NET 8 (Nov 2023): LTS, supported until Nov 2026
- .NET 10 (Nov 2025): LTS, supported until Nov 2028
```

**Recommendation**: Build new projects on LTS versions. Upgrade within the support window before it ends.

## Related terms
- [STS (Standard-Term Support)](/glossary/index) (18-month support; mentioned but not a separate term in this glossary)
- [.NET](/glossary/dotnet)
- [Versions and history](/notes/dotnet-versions-and-history)
