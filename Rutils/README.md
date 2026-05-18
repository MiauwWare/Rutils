# Rutils
A collection of utilities, functions and structures for use in C# .Net 10.0. 

## Automatic NuGet publishing

This repository includes:
- `.github/workflows/nuget-publish-reusable.yml` (generic reusable workflow)
- `.github/workflows/publish-nuget.yml` (repo-specific trigger/wrapper)

On each push to `main` or `master`, it:
- Builds and packs `Rutils/Rutils.csproj`
- Reads `PackageId` and `Version` from the project file
- Checks the latest published version on NuGet.org
- Publishes only when your local project version is greater than the latest published version

### One-time setup

1. In your GitHub repository, open **Settings > Secrets and variables > Actions**.
2. Add a new repository secret named `NUGET_API_KEY`.
3. Set its value to your NuGet.org API key (scoped to push packages).

### Reuse in other C# repos

1. Copy `.github/workflows/nuget-publish-reusable.yml` into the target repo.
2. Create a small `.github/workflows/publish-nuget.yml` wrapper that calls it.
3. Set `project_path` to the repo's `.csproj` file (or leave empty if the repo has exactly one `.csproj`).
4. Add `NUGET_API_KEY` in that repo's GitHub secrets.

After this, pushes to the main branch will only publish when you bump the project version beyond what is already on NuGet.