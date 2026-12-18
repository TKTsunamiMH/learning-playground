---
term: Token Usage
fullName: Model Token Usage
category: AI & .NET
tags: [tokens, usage, cost, context]
date: 2026-12-18
---

## In short
Token usage describes the input and/or output token work reported for an AI request.

## What it means for a .NET Full Stack developer
Microsoft.Extensions.AI exposes usage through a chat response or content details where the provider reports it. Providers and local models differ: missing usage is normal and no exact cost can be inferred without provider pricing.

## Example
Check `ChatResponse.Usage` only when present. Use a provider-neutral logger to record reported values and mark missing usage rather than inventing zero.

## Related terms
- [Token](/glossary/token)
- [Context Window](/glossary/context-window)
- [IChatClient](/glossary/ichatclient)
