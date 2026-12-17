---
title: Microsoft Agent Framework Sessions, Memory, and Context
topic: AI & .NET
tags: [maf, session, memory, context, rag]
date: 2026-12-17
---

A model does not remember prior exchanges by itself. Agent Framework uses an [agent session](/glossary/agent-session) to preserve state across runs, while provider-specific implementations may store history locally or remotely. Reuse the same session for one conversation and create another for every separate user or conversation.

## Session basics

The current C# API creates a session with `CreateSessionAsync` and passes it to `RunAsync`.

```csharp
// check the current docs
AgentSession session = await agent.CreateSessionAsync();

Console.WriteLine(await agent.RunAsync(
    "My name is Alice and I love hiking.",
    session));

Console.WriteLine(await agent.RunAsync(
    "What do you remember about me?",
    session));
// The second answer can refer to Alice and hiking.
```

Do not reuse one session across users. Authentication identity and authorization rules should remain outside model state.

## Persistence

A session can be serialized or stored through provider-supported history and application storage. Use a database or cache for cross-process and restart scenarios. Do not persist secrets or private data by default, and document retention and deletion. Provider APIs differ, especially where the provider owns hosted history.

## Context providers

Context providers add relevant information before a model call. They can load a user profile, insert session state, or retrieve documents. This is a good bridge to [RAG](/glossary/rag): retrieve the most relevant learning-note chunks and pass them as grounded context.

```text
User question:
"Which .NET note explains test doubles?"

Context provider retrieves:
- csharp-test-doubles-and-mocking.md
- csharp-unit-testing-basics.md

Agent answers and names the relevant note.
```

The provider and session should not silently merge unrelated users. Keep source metadata and retrieval scores for debugging.

## Context limits

The [context window](/glossary/context-window) is finite. Long histories increase cost and latency and can crowd out useful text. Use:

- recent-message limits;
- summaries of older turns;
- relevance-based retrieval;
- explicit session reset;
- source filtering.

```mermaid
flowchart LR
    A["User message"] --> B["Agent session"]
    B --> C["Context providers"]
    C --> D["Model"]
    D --> E["Reply"]
    E --> F["Session updated"]
```

Privacy requires a purpose, a retention period, and a deletion path. Do not log full prompts or personal data when the system does not need that audit detail.

## Common mistakes

- Using one shared session for all users.
- Keeping unlimited history forever.
- Storing personal or sensitive context without a policy.

## Quick recap

- Sessions hold conversation state across runs.
- Two users need two sessions.
- Persistence and hosted history require provider-specific care.
- Context providers can add profiles or RAG results.
- Limit history and protect privacy.
