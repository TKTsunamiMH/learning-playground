---
title: Ollama Cheatsheet
topic: AI & .NET
tags: [ollama, cli, api, csharp, rag]
date: 2026-12-16
---

# Ollama Cheatsheet

Ollama runs models locally through a CLI and HTTP API. Replace `MODEL_NAME` with a model installed or available from the official model library.

## CLI commands

| Command | Purpose | Example |
| --- | --- | --- |
| `pull` | Download a model | `ollama pull MODEL_NAME` |
| `run` | Chat interactively or with a one-shot prompt | `ollama run MODEL_NAME "Question"` |
| `list` | List local models | `ollama list` |
| `ps` | Show running models | `ollama ps` |
| `show` | Show model information | `ollama show MODEL_NAME` |
| `rm` | Remove a local model | `ollama rm MODEL_NAME` |
| `create` | Create a model from a Modelfile | `ollama create NAME -f Modelfile` |

Use `/bye` or `Ctrl+D` to exit an interactive chat.

## Local API

Default base address: `http://localhost:11434`.

| Endpoint | Purpose | Key fields |
| --- | --- | --- |
| `POST /api/chat` | Conversation with history | `model`, `messages`, `stream` |
| `POST /api/generate` | Single prompt completion | `model`, `prompt`, `stream` |
| `GET /api/tags` | List local models | Response `models` |
| Embeddings | Create text vectors | Check the current API documentation |

Chat roles are `system`, `user`, and `assistant`. The server does not remember history; send it again.

## Curl request

```bash
curl -X POST http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{"model":"MODEL_NAME","messages":[{"role":"user","content":"Explain C# records"}],"stream":false}'
```

```powershell
$body = @{
  model = "MODEL_NAME"
  messages = @(@{ role = "user"; content = "Explain C# records" })
  stream = $false
} | ConvertTo-Json -Depth 5

Invoke-RestMethod http://localhost:11434/api/chat -Method Post -ContentType "application/json" -Body $body
```

## C# HttpClient chat

```csharp
public record ChatMessage(string Role, string Content);
public record ChatRequest(string Model, List<ChatMessage> Messages, bool Stream);
public record ChatResponse(ChatMessage Message, bool Done);

using var client = new HttpClient
{
    BaseAddress = new Uri("http://localhost:11434")
};

ChatRequest request = new(
    "MODEL_NAME",
    [new ChatMessage("user", "Explain C# records")],
    false);

using HttpResponseMessage response =
    await client.PostAsJsonAsync("/api/chat", request);

response.EnsureSuccessStatusCode();
ChatResponse? result =
    await response.Content.ReadFromJsonAsync<ChatResponse>();

Console.WriteLine(result?.Message.Content);
```

Use `ResponseHeadersRead` and `StreamReader` for streaming. Prefer a reused `HttpClient` or IHttpClientFactory in real apps.

## IChatClient idea

`IChatClient` lets application code send chat messages without provider-specific classes. Register an Ollama implementation for development and a hosted implementation for production. Microsoft package names and APIs vary; verify current documentation and package versions.

## Model and hardware rules

| Choice | Effect |
| --- | --- |
| More parameters | Usually needs more memory and can be slower |
| Q4 quantization | Smaller and often faster, with more accuracy trade-off |
| Q8 quantization | Medium trade-off |
| Full precision | Largest and least quantization loss |
| GPU | Can accelerate inference; VRAM still matters |
| CPU | Works without compatible GPU but is often slower |

Start small. A model that does not fit may become very slow or fail.

## RAG in 6 steps

1. Split documents into chunks.
2. Embed each chunk.
3. Store vectors and source metadata.
4. Embed the user's question.
5. Retrieve similar chunks.
6. Send sources and question to the chat model.

## Security

- Bind Ollama to localhost unless remote access is necessary.
- Never expose its unauthenticated port directly to the internet.
- Use HTTPS and authentication behind a reverse proxy if remote access is required.
- Keep private data local, but check model files, licenses, and surrounding infrastructure.

## Troubleshooting

| Symptom | One-line fix |
| --- | --- |
| Command not found | Restart terminal and check PATH |
| Connection refused | Start Ollama; verify host and port |
| Model not found | Check `ollama list` and pull the name |
| Download interrupted | Retry pull; check network and disk |
| Out of memory | Remove running models or choose smaller quantization |
| Docker app cannot connect | Use `ollama:11434`, not `localhost` inside the API container |
| Very slow | Start smaller; close heavy programs; check CPU/GPU |
| Wrong JSON in terminal | Verify shell quoting and `ConvertTo-Json` |

## Learn more

- [Ollama what and why](/notes/ollama-what-and-why)
- [Installation and first run](/notes/ollama-installation-and-first-run)
- [REST API](/notes/ollama-rest-api)
- [C# with HttpClient](/notes/ollama-with-csharp-and-httpclient)
- [Official Ollama documentation](https://ollama.com/)
