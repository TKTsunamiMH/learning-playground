---
title: Ollama - Embeddings and RAG Basics
topic: AI & .NET
tags: [ollama, embedding, rag, vector-search]
date: 2026-12-16
---

An [embedding](/glossary/embedding) converts text into a numeric vector. Similar meanings tend to produce vectors that are close by distance or angle. Embedding models are separate from chat models.

## Creating embeddings

Use an embedding-capable model and the endpoint documented for the installed Ollama version. The endpoint name and JSON fields have changed over time, so check the official API documentation rather than assuming an old sample.

## Cosine similarity in C#

Cosine similarity measures the angle between vectors and is not based on text length alone.

```csharp
double CosineSimilarity(IReadOnlyList<double> left,
                        IReadOnlyList<double> right)
{
    if (left.Count != right.Count)
        throw new ArgumentException("Vectors must have the same length.");

    double dot = 0;
    double leftLength = 0;
    double rightLength = 0;

    for (int i = 0; i < left.Count; i++)
    {
        dot += left[i] * right[i];
        leftLength += left[i] * left[i];
        rightLength += right[i] * right[i];
    }

    double lengths = Math.Sqrt(leftLength) * Math.Sqrt(rightLength);
    return lengths == 0 ? 0 : dot / lengths;
}
```

This uses the dot product and vector lengths. See [math basics](/cheatsheets/csharp-math-cheatsheet.md).

## Tiny semantic search

Store a label, text, and embedding for each learning note. Before searching, embed the question with the same model. Rank by cosine similarity and return the top results.

```csharp
record NoteResult(string Title, string Text, double[] Embedding);

var notes = new[]
{
    new NoteResult("Dependency Injection",
        "Build objects from registered services.", [0.1, 0.8]),
    new NoteResult("HTTP and REST",
        "Use methods and status codes to access resources.", [0.7, 0.2])
};

double[] question = [0.2, 0.7];
var matches = notes
    .Select(note => new
    {
        note.Title,
        Score = CosineSimilarity(question, note.Embedding)
    })
    .OrderByDescending(match => match.Score);
```

The vectors above are illustrative, not real embeddings.

## RAG pipeline

[RAG](/glossary/rag) retrieves relevant local material and adds it to the model prompt.

1. Split documents into chunks.
2. Embed every chunk.
3. Store vectors and source metadata.
4. Embed the user's question with the same model.
5. Retrieve the closest chunks.
6. Send the question and source context to the chat model.

```mermaid
flowchart LR
    A["Learning notes"] --> B["Split into chunks"]
    B --> C["Embed chunks"]
    C --> D["Vector store"]
    E["Question"] --> F["Embed question"]
    F --> D
    D --> G["Relevant chunks"]
    G --> H["Prompt"]
    E --> H
    H --> I["Local chat model"]
    I --> J["Answer with sources"]
```

[Vector databases](/glossary/vector-database) can be in-memory for prototypes, SQLite or PostgreSQL extensions for moderate applications, or dedicated stores for larger deployments.

RAG helps private or domain-specific answers, but it does not guarantee correctness. Hallucinations, bad chunking, and retrieval errors remain possible.

## Mini project

Build "ask questions about my learning notes": load Markdown files, split them, embed chunks, store title and source path, retrieve the closest matches, and send them with a citation request to Ollama.

## Common mistakes

- Mixing embeddings produced by different models.
- Making chunks too large or too small.
- Returning plausible answers without source verification.

## Quick recap

- Embeddings support semantic search.
- Cosine similarity ranks vectors by angle.
- RAG retrieves context before generation.
- Always evaluate retrieval and retain source metadata.
