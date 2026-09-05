# Troubleshooting

Start here. This page is the index of failure modes: symptom, cause, fix, and a
pointer to the page that covers the subject properly. Several problems have
dedicated pages because they are deep enough to deserve one — this page will send
you there rather than paraphrase them.

## First moves

Three commands answer most "why is it doing that" questions, and none of them
change anything. The first two work unelevated.

Print the configuration the client actually resolved, after policy, file and
preflight have all had their say:

```powershell
managedsoftwareupdate --show-config
```

Verify the installation is intact:

```powershell
managedsoftwareupdate --self-check
```

Run the full detection pass without installing anything, at high verbosity, from
an elevated prompt:

```powershell
managedsoftwareupdate --checkonly -vv
```

`--checkonly -vv` prints the manifest resolution chain, the manifest tree, the
catalogs loaded, and a per-item status with its reason and reason code. If a
package is behaving oddly, this output is where the answer is, and it is the
right thing to attach to a bug report.

Narrow it to one item when the run is long:

```powershell
managedsoftwareupdate --checkonly -vv --item MyApp
```

## Logs and verbosity

| Verbosity | Effect |
|---|---|
| none | Warnings and errors |
| `-v` or `-vv` | Log level `INFO`; phase banners, per-item detail |
| `-vvv` or more | Log level `DEBUG`, plus stack traces on exceptions |

`-v` is counted, not parsed, so `-v -v -v` and `-vvv` are the same thing.

| What | Where |
|---|---|
| Session logs | `C:\ProgramData\ManagedInstalls\logs\YYYY-MM-DD\HHMM\` |
| Structured reports | `C:\ProgramData\ManagedInstalls\reports\` |
| Installer logs (`msiexec`, MSIX) | `C:\ProgramData\ManagedInstalls\logs\installs\` |
| Per-package script output | `C:\ProgramData\ManagedInstalls\logs\packages\<package>\` |
| Self-update installer logs | `C:\ProgramData\ManagedInstalls\logs\selfupdate\` |
| Watcher service log | `C:\ProgramData\ManagedInstalls\logs\cimiwatcher.log` |
| Last session's item state | `C:\ProgramData\ManagedInstalls\InstallInfo.yaml` |

A run started by the scheduled task or the watcher leaves exactly the same logs
as one you started by hand. If a scheduled run misbehaves and a manual run does
not, the difference is almost always the active-user filter (see below), not the
logging.

[Logging](Logging) documents the session format and the report schemas.
[Error Reporting](Error-Reporting) documents what each status and reason code
means.

## Reason codes

Every item's status carries a machine-readable reason code. Seeing the code is
usually faster than reading the prose. The ones that most often surprise people:

| Reason code | Meaning |
|---|---|
| `loop_suppressed` | LoopGuard has stopped retrying this item. |
| `blocking_apps` | A process named in `blocking_applications` is running. |
| `pending_reboot` | The machine is waiting on a restart; installs are held. |
| `deferred_user_active` | Someone is logged in and the item is not safe to install silently. |
| `deferred_install_window` | Outside the item's `install_window`. |
| `architecture_mismatch` | The item is x64-only on an ARM64 machine, or the reverse. |
| `os_version_too_old` / `os_version_too_new` | The item's OS bounds exclude this machine. |
| `agent_version_too_old` | The item requires a newer Cimian than is installed. |
| `download_failed` | The payload could not be fetched or did not verify. |
| `hash_mismatch` | An `installs` entry with an `md5checksum` does not match on disk. |
| `no_checks` | The item declares nothing to check against — see below. |
| `check_failed` | The detection logic itself errored. |

The full list is on [Error Reporting](Error-Reporting).

---

## Install loops

**Symptom.** The same package installs successfully every hour, forever. Reports
show dozens of successful installs of one item.

**Cause.** Detection never converges: the item reports "needs install", the
install succeeds, and the next run's detection still says "needs install". The
usual culprits are an `installs` array pointing at a file whose version does not
match the pkgsinfo version, a bundle installer that stamps a different version
than its wrapper advertises, a pinned MSI `ProductCode` that the vendor rotates
on every build, or an `installs` entry pointing at something the installer never
actually creates (a shortcut, a file written only by a postinstall script that did
not run).

**Fix.** Cimian will suppress the loop on its own after 6-24 hours, which stops
the bleeding but does not fix the package. Diagnose with `--loop-status`, fix the
pkgsinfo, then clear the suppression so the corrected item is retried:

```powershell
managedsoftwareupdate --loop-status
```

```powershell
managedsoftwareupdate --clear-loop MyApp
```

[Install Loop Prevention](Install-Loop-Prevention) covers the backoff thresholds,
the state file and the auto-clear behaviour.
[Importing EXE Bundle Installers](Importing-EXE-Bundle-Installers) covers the
specific loop that WiX Burn, InstallShield and NSIS wrappers cause, and how to
write a pkgsinfo that avoids it.

## Detection that never converges but is not yet suppressed

**Symptom.** An item shows `version_outdated` or `hash_mismatch` on every run,
with the same two versions in the message each time.

**Cause.** The version in the catalog and the version the detection method reads
are different strings for the same build. This is normal for installers whose
`FileVersion` is not the marketing version, and for packages whose payload is
rebuilt with a new hash but the same version.

**Fix.** Look at the reason text — it names both values. Then choose a detection
method that can actually match: prefer an MSI `ProductCode` or `upgrade_code`
check over a file-version check, and prefer a version comparison over a hash
comparison for anything rebuilt regularly. [Installation Checks](Installation-Checks)
documents the priority chain and what each method compares.

## An item is never offered at all

**Symptom.** The package is in a catalog and named in the manifest, but
`--checkonly` does not list it.

**Cause and fix,** in the order worth checking:

| Check | How |
|---|---|
| Is the catalog actually in the resolved manifest? | `--checkonly -vv` prints the manifest tree and the catalogs loaded. |
| Is the item in the catalog you think it is? | Fetch `<SoftwareRepoURL>/catalogs/<name>.yaml` and search for it. If it is missing, `makecatalogs` was not run after the pkgsinfo landed. |
| Does a condition exclude it? | Conditional items are evaluated silently when false. See [Conditional Items](Conditional-Items). |
| Architecture? | An x64-only item is skipped on ARM64 before anything else is considered. |
| OS version bounds? | `os_version_too_old` / `os_version_too_new`. |
| Agent version bound? | `agent_version_too_old` — the item requires a newer client. |

## "No checks" — the item that is always installed or never installed

**Symptom.** An item reports `no_checks`.

**Cause.** The pkgsinfo declares no `installs` array, no `installcheck_script`,
and nothing else the detection chain can use, so Cimian falls back to its
recorded install state and has no way to notice drift.

**Fix.** Give the item something to check. An `installs` array is the cheapest
option; an `installcheck_script` is the most flexible. See
[Pkgsinfo Reference](Pkgsinfo-Reference) and
[Installation Checks](Installation-Checks).

---

## Manifest not found

**Symptom.** The log shows a 404 on the expected manifest, and the client either
falls through to `site_default` or ends up with nothing.

**Cause.** The client's identity does not match a manifest file name. The client
tries, in order: the client certificate common name, `ClientIdentifier`, the
machine name, the serial number, then `Orphaned`, then `site_default`.

**Fix.** Read the chain in `-vv` output — every candidate it tried is logged, with
the ones it warns about (a configured identifier that 404s) distinguished from
the ones it does not (opportunistic probes). Then either create the manifest or
set `ClientIdentifier` correctly. See [Manifests](Manifests) and
[Client Configuration](Client-Configuration).

**The variant that matters more.** If the log says resolution *aborted* rather
than falling through, that is deliberate: only a 404 advances the chain. An
authentication failure, a 5xx or a network error stops resolution outright, so a
broken web server cannot silently reassign every machine in the fleet to the
catch-all manifest. Fix the server, not the manifest.

## Catalog not found, or stale

**Symptom.** A 404 on `catalogs/<name>.yaml`, or the catalog is fetched but does
not contain a package you know you imported.

**Cause.** Catalogs are generated, not authored. A pkgsinfo file that has not been
through `makecatalogs` does not exist as far as any client is concerned. If the
repository is mirrored to more than one origin, a partial sync produces the same
symptom.

**Fix.** Regenerate and re-sync:

```powershell
makecatalogs --repo_path "\\fileserver\share\CimianRepo"
```

Sync payloads before catalogs, always — a catalog that advertises a payload the
origin does not have yet turns into a fleet-wide download failure. See
[Catalogs and Promotion](Catalogs-And-Promotion) and
[Repository Layout](Repository-Layout).

## Repository requires authentication

**Symptom.** Every fetch fails with 401 or 403; manifest resolution aborts.

**Cause.** Credentials are missing or are being applied in a different form than
the server expects. The client tries, in priority order: DPAPI-encrypted
credentials in the registry, then a bearer token, then HTTP basic auth.

**Fix.** Confirm with `--show-config` which of the three is configured. Note that
a repository fronted by a CDN or reverse proxy may accept a bare request at one
URL and require a header at another; test with the exact URL from the log, not the
repository root. See [Client Configuration](Client-Configuration).

---

## Downloads fail or restart from zero

**Symptom.** Large packages never finish, or the log shows the same download
starting repeatedly.

**Cause.** The origin does not advertise `Accept-Ranges: bytes`, so a stalled
transfer cannot resume; or a proxy is terminating long-lived connections. Cimian
treats a stall of more than two minutes as a failure and retries with resume —
without range support, "with resume" means "from the beginning".

**Fix.** Enable range requests on the origin. Check the `HEAD` result in the log:
it records the size and whether resume is supported before the transfer starts.

## Hash mismatch on a cached payload

**Symptom.** "Cached file hash mismatch, re-downloading", every run.

**Cause.** The payload on the origin was replaced without the pkgsinfo hash being
updated, or the reverse.

**Fix.** Re-import, or correct the hash in the pkgsinfo and regenerate the
catalogs. Do not just clear the cache — the mismatch will come straight back.

## The cache is enormous

**Symptom.** `C:\ProgramData\ManagedInstalls\Cache` is tens of gigabytes; disks
start reporting low free space; items begin failing with `disk_space`.

**Cause.** Superseded payloads accumulate. Every version of every large package
the machine has ever been offered can still be sitting there.

**Fix.** Inspect, validate and clean:

```powershell
managedsoftwareupdate --cache-status
```

```powershell
managedsoftwareupdate --validate-cache
```

```powershell
managedsoftwareupdate --clean-cache
```

`--validate-cache` removes corrupt files; `--clean-cache` performs a full cleanup.
Both are safe to run at any time — anything removed is re-downloaded on demand.
On the repository side, [RepoClean](RepoClean) prunes the superseded versions that
were causing the churn in the first place.

---

## "Administrative access required"

**Symptom.** The agent exits `1` immediately with that message.

**Cause.** `managedsoftwareupdate` refuses to do any real work unelevated.
Informational flags (`--show-config`, `--cache-status`, `--self-check`,
`--loop-status`) work without elevation; everything else does not.

**Fix.** Run from an elevated prompt, or — better, and the reason the service
exists — write a trigger flag file and let the SYSTEM-context watcher launch the
run, which needs no UAC interaction at all:

```powershell
cimitrigger
```

[Privilege Elevation](Privilege-Elevation) covers UAC behaviour across joined,
Entra-joined and hybrid devices, and the alternatives when direct elevation is
blocked by policy.

## A run does not start when the trigger file is written

**Symptom.** The flag file is there; nothing happens.

**Cause.** The `CimianWatcher` service is not running, cannot read the directory,
or the file is not at the exact expected path.

**Fix.** Confirm the service and the path:

```powershell
Get-Service CimianWatcher
```

The service polls every 10 seconds, so allow at least that long.
[CimiTrigger Troubleshooting](CimiTrigger-Troubleshooting) is the full diagnostic
sequence; [CimianWatcher Service](CimianWatcher-Service) covers the service itself,
including the case where the MSI installed but the service was never registered.

## Only one instance runs

**Symptom.** A manually started run exits `1` straight away while another run is
in progress.

**Cause.** A global mutex (`Global\CimianManagedSoftwareUpdate_v2`) allows exactly
one agent at a time. This is what stops the hourly task stacking on top of a long
install.

**Fix.** Wait for the running session, or check the current session log directory
to see what it is doing.

## Scripts in a package do not run

**Symptom.** A `preinstall_script`, `postinstall_script` or script-type payload
appears to do nothing, or fails with an execution policy error.

**Cause.** Machine execution policy, or a script written on the assumption of an
interactive session.

**Fix.** Cimian invokes PowerShell with an explicit bypass, so machine policy is
not usually the blocker — [PowerShell Execution Policy](PowerShell-Execution-Policy)
documents exactly how scripts are invoked and what can still interfere. The other
half of this problem is context: package scripts run as SYSTEM in session 0.
Anything that needs a window, a logged-in user's profile, or an interactive
desktop will not work there, and will often report success while doing nothing.
Per-package script output is captured under
`C:\ProgramData\ManagedInstalls\logs\packages\<package>\`; read it before assuming
the script never ran.

---

## Reboot pending blocks everything

**Symptom.** Every item reports `pending_reboot` and nothing installs.

**Cause.** The machine has an outstanding restart. Cimian checks four sources:
the Windows Update `RebootRequired` key, Component Based Servicing
`RebootPending`, Session Manager `PendingFileRenameOperations`, and the
ConfigMgr client's in-progress reboot flag. Any one of them holds installs.

**Fix.** Restart the machine. If the flag is stale — a `PendingFileRenameOperations`
entry left by an uninstaller, most commonly — it will persist across the check
until the reboot actually processes it. This is not a Cimian setting and there is
no override flag.

## Nothing installs while someone is logged in

**Symptom.** The hourly run finds work, defers all of it, and reports
`deferred_user_active`. A manual run installs it immediately.

**Cause.** In `--auto` mode with an active user, only items marked unattended
whose `restart_action` would not reboot or log the user out are eligible.
Recommend-restart counts as disruptive here, not just require-restart.

**Fix.** This is working as intended. If an item genuinely is safe to install
under a user, mark it unattended and give it a `restart_action` that does not
interrupt. If it genuinely is not, leave it — it will install on an idle machine
or in a maintenance window. `install_window` and `force_install_after_date` are
the levers for forcing the issue; see [Pkgsinfo Reference](Pkgsinfo-Reference).

## Blocking applications never close

**Symptom.** An item sits at `blocking_apps` indefinitely.

**Cause.** A process named in `blocking_applications` is always running — often
because the name matches a background helper or an updater service rather than
the application the author meant.

**Fix.** Check what is actually matching. Process names are matched against the
running set; a too-general name (a vendor's tray helper, say) will block forever.

---

## Installer exit codes

The agent glosses the common `msiexec` codes in its failure summaries:

| Code | Meaning |
|---|---|
| `0` | Success |
| `1603` | Fatal error during installation, often a leftover or partial prior install |
| `1618` | Another installation is already in progress |
| `1619` | Installer package could not be opened |
| `1620` | Installer package could not be opened (invalid) |
| `1622` | Error opening installation log file |
| `1625` | Installation forbidden by system policy |
| `1638` | Another version of this product is already installed |
| `1639` | Invalid command line argument |
| `3010` | Success, but a restart is required |

`0` and `3010` are both treated as success. A pkgsinfo may declare additional
codes as successful for installers that use their own convention.

`1618` is retried with backoff — it usually means Windows Update or another
installer holds the Windows Installer mutex. Repeated `1618` across many runs
points at a competing management system, not at the package.

`1603` is the least informative code Windows produces. The useful detail is in the
verbose installer log under
`C:\ProgramData\ManagedInstalls\logs\installs\`, which is kept across sessions
precisely so a failed attempt can be compared against its predecessor.

## The agent's own exit codes

| Code | Meaning |
|---|---|
| `0` | Success, or an informational flag completed |
| `1` | Argument parse failure; another instance running; not administrator; partial install failure; preflight or postflight failure; self-update or cache operation failed; unhandled exception |
| `2` | `--self-check` only: installation drift — an expected executable is missing. A marker is written to `cimian_selfcheck.json`. |
| `3` | `--self-check` only: the marker could not be written, or an unexpected exception occurred |

---

## The agent will not update itself

**Symptom.** A newer Cimian is in the catalog; the client keeps reporting the old
version.

**Cause.** The agent cannot overwrite the binary it is running from, so a Cimian
package is downloaded and *queued*, then applied when the watcher service
restarts. If the service never restarts, the update never lands.

**Fix.** Check the queue and force the restart:

```powershell
managedsoftwareupdate --selfupdate-status
```

```powershell
managedsoftwareupdate --restart-service
```

[Self-Update](Self-Update) covers the detection rules, the recovery path, and the
cases where a package that looks like a Cimian update deliberately is not treated
as one.

## The installation is missing pieces

**Symptom.** Some Cimian commands work and others are "not recognized"; the
watchdog task reports drift.

**Cause.** A partial install or a partial uninstall — most often a previous
version's removal pass running after the new version's files were laid down.

**Fix.**

```powershell
managedsoftwareupdate --self-check
```

Exit `2` means drift, and `cimian_selfcheck.json` names what is missing. Reinstall
the MSI. See [Installation](Installation).

## Related pages

- [Install Loop Prevention](Install-Loop-Prevention)
- [Error Reporting](Error-Reporting)
- [Logging](Logging)
- [Privilege Elevation](Privilege-Elevation)
- [CimiTrigger Troubleshooting](CimiTrigger-Troubleshooting)
- [Installation Checks](Installation-Checks)
- [Importing EXE Bundle Installers](Importing-EXE-Bundle-Installers)
- [CLI Reference](CLI-Reference)
