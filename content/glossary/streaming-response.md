---
term: Streaming response
fullName: Streaming Model Response
category: AI & .NET
tags: [ollama, streaming, ux]
date: 2026-12-16
---

## In short
A streaming response sends generated text or content updates in small pieces instead of waiting for the complete answer.

## What it means for a .NET Full Stack developer
It improves perceived responsiveness in chat interfaces. `IChatClient` exposes this as `IAsyncEnumerable<ChatResponseUpdate>` and the current API offers `ToChatResponseAsync` to combine updates. Native providers may use server-sent or newline-delimited formats internally.

## Example
Await the chat updates and append `update.Text` as it arrives. Do not assume providers send complete words or that every update contains text.

## Related terms
- [Inference](/glossary/inference)
- [Ollama](/glossary/ollama)
- [IChatClient](/glossary/ichatclient)
