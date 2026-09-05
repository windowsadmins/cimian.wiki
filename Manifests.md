# Manifests

A manifest says *what a machine should have*. A pkgsinfo says *what a package
is*. That division is identical to Munki's, and so is most of the vocabulary.

Manifests are YAML files under `manifests/` in the repository. The client fetches
one primary manifest, follows its includes, evaluates its conditions, merges in
the local self-service manifest, and ends up with a flat list of items and
actions.

## Manifest keys

| Key | Type | Effect |
|---|---|---|
| `name` | string | Metadata only. Not used in resolution — the filename is what matters. |
| `catalogs` | list of string | Catalogs this manifest's items are looked up in. Appended to the client's catalog list, deduplicated. |
| `included_manifests` | list of string | Other manifests to pull in. Resolved depth-first, before this manifest's own items. |
| `managed_installs` | list of string | Install and keep installed. |
| `managed_uninstalls` | list of string | Remove and keep removed. |
| `managed_updates` | list of string | Keep up to date *if already installed*, but do not install if absent. |
| `optional_installs` | list of string | Offered in Managed Software Center for the user to install or remove. |
| `default_installs` | list of string | Installed by default, but the user may remove them afterwards. |
| `featured_items` | list of string | Highlighted in Managed Software Center. Produces no install action of its own. |
| `managed_profiles` | list of string | Cimian extension. Configuration profiles enforced externally by MDM. |
| `managed_apps` | list of string | Cimian extension. Applications managed externally by MDM. |
| `conditional_items` | list of objects | Items applied only when a condition evaluates true. |

Unknown keys are ignored silently. A misspelled section does nothing rather than
erroring, so check spelling before assuming the client is broken.

```yaml
name: site_default
catalogs:
  - Production
included_manifests:
  - shared/baseline
managed_installs:
  - Firefox
  - SevenZip
managed_updates:
  - VLC
optional_installs:
  - Inkscape
  - Blender
managed_uninstalls:
  - LegacyToolkit
featured_items:
  - Blender
```

### `managed_installs` vs `managed_updates`

The distinction matters and catches people out. `managed_installs` means *this
must be present*: if it is missing, install it. `managed_updates` means *if it
happens to be present, keep it current*: if it is missing, do nothing. Use
`managed_updates` for software users install themselves that you want patched
anyway.

### `managed_profiles` and `managed_apps`

These name things Cimian does **not** install. They are enforced elsewhere — by
Intune or another MDM — and appear in the manifest so the client can report on
them and so Managed Software Center can show them. The client explicitly excludes
them from install and uninstall actions. See
[Managed Profiles and Apps](Managed-Profiles-And-Apps).

Note that `managed_profiles` and `managed_apps` are *manifest* keys. The same
names exist in some pkgsinfo files, where they do nothing at all — see
[Pkgsinfo Reference](Pkgsinfo-Reference).

## Conditional items

A `conditional_items` entry applies its lists only when its `condition`
evaluates true against the machine's system facts. The predicate syntax is
NSPredicate-shaped, the same idea as Munki's conditional items.

An entry has exactly five keys:

| Key | Type |
|---|---|
| `condition` | string |
| `managed_installs` | list of string |
| `managed_uninstalls` | list of string |
| `managed_updates` | list of string |
| `optional_installs` | list of string |

There is no nesting: a conditional item cannot contain `conditional_items`,
`included_manifests`, `catalogs`, or `default_installs`.

An entry whose `condition` is empty or whitespace is **skipped entirely**. This
differs from a top-level empty condition, which evaluates true — so an
accidentally blank condition inside `conditional_items` silently drops its
payload rather than applying it unconditionally.

```yaml
conditional_items:
  - condition: 'architecture == "arm64"'
    managed_installs:
      - ContosoWidget-ARM
  - condition: 'os_version >= "10.0.22000"'
    optional_installs:
      - Windows11Toolkit
```

[Conditional Items](Conditional-Items) documents the operators and the full list
of available system facts.

## How a client picks its manifest

The client tries a chain of candidate manifest names in order and takes the first
one the server actually serves:

| Order | Candidate | Kind |
|---|---|---|
| 1 | The client certificate's common name | Configured |
| 2 | The configured `ClientIdentifier` | Configured |
| 3 | The machine name | Probe |
| 4 | The BIOS serial number | Probe |
| 5 | `Orphaned` | Catch-all |
| 6 | `site_default` | Catch-all |

The certificate CN is only used when the client is configured both to use a
client certificate and to treat its CN as the identifier. `ClientIdentifier`
comes from the registry or from the config file, and defaults to the machine
name. The serial number is queried lazily, so it costs nothing unless the chain
gets that far. Blank and duplicate candidate names are skipped.

**Only an HTTP 404 advances the chain.** Any other failure — a 500, a TLS error,
an authentication failure — aborts resolution immediately rather than silently
falling through to `site_default`. This is deliberate: a transient server fault
should not cause a machine to quietly adopt the catch-all manifest and start
uninstalling things. When the chain is exhausted the client logs that no primary
manifest could be resolved and the device gets no managed items that run.

The `Orphaned` step is a useful hook: create a manifest by that name and every
machine with no manifest of its own lands somewhere you can see it.

See [Client Configuration](Client-Configuration) for how to set
`ClientIdentifier`.

## Includes and merge order

Resolution runs in three passes.

**Pass 1 — structure.** Starting from the primary manifest and recursing depth
first:

1. This manifest's `catalogs` are appended to the client's catalog list,
   deduplicated.
2. `included_manifests` are resolved recursively, **before** this manifest's own
   items are processed.
3. `featured_items` are collected, deduplicated case-insensitively.
4. This manifest's own item lists are converted into actions.
5. `conditional_items` are deferred to pass 2.

**Pass 2 — conditions.** Every deferred conditional is evaluated once the full
catalog list is known. This ordering matters: a conditional can reference an item
that only exists in a catalog contributed by an included manifest.

**Pass 3 — self-service.** The local self-service manifest at
`C:\ProgramData\ManagedInstalls\SelfServeManifest.yaml` is merged in. This is the
record of what the user chose in Managed Software Center, and it lives on the
client, not on the server.

Include names are normalised: a `.yaml` extension is stripped and backslashes are
converted to forward slashes, so `computer_groups\labs` and
`computer_groups/labs.yaml` both refer to `manifests/computer_groups/labs.yaml`.

A manifest that is included more than once is fetched once; its cached result is
reused. A tentative result is recorded before the fetch, so a circular include
terminates instead of recursing forever. A missing include logs a warning and
resolution continues — it does not abort the run.

## Conflict resolution

The same item may be named by several manifests with different actions. The
winner is decided by a fixed precedence, independent of the order in which the
manifests were read:

| Precedence | Action | From |
|---|---|---|
| 6 (highest) | `install` | `managed_installs` |
| 5 | `uninstall` | `managed_uninstalls` |
| 4 | `update` | `managed_updates` |
| 3 | `default` | `default_installs` |
| 2 | `optional` | `optional_installs` |
| 1 (lowest) | `profile` / `app` | `managed_profiles`, `managed_apps` |

Ties are broken by the higher version; failing that, the first occurrence wins.

The practical consequence: **`managed_installs` beats `managed_uninstalls`.** If
one manifest in a device's tree installs something and another removes it, the
install wins and the item stays. If you intend a removal to be authoritative,
make sure nothing higher in the tree still names it in `managed_installs`.

## Structuring a manifest tree

Nothing in Cimian imposes a layout, but the shape that scales is the same one
Munki admins use: a thin per-machine manifest that includes shared group
manifests, and no item lists of its own except exceptions.

```text
manifests/
├── site_default.yaml
├── Orphaned.yaml
├── shared/
│   ├── baseline.yaml
│   └── security-tools.yaml
├── groups/
│   ├── design-lab.yaml
│   └── kiosk.yaml
└── devices/
    ├── WKSTN-0001.yaml
    └── WKSTN-0002.yaml
```

A device manifest then reads:

```yaml
name: WKSTN-0001
included_manifests:
  - groups/design-lab
managed_installs:
  - SpecialistPlugin
```

Because includes are depth-first and conflicts resolve by action precedence
rather than position, you can safely add an exception at the leaf without
worrying about where in the file it sits.

## Editing manifests

`manifestutil` handles the common edits without hand-editing YAML:

```powershell
manifestutil --list-manifests
```

```powershell
manifestutil --new-manifest groups/kiosk
```

```powershell
manifestutil --add-pkg Firefox --manifest groups/kiosk --section managed_installs
```

```powershell
manifestutil --remove-pkg LegacyToolkit --manifest groups/kiosk --section managed_installs
```

`--section` defaults to `managed_installs` and accepts `managed_installs`,
`managed_uninstalls`, `managed_updates` and `optional_installs`. See
[CLI Reference](CLI-Reference).

## Testing a manifest

Run one server manifest without changing the machine's assignment:

```powershell
managedsoftwareupdate --manifest "groups/design-lab" --checkonly -vv
```

Run a manifest that is not on the server at all:

```powershell
managedsoftwareupdate --local-only-manifest "C:\Temp\trial.yaml" --checkonly -vv
```

To see which manifest contributed each item in a run, see
[Item Source Traceability](Item-Source-Traceability).

## Where manifests are fetched from

The client requests `<repo>/manifests/<name>.yaml` and caches the response under
`C:\ProgramData\ManagedInstalls\manifests\`. See
[Repository Layout](Repository-Layout).

## Related pages

- [Conditional Items](Conditional-Items) — predicate syntax and system facts
- [Catalogs and Promotion](Catalogs-And-Promotion) — what `catalogs:` resolves against
- [Pkgsinfo Reference](Pkgsinfo-Reference) — the items manifests name
- [Coming From Munki](Coming-From-Munki) — key-by-key mapping
