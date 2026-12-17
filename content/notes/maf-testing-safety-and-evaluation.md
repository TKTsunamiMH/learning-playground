---
title: Testing, Safety, and Evaluating Microsoft Agents
topic: AI & .NET
tags: [maf, testing, evaluation, safety, guardrails]
date: 2026-12-17
---

Agent output is non-deterministic, tools may have side effects, and a multi-step run can fail after several model calls. Test application code as normal, replace the model with a fake for determinism, and add smaller evaluations for model-dependent quality.

## Test the deterministic parts

Tools are C# methods and should get normal unit tests. Workflow edges, routing, JSON parsing, authorization, and error handling are also testable. See [unit testing basics](/notes/csharp-unit-testing-basics.md) and [test doubles](/glossary/test-double).

```csharp
// Conceptual test shape
[Fact]
public async Task SearchNotes_EmptyQuery_ReturnsReadableError()
{
    var result = SearchNotes("");

    Assert.Equal("Search query is required.", result);
}
```

## Fake IChatClient

Provide a hand-written or test-double implementation behind `IChatClient` that returns fixed text or tool-call content. Unit tests can then assert routing and control flow without network or model cost.

Use real model integration tests only for a small set of important scenarios and tolerate minor prose differences.

## Evaluation set

For every scenario, define expected properties:

- contains a required term;
- calls tool Y;
- refuses a forbidden request;
- stays within a JSON shape;
- does not invent a source.

Run the set after prompts or model changes, compare versions, and track results over time. LLM-as-judge can score subjective properties, but it can share model bias and must be combined with deterministic assertions and human review. Evaluation cannot prove that every response is safe or correct.

## Safety

Apply:

- least privilege and narrow tool scopes;
- human approval for risky actions;
- input and output validation;
- prompt-injection awareness;
- privacy and retention limits;
- rate and cost budgets;
- audit logs;
- clear UI labeling that the response is AI-generated;
- user guidance to verify important answers.

See [guardrails](/glossary/guardrails) and [prompt injection](/glossary/prompt-injection).

| Pre-production check | Question |
| --- | --- |
| Identity | Is the caller authenticated and authorized? |
| Tools | Can each tool cause side effects, and are they bounded? |
| Approval | Does a human confirm risky actions? |
| Privacy | Is stored and logged data necessary? |
| Limits | Are timeout, retries, tokens, and step counts bounded? |
| Output | Are formats and links validated before rendering? |
| Injection | Is retrieved text treated as untrusted data? |
| Evaluation | Does a repeatable test set cover important behavior? |

```mermaid
flowchart TD
    A["Unit tests with fake IChatClient"] --> B["Workflow and routing tests"]
    B --> C["Small evaluation set"]
    C --> D["Manual review"]
    D --> E["Canary release"]
```

## Common mistakes

- Testing only a happy-path chat response.
- Declaring "it uses AI" instead of testing tools and wiring.
- Letting an agent act with broad permissions and unlimited budgets.

## Quick recap

- Test tools and workflows deterministically.
- Fake `IChatClient` for fast unit tests.
- Use a small, versioned evaluation set.
- Require deterministic properties plus human review.
- Apply least privilege, approval, limits, and privacy controls.
