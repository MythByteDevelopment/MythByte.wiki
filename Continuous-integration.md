# Continuous integration

Workflow: `.github/workflows/ci-build-test.yml`

## When it runs
- Every pull request to `main`
- Every push to `main` (after a merge)

## Steps
1. Checkout
2. Setup .NET 10 (`10.0.x`)
3. `dotnet restore MythByte.slnx`
4. `dotnet build MythByte.slnx --no-restore --configuration Release`
5. `dotnet test MythByte.slnx --no-build --configuration Release`

A failing build or test marks the check as failed.

## Branch protection
`main` has a branch protection rule (Settings > Branches) that requires the **build-test** check to pass before a pull request can be merged.
