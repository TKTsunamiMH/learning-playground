---
title: Ollama - Models and Hardware
topic: AI & .NET
tags: [ollama, quantization, hardware, models]
date: 2026-12-16
---

Model names combine a family or name with a tag, for example `name:tag`. Tags can indicate size or [quantization](/glossary/quantization). Parameter counts such as 1B or 8B describe model scale in billions of parameters; they are a rough clue, not the only measure of quality.

## Model characteristics

- **Chat/general:** conversational answers and following instructions.
- **Code:** code explanation or generation.
- **Embedding:** text vectors for search and [RAG](/glossary/rag).
- **Vision:** text plus image input, where supported.
- **Small/efficient:** lower resource use and faster responses.

Check the [Ollama model library](https://ollama.com/library) for current availability and tags.

## Quantization

Quantization stores model weights with fewer numeric values. It usually reduces memory and storage needs at some cost in accuracy.

| Form | Size | Speed | Quality |
| --- | --- | --- | --- |
| Full precision | Largest | Often slowest | Highest potential fidelity |
| Q8 | Smaller | Often faster | Small trade-off |
| Q4 | Usually smallest | Often fastest | Usually larger trade-off |

Rules of thumb vary by model and hardware.

## RAM, VRAM, CPU, and GPU

The model must fit into available memory. RAM is the general memory pool; VRAM is memory on a GPU. A GPU can accelerate inference, but no exact hardware requirement applies to every model.

- Start small and increase only if it runs comfortably.
- A larger model needs more memory and is more likely to be slow.
- Too little memory can produce very slow responses or a startup failure.

Use `ollama ps` and Task Manager or the operating-system resource monitor to inspect running models. Ollama may keep a model loaded after a request; unloading and keep-alive behavior depend on configuration and runtime state.

## Choosing a model

| Task | Start with |
| --- | --- |
| Simple chat | A small, commonly available chat model; check current docs |
| Summarizing | A small general chat model with enough context |
| Coding help | A model specifically presented as code-oriented |
| [Embeddings](/glossary/embedding) for search | A model intended for embedding; do not mix model families |
| Vision | A model that documents image input |

Try two small models and compare answer quality, speed, and resource use.

```mermaid
flowchart TD
    A["Which model should I try?"] --> B{"Enough memory for a small model?"}
    B -->|No| C["Use a smaller tag or hosted model"]
    B -->|Yes| D{"What is the task?"}
    D --> E["Chat"] 
    D --> F["Code"]
    D --> G["Embedding"]
    D --> H["Vision"]
```

Model licenses and terms differ. Check the license and usage terms before shipping a product.

## Common mistakes

- Downloading the largest model first and only then checking memory.
- Ignoring the quantization tag.
- Running several large models at once and exhausting memory.

## Quick recap

- Read model names and tags before downloading.
- Quantization trades accuracy for size and speed.
- Start small and measure real resource use.
- Choose embedding, chat, code, or vision models for the task.
