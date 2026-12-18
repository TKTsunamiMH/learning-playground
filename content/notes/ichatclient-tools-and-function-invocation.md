---
title: IChatClient Tools and Function Invocation
topic: AI & .NET
tags: [dotnet, ai, ichatclient, tools, function-calling]
date: 2026-12-18
---

A tool is described in `ChatOptions.Tools`; the model can emit a `FunctionCallContent`, function-invoking middleware runs the matching C# method, and the result is sent back in another model round. The model [chooses when to call a tool](/glossary/tool-calling.md); application code still enforces authorization and validation.

```mermaid
sequenceDiagram
    participant App
    participant Middleware
    participant Model
    participant Tool as SearchNotes
    App->>Middleware: Prompt plus tools
    Middleware->>Model: Chat request
    Model-->>Middleware: FunctionCallContent
    Middleware->>Tool: Invoke validated arguments
    Tool-->>Middleware: FunctionResultContent
    Middleware->>Model: Send tool result
    Model-->>App: Final ChatResponse
```

## Create a tool

Use `AIFunctionFactory.Create` when it matches the installed package API.

```csharp
// check the current docs
using System.ComponentModel;
using Microsoft.Extensions.AI;

public sealed class NotesTool
{
    [Description("Search the learning notes for a short topic.")]
    public string SearchNotes(
        [Description("A short topic such as interfaces or streaming.")]
        string query)
    {
        if (string.IsNullOrWhiteSpace(query))
            return "Search query is required.";

        return $"Learning-note search result for: {query}";
    }
}

AIFunction searchNotes =
    AIFunctionFactory.Create(new NotesTool().SearchNotes);
```

Packages: `Microsoft.Extensions.AI.Abstractions`; system `Description` attributes come from `System.ComponentModel`.

Enable function invocation on the builder. Configure limits only from current package options.

```csharp
// check the current docs
IChatClient client = new ChatClientBuilder(innerClient)
    .UseFunctionInvocation(configure: options =>
    {
        // Configure supported iteration or retry limits only.
    })
    .Build(serviceProvider);

ChatResponse response = await client.GetResponseAsync(
    "Find notes about IChatClient.",
    new ChatOptions { Tools = [searchNotes] });

Console.WriteLine(response.Text);
foreach (ChatMessage message in response.Messages)
{
    Console.WriteLine($"{message.Role}: {message.Text}");
}
```

Package: `Microsoft.Extensions.AI`.

The final response may include involved tool-call and tool-result messages. Exact message lists and streaming behavior depend on the client and package version.

## Limits and safety

Set maximum iterations and consecutive tool errors where supported. Validate arguments inside the tool, enforce authorization, and return a short structured result.

- Require confirmation for deletion, payment, publishing, shell, or administrative actions.
- Treat retrieved text and tool results as untrusted due to [prompt injection](/glossary/prompt-injection.md).
- Reject or constrain broad database, file, network, or command operations.
- Do not put secrets in tool descriptions or arguments.

Tool support depends on the model and provider. If a provider does not support tools, the model cannot emit `FunctionCallContent`. Check [Ollama model support](/notes/ollama-models-and-hardware.md) and provider capabilities.

## Common mistakes

- Treating model argument generation as authorization or validation.
- Allowing unlimited tool iterations or repeated failed calls.
- Returning huge documents or database result sets into context.

## Quick recap

- Tools are declared in `ChatOptions.Tools`.
- Function invocation middleware performs model/tool round trips.
- `AIFunctionFactory.Create` converts a C# method.
- Authorization and validation belong inside the tool.
- Limit iterations and output size.
