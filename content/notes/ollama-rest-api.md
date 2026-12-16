---
title: Ollama - REST API
topic: AI & .NET
tags: [ollama, rest, http, json]
date: 2026-12-16
---

The local Ollama server exposes HTTP endpoints used by the CLI and applications. Its default base address is `http://localhost:11434`, but configuration and local setup can differ.

The API has no authentication by default. Do not expose the port directly to the internet. Bind it locally unless you deliberately configure secure access.

## Main endpoints

### Chat

`POST /api/chat` sends a message list and returns a chat response. Streaming and exact fields can vary by model and version; check the [Ollama API documentation](https://github.com/ollama/ollama/blob/main/docs/api.md).

```json
{
  "model": "MODEL_NAME",
  "messages": [
    { "role": "user", "content": "Explain async and await in C#" }
  ],
  "stream": false
}
```

```json
{
  "message": {
    "role": "assistant",
    "content": "Async and await help asynchronous work avoid blocking..."
  },
  "done": true
}
```

### Generate

`POST /api/generate` generates a completion from a prompt.

```json
{
  "model": "MODEL_NAME",
  "prompt": "Name three C# collection types.",
  "stream": false
}
```

### List local models

`GET /api/tags` lists locally available models.

```json
{
  "models": []
}
```

The response shape is illustrative. For the current embedding endpoint and fields, follow the Ollama API documentation rather than relying on examples from old package versions.

## Streaming and history

With streaming enabled, responses arrive as newline-delimited JSON objects rather than one response at the end. `done: true` marks completion in documented native chat and generate responses. Streaming gives the UI earlier output.

Chat roles include `system`, `user`, and `assistant`. The server does not remember prior turns for you; send the conversation history again with every request.

Options such as temperature control [response variation](/glossary/temperature). Lower values are usually more predictable; higher values are usually more varied. Context-size and model options vary, so keep this part general unless the current documentation confirms exact fields.

## Try it

```powershell
$body = @{
  model = "MODEL_NAME"
  messages = @(
    @{ role = "user"; content = "What is a C# record?" }
  )
  stream = $false
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
  -Uri "http://localhost:11434/api/chat" `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

```bash
curl -X POST http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{"model":"MODEL_NAME","messages":[{"role":"user","content":"What is a C# record?"}],"stream":false}'
```

Ollama also provides an OpenAI-compatible API, so compatible tools can often connect with changed configuration. Exact routes and supported features should be checked against the current API documentation.

For structured JSON output, Ollama documents model-specific and API-specific format options. Use the official docs and keep a schema-validation layer in application code.

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Ollama
    participant M as Model
    C->>O: POST /api/chat
    O->>M: Load model
    M-->>O: Stream tokens
    O-->>C: Newline-delimited JSON
    O-->>C: done
```

## Common mistakes

- Forgetting to resend the conversation history.
- Using incorrect shell quoting for JSON.
- Exposing the API port publicly.

## Quick recap

- Native endpoints include chat, generate, and local model listing.
- Use `stream: false` for a single JSON response.
- Resend all chat history on every request.
- Keep the API bound to localhost unless properly secured.
