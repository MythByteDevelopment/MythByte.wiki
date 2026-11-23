# Releases and deployment

## Versions
- The version comes only from the Git tag: `v1.2.3` or `v1.2.3-beta.1`.
- Local builds are `0.0.0-dev` (`Directory.Build.props`); CI passes `-p:Version=<tag without v>`.
- `AppVersion.Of(assembly)` reads the version without the `+commit` suffix.
- `GET /api/system/version` (anonymous) returns `ApiResponse<VersionResponse>` and is used by the server updater as health check.

## Release workflow
`.github/workflows/release.yml` runs when a release is published.

| Job | What it does |
|---|---|
| test | Validates the tag, restores, builds and tests with the version |
| approval | The `images` and `client` jobs use the `release` environment, so they wait until a member of the Admins team approves (Actions run > Review deployments) |
| images | Builds `src/MythByte.API/Dockerfile` and `src/MythByte.GameServer/Dockerfile` and pushes `ghcr.io/mythbytedevelopment/mythbyte-api` and `mythbyte-gameserver` (version tag, `latest` only for non-pre-releases) |
| client | Publishes the client self-contained for `win-x64` (.zip) and `linux-x64` (.tar.gz) with `.sha256` files and attaches them to the release |

## Making a release
1. Merge everything into `main`.
2. GitHub > Releases > Draft a new release.
3. Tag `vX.Y.Z` on `main` (tick "pre-release" for `-beta` tags).
4. Publish.
5. Open the Release run in Actions and approve the `release` environment (Admins only).

Drafts are never built. Pre-releases do not get the `latest` image tag.

## GHCR packages
New GHCR packages are private. Either make them public (Package settings > Change visibility) or log in on the server with a token that has `read:packages`.

## Server deployment
Docker Compose and the automatic updater follow in US48 and US49.
