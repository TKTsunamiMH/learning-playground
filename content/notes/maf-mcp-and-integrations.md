---
title: Microsoft Agent Framework MCP and Integrations
topic: AI & .NET
tags: [maf, mcp, a2a, ag-ui, integrations]
date: 2026-12-17
---

[MCP](/glossary/mcp-model-context-protocol), or Model Context Protocol, is an open standard for exposing tools and data to AI applications through external servers. An MCP client discovers tools and resources; an MCP server implements capabilities. MCP servers can sit beside your process or be hosted remotely.

MCP is about tools and data. [A2A](/glossary/a2a-agent-to-agent) is about communication between agents or agent systems.

## Client and server

- **Tools:** actions the model or application can request.
- **Resources:** read-oriented data supplied by the server.
- **Prompts:** reusable prompt templates supplied by the server.

An agent can use local or hosted MCP tools according to provider support. Expose your own business capabilities with an MCP server only after authorization and validation are designed, not as a shortcut around them.

```mermaid
flowchart LR
    A["Agent"] --> B["MCP client"]
    B --> C["Files server"]
    B --> D["GitHub server"]
    B --> E["Database server"]
```

Use official MCP SDKs and server implementations. APIs and hosting modes change; check the [Model Context Protocol site](https://modelcontextprotocol.io/) and Microsoft Learn before writing a copy-paste integration.

## Wrap your own APIs

An ASP.NET Core API can be exposed to an agent as tools. This is similar to [Adapter](/glossary/adapter-pattern.md) or [Facade](/glossary/facade-pattern.md): keep provider-facing schemas small and translate to typed application commands.

For example, a read-only `SearchNotes` MCP tool can search a database or index. A write tool can create a support ticket only after the caller supplies an authorized user identity and confirmation.

## Security

- Trust only MCP servers you know and review.
- Give read-only access when writes are unnecessary.
- Apply least privilege and network allowlists.
- Validate model-supplied identifiers and parameters.
- Never place raw secrets in tool descriptions or prompts.
- Treat tool output as untrusted prompt-injection data.
- Require confirmation for deletion, payment, publishing, or shell operations.

## Other integrations

MAF also documents or integrates with A2A, AG-UI for agent-driven user interfaces, hosted and durable execution, Microsoft 365, and Azure/Foundry components. Verify availability and preview status for your SDK and language; do not assume provider support from a Python-only sample.

Official resources:

- [Microsoft Agent Framework documentation](https://learn.microsoft.com/en-us/agent-framework/)
- [Microsoft Agent Framework repository](https://github.com/microsoft/agent-framework)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## Common mistakes

- Installing unknown MCP servers and granting broad filesystem or network access.
- Giving a write tool when a read tool is enough.
- Calling an A2A agent an MCP server or vice versa.

## Quick recap

- MCP standardizes access to external tools and data.
- A2A standardizes communication between agents.
- MCP servers can expose tools, resources, and prompts.
- Wrap APIs with clear schemas and strong authorization.
- Treat tool output as untrusted and review server permissions.
