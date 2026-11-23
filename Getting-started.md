# Getting started

## Requirements
- .NET 10 SDK
- Visual Studio 2022 17.14+ / Visual Studio 2026 or Rider

## Build and test
```
dotnet build MythByte.slnx
dotnet test MythByte.slnx
```

## Run
```
dotnet run --project src/MythByte.API
dotnet run --project src/MythByte.GameServer
dotnet run --project src/MythByte.Client
```

The API listens on https 7390 / http 5390 in development. The game server will use UDP 7780. The client opens a game window; see [[Client]] for settings and controls.
