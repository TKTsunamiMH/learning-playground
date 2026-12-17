---
title: Your First Microsoft Agent Framework Agent
topic: AI & .NET
tags: [maf, ollama, first-agent, csharp]
date: 2026-12-17
---

The fastest local path is to create a net10.0 console project, install the Agent Framework core and OllamaSharp packages, start Ollama, and pull a model. API and package details can move quickly, so treat the package commands below as **check the current docs** rather than a permanent setup recipe.

## Setup

```bash
# check the current docs
dotnet new console --framework net10.0
dotnet add package Microsoft.Agents.AI --prerelease
dotnet add package OllamaSharp
ollama pull llama3.2
```

For hosted credentials, use user secrets or environment variables. See [configuration and logging](/notes/dotnet-configuration-and-logging.md). Never commit keys.

```bash
# development-only secret example
dotnet user-secrets init
dotnet user-secrets set "HostedModel:ApiKey" "REPLACE_ME"
```

## Local Ollama agent

This shape follows the current Microsoft Learn Ollama example and uses `OllamaApiClient` as the provider implementation.

```csharp
// check the current docs
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OllamaSharp;

var endpoint = Environment.GetEnvironmentVariable("OLLAMA_ENDPOINT")
    ?? "http://localhost:11434";
var model = Environment.GetEnvironmentVariable("OLLAMA_MODEL_NAME")
    ?? "llama3.2";

IChatClient chatClient = new OllamaApiClient(new Uri(endpoint), model);
AIAgent agent = chatClient.AsAIAgent(
    instructions: """
    You are NotesAssistant.
    Answer questions about this learning site's C# and .NET notes.
    Stay in scope. Say when a request is outside the notes.
    """,
    name: "NotesAssistant");

using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(60));
AgentResponse response = await agent.RunAsync(
    "Summarize C# interfaces.",
    cancellationToken: timeout.Token);

Console.WriteLine(response.Text);
// Expected output: a short answer about interfaces.
```

The exact namespace/import list and package lifecycle may change. `IChatClient` comes from Microsoft.Extensions.AI; MAF uses it to keep agent construction separate from provider implementation. This follows the [Adapter pattern](/glossary/adapter-pattern.md) and [Strategy pattern](/glossary/strategy-pattern.md).

## Streaming

```csharp
// check the current docs
await foreach (AgentResponseUpdate update in
    agent.RunStreamingAsync("Explain dependency injection.", timeout.Token))
{
    Console.Write(update.Text);
}
```

The Ollama route is useful for development because it uses a provider implementation you already understand from [Ollama with .NET AI Libraries](/notes/ollama-with-dotnet-ai-libraries.md). Hosted providers use the same agent concepts but require provider-specific setup and credentials.

## Instructions

Good instructions cover:

- Role: who the agent is;
- Rules: factual, safety, and scope constraints;
- Output format: bullets, JSON, concise prose, or no format;
- Scope: topics and source material;
- Prohibited behavior: secrets, claims, or actions it must not take.

Link instruction wording back to [prompt customization](/notes/ollama-customizing-models-and-prompts.md) and the [system prompt](/glossary/system-prompt) term.

## Failures

Use cancellation for user-aborted requests and timeouts for unavailable providers. Catch provider, network, HTTP, and cancellation errors without pretending the agent succeeded. See [exception handling](/notes/csharp-exception-handling-best-practices.md) and [async-await](/glossary/async-await).

```mermaid
sequenceDiagram
    participant App as Your code
    participant Agent as MAF agent
    participant Chat as IChatClient
    participant Model as Ollama or hosted provider
    App->>Agent: RunAsync(prompt, cancellation)
    Agent->>Chat: Chat request
    Chat->>Model: Provider request
    Model-->>Chat: Response or error
    Chat-->>Agent: Chat response
    Agent-->>App: AgentResponse
```

## Common mistakes

- Hard-coding API keys or committing secret configuration.
- Starting work without cancellation or a timeout.
- Immediately judging the first local response; the model may be slow until loaded.

## Quick recap

- Start with a net10.0 console app and a local Ollama model.
- Build an agent from an `IChatClient` implementation.
- Keep instructions explicit and scoped.
- Add cancellation and timeout handling.
- Verify package and API names against current Microsoft Learn guidance.
