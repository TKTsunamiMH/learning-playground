---
term: Streaming response
fullName: Streaming Model Response
category: AI & .NET
tags: [ollama, streaming, ux]
date: 2026-12-16
---

## In short
A streaming response sends generated text in small pieces instead of waiting for the whole answer.

## What it means for a .NET Full Stack developer
It improves perceived responsiveness in chat interfaces. Native Ollama APIs return newline-delimited JSON objects when streaming; applications should process each object as it arrives.

## Example
Read a streaming chat response line by line and append tokens to a console or UI.

## Related terms
- [Inference](/glossary/inference)
- [Ollama](/glossary/ollama)
