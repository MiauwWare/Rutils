# Rutils
A collection of utilities, functions and structures for use in C# .Net 10.0. 

## Automatic NuGet publishing

This repository includes a GitHub Actions workflow at `.github/workflows/publish-nuget.yml`.

On each push to `main` or `master`, it:
- Builds and packs `Rutils/Rutils.csproj`
- Uses the project version from `Rutils.csproj`
- Appends a CI suffix (`-ci.<run_number>`) so each package version is unique
- Pushes the package to NuGet.org

### One-time setup

1. In your GitHub repository, open **Settings > Secrets and variables > Actions**.
2. Add a new repository secret named `NUGET_API_KEY`.
3. Set its value to your NuGet.org API key (scoped to push packages).

After this, every push to the main branch will publish an updated prerelease package automatically.