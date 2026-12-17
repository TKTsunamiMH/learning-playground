---
title: Microsoft Agent Framework Multi-Agent Systems
topic: AI & .NET
tags: [maf, multi-agent, orchestration, handoff]
date: 2026-12-17
---

Several agents can separate responsibilities and reduce prompt complexity: a researcher gathers facts, a writer drafts, and a reviewer checks. They also add more [orchestration](/glossary/orchestration), cost, latency, and debugging work. Start with one agent and split it only when measured behavior improves.

## Orchestrator versus workflow

An agent can use other agents as tools. This is useful when an orchestrator decides which specialist to call. It is less predictable and costs more model turns.

A workflow is often better when the sequence is known. It connects agents with plain code and explicit edges, and it can checkpoint or pause for approval.

```mermaid
flowchart LR
    O["Orchestrator"] --> R["Researcher agent"]
    O --> W["Writer agent"]
    O --> V["Reviewer agent"]
    R --> O
    W --> O
    V --> O
```

## Patterns

- **Handoff:** one agent transfers control or a task to another.
- **Shared state:** each step reads and updates an application-owned state.
- **Messages:** agents exchange typed results rather than relying on hidden state.
- **Specialization:** smaller prompts and narrower tool sets.

The framework supports orchestration patterns such as sequential, concurrent, handoff, group chat, and Magentic. Use built-ins where they fit, and check current docs for supported patterns and stability.

## A2A

[A2A](/glossary/a2a-agent-to-agent) is a general protocol for agents in different languages or teams to exchange tasks and results. MCP connects an agent to tools and data; A2A connects agents or agent systems. See the official Agent Framework integration docs for current hosting and invocation APIs.

## Game development analogy

A director agent could choose a quest, while rule-based C# code controls NPC movement and animation. Often, classic state machines, behavior trees, and navigation code are more reliable and cheaper. Use agents for ambiguous dialogue, planning, or summarizing context, not for core real-time game mechanics.

## Evaluate before expanding

Compare a multi-agent design with a single-agent baseline using the same questions and scoring. Track:

- correctness;
- tool calls;
- token cost;
- latency;
- failure recovery;
- number of model turns.

## Common mistakes

- Creating a swarm for a problem that one prompt or function solves.
- Allowing agents to exchange messages without a budget or stop condition.
- Hiding responsibility between agents until debugging becomes guesswork.

## Quick recap

- Start with one agent.
- Use specialists for clear responsibilities and measurable gains.
- Prefer a workflow for fixed paths.
- Use A2A for inter-agent interoperability, not as a tool protocol.
- Keep model, latency, and loop budgets visible.
