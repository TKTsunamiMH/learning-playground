---
title: Practical Facade Examples in C#
topic: C#
tags: [csharp, facade, media, game, sdk, structural-pattern]
date: 2026-12-14
---

# Practical Facade Examples in C#

The most useful facades group a small set of low-level operations behind a real application use case. Keep examples centered on one call and leave advanced subsystem access available.

## Media conversion facade

The subsystem contains a codec factory, bitrate reader, and audio mixer. The client needs one operation:

```csharp
public sealed class CodecFactory
{
    public object CreateFor(string format) => new object();
}

public sealed class BitrateReader
{
    public int Read(string inputPath) => 192;
}

public sealed class AudioMixer
{
    public void Mix(object codec, string inputPath, string outputPath) { }
}

public sealed class VideoConverter
{
    private readonly CodecFactory _codecs = new();
    private readonly BitrateReader _bitrates = new();
    private readonly AudioMixer _mixer = new();

    public void Convert(string inputPath, string outputPath, string format)
    {
        var codec = _codecs.CreateFor(format);
        var bitrate = _bitrates.Read(inputPath);
        _mixer.Mix(codec, inputPath, outputPath);
        Console.WriteLine($"Converted at {bitrate} kbps");
    }
}

var converter = new VideoConverter();
converter.Convert("clip.mp4", "clip.webm", "webm");
// Output: Converted at 192 kbps
```

This is intentionally small. A real implementation would need validated format and codec APIs.

## User registration facade

Account creation, password hashing, email, and auditing are separate services:

```csharp
public interface IPasswordHasher
{
    string Hash(string password);
}

public interface IAccountStore
{
    void Create(string email, string passwordHash);
}

public interface IWelcomeEmailSender
{
    void Send(string email);
}

public interface IAuditLog
{
    void UserRegistered(string email);
}

public sealed class UserRegistrationFacade(
    IPasswordHasher hasher,
    IAccountStore accounts,
    IWelcomeEmailSender emails,
    IAuditLog audit)
{
    public void Register(string email, string password)
    {
        var passwordHash = hasher.Hash(password);
        accounts.Create(email, passwordHash);
        emails.Send(email);
        audit.UserRegistered(email);
    }
}
```

The interface leaves the concrete password-hashing technology unspecified. It is not shown as a public API.

## Game audio facade

```csharp
public sealed class SoundManager
{
    public string LoadTrack(string name) => name;
}

public sealed class Mixer
{
    public void SetVolume(string track, float volume) { }
}

public sealed class FadeController
{
    public void FadeIn(string track) { }
}

public sealed class GameFacade
{
    private readonly SoundManager _sounds = new();
    private readonly Mixer _mixer = new();
    private readonly FadeController _fades = new();

    public void PlayCombatMusic()
    {
        var track = _sounds.LoadTrack("combat-theme");
        _mixer.SetVolume(track, 0.8f);
        _fades.FadeIn(track);
    }
}
```

The game code calls one combat-music operation instead of coordinating loading, mixing, and fades.

## Third-party SDK upload facade

A third-party SDK may require connect, authenticate, bucket selection, upload, and verification. An upload facade can expose `Upload(file)` while the [Adapter](/content/notes/csharp-adapter-pattern-basics.md) translates that SDK into the application's interface.

```csharp
public sealed record UploadResult(string FileId);

public sealed class UploadFacade
{
    public UploadResult Upload(string filePath)
    {
        // Low-level SDK steps stay here:
        // connect, authenticate, select bucket, upload, verify.
        return new UploadResult(Guid.NewGuid().ToString());
    }
}

var result = new UploadFacade().Upload("avatar.png");
Console.WriteLine($"Uploaded file id: {result.FileId}");
// Output: Uploaded file id: <a generated GUID>
```

The GUID line is a format, not a fixed SDK response.

## Facade in a layered application

Controllers call application services. Those services are often facades over domain objects and repositories:

```csharp
// Controller endpoint: thin and use-case oriented
app.MapPost("/orders", (IOrderFacade orders, OrderRequest request)
    => orders.PlaceOrder(request));
```

See [Project Structure](/content/notes/dotnet-project-structure.md). The application service may coordinate one or more domain operations but should not absorb HTTP concerns.

## Return results for expected failures

For expected failures, a record can communicate success or a user-facing issue instead of throwing:

```csharp
public sealed record FacadeResult(bool Success, string? Error);

public sealed class RegistrationResultFacade
{
    public FacadeResult Register(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            return new FacadeResult(false, "Email is required.");

        return new FacadeResult(true, null);
    }
}
```

Unexpected infrastructure failures can still be exceptions; see [Records](/content/notes/csharp-records.md) and [Exceptions Basics](/content/notes/csharp-exceptions-basics.md).

```mermaid
classDiagram
    class Client
    class Facade
    class ServiceA
    class ServiceB
    class ServiceC

    Client --> Facade
    Facade --> ServiceA
    Facade --> ServiceB
    Facade --> ServiceC
```

## Common mistakes

- Using a facade to hide a dependency that the client truly must control.
- Treating DTO mapping or orchestration as a reason for another large wrapper.
- Returning a success-shaped result for an unexpected infrastructure failure.

## Quick recap

- Facades are useful for media workflows, registration, game systems, and SDK setup.
- Controllers should stay thin and application services should expose use cases.
- Use result records for expected failures and exceptions for exceptional failures.
- An adapter and a facade can collaborate at different boundaries.
