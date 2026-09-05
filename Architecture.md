# Architecture

Cimian has no server component. A web server hands out static YAML and installer
payloads; everything that decides anything runs on the endpoint. This is the same
architecture as [Munki](https://github.com/munki/munki), and for the same reason:
the repository is a set of files, so it can live in git, be reviewed as pull
requests, and be served by anything that can serve files over HTTP.

This page covers the pieces that ship, the order a managed-software run proceeds
in, where state lands on disk, what goes over the network, and how the client,
the watcher service and the status UI relate to one another.

For the source tree rather than the deployed shape, see
[Project Structure](Project-Structure).

## The shape of the system

```mermaid
flowchart LR
    subgraph repo["Repository (static HTTP or UNC)"]
        M["manifests/*.yaml"]
        C["catalogs/*.yaml"]
        P["pkgs/**"]
        I["icons/*"]
    end

    subgraph endpoint["Managed endpoint"]
        W["CimianWatcher service<br/>(SYSTEM, polls flag files)"]
        T["Scheduled tasks<br/>hourly run + 4-hourly watchdog"]
        MSU["managedsoftwareupdate.exe<br/>(the agent)"]
        S["cimistatus.exe /<br/>Managed Software Center"]
        D[("C:\ProgramData\ManagedInstalls")]
    end

    subgraph admin["Admin workstation or CI runner"]
        A["cimiimport, cimipkg,<br/>makepkginfo, makecatalogs,<br/>manifestutil, repoclean"]
    end

    A -->|writes| repo
    repo -->|HTTP GET| MSU
    W -->|launches| MSU
    T -->|launches| MSU
    MSU <-->|TCP 19847| S
    MSU -->|reads and writes| D
```

Nothing initiates a connection to the endpoint. There is no agent-to-server
channel, no check-in, no push. Inventory and reporting are somebody else's job —
Cimian writes structured reports to disk and an inventory agent collects them.
See [ReportMate Status Specification](ReportMate-Status-Specification) for the
contract that integration relies on.

## What ships

The MSI installs eleven executables into `C:\Program Files\Cimian\`, which the
installer adds to the machine `PATH`. All are self-contained, single-file .NET
binaries; there is no runtime prerequisite.

| Executable | Role | Runs where |
|---|---|---|
| `managedsoftwareupdate.exe` | The agent. Resolves manifests and catalogs, decides, downloads, installs, removes, reports. | Endpoint, as SYSTEM |
| `cimiwatcher.exe` | The `CimianWatcher` service. Polls for flag files and launches the agent. | Endpoint, as SYSTEM |
| `cimitrigger.exe` | Writes a flag file (or elevates directly) to start a run. | Endpoint, any user |
| `cimistatus.exe` | The small progress window shown during a run. | Endpoint, user session |
| `Managed Software Center.exe` | The self-service application. | Endpoint, user session |
| `cimiimport.exe` | Imports an installer into the repository: copies the payload, generates a pkgsinfo, regenerates catalogs. | Admin workstation |
| `cimipkg.exe` | Builds a package (MSI, nupkg, pkg) from a project directory. | Admin workstation |
| `makepkginfo.exe` | Generates a pkgsinfo from an installer without importing it. | Admin workstation |
| `makecatalogs.exe` | Regenerates `catalogs/` from `pkgsinfo/`. | Admin workstation |
| `manifestutil.exe` | Reads and edits manifests. | Admin workstation |
| `repoclean.exe` | Prunes superseded versions and finds orphaned payloads. | Admin workstation |

The repository tools are installed on endpoints too — they are in the same MSI —
but nothing on an endpoint invokes them. Full flag and exit-code detail for every
one of them is in the [CLI Reference](CLI-Reference).

Internally the executables share three libraries: `Cimian.Core` (models, paths,
session logging, loop suppression, self-update), `Cimian.Engine` (the predicate
evaluator behind [Conditional Items](Conditional-Items)) and
`Cimian.Infrastructure` (system-fact collection).

## The order a run proceeds in

A run is a single invocation of `managedsoftwareupdate`. It is elevated,
single-instance (a global mutex named `Global\CimianManagedSoftwareUpdate_v2`
makes a second instance exit `1`) and it either completes or is truncated — there
is no resumable state between phases beyond the download cache.

The verbose log prints each phase as a banner, so the phase names below are what
you will actually see in `-vv` output.

1. **Preflight.** `C:\ProgramData\ManagedInstalls\sbin\preflight.ps1`, if it
   exists. Because preflight is allowed to rewrite `Config.yaml` — that is its
   main use, setting `SoftwareRepoURL` or `ClientIdentifier` from something only
   the endpoint knows — the configuration is reloaded after it returns. What
   happens on failure is governed by `PreflightFailureAction`: `abort`, `warn`
   or `continue`.

2. **Manifest retrieval.** The client resolves its primary manifest by walking a
   candidate chain, taking the first that does not return 404:

   | Order | Candidate | Kind |
   |---|---|---|
   | 1 | Client certificate common name | configured |
   | 2 | `ClientIdentifier` from configuration | configured |
   | 3 | The machine name | probe |
   | 4 | The hardware serial number | probe |
   | 5 | `Orphaned` | catch-all |
   | 6 | `site_default` | catch-all |

   Only a 404 advances the chain. An auth failure, a 5xx or a network error
   aborts resolution outright rather than silently degrading to `site_default` —
   which would otherwise turn a broken web server into a fleet-wide manifest
   change. Candidates are resolved lazily, so the WMI query for the serial number
   never runs if an earlier candidate succeeds. Includes and nested manifests are
   then walked; see [Manifests](Manifests).

3. **Catalog loading.** Each catalog named by the resolved manifests is fetched
   and cached. See [Catalogs and Promotion](Catalogs-And-Promotion).

4. **Status checking.** For every item in the merged manifest, the detection
   chain runs and produces a status, a reason and a machine-readable reason code.
   This is the part that decides everything else, and it is documented on its own
   page: [Installation Checks](Installation-Checks). Dependencies are resolved
   here and the action summary is printed.

   With `--checkonly` the run stops at the end of this phase, writes its reports,
   and exits.

5. **Filtering.** Items that passed detection are then dropped or deferred for
   reasons that have nothing to do with whether they are installed:

   | Filter | Effect |
   |---|---|
   | `install_window` | Deferred outside the window, unless `force_install_after_date` has passed, which overrides it. |
   | `blocking_applications` | Deferred while any named process is running. Always applied, in every mode. |
   | Active user in `--auto` | Only items marked unattended whose `restart_action` would not reboot or log the user out survive. Everything else waits for an idle machine or an interactive run. |

6. **Precache.** Optional items marked `precache: true` are downloaded so they are
   already local if a user later requests them from Managed Software Center.

7. **Downloading.** Payloads are fetched to the cache and verified against the
   pkgsinfo hash.

8. **Self-update triage.** Any item detected as a Cimian core package is split out
   of the install list, downloaded, and *scheduled* rather than installed — the
   agent cannot replace the binary it is executing from. It is applied on the next
   service restart. See [Self-Update](Self-Update).

9. **Installing.** Regular items install, in dependency order.

10. **Removing.** Uninstalls run after installs. Satisfied self-service removal
    requests are then consumed so they do not re-queue every run. See
    [Uninstall Methods](Uninstall-Methods).

11. **Reports.** `InstallInfo.yaml` and the JSON reports under `reports\` are
    written.

12. **Postflight.** `sbin\postflight.ps1` runs *after* the reports are on disk and
    *before* the session log is closed. Both halves of that sentence are
    deliberate: postflight's purpose is to hand this session's state to a
    reporting client, so it cannot run before the reports exist, and anything it
    logs after the session closes is invisible.

13. **Session complete.** The summary is printed and the session log is finalized.

## Where state lives

Every path is derived from `%ProgramData%` and `%ProgramFiles%` at runtime rather
than hard-coded, so a relocated `ProgramData` is followed correctly.

| Path | Contents |
|---|---|
| `C:\Program Files\Cimian\` | The executables and the MSI's support scripts. |
| `C:\ProgramData\ManagedInstalls\` | Everything else. The system data root. |
| `…\Config.yaml` | Client configuration. See [Client Configuration](Client-Configuration). |
| `…\InstallInfo.yaml` | Last session's item state, read by Managed Software Center. |
| `…\SelfServeManifest.yaml` | What the user asked for or asked to remove. |
| `…\Cache\` | Downloaded payloads, with resume state. |
| `…\catalogs\` | Cached catalogs. |
| `…\manifests\` | Cached manifests. |
| `…\icons\` | Cached icons for the self-service UI. |
| `…\conditions\` | Operator-supplied scripts that contribute facts to predicates. |
| `…\facts\` | Persisted hardware facts, notably the GPU adapter cache. |
| `…\sbin\` | `preflight.ps1` and `postflight.ps1`. |
| `…\Receipts\` | Install receipts. |
| `…\SelfUpdateBackup\` | The previous agent, kept so a bad self-update can be rolled back. |
| `…\reports\` | `sessions.json`, `events.json`, `items.json`, `packages.json`. |
| `…\logs\YYYY-MM-DD\HHMM\` | One directory per session. |
| `…\logs\installs\` | Verbose `msiexec` and MSIX logs, kept across sessions. |
| `…\logs\selfupdate\` | Verbose logs from agent self-updates. |
| `…\logs\packages\` | Per-package script output, one directory per package. |
| `…\logs\cimiwatcher.log` | The watcher service's rolling log. |
| `…\.cimian.bootstrap` | GUI trigger flag file. |
| `…\.cimian.headless` | Headless trigger flag file. |
| `…\.cimian.selfupdate` | A self-update is queued for the next restart. |
| `…\cimian_selfcheck.json` | Written by `--self-check` when installation drift is found. |

Two registry locations hold state rather than configuration:

| Key | Contents |
|---|---|
| `HKLM\SOFTWARE\ManagedInstalls` | Recorded installed versions, the last resort in the detection chain. |
| `HKLM\SOFTWARE\Cimian` | Agent state, including `InstalledPackages\` per-package records. |

Configuration read from `HKLM\SOFTWARE\Policies\Cimian` is a separate matter and
is covered in [Client Configuration](Client-Configuration).

Log format, session structure and the JSON report schemas are on
[Logging](Logging) and [Error Reporting](Error-Reporting).

## What goes over the network

Only the agent makes network requests, only over HTTP(S) (or a UNC path), and
only GETs. Four URL shapes are constructed, all relative to `SoftwareRepoURL`:

| Request | URL |
|---|---|
| Manifest | `<SoftwareRepoURL>/manifests/<name>.yaml` |
| Catalog | `<SoftwareRepoURL>/catalogs/<name>.yaml` |
| Payload | `<SoftwareRepoURL>/pkgs/<installer_location>` |
| Icon | `<SoftwareRepoURL>/icons/<icon_name>` |

Authentication, if the repository requires it, is applied in a fixed priority:
credentials stored DPAPI-encrypted in the registry, then a bearer token, then
HTTP basic auth. Requests carry no client identity beyond that — the manifest
name in the URL is the entire "who am I" protocol. A client certificate, if one
is present, is used for its common name during manifest resolution.

Downloads use a `HEAD` first to size the payload and detect `Accept-Ranges`. If
the server supports ranges, an interrupted download resumes rather than
restarting; stalls longer than two minutes abort the attempt and retry with
resume. Payloads are SHA-256 verified before being moved into place, and a
successful verification is recorded so the next run does not re-hash a
multi-gigabyte file it already checked.

## The service and task model

Three things can start a run, and they exist for different reasons.

| Trigger | Mechanism | Cadence |
|---|---|---|
| `Cimian Managed Software Update Hourly` | Scheduled task, SYSTEM, highest privileges, hidden | Hourly, first run 5 minutes after install |
| `Cimian Watchdog` | Scheduled task, SYSTEM, running `managedsoftwareupdate --self-check` | Every 4 hours, first run 10 minutes after install |
| `CimianWatcher` service | Polls for `.cimian.bootstrap` / `.cimian.headless` every 10 seconds | On demand |

The hourly task is the steady state. The watchdog does not install anything; it
verifies that the expected executables are still present and writes
`cimian_selfcheck.json` if they are not, so an inventory system can surface a
half-broken install that would otherwise sit silent.

The watcher service exists so that *anything that can write a file* can start a
run — an MDM script, a GPO startup script, a logon task, a user clicking a button
in a UI — with no MDM-specific code inside Cimian. Its whole interface is the
existence of a file. The flag file may carry an `Args:` line to override the
launched command line, which is how Managed Software Center drives a run while
keeping its own UI. Details and diagnosis on
[CimianWatcher Service](CimianWatcher-Service),
[Bootstrap Mode](Bootstrap-Mode) and
[CimiTrigger Troubleshooting](CimiTrigger-Troubleshooting).

## Client, watcher and status UI

These three are deliberately decoupled, because they run in different security
contexts and one of them may not exist at all.

- **The agent** must be elevated. It refuses to do real work otherwise, exiting
  `1` with "Administrative access required." Informational flags
  (`--show-config`, `--cache-status`, `--self-check`, `--loop-status`) work
  unelevated.
- **The watcher** runs as SYSTEM and is always resident, so it can launch an
  elevated agent without any UAC interaction. This is why a user-initiated run
  should go through a flag file rather than trying to elevate directly: the
  service is already at the privilege level required. See
  [Privilege Elevation](Privilege-Elevation).
- **The status UI** runs in the user's session, unelevated. It cannot be a child
  of the SYSTEM process in any useful sense, so the agent talks to it over a
  loopback TCP listener on port `19847` by default, pushing status text, per-item
  stages and percentages. `--status-port` moves it; Managed Software Center passes
  its own port so the two listeners never collide.

The consequence worth internalising is that the status window is a *view*, not a
participant. If it is closed, not running, or blocked, the run proceeds exactly
as it would otherwise; the agent's reports on disk are the authoritative record
of what happened, not anything the window displayed. See
[CimianStatus UI](CimianStatus-UI) and
[Item Source Traceability](Item-Source-Traceability).

## Related pages

- [Coming From Munki](Coming-From-Munki) — the concept-by-concept mapping
- [Installation Checks](Installation-Checks) — the detection chain in full
- [Repository Layout](Repository-Layout) — the server side of the picture
- [Troubleshooting](Troubleshooting) — when the above does not happen
