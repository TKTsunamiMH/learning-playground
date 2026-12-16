---
term: RAG
fullName: Retrieval-Augmented Generation
category: AI & .NET AI
tags: [ai, retrieval, llm]
date: 2026-10-29
---

## In short
RAG combines document retrieval with LLM generation so answers are grounded in your data.

## What it means for a .NET Full Stack developer
A .NET backend can retrieve relevant content from a knowledge store before calling the model.  
This reduces hallucinations and improves domain-specific answers.  
You still need source attribution, security filtering, and evaluation checks.

RAG stores private or domain-specific context separately from model weights, but retrieved text can still be wrong or unsafe.

## Example
Scenario: Retrieve top 5 policy snippets, then ask LLM to answer using only those snippets.

## Related terms
- [Embedding](/glossary/embedding)
- [LLM](/glossary/llm)
- [Semantic Kernel](/glossary/semantic-kernel)

