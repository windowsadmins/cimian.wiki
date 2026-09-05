# Coming From Munki

If you already know [Munki](https://github.com/munki/munki), you already know
Cimian. That is the design. The repository layout is the same tree, the pkginfo
vocabulary is the same vocabulary, and `managedsoftwareupdate` runs the same
detect, download, install loop.

This page is the orientation: where every Munki concept lives on the Windows
side, which tool replaces which, where the two genuinely diverge, and — at the
end — an honest ledger of what each system has that the other does not.

## The thirty-second model

- **The repository is the same tree.** `pkgsinfo/`, `catalogs/`, `manifests/`,
  `pkgs/`, `icons/`. Put it on any HTTPS server and point clients at it.
- **Pkginfo is YAML rather than plist**, with the field names you already use:
  `name`, `version`, `catalogs`, `requires`, `update_for`,
  `blocking_applications`, `installs`, `preinstall_script`,
  `postinstall_script`, `installcheck_script`, `OnDemand`,
  `force_install_after_date`, `unattended_install`.
- **The client runs the same loop.** Fetch catalogs, walk the manifest, resolve
  conditional items, check for installed state, download, install, report.

## Rosetta stone

### Commands

| Munki | Cimian |
|---|---|
| `munkiimport` | `cimiimport` |
| `managedsoftwareupdate` | `managedsoftwareupdate` |
| `makecatalogs` | `makecatalogs` |
| `makepkginfo` | `makepkginfo` |
| `manifestutil` | `manifestutil` |
| `repoclean` | `repoclean` |
| `munkipkg` / `pkgbuild` | `cimipkg` |
| Managed Software Center | Managed Software Center (`Managed Software Center.exe`) |
| — | `cimistatus`, `cimitrigger`, `cimiwatcher` |

### Paths

| Munki | Cimian |
|---|---|
| `/Library/Managed Installs/` | `C:\ProgramData\ManagedInstalls\` |
| `/Library/Preferences/ManagedInstalls.plist` | `C:\ProgramData\ManagedInstalls\Config.yaml`, plus registry and MDM-delivered policy |
| `/Library/Managed Installs/catalogs/` | `C:\ProgramData\ManagedInstalls\catalogs\` |
| `/Library/Managed Installs/manifests/` | `C:\ProgramData\ManagedInstalls\manifests\` |
| `/Library/Managed Installs/Cache/` | `C:\ProgramData\ManagedInstalls\Cache\` |
| `/Library/Managed Installs/Logs/*.log` | `C:\ProgramData\ManagedInstalls\Logs\<timestamp>\` |
| `/Library/Managed Installs/ManagedInstallReport.plist` | `C:\ProgramData\ManagedInstalls\InstallInfo.yaml` and `reports\` |
| `/Users/Shared/.com.googlecode.munki.checkandinstallatstartup` | `C:\ProgramData\ManagedInstalls\.cimian.bootstrap` |
| SelfServeManifest | `C:\ProgramData\ManagedInstalls\SelfServeManifest.yaml` |

### Concepts

| Munki | Cimian |
|---|---|
| `.pkg`, `.dmg`, `.app` | `.msi`, `.exe`, `.nupkg`, `.ps1`, `.msix` / `.appx` |
| `preinstall_script` in bash | `preinstall_script` in PowerShell |
| launchd agent and daemon | `CimianWatcher` service plus two scheduled tasks |
| Receipts array in pkginfo | `installs` array, plus MSI ProductCode and UpgradeCode identity |
| NSPredicate conditions | NSPredicate-shaped conditions, same syntax |
| `ClientIdentifier` | `ClientIdentifier`, optionally the client certificate CN |
| `SoftwareRepoURL` | `software_repo_url` |

## Pkginfo keys that transfer unchanged

These behave as they do in Munki:

`name`, `display_name`, `version`, `description`, `category`, `developer`,
`icon_name`, `catalogs`, `requires`, `update_for`, `supported_architectures`,
`minimum_os_version`, `maximum_os_version`, `blocking_applications`,
`unattended_install`, `unattended_uninstall`, `force_install_after_date`,
`restart_action`, `installs`, `installcheck_script`, `version_script`,
`preinstall_script`, `postinstall_script`, `preuninstall_script`,
`postuninstall_script`, `precache`, `OnDemand`.

**`installcheck_script` exit codes match Munki**, which is the question everyone
asks first: exit `0` means "this needs installing", non-zero means "already
installed, or not applicable". A Munki `installcheck_script` translated from bash
to PowerShell keeps working.

`version_script` also matches Munki 7: stdout is the installed version, and an
empty result or non-zero exit means not installed.

## Pkginfo keys that do not exist in Cimian

These are silently ignored — unmatched keys do not error — so porting a Munki
pkginfo wholesale will appear to work while quietly dropping behaviour:

| Munki key | Cimian equivalent |
|---|---|
| `installer_item_location` | `installer.location` |
| `installer_item_hash` | `installer.hash` |
| `installer_item_size` | `installer.size`, in **kilobytes** |
| `uninstaller_item_location` | `uninstaller[0].command` |
| `receipts` | `installs` entries of `type: msi` |
| `uninstall_method` | `uninstaller[0].type` |
| `items_to_copy` | No equivalent. Use a `nopkg` item with an `install_script`. |
| `installable_condition` | No equivalent on a pkginfo. Use `conditional_items` on the manifest. |
| `installer_environment` | No equivalent. |
| `notes` | No equivalent. |
| `featured` | `featured_items` on the manifest. |
| `installed_size` | No equivalent. |
| `apple_item` | Not applicable. |

Full detail in [Pkgsinfo Reference](Pkgsinfo-Reference).

## Cimian-only pkginfo keys

| Key | What it does |
|---|---|
| `minimum_cimian_version` | Skip the item on agents older than this, so a pkgsinfo using a new key can be published safely to a mixed fleet. |
| `check` | Registry, file or script detection, for packages an `installs` entry cannot describe. |
| `install_window` | Restrict installs to a time window and set of weekdays. |
| `installer_timeout` | Per-item override of the fleet installer timeout. |
| `recurring` | Exempt an idempotent maintenance item from loop suppression while keeping normal tracking. |
| `uninstallable` | Opt a package out of removal entirely. |
| `installer.switches` / `flags` / `subcommand` / `success_codes` / `temp_dir` | Windows installer argument handling. |
| `installs[].upgrade_code`, `identity_name`, `key_path`, `display_name` | Windows-native identity and verification. |
| `loop_fingerprint` | Generated, not authored. Changing a pkgsinfo clears its loop suppression. |
| `unused_software_removal_info.minimum_history_days` | Refuse to strip software from a device with too little usage history. |

## Manifests

`catalogs`, `managed_installs`, `managed_updates`, `managed_uninstalls`,
`optional_installs`, `default_installs`, `featured_items`,
`included_manifests` and `conditional_items` all work as you expect. A Munki
manifest, translated to YAML, parses and behaves correctly.

Differences worth knowing:

- Cimian adds `managed_profiles` and `managed_apps`, which name things enforced
  by MDM rather than by Cimian.
- A `conditional_items` entry has exactly five keys and **cannot nest**: no
  `conditional_items`, `included_manifests` or `catalogs` inside a conditional.
- The manifest fallback chain is certificate CN, `ClientIdentifier`, machine
  name, serial number, `Orphaned`, `site_default`. Only a 404 advances the
  chain — any other error aborts rather than falling through to the catch-all.

See [Manifests](Manifests).

## Where the two genuinely diverge

Everything above is familiar. This is the part where Mac instincts mislead.

### Configuration is YAML, registry and MDM policy

`Config.yaml` replaces `ManagedInstalls.plist`, but it is not the only input.
Values can also arrive from the registry and from MDM-delivered policy, which is
the normal way to configure a fleet from Intune without shipping a file. See
[Client Configuration](Client-Configuration).

### Logs are structured, per session, in a directory

Munki writes flat text to `/Library/Managed Installs/Logs/`. Cimian writes a
fresh directory per run under `C:\ProgramData\ManagedInstalls\Logs\`, containing
structured JSON alongside a human-readable log. Excellent for log shipping and
inventory; different for `tail -f` muscle memory. See [Logging](Logging).

### Detection has more layers, because Windows does

Munki's model is receipts plus `installs` plus `installcheck_script`. Cimian adds
`version_script`, a `check` block, MSI ProductCode and UpgradeCode identity, and
an Add/Remove Programs `DisplayName` fallback for wrapper installers — because
Windows installers lie about what they installed far more often than macOS
packages do. See [Installation Checks](Installation-Checks).

### Scripts are PowerShell

Exit-code contracts are unchanged; syntax is not. Cimian invokes PowerShell so
that corporate execution policy does not block pkginfo scripts. See
[PowerShell Execution Policy](PowerShell-Execution-Policy).

### A service, not launchd

`CimianWatcher` runs as SYSTEM and polls for trigger files; two scheduled tasks
provide the hourly cycle and a health check. Think of it as launchd's periodic
run and Munki's bootstrap flag merged into one always-resident process. See
[CimianWatcher Service](CimianWatcher-Service).

### The MDM file trigger

Write a file, get a deployment run within ten seconds. Any MDM, script or
orchestration tool that can create a file can start a Cimian cycle, and there is
no MDM-specific code in Cimian at all. Munki has no cousin for this. See
[Bootstrap Mode](Bootstrap-Mode).

### Install loops are a first-class problem

A Windows installer that reports success without changing detectable state will
reinstall forever. Cimian has a dedicated suppression system with backoff and a
fingerprint that releases suppression when you fix the pkgsinfo. Munki admins
generally have not had to think about this. See
[Install Loop Prevention](Install-Loop-Prevention).

### Intune packaging

`cimipkg` can emit an `.intunewin` alongside the MSI, removing a separate
packaging step from a pipeline that ships through Intune Win32 apps.

### winget is not integrated

Cimian does not talk to winget. To use a winget package, wrap the `winget
install` call in a script-type item. This is deliberate: winget's detection model
does not compose with Cimian's authoritative detection chain.

## Gap ledger

### Munki features Cimian has

Blocking applications with an "install anyway" prompt, preflight and postflight
scripts with abort/warn/continue semantics, `restart_action` enforcement,
`OnDemand`, `unattended_install`, `force_install_after_date` with deadline
ordering and escalating notification, pre-action alerts, screenshots in the
self-service UI, `installcheck_script`, `version_script`, `default_installs`
with install-once semantics, `featured_items`, `precache`, admin-provided
custom conditions (scripts in the client's `conditions` directory whose stdout
is parsed as `key=value` and merged into the fact set), AutoRemove, and SSL
client certificates with custom CA validation.

### Munki features Cimian does not have

| Gap | Status |
|---|---|
| Deep-link URL scheme (`munki://` equivalent) | Not implemented. |
| Localisation | The framework is in place but all strings are English. |
| `items_to_copy` | No equivalent. Use a script-type item. |
| `installable_condition` on a pkginfo | No equivalent. Use manifest `conditional_items`. |
| Licence seat tracking | Not implemented; would need a server-side component. |

### Cimian features Munki does not have

| Feature | See |
|---|---|
| A persistent watcher service | [CimianWatcher Service](CimianWatcher-Service) |
| MDM file trigger for near-real-time runs | [Bootstrap Mode](Bootstrap-Mode) |
| Bootstrap mode with relaxed thresholds | [Bootstrap Mode](Bootstrap-Mode) |
| Multi-format installers: MSI, EXE, PowerShell, NuPkg, MSIX | [Pkgsinfo Reference](Pkgsinfo-Reference) |
| Install-loop suppression with fingerprint release | [Install Loop Prevention](Install-Loop-Prevention) |
| Item source traceability — which manifest or condition produced each item | [Item Source Traceability](Item-Source-Traceability) |
| `managed_profiles` and `managed_apps` reporting on MDM-enforced state | [Managed Profiles and Apps](Managed-Profiles-And-Apps) |
| Chocolatey shim prevention | [Chocolatey Shim Prevention](Chocolatey-Shim-Prevention) |
| Install window scheduling | [Pkgsinfo Reference](Pkgsinfo-Reference) |
| Agent self-update with deferral and rollback | [Self-Update](Self-Update) |
| Per-item installer timeout override | [Pkgsinfo Reference](Pkgsinfo-Reference) |

## Your first import, end to end

Assume a repository at `\\fileserver\share\CimianRepo` and an MSI in hand.

Import the installer. This extracts the ProductCode, UpgradeCode, display name
and version, writes a pkgsinfo, copies the payload into `pkgs/`, and regenerates
the catalogs:

```powershell
cimiimport "C:\Downloads\MyApp-1.2.3.msi" --arch x64
```

Preview what detection array the installer would produce, without importing, if
you would rather look before you leap:

```powershell
cimiimport "C:\Downloads\MyApp-1.2.3.msi" --emit-installs
```

Edit the generated pkgsinfo. Set `catalogs`, add a `display_name` and
`developer`, set `unattended_install: true`, add `blocking_applications`. The
keys are the Munki keys.

Regenerate the catalogs after your edit:

```powershell
makecatalogs --repo_path "\\fileserver\share\CimianRepo"
```

Add it to a manifest:

```powershell
manifestutil --add-pkg MyApp --manifest site_default --section managed_installs
```

Test on a client. As in Munki, check-only is your safety net — it does a full
detection pass and prints what would happen:

```powershell
managedsoftwareupdate --checkonly -vv
```

Then run it for real, from an elevated prompt:

```powershell
managedsoftwareupdate --auto -vv
```

If a step surprises you, the surprise is almost certainly one of the Windows
divergences above rather than a Cimian oddity.

## Where to go next

- [Installation Checks](Installation-Checks) — the detection chain in full
- [Conditional Items](Conditional-Items) — predicate syntax and system facts
- [Pkgsinfo Reference](Pkgsinfo-Reference) — every key
- [Manifests](Manifests) — structure and resolution
- [Logging](Logging) — the session log format
- [Uninstall Methods](Uninstall-Methods) — the removal matrix
