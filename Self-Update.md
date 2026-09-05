# Self-Update

Cimian can update itself from your own repository, the same way it updates any
other package. This page covers the whole mechanism: how a Cimian package is
recognised, how the update is deferred and applied, the operator commands, and
what to do when it goes wrong.

Munki has no direct equivalent — Mac admins usually ship `munkitools` as an
ordinary managed install and accept that the agent replaces itself mid-run.
Cimian instead detects that the item being installed *is Cimian*, defers it, and
applies it from the service at a moment when nothing is holding the binaries
open.

## Why it is deferred

A running `managedsoftwareupdate.exe` cannot replace `managedsoftwareupdate.exe`.
Rather than fight file locking, Cimian splits the operation:

1. **Detection.** During a normal run, the agent notices a Cimian package in the
   catalog that is newer than what is installed.
2. **Scheduling.** Instead of installing it, the agent downloads the payload and
   writes a flag file recording what to install.
3. **Execution.** The `CimianWatcher` service checks for that flag when it
   starts. If one is present, it performs the install — at which point the agent
   process is not running.
4. **Cleanup or rollback.** On success the flag and backup are removed; on
   failure the previous installation is restored.

The flag file lives at `C:\ProgramData\ManagedInstalls\.cimian.selfupdate` and
holds the item name, version, installer type, the path to the downloaded payload,
and the time it was scheduled. It survives reboots, so a machine that is shut
down between scheduling and execution still gets the update.

## What counts as a Cimian package

Detection is deliberately narrow. Only the *core platform* package triggers
self-update handling; anything else named `Cimian`-something is installed
normally.

Recognised as a self-update:

| Form | Examples |
|---|---|
| Exact package name | `cimian`, `cimiantools` |
| Name with a format suffix | `cimian-msi`, `cimian-nupkg`, `cimiantools-msi`, `cimiantools-nupkg`, `cimian.msi`, `cimian.nupkg` |
| Installer location pattern | `/cimian-*.msi`, `/cimian-*.nupkg`, `/cimiantools-*.msi`, `/cimiantools-*.nupkg`, `/cimian.msi`, `/cimian.nupkg` |

Name matching is case-insensitive.

Explicitly **not** treated as a self-update, even though the names start with
`cimian`: package names beginning `cimianpreflight`, `cimianauth`,
`cimianbrowser`, `cimianhelper`, `cimianconfig`, `cimianreport` or `cimianlog`.
These are helper packages and go through the ordinary install path.

The location patterns match the artifact names releases produce
(`Cimian-<version>-x64.msi`), so a package pointed at a release artifact is
detected without any extra naming discipline.

Architecture still applies. A package restricted to x64 is skipped on an ARM64
machine before self-update handling is ever considered — the log will show the
package detected and then skipped for architecture mismatch, which is correct
behaviour rather than a failure.

## Installer types

Self-update dispatches on the package's installer type:

| Type | How it is applied |
|---|---|
| `msi` | `msiexec.exe` with `/quiet /norestart`, verbose logging into the Cimian log directory, and upgrade flags that reinstall over the existing product. |
| `pkg` | The sbin installer. |
| `nupkg` | The sbin installer, same code path as `pkg`. |
| anything else | Rejected with "Unsupported installer type for self-update". |

## Publishing a Cimian update to your fleet

Cimian is packaged for your repository like anything else. A minimal pkgsinfo:

```yaml
name: Cimian
display_name: Cimian
version: 2026.05.01.0930
catalogs:
  - Testing
supported_architectures:
  - x64
installer:
  location: cimian/Cimian-2026.05.01.0930-x64.msi
  type: msi
unattended_install: true
installs:
  - type: file
    path: C:\Program Files\Cimian\managedsoftwareupdate.exe
    version: 2026.05.01.0930
```

Publish x64 and ARM64 as separate items with the correct
`supported_architectures`, exactly as you would for any other
architecture-specific package. Version strings are build datestamps
(`yyyy.MM.dd.HHmm`) and compare correctly as-is.

Then promote through catalogs like anything else. Self-update is the one package
where a staged rollout genuinely matters: a broken agent cannot fix itself.
Prove it on a pilot ring before it reaches `Production`. See
[Catalogs and Promotion](Catalogs-And-Promotion).

## Operator commands

All self-update management lives in `managedsoftwareupdate`.

Show detailed status:

```powershell
managedsoftwareupdate --selfupdate-status
```

When an update is pending this prints the item, version, installer type and the
time it was scheduled, along with the command to apply it. When nothing is
pending it prints that Cimian is up to date.

A terser check, intended for scripts:

```powershell
managedsoftwareupdate --check-selfupdate
```

Cancel a pending update:

```powershell
managedsoftwareupdate --clear-selfupdate
```

Apply a pending update by restarting the service:

```powershell
managedsoftwareupdate --restart-service
```

`--restart-service` runs `sc.exe stop CimianWatcher` followed by
`sc.exe start CimianWatcher`. It does not perform the install itself — it
restarts the service so the queued self-update is picked up on start. There is
also `--perform-selfupdate`, which applies the pending update in the current
process; it exists for internal use and for recovery, not for routine operation.

### Scripting caveat

`--check-selfupdate` returns exit code `0` in **both** the "pending" and "not
pending" cases. Only a metadata read error returns `1`. Scripts must parse
stdout rather than rely on the exit code:

```powershell
$output = & managedsoftwareupdate --check-selfupdate
if ($output -match 'Update available') {
    & managedsoftwareupdate --restart-service
}
```

## Verifying a self-update by hand

Check whether a flag file exists and what it says:

```powershell
Get-Content "C:\ProgramData\ManagedInstalls\.cimian.selfupdate"
```

Apply it and watch the service pick it up:

```powershell
Restart-Service CimianWatcher
```

Confirm the version moved:

```powershell
managedsoftwareupdate --version
```

## Recovery

If a self-update fails, the service restores the backup it took before the
install. The flag file is left in place unless the update succeeded, so a failed
update will be retried on the next service start — which is right when the cause
was transient, and unhelpful when it is not.

To break out of a repeating failure:

1. Check what is pending:

   ```powershell
   managedsoftwareupdate --selfupdate-status
   ```

2. Clear it:

   ```powershell
   managedsoftwareupdate --clear-selfupdate
   ```

3. Run a normal cycle and see whether it schedules again:

   ```powershell
   managedsoftwareupdate --auto -vv
   ```

4. If it does and fails again, install the MSI directly to get the machine to a
   known version, then fix the package.

Self-update operations are written to the standard session logs. Raise verbosity
when investigating:

```powershell
managedsoftwareupdate -vv --selfupdate-status
```

See [Logging](Logging).

If the binaries are gone altogether rather than merely stale, the Watchdog
scheduled task will have noticed — `managedsoftwareupdate --self-check` exits `2`
and writes `C:\ProgramData\ManagedInstalls\cimian_selfcheck.json`. See
[Installation](Installation).

## Interaction with other subsystems

| Subsystem | Interaction |
|---|---|
| Bootstrap | Self-updates are processed during bootstrap sequences, so a freshly provisioned machine converges on the current agent before doing anything else. See [Bootstrap Mode](Bootstrap-Mode). |
| CimianWatcher | The service is what applies the update, and is also what gets restarted to trigger it. See [CimianWatcher Service](CimianWatcher-Service). |
| Loop prevention | A Cimian package that repeatedly fails to install is suppressed like any other. Republishing the pkgsinfo changes its fingerprint and clears the suppression. See [Install Loop Prevention](Install-Loop-Prevention). |

## Related pages

- [Installation](Installation)
- [CimianWatcher Service](CimianWatcher-Service)
- [CLI Reference](CLI-Reference)
- [Catalogs and Promotion](Catalogs-And-Promotion)
