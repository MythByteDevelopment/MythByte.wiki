# Team and access

## Teams
Everyone gets access through a team in the MythByteDevelopment organization. Only Admins are organization owners.

| Team | Repo role | Project board | Discord role |
|---|---|---|---|
| Admins | Admin | Admin | Admin |
| Developers | Write | Write | Developer |
| Pixel Artists | Write | Write | Pixel Artist |
| Testers | Triage (issues and labels, no pushes) | Write | Tester |

New member: invite them to the organization as a member and add them to their team. Their Discord role is still given by hand until US80 syncs it.

## Code owners
`.github/CODEOWNERS` decides who must approve a pull request:

| Path | Code owners |
|---|---|
| Everything | Admins, Developers |
| `src/MythByte.Client/Content/` | Admins, Pixel Artists |
| `.github/`, `deploy/`, `Directory.Build.props` | Admins |

## Rules on main
The ruleset "Merge Request Blocks" on the default branch:
- Changes only through a pull request with 1 approval from a code owner
- The `build-test` check from CI must pass and the branch must be up to date
- No force-pushes and no deleting `main`

## Organization settings
- Only Admins (owners) can create repositories.
- Merged branches are deleted automatically.
- The `release` environment needs an Admin approval before images and client packages are published.
- Issue templates (Bug, User story, Task), a pull request template and `CONTRIBUTING.md` live in the repo.
- The project is all rights reserved (`LICENSE`).

## Discord
- `mythbyte-github`: pushes, pull requests, issues and releases
- `releases`: published releases only
