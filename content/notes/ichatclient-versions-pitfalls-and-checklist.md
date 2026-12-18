---
title: IChatClient Versions, Pitfalls, and Checklist
topic: AI & .NET
tags: [dotnet, ai, ichatclient, api-drift, checklist]
date: 2026-12-18
---

Microsoft.Extensions.AI changed between previews and stable releases. Method names, message parameter types, package splits, and middleware extensions may differ. Read release notes and installed API docs rather than copying old samples.

## API drift

Pin packages, use package lock or restore policy appropriate to the repo, inspect compile errors, and update provider adapters together. Package names and version numbers change independently.

```bash
# check the current docs
dotnet add package Microsoft.Extensions.AI.Abstractions
dotnet list package --outdated
dotnet list package --include-transitive
```

The package API browser is part of [NuGet and dependencies](/notes/dotnet-nuget-and-dependencies.md). Verify official names at [Microsoft Learn - Microsoft.Extensions.AI](https://learn.microsoft.com/dotnet/ai/) and [dotnet/extensions on GitHub](https://github.com/dotnet/extensions).

## Pitfalls

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Call works but never streams | Streaming method not implemented or response type is non-streaming | Implement `GetStreamingResponseAsync` and consume `IAsyncEnumerable` |
| History grows forever | No conversation trimming | Bound by message count or estimated tokens |
| Tool is never called | Tool support missing or middleware not enabled | Check model/provider support and `UseFunctionInvocation` |
| Answers differ across providers | Defaults and capabilities differ | Set and validate options; normalize application behavior |
| `ObjectDisposedException` | Shared client or `HttpClient` disposed during use | Dispose only when lifetime is ending |
| First local request times out | Model loading or gateway cold start | Give first request a suitable timeout and warm up explicitly |
| Usage numbers are missing | Provider does not report counts | Treat usage as optional |
| Options are ignored | Provider does not support or map the option | Check provider docs and capabilities |

## Provider differences

No provider implements every option or content type. Check capabilities before relying on tools, structured output, images, usage, stop sequences, or exact finish reasons. Provide a clear fallback rather than silently changing behavior.

`IChatClient` is below orchestration frameworks. [Microsoft Agent Framework](/notes/maf-what-and-why.md) agents and workflows compose chat calls, tools, sessions, and state on top of this abstraction. Semantic Kernel also has orchestration and provider abstractions; do not assume the frameworks expose identical APIs.

## Writing a good IChatClient checklist

- [ ] Stateless apart from configuration and reusable dependencies
- [ ] Cancellation passed to HTTP and async operations
- [ ] Normal and streaming methods implemented
- [ ] Message roles and content mapped correctly
- [ ] Supported options mapped explicitly
- [ ] Provider failures converted into meaningful exceptions
- [ ] No API keys or sensitive prompt data in logs
- [ ] Injected `HttpClient` not disposed by the client
- [ ] Tool call and result content mapped if supported
- [ ] Fake and HTTP-handler tests cover success and failure

## Common mistakes

- Searching old package samples instead of the installed API documentation.
- Assuming one provider's optional usage or tool capabilities exist everywhere.
- Updating abstractions without updating provider adapters and middleware.

## Quick recap

- Preview API names and signatures are not stable assumptions.
- Pin and verify packages together.
- Provider capabilities and options vary.
- Build clients that are stateless, cancellable, streaming-aware, and tested.
- Agent frameworks build on top of `IChatClient`.
