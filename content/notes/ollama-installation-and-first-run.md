---
title: Ollama - Installation and First Run
topic: AI & .NET
tags: [ollama, cli, installation]
date: 2026-12-16
---

Install Ollama from the official download page, then open a new terminal and verify the CLI. Installer names and steps can change, so use the [official Ollama documentation](https://ollama.com/) for Windows, macOS, or Linux instructions.

```bash
ollama --version
```

## Server and CLI

The Ollama background server exposes the local HTTP API, typically on `http://localhost:11434`. The CLI is a client of that server. If the server is stopped, commands and HTTP requests commonly fail with a connection or refused-connection error.

## Pull and run a model

Replace `<model>` with a model name shown in the [Ollama model library](https://ollama.com/library). Details change, so check the current model documentation.

```bash
# Download a model
ollama pull <model>

# Start an interactive chat
ollama run <model>
```

Inside interactive chat, enter `/bye` or press `Ctrl+D` to exit. Ollama accepts a one-shot prompt directly:

```bash
ollama run <model> "Explain records in C#"
```

Text can also be piped from another command; this varies by shell.

```bash
Get-Content .\notes.txt | ollama run <model>
```

## CLI commands

| Command | Purpose | Example |
| --- | --- | --- |
| `ollama pull` | Download a model | `ollama pull <model>` |
| `ollama run` | Interactive or one-shot chat | `ollama run <model>` |
| `ollama list` | Show locally available models | `ollama list` |
| `ollama ps` | Show running models and resources | `ollama ps` |
| `ollama rm` | Remove a local model | `ollama rm <model>` |
| `ollama show` | Show model information | `ollama show <model>` |
| `ollama create` | Create a model from a Modelfile | `ollama create <name> -f Modelfile` |

For general terminal concepts, see [Terminal cheatsheet](/cheatsheets/terminal-cheatsheet.md) and [.NET CLI](/cheatsheets/dotnet-cli.md).

## Models on disk

Downloaded models are stored outside the project by default and can use significant disk space. The `OLLAMA_MODELS` environment variable can affect the model storage location on systems where it is supported; check the official docs before changing it.

## Troubleshooting

| Problem | Likely fix |
| --- | --- |
| Command not found | Restart the terminal and check that Ollama is on `PATH` |
| Server not running | Start the Ollama application or service |
| Download interrupted | Retry `ollama pull`; check network and disk space |
| Not enough disk or memory | Remove unused models or choose a smaller model |
| Port already in use | Check for another process or configured server; use official configuration guidance |

## Common mistakes

- Assuming a failed model command means the model is missing when the server is stopped.
- Keeping every downloaded model; remove unused models with `ollama rm`.

## Quick recap

- Verify installation with `ollama --version`.
- Use `pull`, `run`, `list`, `ps`, `show`, and `rm` for model management.
- The background server is required for CLI and HTTP API use.
- Model storage can consume substantial disk space.
