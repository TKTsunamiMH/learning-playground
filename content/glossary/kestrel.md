---
term: Kestrel
fullName: Kestrel Web Server
category: Backend & .NET
tags: [web-server, aspnet-core, http]
date: 2026-12-07
---

## In short
Kestrel is the high-performance web server built into ASP.NET Core that listens for HTTP requests and serves responses.

## What it means for a .NET Full Stack developer
Every ASP.NET Core app runs on Kestrel by default.  
It listens on a port (usually `http://localhost:5000` or `https://localhost:5001` in development) and handles HTTP requests.  
In production, Kestrel usually sits behind a reverse proxy like nginx or runs in a container.  
You rarely configure Kestrel directly, but understanding it helps when troubleshooting network issues or deployment.

## Example
```csharp
var app = builder.Build();
app.Run();  // Kestrel starts here, listening on the default port
```

**Local development (default):**
- HTTP: `http://localhost:5000`
- HTTPS: `https://localhost:5001`

**Production setup:**
- Kestrel listens on port 5000 (or any internal port).
- nginx or Apache (reverse proxy) listens on port 80/443.
- Reverse proxy forwards requests to Kestrel, handles SSL termination, caching, etc.

## Related terms
- [ASP.NET Core](/glossary/aspnet-core)
- [HTTP/HTTPS](/glossary/http-https)
- [Middleware](/glossary/middleware) (request pipeline)
