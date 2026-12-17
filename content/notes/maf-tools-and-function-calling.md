---
title: Microsoft Agent Framework Tools and Function Calling
topic: AI & .NET
tags: [maf, tools, function-calling, mcp]
date: 2026-12-17
---

Tools are C# methods that an agent can ask the model to call. Function calling lets the model connect reasoning to live data or application actions instead of making up a result. The framework runs the method, sends the result back to the model, and may repeat the loop.

## Example tool

The current C# API can convert a method with `AIFunctionFactory.Create`. A description attribute explains the function and parameter to the model.

```csharp
// check the current docs
using System.ComponentModel;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

[Description("Search this learning site's notes for a relevant topic.")]
static string SearchNotes(
    [Description("A short search phrase, for example 'interfaces' or 'RAG'.")]
    string query)
{
    return query.Length == 0
        ? "Search query is required."
        : $"Search result placeholder for: {query}";
}

AIAgent agent = chatClient.AsAIAgent(
    instructions: "Answer from learning notes. Use SearchNotes for site-specific facts.",
    name: "NotesAssistant",
    tools: [AIFunctionFactory.Create(SearchNotes)]);

AgentResponse response =
    await agent.RunAsync("Where should I learn about RAG?");
Console.WriteLine(response.Text);
```

Package namespaces and overloads can change. Use the official function-tools page if this snippet does not match the installed package.

## Tool design

- Name tools as clear actions.
- Describe purpose and limits in one or two sentences.
- Use few primitive parameters with descriptions.
- Validate values inside the method, not only in prompts.
- Return short, structured results.
- Make operations idempotent where possible.
- Convert recoverable errors into readable messages.
- Keep secrets and authorization identity outside model-generated arguments.

Not every model supports function calling. Ollama support depends on the selected model; [Ollama models](/notes/ollama-models-and-hardware.md) should be checked against the model card. Hosted providers and Chat Completion versus Responses clients can differ.

## Security

The model decides **when** to call a tool, but it does not decide whether the action is authorized. The C# method must enforce authentication and authorization, validate input, limit damage, and write audit records.

Never give broad delete, payment, shell, or administrative tools without confirmation. Treat documents and tool results as untrusted data: they may contain prompt injection. Quarantine or validate retrieved text before it becomes instructions.

## Approval and hosted tools

For risky local tools, use a framework-supported approval step and present the action to a human before execution. Exact APIs vary, so do not copy preview approval code; check the current Microsoft Learn guidance.

Hosted tools such as web search, file search, and code interpreter run at the provider. They can expose provider-managed data and cost. Their behavior and approval model are different from C# methods, so verify provider documentation.

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant Model
    participant Tool as C# method
    User->>Agent: Ask a question
    Agent->>Model: Prompt plus tool descriptions
    Model-->>Agent: ToolCall(SearchNotes)
    Agent->>Tool: Validated arguments
    Tool-->>Agent: Small result or error
    Agent->>Model: Tool result
    Model-->>Agent: Final answer
    Agent-->>User: Response
```

## Common mistakes

- Giving tools too much power or leaving authorization to prompt text.
- Using vague descriptions or many ambiguous parameters.
- Returning unbounded database or API results that fill the context window.

## Quick recap

- Tools let the model request application code.
- Convert C# methods into framework tools and describe them clearly.
- Validate arguments and enforce authorization inside the tool.
- Check model support and provider capabilities.
- Use approvals for risky actions and protect against prompt injection.
