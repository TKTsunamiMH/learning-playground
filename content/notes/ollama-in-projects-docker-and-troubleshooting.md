---
title: Ollama in Projects, Docker, and Troubleshooting
topic: AI & .NET
tags: [ollama, docker, aspnet-core, troubleshooting]
date: 2026-12-16
---

The official Ollama container can be used for development or deployment. It needs a volume for model storage, a port mapping, and separate GPU configuration. Container GPU support and commands vary by platform.

## Docker Compose

An ASP.NET Core API container should call the Ollama service by its Compose service name, not `localhost`. Inside the API container, `localhost` means the API container itself.

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      Ollama__BaseAddress: "http://ollama:11434"
    depends_on:
      - ollama

  ollama:
    image: ollama/ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama-models:/root/.ollama

volumes:
  ollama-models:
```

Check the official Docker documentation for GPU and platform-specific settings. Use the [.NET build and publish note](/notes/dotnet-build-run-and-publish.md) for container builds.

## Configuration

`OLLAMA_HOST` affects which address Ollama listens on in environments that support it. `OLLAMA_MODELS` can affect model storage. Prefer the official configuration docs because environment variable support changes.

## Security and privacy

- Bind to localhost unless remote access is explicitly required.
- Ollama has no authentication by default.
- Never expose the port directly to the internet.
- Put remote access behind a secure reverse proxy with authentication.
- "Local" keeps data on that machine, but model files and licenses still matter.

## Testing AI code

Do not call the real model in every unit test. Hide it behind an interface and use a fake. See [unit testing basics](/notes/csharp-unit-testing-basics.md). Integration tests may use one local model occasionally and assert broad properties because generated text varies.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Very slow response | Large model or CPU-only inference | Try a smaller quantized model; close heavy programs |
| Out of memory | Model or context too large | Remove running models or choose a smaller model |
| Model not found | Typo or model not pulled | Check `ollama list` and pull the model |
| Connection refused | Server stopped or wrong port | Start Ollama and verify `11434` or configured host |
| Works in terminal, fails in Docker | `localhost` is inside the container | Use the Ollama Compose service name |
| Garbled output | Bad prompt, incompatible model, or package | Simplify input and verify model and API versions |
| First request slow | Model loading | Allow startup time and keep the model loaded |

Performance tips: start small, use quantized models, limit context and prompt size, and keep useful models loaded for repeated requests.

```mermaid
flowchart LR
    A["ASP.NET Core container"] -->|ollama:11434| B["Ollama container"]
    B --> C["Model volume"]
    B --> D["CPU or GPU"]
```

## Common mistakes

- Using `localhost` inside a container.
- Exposing an unauthenticated Ollama port.
- Calling the real model in every unit test.

## Quick recap

- Use a volume for models in Docker.
- Call the Ollama service by its Compose name.
- Keep the API local and authenticated when remote.
- Test provider behavior behind an interface.
