# Repository Layout

A Cimian repository is a directory of YAML and payload files served over HTTP.
The layout is deliberately the same shape as a Munki repo, and the same
discipline applies: some directories are hand-authored source of truth, others
are generated and should never be edited.

## The tree

```text
CimianRepo/
├── pkgsinfo/
│   ├── apps/
│   │   ├── contoso/
│   │   │   └── ContosoWidget-x64-4.2.0.yaml
│   │   └── mozilla/
│   │       └── Firefox-x64-128.0.1.yaml
│   └── utilities/
├── pkgs/
│   ├── apps/
│   │   ├── contoso/
│   │   │   └── ContosoWidget-x64-4.2.0.msi
│   │   └── mozilla/
│   │       └── Firefox-x64-128.0.1.msi
│   └── utilities/
├── catalogs/
│   ├── All.yaml
│   ├── Development.yaml
│   ├── Testing.yaml
│   └── Production.yaml
├── manifests/
│   ├── site_default.yaml
│   ├── Orphaned.yaml
│   ├── groups/
│   └── devices/
└── icons/
    ├── ContosoWidget.png
    └── Firefox.png
```

## What is source of truth and what is generated

| Directory | Status | Who writes it |
|---|---|---|
| `pkgsinfo/` | **Source of truth** | You, `makepkginfo`, `cimiimport`, promotion tooling |
| `pkgs/` | **Source of truth** | `cimiimport`, or copied by hand |
| `manifests/` | **Source of truth** | You, `manifestutil` |
| `icons/` | **Source of truth** | You, or `cimiimport --extract-icon` |
| `catalogs/` | **Generated** | `makecatalogs`, and nothing else |

Never edit a file in `catalogs/`. It will be overwritten on the next
`makecatalogs` run, and `makecatalogs` additionally deletes any `.yaml` in that
directory whose basename is no longer a live catalog name.

Put the whole repository except `pkgs/` in git. Payloads are large, opaque and
immutable; the metadata is what benefits from review and history.

## `pkgsinfo/` and `pkgs/` mirror each other

The subdirectory structure under `pkgsinfo/` and `pkgs/` is parallel by
convention, and `cimiimport` maintains it: a package imported into
`apps/contoso/` puts its metadata at `pkgsinfo/apps/contoso/` and its payload at
`pkgs/apps/contoso/`.

The link between them is the `installer.location` key in the pkgsinfo, which is
a path **relative to `pkgs/`**:

```yaml
installer:
  location: apps/contoso/ContosoWidget-x64-4.2.0.msi
```

`makecatalogs` resolves that against `pkgs/` when it verifies payloads. Nothing
enforces the mirroring — a pkgsinfo in one subtree may point at a payload in
another — but breaking the convention makes `repoclean` harder to reason about.

`cimiimport` names imported files
`<sanitized-name><arch-tag><version><extension>`. Uninstaller payloads are placed
flat in `pkgs/` rather than in a subdirectory.

Subpaths are validated: `cimiimport` rejects UNC and drive-qualified subpaths.

## `catalogs/`

One file per catalog name, plus `All.yaml`, which `makecatalogs` always writes
and which contains every package in the repository regardless of its `catalogs:`
list.

A catalog file is a top-level `items:` list whose entries are full pkgsinfo
bodies:

```yaml
items:
  - name: ContosoWidget
    display_name: Contoso Widget
    version: 4.2.0
    catalogs:
      - Production
    installer:
      location: apps/contoso/ContosoWidget-x64-4.2.0.msi
      type: msi
    loop_fingerprint: 2f8c1a...
```

Catalog names are matched case-insensitively.

The catalog is *nearly* a passthrough of the pkgsinfo, with two differences:

- `loop_fingerprint` is added, a hash of the whole serialized item used by loop
  suppression.
- Line endings in the description and every script field are normalised.

It is also, importantly, a *lossy* passthrough: `makecatalogs` has its own model
of a pkgsinfo, and any key that model does not know about is dropped on the way
through. See [Pkgsinfo Reference](Pkgsinfo-Reference) for the current list of
keys that do not survive.

See [Catalogs and Promotion](Catalogs-And-Promotion).

## `manifests/`

Hand-authored, freely nested. The client requests them by name and a name may
contain a subpath. See [Manifests](Manifests).

## `icons/`

Flat, served by filename. The client asks for `icons/<icon_name>` when a package
sets `icon_name`, and falls back to `icons/<name>.png`. Icon names containing
`/`, `\` or `..` are rejected.

Icon sync uses `If-Modified-Since` against the local file's modification time, so
a 304 means unchanged and a 404 simply means the package has no icon.

## URLs the client requests

Everything is relative to the configured repository base URL.

| Resource | Path | Cached locally at |
|---|---|---|
| Manifest | `/manifests/<name>.yaml` | `C:\ProgramData\ManagedInstalls\manifests\` |
| Catalog | `/catalogs/<name>.yaml` | `C:\ProgramData\ManagedInstalls\catalogs\` |
| Package payload | `/pkgs/<installer.location>` | `C:\ProgramData\ManagedInstalls\Cache\` |
| Icon | `/icons/<icon_name>` | `C:\ProgramData\ManagedInstalls\icons\` |

Backslashes in `installer.location` are normalised to forward slashes. An
`installer.location` that is already an absolute `http://` or `https://` URL is
used verbatim, which is how you point a package at a CDN without moving the
metadata.

If a catalog fetch fails for any reason, the client falls back to its locally
cached copy rather than treating the run as having no items. Manifests do not get
that treatment — see the 404-only fallback rule in [Manifests](Manifests).

## Hosting the repository

Any static HTTP server will do. Cimian is a pull-only client and needs nothing
but `GET`. Practical requirements:

- Serve `.yaml` with a sane content type, or at least do not transform it.
- Serve payloads with a correct `Content-Length` so download progress works.
- Support `If-Modified-Since` if you want icon sync to be cheap.

Authentication options — basic auth, client certificates — are covered in
[Client Configuration](Client-Configuration).

Because the client always requests `/pkgs/...` and `/catalogs/...` under one base
URL, a common arrangement is to keep metadata on an origin you control and put
payloads behind a CDN by writing absolute URLs into `installer.location`.

## The client-side mirror

The endpoint keeps its own copy of the parts of the repository it uses, under
`C:\ProgramData\ManagedInstalls\`:

| Path | Contents |
|---|---|
| `Config.yaml` | Client configuration |
| `catalogs\` | Cached catalogs |
| `manifests\` | Cached manifests |
| `icons\` | Cached icons |
| `Cache\` | Downloaded payloads |
| `Receipts\` | Install receipts |
| `logs\` | Session logs |
| `reports\` | Session reports |
| `conditions\` | Condition scripts and results |
| `facts\` | Collected system facts |
| `sbin\` | Helper binaries |
| `SelfServeManifest.yaml` | The user's self-service choices |
| `InstallInfo.yaml` | The resolved plan for the current run |

Full detail in [Client Configuration](Client-Configuration).

## Maintenance

Generate or regenerate catalogs after any pkgsinfo change:

```powershell
makecatalogs --repo_path "\\fileserver\share\CimianRepo"
```

Verify payload hashes and sizes as well as presence, which is slower but catches
a truncated upload:

```powershell
makecatalogs --repo_path "\\fileserver\share\CimianRepo" --hash_check
```

Prune old versions. This is a dry run:

```powershell
repoclean --repo-url "\\fileserver\share\CimianRepo" --keep 3 --show-all
```

`repoclean` reads manifests to find what is still referenced, groups pkgsinfo
files into version families, and reports payloads in `pkgs/` that nothing points
at. Two limits are worth knowing before you rely on it:

- It does **not** follow `included_manifests`, so an item referenced only through
  an include can be reported as unused.
- It does **not** regenerate catalogs. Run `makecatalogs` yourself afterwards.

See [RepoClean](RepoClean).

## Related pages

- [Pkgsinfo Reference](Pkgsinfo-Reference)
- [Manifests](Manifests)
- [Catalogs and Promotion](Catalogs-And-Promotion)
- [Client Configuration](Client-Configuration)
- [Coming From Munki](Coming-From-Munki)
