---
title: Microsoft Agent Framework Workflows
topic: AI & .NET
tags: [maf, workflows, executors, edges, hitl]
date: 2026-12-17
---

Workflows describe known, repeatable steps through an explicit graph. They are a better fit than free-roaming agents when a process must be inspectable, conditioned, resumable, or reviewed. In MAF, executors do work, edges route typed messages, and the runtime exposes events and checkpoints.

## Building blocks

- **Executor:** a step backed by plain C# or an agent.
- **Edge:** a connection that sends a typed value to another executor.
- **Conditional edge:** a route chosen according to an application condition.
- **Checkpoint:** saved workflow progress at a supported boundary.
- **Human request:** an interruption that waits for user or operator input.
- **Sub-workflow:** a nested workflow used as a larger workflow component.

The .NET SDK uses graph-based APIs. API names such as `WorkflowBuilder` are current concepts, but exact construction APIs should be checked in the official workflow guide.

## Orchestration patterns

| Pattern | Behavior | Use |
| --- | --- | --- |
| Sequential | Steps run in a defined order | Pipelines and content drafting |
| Concurrent | Independent steps fan out | Parallel research or checks |
| Branching | Conditions select edges | Ticket categories or approval paths |
| Handoff | Control moves between agents | Specialist escalation |
| Group chat | Agents collaborate in a shared conversation | Collaborative review |
| Magentic | A manager dynamically coordinates agents | Complex, less predictable work |

These patterns are supported in the .NET workflow area, but always check the current set of built-ins before choosing an API.

## Content pipeline example

```mermaid
flowchart LR
    A["Support ticket"] --> B["Plain C# classifier"]
    B --> C{"Needs account action?"}
    C -->|No| D["Agent: draft answer"]
    C -->|Yes| E["Human approval"]
    E --> F["Agent: draft answer"]
    D --> G["Agent: review"]
    F --> G
    G --> H["Human or system output"]
```

Use plain C# for classification when rules are clear, routing based on a status field, data validation, and deterministic formatting. Use an agent for a draft or review that needs model judgment. This example reduces model calls and gives the risky branch an approval step.

```csharp
// check the current docs
// Conceptual .NET shape:
// ClassifierExecutor -> conditional edge -> approval request -> draft executor
// -> review executor -> output
```

No code sample is shown for `WorkflowBuilder` because the exact graph API and package version should be verified against a runnable official sample.

## Human review, retry, and limits

Pause at a request node, persist the checkpoint, and resume only after an authorized decision. For provider errors, use bounded retries with backoff; for tool and model calls, use cancellation and timeout. A workflow loop needs an iteration limit and a terminal failure state.

See [C# exceptions](/notes/csharp-exceptions-basics.md) and [async-await](/glossary/async-await).

```mermaid
flowchart TD
    A["Choose approach"] --> B{"Is the process deterministic?"}
    B -->|Yes| C["Plain C#"]
    B -->|No| D{"Are steps fixed?"}
    D -->|Yes| E["Workflow"]
    D -->|No| F["Agent"]
```

## Common mistakes

- Calling an LLM for every step when C# would be more reliable.
- No stop condition or retry budget for loops.
- Continuing to high-impact actions without human approval.

## Quick recap

- Workflows make execution paths explicit and inspectable.
- Executors perform work; edges carry typed values.
- Use plain C# for deterministic steps and agents for judgment.
- Checkpoint and pause when human review or long-running recovery matters.
- Bound retries and loop iterations.
