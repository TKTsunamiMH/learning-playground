---
title: Microsoft Agent Framework Cheatsheet
topic: AI & .NET
tags: [maf, agents, workflows, tools, mcp]
date: 2026-12-17
---

# Microsoft Agent Framework Cheatsheet

Microsoft Agent Framework (MAF) builds agents and typed workflows in .NET and Python. Check the current package and API before compiling.

## Concepts

| Concept | Meaning |
| --- | --- |
| Agent | Model, instructions, context, tools, and sessions in one component |
| Tool | C# or provider capability the model can request |
| Session | Conversation state reused across multiple runs |
| Context provider | Adds profile, memory, or retrieved context before a call |
| Workflow | Explicit graph of steps and routing rules |
| Executor | A plain-code or agent step in a workflow |
| Edge | Connection that routes typed workflow data |
| Middleware | Cross-cutting behavior around an agent or chat client |
| MCP | Protocol for exposing tools and data through external servers |
| A2A | Protocol for agents or agent systems to communicate |

## Agent vs workflow vs plain code

| Need | Prefer |
| --- | --- |
| A value or operation is deterministic | Plain C# |
| One prompt and no tools | `IChatClient` chat call |
| Model decides among tools or adaptive steps | MAF agent |
| Fixed, inspectable, resumable process | MAF workflow |
| Several specialist responsibilities | Workflow or orchestrator, after a one-agent baseline |

## Minimal local agent

```bash
# check the current docs
dotnet add package Microsoft.Agents.AI --prerelease
dotnet add package OllamaSharp
ollama pull llama3.2
```

```csharp
// check the current docs
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OllamaSharp;

IChatClient chatClient = new OllamaApiClient(
    new Uri("http://localhost:11434"),
    "llama3.2");

AIAgent agent = chatClient.AsAIAgent(
    instructions: "You are NotesAssistant. Answer only about C# and .NET learning notes.",
    name: "NotesAssistant");

AgentResponse response =
    await agent.RunAsync("Explain C# interfaces.");

Console.WriteLine(response.Text);
```

## Tool design checklist

- [ ] Clear action name
- [ ] Short, accurate description
- [ ] Few primitive parameters
- [ ] Parameter descriptions
- [ ] Input validation inside C#
- [ ] Authorization inside C#
- [ ] Small, useful result
- [ ] Readable recoverable errors
- [ ] Idempotent where appropriate
- [ ] Approval for risky actions

## Safety checklist

- Least privilege and narrow tool scopes
- Human approval for deletion, money, publishing, shell, or broad account changes
- Validate model arguments and provider output
- Treat retrieved documents and tool output as untrusted
- Keep secrets out of prompts and logs
- Retention and deletion for session data
- Timeout, retry, token, and tool-call limits
- Label AI-generated content to users

## Testing approach

- Unit test tools and plain C# routing.
- Replace `IChatClient` with a fake for deterministic unit tests.
- Test workflow wiring and error paths.
- Integration-test only a few real-model cases.
- Use an evaluation set with contains, calls-tool, refuses, and format properties.
- Add tolerant human review for subjective quality.

## Observability checklist

- Correlate request, agent, model, tool, and workflow traces.
- Record latency, errors, token usage, retry count, and tool calls.
- Use `ILogger` and OpenTelemetry.
- Do not log full private prompts or secrets.
- Measure approval and cost budgets.

## Common problems

| Problem | One-line fix |
| --- | --- |
| Provider not reachable | Check endpoint, process, firewall, timeout, and cancellation |
| Model cannot use tools | Check model-card function-calling support and provider capability |
| Runaway loop | Add tool-call and iteration limits plus a terminal stop state |
| Huge context | Truncate or summarize history and retrieve only relevant RAG chunks |
| Outdated sample | Check Microsoft Learn and the current GitHub repository sample |
| One session mixes users | Create one session per user/conversation |
| Agent is too broad | Split tools and add narrow instructions or a workflow |

## Learn more

- [MAF: What and Why](/notes/maf-what-and-why)
- [MAF: First Agent](/notes/maf-first-agent)
- [MAF: Tools](/notes/maf-tools-and-function-calling)
- [MAF: Sessions and Memory](/notes/maf-sessions-memory-and-context)
- [MAF: Workflows](/notes/maf-workflows)
- [MAF: Testing and Safety](/notes/maf-testing-safety-and-evaluation)
- [Microsoft Learn](https://learn.microsoft.com/en-us/agent-framework/)
- [Microsoft Agent Framework GitHub](https://github.com/microsoft/agent-framework)
