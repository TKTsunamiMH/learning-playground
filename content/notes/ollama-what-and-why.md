---
title: Ollama - What It Is and Why Use It
topic: AI & .NET
tags: [ollama, local-llm, ai, dotnet]
date: 2026-12-16
---

Ollama makes large language models available on your own computer through a simple CLI and local HTTP API. It manages models and runs inference locally, including on CPU or GPU hardware.

## Local and hosted models

| Area | Local with Ollama | Hosted API |
| --- | --- | --- |
| Privacy | Data stays on your machine unless you choose to send it elsewhere | Provider receives requests and subject to its retention policy |
| Cost | No per-token API fee; uses your hardware and electricity | Usually usage-based |
| Internet | Not needed after setup and model download | Required |
| Speed | Hardware dependent | Often fast, but network dependent |
| Capability | Often smaller, with trade-offs | Access to a broad range of model sizes |
| Setup | Install, download, and manage models | Account, credentials, and SDK setup |
| Scaling | Limited by local resources | Managed scaling |

```mermaid
flowchart LR
    A[".NET app"] --> B["Local Ollama server"]
    B --> C["Model on CPU/GPU"]
    D[".NET app"] --> E["Hosted cloud API"]
```

## Why developers use it

- Experiment with AI features without an API key or per-token cost.
- Work offline after the model is downloaded.
- Prototype private or sensitive workflows on a local machine.
- Learn how prompts, [tokens](/glossary/token), and model behavior work.

It fits prototyping, development, testing, offline demos, and privacy-sensitive development. Hosted services are usually better for highly capable models, reliable scaling, and production workloads with managed infrastructure.

## Alternatives

- [LM Studio](https://lmstudio.ai/) provides a graphical local-model experience.
- llama.cpp is a low-level inference runtime for local models.
- vLLM is a high-throughput serving option commonly used with larger deployments.
- Hosted APIs provide managed cloud model access.

## Common mistakes

- Expecting a small local model to match a large hosted model in every task.
- Forgetting that inference consumes CPU, RAM, GPU memory, and disk space.

## Quick recap

- Ollama combines model management and local inference.
- It is useful for offline development and privacy-conscious prototypes.
- Local models trade capability for hardware and operational control.
- Use hosted APIs when scaling or the most capable models matter.
