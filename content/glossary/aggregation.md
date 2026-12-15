---
term: Aggregation
fullName: UML shared-ownership relationship
category: Software Design
tags: [uml, relationship, aggregation]
date: 2026-12-15
---

## In short
Aggregation is a "has-a" relationship where the part can exist independently of the whole. UML uses an open diamond.

## What it means for a C# developer
Mermaid renders aggregation with `o--`. It is easily confused with composition; when lifetime is unclear, a plain association is often safer.
