---
term: Tool Calling
fullName: Tool Calling and Function Calling
category: AI & .NET
tags: [agents, tools, function-calling]
date: 2026-12-17
---

## In short
Tool calling is the model's ability to request that application code run a declared function and return its result.

## What it means for a .NET Full Stack developer
The framework exposes C# methods as tools, sends generated arguments to the model-facing schema, and validates or authorizes the call before execution. The model chooses when to request a tool; application code still controls permissions.

## Example
`SearchNotes("RAG")` returns note summaries to the model, which then cites a relevant learning note.

## Related terms
- [AI Agent](/glossary/ai-agent)
- [MCP](/glossary/mcp-model-context-protocol)
- [Prompt Injection](/glossary/prompt-injection)
