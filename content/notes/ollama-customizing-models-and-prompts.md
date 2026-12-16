---
title: Ollama - Customizing Models and Prompts
topic: AI & .NET
tags: [ollama, prompt, modelfile, tools, vision]
date: 2026-12-16
---

A [system prompt](/glossary/system-prompt) gives the model standing instructions for role, tone, format, and rules. A user prompt should be specific and include enough context to complete the task.

Small local models generally need clearer instructions and shorter prompts. Ask for a format, provide examples, and break complex tasks into steps.

## Few-shot example

```text
Classify the note as C#, .NET, or General.

Example: "Use IReadOnlyList<T>" -> C#
Example: "Configure the DI container" -> .NET

Input: "Parse HTTP status codes"
Output:
```

## Modelfile

A Modelfile is a recipe that creates a customized model from a base model. Commonly supported directives include `FROM` and `SYSTEM`; `PARAMETER` sets model options. Exact behavior varies by Ollama version.

```text
FROM <base-model>
SYSTEM "You explain C# concepts briefly and use small examples."
PARAMETER temperature 0.2
```

Create and run it:

```bash
ollama create learning-assistant -f Modelfile
ollama run learning-assistant
```

Temperature controls [output variability](/glossary/temperature). A low temperature is usually more predictable, but it does not guarantee identical output.

## Context window

The [context window](/glossary/context-window) limits how much text can be considered in a request. Long conversations consume it; older text may disappear or the request may become slower. Summarize earlier turns and keep only important messages.

## Tools and vision

Tool calling, also called function calling, lets a model request an application-defined operation. Only certain models and Ollama versions support it; check the current Ollama documentation and model library. Vision or multimodal models can accept images with text, when supported.

Reproducibility depends on temperature and, for supported APIs, seed options. Outputs can still differ because of runtime and model behavior.

## Common mistakes

- Sending very long prompts to a small model.
- Expecting a system prompt to be a hard security boundary.
- Copying hosted-model prompts without shortening or simplifying them.

## Quick recap

- System prompts define persistent behavior.
- Few-shot examples and explicit formats improve clarity.
- Modelfiles create named customized model configurations.
- Long history should be summarized or trimmed.
