# Pkgsinfo Reference

A pkgsinfo file is a YAML document describing one version of one package: where
its payload lives, how to install it, how to tell whether it is already
installed, and how to remove it. It is the direct equivalent of a Munki pkginfo
plist, and it plays exactly the same role — the source of truth from which
catalogs are generated.

One file per package version, under `pkgsinfo/` in the repository. See
[Repository Layout](Repository-Layout).

## How the YAML is read and written

Cimian does **not** use a naming convention to map C# properties to YAML keys.
Every key is an explicit alias. The practical consequences are worth knowing
before you hand-author a file:

| Behaviour | Consequence |
|---|---|
| Every key alias is hand-written | Keys are snake_case *by convention*, not by transformation. The one exception is `OnDemand`, which is literally PascalCase on disk. |
| Unmatched properties are ignored | A misspelled key does not error. It silently does nothing. This is the single most common authoring mistake. |
| Null and empty collections are omitted on write | Tools will not emit keys they have no value for. |
| Defaults are *not* omitted | `unattended_install: false` is written out explicitly rather than left implicit. |
| Multi-line scalars are forced to literal `|` style | Embedded PowerShell survives a round-trip through the tooling unmangled. |

Key order on disk after a tool rewrites a file is `name`, `display_name`,
`version`, then everything else alphabetically, with `_metadata` last.

### The catalog is a narrower document than the pkgsinfo

`makecatalogs` deserializes each pkgsinfo into its own model and re-serializes it
into the catalog. **A key that model does not know about is silently dropped, and
the client never sees it.** Several keys in the wild are in exactly that state —
they are listed under [Keys that do not reach the client](#keys-that-do-not-reach-the-client)
below. If a key appears to have no effect on the fleet, check whether it survives
into the catalog before assuming the client is at fault.

---

## Identity and versioning

| Key | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | required | The package's identity. This is the string manifests reference. |
| `display_name` | string | `name` | Human-readable name shown in Managed Software Center. Also used as the Add/Remove Programs `DisplayName` search term in the MSI detection fallback. |
| `version` | string | required | The version of this package. Compared with the installed version to decide whether an update is needed. |
| `identifier` | string | none | Package identifier (a nuspec id). Reaches the catalog but the client has no field for it. Informational. |
| `_metadata` | map | none | Free-form trailing map used by promotion and AutoPkg tooling, e.g. `created_by`, `creation_date`. Not read by the client, and dropped by `makecatalogs`. |

```yaml
name: Firefox
display_name: Mozilla Firefox
version: 128.0.1
```

## Display and categorisation

| Key | Type | Default | Meaning |
|---|---|---|---|
| `description` | string | none | Long description shown in Managed Software Center. |
| `category` | string | none | Grouping in the Managed Software Center category view. |
| `developer` | string | none | Vendor name shown in the UI. |
| `icon_name` | string | `<name>.png` | Icon filename in the repository's `icons/` directory. When unset, the client looks for an icon named after the package. |

## Catalog and deployment

| Key | Type | Default | Meaning |
|---|---|---|---|
| `catalogs` | list of string | `[]` | Which catalogs this item is published into. `makecatalogs` always additionally writes it into `All`. |
| `requires` | list of string | `[]` | Names of packages that must be installed first. Resolved as a dependency graph at run time. |
| `update_for` | list of string | `[]` | Names of packages this item is an update for. The client builds a reverse index so the update is pulled in whenever the base item is managed. |
| `supported_architectures` | list of string | `[]` (all) | Restricts the item to matching architectures. `amd64` and `x86_64` are normalised to `x64`. |
| `loop_fingerprint` | string | generated | **Never hand-authored.** `makecatalogs` stamps a hash of the whole serialized item. Loop suppression is cleared automatically when the fingerprint changes, so editing a pkgsinfo releases a package that LoopGuard had suppressed. See [Install Loop Prevention](Install-Loop-Prevention). |

```yaml
catalogs:
  - Testing
supported_architectures:
  - x64
  - arm64
requires:
  - VCRedist2015
```

---

## The `installer` block

Describes the payload and how to run it.

| Sub-key | Type | Default | Meaning |
|---|---|---|---|
| `location` | string | `""` | Path to the payload, relative to the repository's `pkgs/` root. |
| `type` | string | inferred | Which installer engine to use. See the table below. If omitted, inferred from the downloaded file's extension. |
| `hash` | string | none | SHA-256 of the payload. Verified after download. |
| `size` | integer | none | Payload size **in kilobytes**, not bytes. |
| `switches` | list of string | `[]` | Windows-style arguments. A leading `/` is added if you omit it, so `VERYSILENT` and `/VERYSILENT` are equivalent. |
| `flags` | list of string | `[]` | Unix-style arguments. A leading `-` (single character) or `--` is added if you omit it. |
| `args` | list of string | `[]` | Arguments passed through verbatim, with no normalisation. |
| `subcommand` | string | none | Placed first on the command line, before any flags or switches, for installers shaped like `setup.exe install --silent`. |
| `success_codes` | list of integer | none | Additional process exit codes to treat as success, on top of `0` and `3010`. |
| `product_code` | string | none | Legacy MSI identity. Still honoured as an uninstall fallback for older pkgsinfo files, but the canonical home is an `installs` entry. |
| `upgrade_code` | string | none | Legacy MSI identity, same status as `product_code`. |
| `identity_name` | string | none | MSIX/APPX package identity. Reaches the catalog but the client reads identity from `installs` instead. |
| `temp_dir` | string | none | Staging directory for the payload. Use a short path such as `C:\Temp` for installers that break on the 260-character path limit. |

Arguments are assembled in a fixed order: `subcommand`, then `switches`, then
`flags`, then `args`.

### Installer types

| `type` | Behaviour |
|---|---|
| `msi` | `msiexec` install. |
| `exe` | Runs the executable with the assembled arguments. Also the fallback for any unrecognised type. |
| `msix`, `appx` | App package install by identity. |
| `powershell`, `ps1` | Runs the payload as a PowerShell script. |
| `nupkg` | NuGet package install. |
| `chocolatey` | Chocolatey package install. See [Chocolatey Shim Prevention](Chocolatey-Shim-Prevention). |
| `pkg` | Cimian's own package format, produced by `cimipkg`. |
| `nopkg` | No payload at all. The work is done entirely by `install_script`. |
| `script` | Script-driven install. Also the inferred type when there is no local payload file. |

When `type` is absent, extension inference applies: `.msi` → `msi`, `.exe` →
`exe`, `.pkg` → `pkg`, `.nupkg` → `nupkg`, `.msix` / `.appx` / `.msixbundle` /
`.appxbundle` → `msix`, `.ps1` → `powershell`, anything else → `exe`.

```yaml
installer:
  location: apps/firefox/Firefox-128.0.1-x64.msi
  type: msi
  hash: 6f1c4e2a9b7d5c3f8e0a1b2c3d4e5f60718293a4b5c6d7e8f9a0b1c2d3e4f506
  size: 61440
  switches:
    - qn
    - norestart
  success_codes:
    - 1641
```

---

## Detection: how Cimian decides an item is installed

Detection runs as a priority chain. The first mechanism that yields an answer
wins. [Installation Checks](Installation-Checks) walks the chain in full detail;
this section documents the keys.

| Priority | Key | Notes |
|---|---|---|
| 0 | `OnDemand` | Never considered installed. Deliberately precedes everything else. |
| 1 | `installcheck_script` | Exit code decides. Overrides all other checks. |
| 1.5 | `version_script` | Standard output is taken as the installed version. Cimian-only. |
| 2 | `installs` | The main mechanism, and the one to prefer. |
| 3 | `check.registry` | Cimian-only. |
| 4 | `check.file` | Cimian-only. |
| 5 | `check.script` | Cimian-only. |
| 6 | *(fallback)* | The version recorded in the ManagedInstalls registry from the last successful install. |

| Key | Type | Default | Meaning |
|---|---|---|---|
| `installs` | list of objects | `[]` | Detection entries. See below. |
| `installcheck_script` | string | none | Inline PowerShell. Runs before every other check. |
| `version_script` | string | none | Inline PowerShell whose stdout is the installed version string. |
| `check` | object | none | Registry, file and script checks. See below. |

### `installs` entries

The equivalent of Munki's `installs` array. MSI install identity belongs here,
not in the `installer` block.

| Sub-key | Type | Meaning |
|---|---|---|
| `type` | string | `file`, `directory`, `msi`, `msix` or `appx`. Inferred when omitted — see below. |
| `path` | string | Filesystem path, for `file` and `directory` entries. |
| `md5checksum` | string | Despite the name, may hold an MD5, SHA-1 or SHA-256; the algorithm is inferred from the value's length. When a hash matches, it is authoritative and a version mismatch becomes informational only. |
| `version` | string | Minimum acceptable version for this entry. Falls back to the top-level `version` when omitted. |
| `product_code` | string | MSI ProductCode. Changes with every version. |
| `upgrade_code` | string | MSI UpgradeCode. Stable across versions, which makes it the better identity for most packages. |
| `display_name` | string | Add/Remove Programs `DisplayName` substring, as a fallback for wrapper MSIs whose File table is empty because an embedded `setup.exe` laid down the real payload. Opt-in per entry. |
| `identity_name` | string | MSIX/APPX identity name, from the package manifest's `Identity/@Name`. |
| `key_path` | string | Absolute path to the package's primary executable. An MSI check additionally verifies that this file's `FileVersion` is at or above the catalog version. Catches silent overwrites where another installer drops older binaries over a current MSI without touching the Add/Remove Programs entry. |

If `type` is omitted it is inferred: an `identity_name` implies `msix`; a
`product_code` or `upgrade_code` implies `msi`; a `path` implies `file`.
An entry with none of those is skipped with a loud warning.

```yaml
installs:
  - type: msi
    upgrade_code: "{3118AB4C-B433-4FBB-B9FA-8F9CA4B5C7E1}"
    version: 128.0.1
    key_path: C:\Program Files\Mozilla Firefox\firefox.exe
```

```yaml
installs:
  - type: file
    path: C:\Program Files\Contoso\Widget\widget.exe
    version: 4.2.0
```

### The `check` block

Cimian-only. Use it when a package cannot be described by an `installs` entry.

```yaml
check:
  registry:
    name: Contoso Widget
    version: 4.2.0
    path: HKLM\SOFTWARE\Contoso\Widget
    value: InstalledVersion
  file:
    path: C:\Program Files\Contoso\Widget\widget.exe
    version: 4.2.0
    hash: 6f1c4e2a9b7d5c3f8e0a1b2c3d4e5f60718293a4b5c6d7e8f9a0b1c2d3e4f506
  script: |
    if (Test-Path 'C:\ProgramData\Contoso\configured.flag') { exit 0 } else { exit 1 }
```

The registry check activates when `check.registry.name` is set; the file check
activates when `check.file.path` is set.

---

## Uninstall

| Key | Type | Default | Meaning |
|---|---|---|---|
| `uninstaller` | **list** of objects | `[]` | How to remove the package. It is a list for historical reasons, but **only the first entry is ever used**. |
| `uninstall_script` | string | none | Inline PowerShell, used when `uninstaller` is empty. |
| `uninstallable` | bool | `true` | Setting this to `false` opts the package out of removal entirely. See [Uninstallable Key](Uninstallable-Key). |
| `unattended_uninstall` | bool | `false` | The package may be removed silently in the background without a logged-in user being prompted. Orthogonal to `uninstallable`. |

`uninstaller` entry sub-keys: `type`, `product_code`, `command`,
`identity_name`, `switches`, `flags`, `subcommand`, `args`. Dispatch is on
`type`: `msi`, `exe`, `powershell` / `ps1`, `msix` / `appx`. **An unrecognised or
absent `type` defaults to `msi`.**

An item is considered removable when `uninstallable` is true *and* at least one
of the following holds:

- `uninstaller` is non-empty
- `check.registry.name` is set
- `installer.type` is `exe`
- an `installs` entry of type `msi` carries a `product_code`
- `installer.type` is `msi`
- `uninstall_script` is non-blank
- an `installs` entry of type `msix` or `appx` carries an `identity_name`

[Uninstall Methods](Uninstall-Methods) has the full matrix with worked examples.

```yaml
uninstaller:
  - type: msi
    product_code: "{9A1D8FCE-2B47-4C1E-9E60-5D3F2A1B7C88}"
    switches:
      - qn
      - norestart
uninstallable: true
unattended_uninstall: true
```

---

## Scripts

Every script key holds **inline PowerShell as a string**, not a path. When
`makepkginfo` or `cimiimport` is given a path on the command line, it reads the
file and inlines its contents. Write them as literal `|` blocks.

| Key | When it runs | Failure behaviour |
|---|---|---|
| `preinstall_script` | Before the installer | **Aborts the install.** |
| `postinstall_script` | After a successful install | Warns only; the install still counts as successful. |
| `install_script` | *Is* the install, for `nopkg` and `script` types | Failure fails the item. |
| `preuninstall_script` | Before removal | Aborts the removal. |
| `postuninstall_script` | After removal | Warns only. |
| `uninstall_script` | *Is* the removal, when `uninstaller` is empty | Failure fails the removal. |
| `installcheck_script` | Detection, priority 1 | Exit code is the answer. |
| `version_script` | Detection, priority 1.5 | Stdout is the installed version. |
| `check.script` | Detection, priority 5 | Exit code is the answer. |

A `postinstall_script` can emit a line beginning `CIMIAN-WARNING:` to make the
item report a Warning outcome without failing.

```yaml
postinstall_script: |
  $target = 'C:\Program Files\Contoso\Widget\config.json'
  if (-not (Test-Path $target)) {
      Write-Output "CIMIAN-WARNING: config.json was not created by the installer"
  }
```

See [PowerShell Execution Policy](PowerShell-Execution-Policy) for how these are
invoked.

---

## Conditions and gating

| Key | Type | Default | Meaning |
|---|---|---|---|
| `minimum_os_version` | string | none | Skip on older Windows. Reported with reason code `os_version_too_old`. |
| `maximum_os_version` | string | none | Skip on newer Windows. Reason code `os_version_too_new`. |
| `minimum_cimian_version` | string | none | Cimian-only. Skip when the running agent is older than this, so a pkgsinfo using a new key can be published safely to a mixed fleet. |
| `install_window` | object | none | Restricts installs to a time window. |
| `force_install_after_date` | datetime | none | Once this date has passed, the item installs regardless of `install_window`. |
| `blocking_applications` | list of string | `[]` | Process names. While any is running the item is deferred with reason code `blocking_apps`. |

`install_window` has `start`, `end` and `weekdays`. `start` is inclusive and
`end` is exclusive; a window that wraps midnight (`22:00` to `06:00`) is
supported. `weekdays` uses `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, `Sun`. An
unparseable time **fails open** — an invalid window is treated as no restriction
at all, not as a closed window.

```yaml
install_window:
  start: "22:00"
  end: "06:00"
  weekdays:
    - Mon
    - Tue
    - Wed
    - Thu
    - Fri
force_install_after_date: 2026-06-01T00:00:00
blocking_applications:
  - firefox
  - crashreporter
```

For conditions evaluated against system facts, see
[Conditional Items](Conditional-Items) — those live on manifests, not here.

---

## Behaviour and timeouts

| Key | Type | Default | Meaning |
|---|---|---|---|
| `unattended_install` | bool | `false` | May install without user interaction. Convention is to write it explicitly on every package. |
| `unattended_uninstall` | bool | `false` | May uninstall without user interaction. |
| `installer_timeout` | integer (seconds) | fleet default `900` | Per-item override of the fleet installer timeout. Raise it for large payloads rather than raising the fleet default. |
| `restart_action` | string | none | `RequireRestart` and `RecommendRestart` both trigger a reboot; `RequireLogout` triggers a logout. Also used to defer an item that would interrupt an active user. |
| `precache` | bool | `false` | Cimian-only. Proactively downloads the payload for an optional item so a user-initiated install from Managed Software Center is instant. |
| `OnDemand` | bool | `false` | Cimian-only, and **literally PascalCase on disk**. The item is never considered installed, never receives a receipt, and re-runs every cycle. For transient `nopkg` actions such as provisioning or enrolment steps. |
| `recurring` | bool | `false` | Cimian-only. Exempts an idempotent maintenance item from LoopGuard suppression while keeping normal tracking — unlike `OnDemand`, the item still gets a receipt and still reports as installed. |

Choosing between `OnDemand` and `recurring` is the usual point of confusion:
`OnDemand` means *this has no installed state at all*; `recurring` means *this
has installed state, and it is fine for it to run repeatedly*.

---

## `unused_software_removal_info`

Cimian's equivalent of Munki's unused-software removal. Uninstall a package
nobody has launched in a while.

| Sub-key | Type | Default | Meaning |
|---|---|---|---|
| `removal_days` | integer | none | Uninstall when none of the tracked executables has been used for this many days. A value of `0` or less disables the feature for this package. |
| `paths` | list of string | `installs` `.exe` entries | Absolute paths to executables whose usage gates removal. |
| `minimum_history_days` | integer | fleet default `14` | Cimian extension. How many days of usage history a device must have accumulated before removal is allowed to act, so a freshly imaged machine does not immediately strip its own software. |

The whole block is absent by default, which means the feature is off. It
additionally requires `unattended_uninstall: true` and a usage data source, and
there is a fleet-wide kill switch in the client configuration. See
[Client Configuration](Client-Configuration).

```yaml
unattended_uninstall: true
unused_software_removal_info:
  removal_days: 180
  minimum_history_days: 30
  paths:
    - C:\Program Files\Contoso\Widget\widget.exe
```

---

## Keys that do not reach the client

These appear in real pkgsinfo files and are written by the tools, but have no
effect on a managed endpoint today. They are documented so you do not spend an
afternoon debugging one.

| Key | What happens |
|---|---|
| `installs[].key_path` | Written by `cimiimport` and read by the client, but `makecatalogs` does not carry it, so it is stripped from every catalog. The check silently does not run. |
| `uninstallcheck_script` | Written by the authoring tools and carried into the catalog, but the client has no field for it and never reads it. |
| `installer_type` (top level) | Written by `makepkginfo`, dropped by `makecatalogs`. Use `installer.type`. |
| `installer.arguments` | Reaches the catalog but is never executed. Use `args`, `switches` or `flags`. |
| `managed_profiles`, `managed_apps` in a pkgsinfo | Written by `makepkginfo`, dropped by `makecatalogs`. These are **manifest** keys, not pkgsinfo keys — see [Managed Profiles and Apps](Managed-Profiles-And-Apps). |
| `identifier` | Reaches the catalog; the client has no field for it. |
| `uninstaller_path` (scalar) | Historical. Was never carried into catalogs and never read. Use the `uninstaller` list. |

## Munki keys with no Cimian equivalent

Do not port these across; they are not recognised and, because unmatched keys are
ignored, they will fail silently:

`installer_item_location`, `installer_item_hash`, `installer_item_size`,
`uninstaller_item_location`, `uninstaller_item_size`, `receipts`,
`uninstall_method`, `items_to_copy`, `installable_condition`,
`installer_environment`, `notes`, `featured`, `installed_size`, `apple_item`.

Their Cimian counterparts, where one exists, are in
[Coming From Munki](Coming-From-Munki).

---

## Complete worked example

An MSI with a wrapper installer, a version floor, a maintenance window and a
post-install verification step:

```yaml
name: ContosoWidget
display_name: Contoso Widget
version: 4.2.0
description: |
  Contoso Widget, the departmental drawing tool.
  Licensed per device.
category: Design
developer: Contoso
icon_name: contosowidget.png
catalogs:
  - Testing
supported_architectures:
  - x64
installer:
  location: apps/contoso/ContosoWidget-4.2.0-x64.msi
  type: msi
  hash: 6f1c4e2a9b7d5c3f8e0a1b2c3d4e5f60718293a4b5c6d7e8f9a0b1c2d3e4f506
  size: 184320
  switches:
    - qn
    - norestart
  success_codes:
    - 1641
installs:
  - type: msi
    upgrade_code: "{3118AB4C-B433-4FBB-B9FA-8F9CA4B5C7E1}"
    version: 4.2.0
uninstaller:
  - type: msi
    product_code: "{9A1D8FCE-2B47-4C1E-9E60-5D3F2A1B7C88}"
    switches:
      - qn
      - norestart
uninstallable: true
unattended_install: true
unattended_uninstall: true
installer_timeout: 3600
blocking_applications:
  - widget
minimum_os_version: 10.0.19041
restart_action: RecommendRestart
postinstall_script: |
  $config = 'C:\ProgramData\Contoso\Widget\site.json'
  if (-not (Test-Path $config)) {
      Write-Output "CIMIAN-WARNING: site.json missing after install"
  }
```

A script-only item that runs every cycle, with no payload and no installed state:

```yaml
name: EnsureDriveMappings
display_name: Ensure Drive Mappings
version: 2026.05.01
catalogs:
  - Production
installer:
  type: nopkg
OnDemand: true
unattended_install: true
install_script: |
  $ErrorActionPreference = 'Stop'
  New-PSDrive -Name R -PSProvider FileSystem -Root '\\fileserver\share' -Persist -Scope Global -ErrorAction SilentlyContinue
```

## Related pages

- [Installation Checks](Installation-Checks) — the detection chain in full
- [Uninstall Methods](Uninstall-Methods) — every removal path with examples
- [Repository Layout](Repository-Layout) — where these files live
- [Catalogs and Promotion](Catalogs-And-Promotion) — how `catalogs:` becomes a deployment stage
- [Importing EXE Bundle Installers](Importing-EXE-Bundle-Installers) — the hardest packaging case
- [CLI Reference](CLI-Reference) — `makepkginfo` and `cimiimport` flags that map onto these keys
