# CimianWatcher Service

`CimianWatcher` is the Windows service that turns a file on disk into a software
deployment run. It polls for trigger files and, when one appears, launches
`managedsoftwareupdate`. That is nearly all it does — and the small surface is
the point. Any system that can write a file can start a Cimian run, with no
MDM-specific code inside Cimian at all.

Munki has no direct counterpart. The nearest analogue is the combination of the
`managedsoftwareupdate` LaunchDaemon and Munki's bootstrap flag file, folded into
one always-resident service.

This page covers the service itself: what it is, how to install and manage it,
the two trigger modes, deployment at scale, and diagnosis. For the flag-file
contract and the provisioning story, see [Bootstrap Mode](Bootstrap-Mode).

## At a glance

| Property | Value |
|---|---|
| Executable | `C:\Program Files\Cimian\cimiwatcher.exe` |
| Service name | `CimianWatcher` |
| Display name | `Cimian Bootstrap File Watcher` |
| Start type | Automatic |
| Runs as | `NT AUTHORITY\SYSTEM` |
| Service type | Win32 own process |
| Dependencies | None |
| Poll interval | 10 seconds |
| Network use | None |

The poll interval, the monitored paths and the service name are compile-time
constants. There is no configuration file for the service and no way to change
the interval without rebuilding.

## The two trigger modes

The service watches two flag files simultaneously, in the same directory.

| Mode | Flag file | What it launches |
|---|---|---|
| GUI | `C:\ProgramData\ManagedInstalls\.cimian.bootstrap` | `managedsoftwareupdate.exe --auto --show-status -vv`, plus `cimistatus.exe` so the status window is visible |
| Headless | `C:\ProgramData\ManagedInstalls\.cimian.headless` | `managedsoftwareupdate.exe --auto --show-status`, in the background with no window and without launching `cimistatus.exe` |

The only difference in the command line between the two is the `-vv` verbosity
on the GUI path. The visible difference is whether the status window appears.

A flag file may contain an `Args:` line to override the default arguments
entirely. When present, the service uses those arguments verbatim and does not
launch `cimistatus.exe` — which is how Managed Software Center drives a run while
managing its own UI.

Otherwise the file's contents are informational. What matters is that the file
exists. Tools that write one typically record when and why:

```text
Bootstrap triggered at: 2026-05-01 14:30:25
Mode: headless
Triggered by: cimitrigger CLI
```

### Trigger file lifecycle

The service deletes the trigger file **immediately after reading it**, before the
update process starts. That early acknowledgement is deliberate: a caller such as
Managed Software Center polls for the file's disappearance as the "trigger
accepted" signal, and would otherwise time out waiting through a long install.

The consequence is that the file's absence means *accepted*, not *finished*. To
know whether the run succeeded, read the session log or the report, not the flag
file.

Trigger files are removed even when the update process itself fails.

### Choosing a mode

| Use GUI mode for | Use headless mode for |
|---|---|
| A user asking for updates now | Scheduled maintenance windows |
| Troubleshooting, where progress visibility helps | Deployment scripts and automation |
| First deployment where a visible progress window reassures | Servers and unattended machines |
| | Configuration management integrations |

## Installing and managing the service

The MSI registers and starts the service for you. These commands are for
recovery, for a manual deployment, or for troubleshooting.

The management verbs require an elevated prompt — `cimiwatcher.exe` requests
`requireAdministrator` and will not start otherwise.

```powershell
cimiwatcher install
```

```powershell
cimiwatcher start
```

```powershell
cimiwatcher status
```

Full verb list, including `remove`, `stop`, `pause`, `continue` and `debug`, with
exit codes, is in [CLI Reference](CLI-Reference).

Standard Windows service tooling works as well:

```powershell
Get-Service -Name CimianWatcher
```

```powershell
Restart-Service -Name CimianWatcher
```

Restarting the service is also how a pending self-update gets applied. See
[Self-Update](Self-Update).

### Installed by the MSI

The package's custom actions handle the service idempotently across fresh
installs, upgrades and repairs:

- Service missing → install and start.
- Service present but stopped → start it.
- Service present and running → do nothing. Calling `Start-Service` on an
  already-running service throws, which would otherwise send the installer down
  the reinstall branch and tear down a healthy service for no reason.
- Start fails → uninstall and reinstall the service, then start.

On uninstall the service is stopped and removed *before* file removal, so the
Service Control Manager is not holding a handle that blocks the delete. If the
binary is already gone, `sc.exe delete CimianWatcher` is the fallback. See
[Installation](Installation).

## Enterprise deployment

Because the service comes with the MSI, deploying the service is deploying
Cimian. No separate step, and no per-platform service registration script.

| Platform | Approach |
|---|---|
| Microsoft Intune | Deploy the MSI as a Win32 app, install behaviour System. The custom actions register the service. |
| Group Policy | Computer Configuration software installation, or a startup script running `msiexec`. |
| Configuration Manager | An application deployment type wrapping the MSI, deployed to the System context. |
| PowerShell DSC | A `Package` resource for the MSI plus a `Service` resource asserting `CimianWatcher` is `Running`. |

For a staged rollout, prove the MSI on a pilot ring first and verify the service
reaches `Running` before widening. Service registration failures are the one
class of problem that does not self-heal on the next cycle, because the thing
that would retry is the service.

### Triggering a run from an MDM

The whole integration surface is "write a file". An Intune remediation script:

```powershell
$flagFile = 'C:\ProgramData\ManagedInstalls\.cimian.headless'
New-Item -ItemType Directory -Path (Split-Path $flagFile) -Force -ErrorAction SilentlyContinue | Out-Null
Set-Content -Path $flagFile -Value "MDM triggered bootstrap - $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')" -Encoding UTF8
```

A Group Policy startup script:

```cmd
powershell.exe -Command "Set-Content -Path 'C:\ProgramData\ManagedInstalls\.cimian.bootstrap' -Value 'GPO startup trigger'"
```

Or use the supported tool rather than writing the file yourself:

```powershell
cimitrigger headless
```

## Performance

| Metric | Typical |
|---|---|
| CPU | Under 0.1% average; brief spikes at each poll |
| Memory | Low single-digit MB |
| Disk I/O | Two file existence checks every 10 seconds |
| Network | None |
| Detection latency | 0 to 10 seconds after the flag file appears |
| Launch latency | Under 5 seconds after detection |

Polling survives sleep and wake, and the service restarts automatically on
failure.

## Security posture

The service runs as SYSTEM, which it needs in order to launch an installer.
Everything else about it is deliberately small:

- It monitors two file paths and reads no file contents beyond an optional
  `Args:` line.
- It opens no network sockets, inbound or outbound. No firewall rules are needed.
- It executes one known binary from a fixed path.
- The directory it watches, `C:\ProgramData\ManagedInstalls`, is a system
  location. **Anyone who can write there can start a SYSTEM-context deployment
  run**, so treat its ACL as a security boundary and do not loosen it.

## Diagnosis

### Logs

The service writes to two places:

| Sink | Location |
|---|---|
| Rolling file log | `C:\ProgramData\ManagedInstalls\Logs\cimiwatcher.log` |
| Windows Event Log | Application log, source `CimianWatcher` |

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'CimianWatcher' } -MaxEvents 50
```

Events cover service start and stop, trigger detection, update process launch,
and errors. The agent's own session logs are separate — see [Logging](Logging).

### Debug mode

The most direct way to see what the watcher is doing is to stop the service and
run the same code in a console:

```powershell
Stop-Service CimianWatcher
```

```powershell
cimiwatcher debug
```

This prints service initialisation, file monitoring events, trigger detection,
command execution results, and full error detail. Remember to start the service
again afterwards.

### Symptom table

| Symptom | Likely cause | Check |
|---|---|---|
| MSI installs but no service appears | Custom action failed: insufficient privileges, or security software blocked service registration | `Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Services\CimianWatcher`; then install manually with `cimiwatcher install` from an elevated prompt |
| Service present but will not start | Corrupted or blocked executable | Application and System event logs for `Service Control Manager`; run `cimiwatcher debug` to see the failure directly |
| Service running, trigger ignored | The flag file is in the wrong place, or the service cannot read the directory | Confirm the file is exactly `C:\ProgramData\ManagedInstalls\.cimian.bootstrap` or `.cimian.headless`, and that the path is readable by SYSTEM |
| Trigger file vanishes but nothing installs | Working as designed for the file; the failure is in the run | Read the session log, not the flag file |
| `managedsoftwareupdate.exe` not found | Partial install or drift | `managedsoftwareupdate --self-check`, which exits `2` on drift |
| Service is fine but nothing runs on schedule | The hourly scheduled task is missing — that is a separate mechanism from the watcher | `Get-ScheduledTask -TaskName "Cimian Managed Software Update Hourly"` |

`sc.exe` and `net` return their own codes when a verb cannot be applied: `1056`
means an instance is already running, `1060` means the service is not installed.
These come from the Service Control Manager, not from `cimiwatcher.exe`.

### Health check

```powershell
$service = Get-Service -Name CimianWatcher -ErrorAction SilentlyContinue
[pscustomobject]@{
    ServiceInstalled = $null -ne $service
    ServiceRunning   = $service.Status -eq 'Running'
    ExecutableExists = Test-Path 'C:\Program Files\Cimian\cimiwatcher.exe'
    WatchDirectory   = Test-Path 'C:\ProgramData\ManagedInstalls'
}
```

## Not implemented

These come up often enough to state plainly. None of them exist today:

- A configuration file for the service.
- Additional or configurable monitor paths.
- A configurable poll interval.
- A status web interface or metrics endpoint.

## Related pages

- [Bootstrap Mode](Bootstrap-Mode) — the flag-file contract and provisioning flows
- [CimiTrigger Troubleshooting](CimiTrigger-Troubleshooting) — the tool that writes the flag files
- [Self-Update](Self-Update) — the other job a service restart performs
- [Installation](Installation) — what registers the service
- [CLI Reference](CLI-Reference) — `cimiwatcher` verbs and exit codes
