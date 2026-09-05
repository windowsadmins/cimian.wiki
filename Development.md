# Development

How to get a working build of Cimian, run its tests, and cut a release.

Source and issues: [windowsadmins/cimian](https://github.com/windowsadmins/cimian).
The runtime shape of what you are building is on [Architecture](Architecture); the
project and namespace map is on [Project Structure](Project-Structure).

## Prerequisites

| Requirement | Detail |
|---|---|
| Windows | The build is Windows-only. Every project targets `net10.0-windows`. |
| .NET SDK | 10.0.x. CI uses the preview quality channel (`dotnet-quality: preview`). |
| PowerShell | 7.0 or later. `build.ps1` declares `#Requires -Version 7.0`; Windows PowerShell 5.1 will not run it. |
| Git submodules | `cli/cimipkg` is a submodule ([windowsadmins/cimian-pkg](https://github.com/windowsadmins/cimian-pkg)). The build fails without it. |
| Chocolatey and `nuget.exe` | Only for `.nupkg` packaging. `build.ps1` installs both automatically if they are missing. |
| Code signing certificate | Optional. Configured per checkout through `.env`; see below. |

**There is no WiX dependency.** MSI packaging is done by `cimipkg.exe`, which the
build produces from the submodule and then invokes on a staged payload directory.
This is why the submodule is not optional: without it there is no packaging step.

Clone with submodules:

```powershell
git clone --recurse-submodules https://github.com/windowsadmins/cimian.git
```

If you already cloned without them:

```powershell
git submodule update --init --recursive
```

Plain `git worktree add` does not recurse into submodules even with
`submodule.recurse=true` set, so the repository ships a wrapper that does:

```powershell
.\scripts\new-worktree.ps1 ../cimian.worktrees/my-feature -b feature/my-feature
```

## Repository layout

| Path | Contents |
|---|---|
| `cli/` | One directory per command-line executable: `managedsoftwareupdate`, `cimiimport`, `cimipkg` (submodule), `cimitrigger`, `cimiwatcher`, `makecatalogs`, `makepkginfo`, `manifestutil`, `repoclean`, `cimistatus`. |
| `gui/CimianStatus/` | The progress window. Builds to `cimistatus.exe`. |
| `gui/ManagedSoftwareCenter/` | The self-service application. Builds to `Managed Software Center.exe`. |
| `shared/core/` | `Cimian.Core` — models, `CimianPaths`, session logging, `LoopGuard`, self-update, self-service manifest handling. |
| `shared/engine/` | `Cimian.Engine` — the predicate evaluator behind conditional items. |
| `shared/infrastructure/` | `Cimian.Infrastructure` — system-fact and GPU-identity collection. |
| `shared/import/` | `Cimian.Import` — import models and services. |
| `tests/` | xUnit tests, fixtures, golden-master outputs and harness scripts. |
| `build/msi/`, `build/nupkg/`, `build/pkg/` | Packaging inputs: the payload scripts, nuspecs, and the default `Config.yaml` shipped with the MSI. |
| `scripts/` | Repository tooling. |
| `.github/workflows/` | `ci.yml` and `release.yml`. |
| `build.ps1` | The build and packaging entry point. |
| `Directory.Build.props` | Shared MSBuild properties and the global package versions. |

`CimianPaths` in `shared/core` is the single definition of every filesystem
location the tools use. Add a path there rather than composing one at a call
site.

### Build properties worth knowing

`Directory.Build.props` sets these for every project:

| Property | Value | Consequence |
|---|---|---|
| `TargetFramework` | `net10.0-windows` | |
| `RuntimeIdentifiers` | `win-x64;win-arm64` | Both architectures are first-class. |
| `PublishSingleFile`, `SelfContained` | `true` | Endpoints need no .NET runtime installed. |
| `PublishTrimmed`, `TrimMode` | `true`, `partial` | Reflection-heavy APIs can be trimmed away; test anything new that reflects. |
| `Nullable`, `ImplicitUsings` | `enable` | |
| `LangVersion` | `preview` | |
| `Deterministic` | `true` | |
| `AssemblyVersion` / `FileVersion` / `Version` | `yyyy.MM.dd.HHmm` at build time | The version is a build timestamp, not a semantic version. |

That last row matters more than it looks. Every build stamps the current time as
its version, so two builds of the same commit have different versions. Release
builds pin the value instead — see below.

## Building

The whole solution, the ordinary way:

```powershell
dotnet build CimianTools.sln --configuration Release
```

`build.ps1` is what produces shippable output. With no arguments it builds
binaries for both architectures and packages them as MSI and `.nupkg`, signing if
a certificate is configured:

```powershell
.\build.ps1
```

The flags worth memorising:

| Flag | Effect |
|---|---|
| `-Binaries` | Build all binaries, skip packaging. |
| `-Binary <name>` | Build one binary only, e.g. `-Binary managedsoftwareupdate`. |
| `-Dev` | Development mode: stops the services first, faster iteration, skips signing. |
| `-Install` | Install the resulting MSI. Requires elevation. |
| `-PackageOnly` | Package existing binaries without rebuilding. |
| `-MsiOnly` / `-NupkgOnly` / `-SkipMSI` | Restrict which package formats are produced. |
| `-IntuneWin` | Also produce `.intunewin` packages. |
| `-Architecture x64 \| arm64 \| both` | Default `both`. |
| `-Configuration Debug \| Release` | Default `Release`. |
| `-Clean` | Remove build artifacts first. |
| `-NoSign` | Skip code signing. |
| `-Sign`, `-Thumbprint <hash>`, `-SignMSI` | Signing controls. |
| `-ReleaseVersion <yyyy.MM.dd.HHmm>` | Pin the build to a specific version identity. Release automation uses this. |

Output lands in `release\x64\` and `release\arm64\` for binaries, with packages
named `Cimian-<version>-<arch>.msi`, `.nupkg` and `.zip` at the `release\` root.

The fast inner loop for working on the agent:

```powershell
.\build.ps1 -Dev -Binary managedsoftwareupdate
```

### Signing configuration

No certificate identity is committed. `build.ps1` reads one from `.env` in the
repository root, which is gitignored; copy `.env.example` and fill it in:

| Variable | Purpose |
|---|---|
| `CIMIAN_CERT_CN` | The certificate common name, for reference. |
| `CIMIAN_CERT_SUBJECT` | A partial subject match used to find the certificate in the store. |
| `CIMIAN_CERT_THUMBPRINT` | Optional. Selects a certificate directly. |
| `CIMIAN_CERT_STORE` | Optional. Overrides the store location. |

If neither the CN nor the subject is set, signing is skipped rather than guessed
at — an empty subject pattern would match every certificate in the store.

## Tests

xUnit, with Moq and FluentAssertions. Roughly 45 test classes covering the
predicate engine, catalog and manifest deserialization, the detection and
installer services, `LoopGuard`, the download and script services, the watcher's
file watching, `cimitrigger`'s elevation and diagnostics, `cimiimport`'s metadata
extraction, and the `makecatalogs` / `makepkginfo` builders.

Run them the way CI does:

```powershell
dotnet test tests/Cimian.Tests/Cimian.Tests.csproj --configuration Release --runtime win-x64
```

One class at a time while iterating:

```powershell
dotnet test tests/Cimian.Tests/Cimian.Tests.csproj --filter "FullyQualifiedName~LoopGuardTests"
```

Fixtures live in `tests/fixtures/` (catalogs, manifests, system facts) and
golden-master outputs in `tests/golden/`. `tests/gui-harness/` and
`tests/docker/` hold scripted harnesses that are not part of the automated run.

Test fixtures are hand-authored. Do not paste collected endpoint data into the
repository as a fixture, and do not commit anything captured from a live machine.

## Continuous integration

`.github/workflows/ci.yml` runs on pull requests to `main` and on pushes to
`main`, on `windows-latest`, with a 30-minute timeout and in-progress runs
cancelled when a newer commit arrives. It checks out submodules recursively, sets
up the .NET 10 preview SDK, restores, builds the solution in Release, runs the
test project against `win-x64`, and uploads the `.trx` results as an artifact.

There is no NuGet caching, deliberately: the cache actions fail on this
combination of runner image and Windows, and a cold restore costs about a minute.

CI does not package and does not sign. It builds and tests.

## Cutting a release

`.github/workflows/release.yml` fires on a pushed tag matching the datestamp
pattern `YYYY.MM.DD.HHMM` — four digits, two, two, four, separated by dots. No
`v` prefix, no other tag shape triggers it.

```powershell
git tag 2026.05.01.0930
```

```powershell
git push origin 2026.05.01.0930
```

The workflow then:

1. Checks out with submodules and sets up the .NET 10 preview SDK.
2. Runs `.\build.ps1 -NoSign -ReleaseVersion '<tag>'`, so the artifacts carry the
   tag as their version rather than the build clock.
3. Locates the produced x64 MSI and parses its datestamp out of the file name.
   **If that datestamp does not equal the tag, the workflow throws and the release
   does not happen.** The tag and the artifact version cannot drift apart.
4. Records the .NET SDK version, the runner OS caption and the `cimipkg`
   submodule's `git describe` output for the release notes.
5. Zips `release\x64\` and `release\arm64\` into
   `Cimian-<datestamp>-<arch>.zip`, so downstream automation can take
   `cimiimport.exe` and `makecatalogs.exe` without unpacking an MSI.
6. Creates the GitHub release with `gh release create`, uploading every `.msi`,
   `.nupkg`, `.pkg`, `.intunewin` and `.zip` under `release\`, x64 listed before
   arm64. Release notes are GitHub's generated notes with contributor attribution
   and the "New Contributors" section stripped, wrapped in a build-info header and
   a signing footer.

### Published artifacts are unsigned

Say it plainly: **the artifacts attached to a GitHub release are not code-signed.**
The release job builds with `-NoSign`, and the generated release notes state so
and include a `signtool` recipe.

This is a deliberate split. The signing identity is organization-specific and is
never committed, so a public CI runner has nothing to sign with. Anyone deploying
Cimian at scale is expected to sign the binaries and the MSIs with their own
certificate before distribution — extract the payload, sign the `.exe` and `.dll`
files, repackage, then sign the MSI. If your fleet enforces WDAC, AppLocker or
constrained-language mode, plan for that step; the downloaded MSI will not
satisfy those policies as shipped.

The `.env` mechanism exists so an internal build of the same source can sign in
one pass with `.\build.ps1`.

## Conventions

- Nullable reference types are on. Do not suppress the warnings; fix the
  nullability.
- New filesystem locations go in `CimianPaths`, not inline.
- The binaries are trimmed. Anything that depends on reflection needs a test that
  runs against the published single-file output, not just against a debug build.
- The suite's CLI flag style is inconsistent for historical reasons — two parser
  libraries, mixed underscores and hyphens. [CLI Reference](CLI-Reference)
  documents the quirks. New flags should follow the tool they are added to rather
  than introducing a third style.
- Commit messages and PR descriptions are public. Do not put hostnames, machine
  names, user names, certificate subjects, tenant identifiers or internal
  infrastructure names in them.

## Related pages

- [Project Structure](Project-Structure) — projects, namespaces, output executables
- [Architecture](Architecture) — what the built system does at run time
- [Installation](Installation) — the distribution formats and what the MSI registers
- [FAQ](FAQ)
