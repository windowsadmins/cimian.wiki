# FAQ

Questions a Windows administrator who already knows Munki tends to ask, in
roughly the order they tend to ask them. The concept-by-concept mapping lives on
[Coming From Munki](Coming-From-Munki); this page answers the questions that map
does not.

## Do I need a server?

No. The repository is static files — YAML and installer payloads — served over
HTTP(S), or reachable as a UNC path. Anything that can serve files will do: IIS,
nginx, a storage bucket behind a CDN, a file share. There is no database, no
console, no agent-to-server channel, and nothing on the endpoint ever accepts an
inbound connection.

The consequence is the same as with Munki: put the repository in git, review
changes as pull requests, and your deployment history is your commit history.
See [Repository Layout](Repository-Layout) and [Architecture](Architecture).

## Can I point Cimian at my existing Munki repository?

Not directly. The tree shape is identical (`pkgsinfo/`, `catalogs/`,
`manifests/`, `pkgs/`, `icons/`) and the vocabulary is the same, but pkginfo is
YAML rather than plist and the payloads are Windows installers. In practice you
run a second repository for Windows with the same structure and the same review
process — and if you are already managing both platforms, the same git host.

A Munki manifest translated to YAML parses and behaves correctly. A Munki
pkginfo translated to YAML mostly does, with the exception of the keys listed as
having no equivalent in [Coming From Munki](Coming-From-Munki) — those are
*silently ignored*, so a wholesale port appears to work while dropping behaviour.

## How does a client know which manifest is its own?

It tries a chain of candidates and takes the first that does not 404: the client
certificate common name, then `ClientIdentifier` from configuration, then the
machine name, then the hardware serial number, then `Orphaned`, then
`site_default`.

Only a 404 advances the chain. An authentication failure, a 5xx or a network
error aborts resolution outright rather than degrading to the catch-all — which
would otherwise let a broken web server silently reassign the whole fleet.
See [Manifests](Manifests).

## What replaces launchd?

A Windows service and two scheduled tasks, all running as SYSTEM:

| Component | Role |
|---|---|
| `Cimian Managed Software Update Hourly` | The steady-state run, hourly. |
| `Cimian Watchdog` | Every four hours, verifies the install is intact. Installs nothing. |
| `CimianWatcher` service | Polls every 10 seconds for a trigger flag file. |

See [Architecture](Architecture) and
[CimianWatcher Service](CimianWatcher-Service).

## How do I make a machine run right now, from my MDM?

Write a file. `C:\ProgramData\ManagedInstalls\.cimian.bootstrap` gets a run with
a visible status window; `.cimian.headless` gets a silent one. The watcher picks
it up within ten seconds.

That is the entire interface, and it is deliberately that small: any MDM, GPO
startup script, logon task or orchestration tool that can create a file can start
a deployment run, with no MDM-specific code inside Cimian. `cimitrigger` is a
convenience wrapper around the same thing. See [Bootstrap Mode](Bootstrap-Mode)
and [CimiTrigger Troubleshooting](CimiTrigger-Troubleshooting).

## Do `installcheck_script` exit codes mean the same thing as in Munki?

Yes, and this is the question everyone asks first. Exit `0` means "this needs
installing"; non-zero means "already installed, or not applicable". A Munki
`installcheck_script` translated from bash to PowerShell keeps working.

`version_script` also matches Munki 7: stdout is the installed version, an empty
result or a non-zero exit means not installed. See
[Installation Checks](Installation-Checks).

## Why does my package reinstall every hour?

Because detection never converges: the item reports "needs install", the install
succeeds, and the next run's detection still says "needs install". This is far
more common on Windows than on macOS, because Windows installers routinely report
a version different from the one their wrapper advertises, rotate their MSI
`ProductCode` on every build, or write files a `postinstall_script` was supposed
to create.

Cimian will suppress the loop after 6-24 hours so it stops burning bandwidth, but
suppression is a symptom-stopper, not a fix. Diagnose with
`managedsoftwareupdate --loop-status`, correct the pkgsinfo, then
`--clear-loop <name>`.

This is the single biggest behavioural difference from Munki in day-to-day work.
Read [Install Loop Prevention](Install-Loop-Prevention) before you deploy your
first EXE wrapper, and [Importing EXE Bundle Installers](Importing-EXE-Bundle-Installers)
before your first WiX Burn, InstallShield or NSIS installer.

## What installer types are supported?

MSI, EXE, MSIX/APPX, NuPkg and PowerShell script payloads. MSI is the type to
prefer whenever the vendor offers one: an MSI `ProductCode` is authoritative,
rotates cleanly across versions, and is registered with Windows Installer, where
a file-version check is at the mercy of however the vendor's build pipeline
stamps its binaries. See [Pkgsinfo Reference](Pkgsinfo-Reference).

## Does Cimian use winget?

No, and not by accident. To deploy something that only exists in winget, wrap the
`winget install` call in a script-type item. winget's own detection and update
model does not compose with Cimian's authoritative detection chain — if both
decide what "installed" means, neither is right.

## Where are the logs, and how do I turn up the volume?

Each run gets its own directory under
`C:\ProgramData\ManagedInstalls\logs\YYYY-MM-DD\HHMM\`, with structured JSON
reports alongside a readable log. Verbose installer logs live in
`logs\installs\` and are kept across sessions.

`-v` or `-vv` raises the log level to `INFO`; `-vvv` gives `DEBUG` plus stack
traces. `-v` is counted, so `-vvv` and `-v -v -v` are equivalent.

If you have `tail -f` muscle memory from Munki's flat log files, this is the
adjustment that takes longest. See [Logging](Logging) and
[Troubleshooting](Troubleshooting).

## Can I run the client as a normal user?

Only the read-only parts. `--show-config`, `--cache-status`, `--self-check` and
`--loop-status` work unelevated. Any real run refuses without administrator
rights and exits `1` with "Administrative access required."

The right way for a user-initiated run is not to elevate at all — write a trigger
flag file and let the SYSTEM-context watcher service launch the run, which needs
no UAC interaction. See [Privilege Elevation](Privilege-Elevation).

## Is there a self-service application?

Yes, Managed Software Center, same name and same idea as Munki's. Users pick from
`optional_installs` and request removals; their choices are recorded in
`SelfServeManifest.yaml` and consumed by the next run. `featured_items`,
`default_installs` with install-once semantics, icons and screenshots all work.

`cimistatus.exe` is a different thing — the small progress window shown during a
run. See [CimianStatus UI](CimianStatus-UI).

## How does the agent update itself?

It cannot overwrite the binary it is executing from, so a Cimian package found in
a catalog is downloaded and *queued*, then applied when the `CimianWatcher`
service next restarts. If the service never restarts, the update never lands —
which is the usual reason a client sits on an old version while the catalog
advertises a new one.

Check with `--selfupdate-status` and force it with `--restart-service`. Detection
is deliberately narrow: only the core package triggers this path, and helper
packages whose names merely start with `cimian` install normally. See
[Self-Update](Self-Update).

## Are the GitHub release artifacts signed?

No. The release workflow builds with `-NoSign` and the generated release notes
say so, with a `signtool` recipe attached. The signing identity is
organization-specific and is never committed, so a public CI runner has nothing
to sign with.

Sign the binaries and the MSIs with your own certificate before distributing them
in a fleet — extract the payload, sign the `.exe` and `.dll` files, repackage,
then sign the MSI. If you enforce WDAC, AppLocker or constrained language mode,
plan for that step. See [Development](Development).

## What versioning scheme is that?

`YYYY.MM.DD.HHMM` — a build timestamp, not a semantic version. Every ordinary
build stamps the current time; release builds pin the value from the git tag, and
the release workflow fails outright if the tag and the produced artifact's
datestamp disagree. Tags carry no `v` prefix.

## Nothing installs while someone is logged in. Is that a bug?

No. In `--auto` mode with an active user, only items marked unattended whose
`restart_action` would not reboot or log the user out are eligible; everything
else is deferred with reason code `deferred_user_active`. A recommended restart
counts as disruptive here, not just a required one.

The same run started by hand installs everything, which is what makes this look
like a bug. `install_window` and `force_install_after_date` are the levers if you
need to force the issue. See [Troubleshooting](Troubleshooting).

## Why is every item stuck on "pending reboot"?

Because Windows has an outstanding restart and Cimian holds installs until it is
done. It checks four sources: the Windows Update `RebootRequired` key, Component
Based Servicing `RebootPending`, Session Manager `PendingFileRenameOperations`,
and the ConfigMgr client's in-progress flag. Any one of them is enough.

There is no override. If the flag is stale — usually a
`PendingFileRenameOperations` entry left behind by an uninstaller — it persists
until a reboot actually processes it.

## Does Cimian do inventory?

Not itself. It writes structured JSON reports to
`C:\ProgramData\ManagedInstalls\reports\` after every run and expects an
inventory agent to collect them. The `postflight.ps1` hook runs after those
reports are on disk specifically so it can hand this session's state to whatever
you use. See [Error Reporting](Error-Reporting) and
[ReportMate Status Specification](ReportMate-Status-Specification).

## Does it work on ARM64?

Yes. Both architectures are first-class: the MSI ships per-architecture, binaries
are built for `win-x64` and `win-arm64`, and `supported_architectures` on a
pkgsinfo works as it does in Munki. An x64-only item on an ARM64 machine is
skipped with reason code `architecture_mismatch` — logged as detected, then
skipped, which is correct behaviour rather than a failure.

## Where do I start if something is wrong?

```powershell
managedsoftwareupdate --checkonly -vv
```

It changes nothing and prints the manifest resolution chain, the manifest tree,
the catalogs loaded, and a per-item status with a reason and a machine-readable
reason code. That output answers most questions and is the right thing to attach
to a bug report. Then [Troubleshooting](Troubleshooting).
