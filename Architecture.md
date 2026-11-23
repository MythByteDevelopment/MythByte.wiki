# Architecture

## Projects and references

| Project | References |
|---|---|
| Domain | nothing |
| Shared | nothing |
| Application | Domain, Shared |
| Infrastructure | Application, Domain |
| Networking | Shared |
| API | Application, Infrastructure, Shared |
| GameServer | Application, Infrastructure, Networking, Shared |
| Client | Networking, Shared |
| BotClient | Networking, Shared |
| UnitTests | Application, Client, Domain, Shared |
| IntegrationTests | Application, Infrastructure, Networking, Shared |

The client never references Domain, Application or Infrastructure. The game server reuses Application and Infrastructure directly and never calls the API for persistence.

## Dependency injection

Every project that registers services has one static `Dependencies` class with a public `RegisterX()` extension on `IServiceCollection` and private helpers per concern. `Program.cs` only chains these calls and configures the pipeline.

## Shared base types

| Type | Purpose |
|---|---|
| `ApiResponse<T>` | Envelope for every API result (`Value`, `Succeeded`, `Message`, `Ok`, `Fail`) |
| `Roles` | Role names: Player, Moderator, Admin |
| `Permissions` | Role lists for `[Authorize(Roles = ...)]`: Player (all roles), Moderator (Moderator, Admin), Admin |
| `FieldLimits` | Maximum and minimum lengths shared by API validation and client inputs |
| `AppVersion` | Reads the informational version without the `+commit` suffix |
