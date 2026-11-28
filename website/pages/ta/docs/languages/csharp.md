---
title: "C# (preview)"
description: "C# preview-ல இருக்கு. analyze .csproj projects-ஐ படிக்கும், மேலும் ஒரு C# CLI அல்லது ASP.NET server-ஐ record பண்ணி, replay பண்ணி, Rust front door-க்கு பின்னாடி வைக்கலாம்."
---

# C# (preview)

| | |
| --- | --- |
| Unit | `public static` methods கொண்ட ஒரு folder |
| Bridge | அடுத்து வருது: ஒரு C ABI மேல P/Invoke |
| இப்போதைக்கு | முழு apps: CLIs மற்றும் ASP.NET servers (`dotnet <app>.dll`)-க்காக `app record`, `app replay` மற்றும் front door |
| நிலை | Preview: `analyze` மற்றும் முழு apps மட்டும்; units-ஐ இன்னும் bridge பண்ண முடியாது |

`analyze` `.csproj` projects மற்றும் அதுங்களோட NuGet packages-ஐ (crates-க்கு map பண்ணப்பட்டது) படிக்கும், `using` directives-ஐ folders-க்கு resolve பண்ணும், மேலும் C# வித்தியாசமா செய்யுற விஷயங்களை flag பண்ணும்: `decimal`, `dynamic`, LINQ-ஓட deferred queries, `Task`, `lock`, reflection.

Build பண்ணப்பட்ட ஒரு app-ஐ record பண்ணுங்க:

```sh
rust-anything app record . -- dotnet out/app.dll
rust-anything app record . --http -- dotnet out/app.dll --urls http://127.0.0.1:{port}
rust-anything app replay .
rust-anything app front-door .
```

P/Invoke வழியா units-ஐ port பண்றது அடுத்து வரும். அதுவரைக்கும், `bridge` தெளிவான message-ஓட C# units-ஐ மறுத்துவிடும்.

CI .NET-ஐ install பண்ணாது, அதனால C# tests அது உள்ள machine-ல மட்டும் தான் run ஆகும். Kotlin மற்றும் Swift இன்னும் support செய்யப்படல; உங்களுக்குத் தேவையான மொழிக்கு ஒரு issue open பண்ணுங்க (அல்லது ஒண்ணை upvote பண்ணுங்க).
