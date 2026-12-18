---
term: Function Invocation
fullName: Automatic Function Invocation Middleware
category: AI & .NET
tags: [dotnet, ai, tools, function-calling]
date: 2026-12-18
---

## In short
Function invocation is middleware that reads model tool-call requests, runs matching C# functions, and sends results back to the model.

## What it means for a .NET Full Stack developer
The model requests a function; middleware performs the loop. The C# method still needs argument validation, authorization, limits, and error handling.

## Example
Create a tool with `AIFunctionFactory.Create` and enable function invocation on `ChatClientBuilder`. The exact overloads and configuration names can change, so check current package docs.

## Related terms
- [Tool Calling](/glossary/tool-calling)
- [IChatClient](/glossary/ichatclient)
- [Prompt Injection](/glossary/prompt-injection)
