# Catalogs and Promotion

A catalog is a generated index of packages. Clients do not read `pkgsinfo/` —
they read one or more catalogs, and a catalog only contains the packages whose
pkgsinfo named it. That indirection is what gives you deployment stages.

This works exactly as it does in Munki, including the part people find
surprising: **there is no stage field.** A "stage" is nothing more than a catalog
name, and promotion is nothing more than editing a `catalogs:` list and
regenerating.

## Generating catalogs

`makecatalogs` scans `pkgsinfo/` recursively for `*.yaml`, and writes one file
per catalog name into `catalogs/`.

```powershell
makecatalogs --repo_path "\\fileserver\share\CimianRepo"
```

With no `--repo_path` it reads `repo_path` from the local configuration file, so
on a properly configured admin workstation it is just:

```powershell
makecatalogs
```

### What it does, in order

1. **Scan.** Every `*.yaml` under `pkgsinfo/`, at any depth. A missing `pkgsinfo`
   directory is a hard error.
2. **Verify payloads.** For each item, check that the file named by
   `installer.location` exists under `pkgs/`, and the same for any uninstaller.
   An MSIX or APPX uninstaller identified only by `identity_name`, with no
   `location`, is skipped.
3. **Stamp loop fingerprints.** Each item gets a `loop_fingerprint`: a hash of
   the whole serialized item, computed with that field itself nulled out first.
4. **Build.** Each item is added to `All`, plus one entry per name in its own
   `catalogs:` list.
5. **Write.** One `<name>.yaml` per catalog. Any other `.yaml` in `catalogs/`
   whose basename is no longer a live catalog name is deleted.

Line endings are normalised — CRLF to LF, and runs of blank lines collapsed — in
the description and every script field, before hashing and before writing. This
is what stops a Windows text editor from changing a fingerprint and releasing
loop suppression for no reason.

### Flags worth knowing

| Flag | Why |
|---|---|
| `--hash_check` | Also verify the payload hash. Slow, because it re-reads every package. Payload *size* is checked on every run regardless of this flag. |
| `--skip_payload_check` | Do not check payloads at all. For a metadata-only repository whose payloads live elsewhere. |
| `--tolerate_parse_errors` | Write catalogs even when some pkgsinfo files fail to parse. The failing items are omitted. |
| `--silent` | Minimise output. What `cimiimport` uses when it calls `makecatalogs` for you. |

By default a parse error fails the whole run and no catalogs are written. That is
usually what you want: a half-written catalog is worse than a stale one.
`--tolerate_parse_errors` is for a large repository where one bad file should not
block everything, but you then have to notice which item vanished.

## `All.yaml`

`makecatalogs` always writes `All.yaml` containing every package in the
repository, regardless of what any pkgsinfo's `catalogs:` list says. A package
with no `catalogs:` at all still appears there and nowhere else.

`All` is a tool, not a deployment target. **Do not point production clients at
`All`** — it means "every version of everything, including things that were never
promoted". Use it for repository inspection, and note that `cimiimport` reads it
to find the highest-version existing item with a matching name to use as an
import template.

## Deployment stages

The convention Cimian's own defaults assume is a three-stage pipeline:

| Catalog | Meaning | Who is on it |
|---|---|---|
| `Development` | Just imported. Not yet tried on a real machine. | The packager's own workstation |
| `Testing` | Believed to work. Being proved on real hardware. | A small pilot ring |
| `Production` | Shipped. | Everything else |

Different tools default to different points in that pipeline, which is worth
knowing so you are not surprised:

| Tool or setting | Default catalog |
|---|---|
| `makepkginfo --catalogs` | `Development` |
| `cimiimport` default catalog | `Development` |
| Client, when no catalogs are configured | `Production` |

Nothing forces this scheme. The names are arbitrary strings and you can run two
stages, five, or one per department. What matters is that a catalog name is the
*only* mechanism — there is no separate stage attribute anywhere in the data
model.

## Promoting a package

Promotion is a metadata edit plus a regeneration. There is no promote command in
this repository.

Edit the pkgsinfo:

```yaml
name: ContosoWidget
version: 4.2.0
catalogs:
  - Testing
```

becomes:

```yaml
name: ContosoWidget
version: 4.2.0
catalogs:
  - Production
```

Then regenerate:

```powershell
makecatalogs --repo_path "\\fileserver\share\CimianRepo"
```

The payload does not move and the pkgsinfo filename does not change. Only the
catalog membership changes, and clients pick it up on their next run.

Because the pkgsinfo is the only thing that changed, promotion is a
one-line diff and a reviewable pull request — which is the main argument for
keeping `pkgsinfo/` and `manifests/` in git.

### Promoting into multiple catalogs

A package can be in more than one catalog at once, which is how you promote
without demoting:

```yaml
catalogs:
  - Testing
  - Production
```

This is useful when the pilot ring should keep receiving the item as it moves to
production, and it is required if your pilot manifests list only `Testing`.

### Automated promotion

There is no promoter in this repository, but the data model has an explicit hook
for one. Pkgsinfo files carry a free-form `_metadata` map that external tooling
uses to stamp provenance:

```yaml
_metadata:
  created_by: autopkg
  creation_date: 2026-05-01T09:30:00Z
```

`cimiimport` preserves an existing `_metadata` block when it overwrites a
pkgsinfo, so an automated re-import does not clobber a promoter's bookkeeping.
`makecatalogs` does not carry `_metadata` into catalogs — it is repository-side
bookkeeping only, invisible to clients.

## Which catalogs a client uses

A client's catalog list is assembled from the `catalogs:` keys of every manifest
in its resolved tree, appended in the order encountered and deduplicated. If none
of them names any catalog, the client falls back to `Production`.

```yaml
name: pilot-ring
catalogs:
  - Testing
  - Production
managed_installs:
  - ContosoWidget
```

Order matters when the same package name appears in more than one catalog: the
client resolves against the assembled list, so a pilot manifest that lists
`Testing` before `Production` picks up the pilot version.

Note that catalogs are contributed by *included* manifests too, and all
`conditional_items` are evaluated only after the whole catalog list is known —
so a condition can safely reference an item that exists only in a catalog an
include brought in. See [Manifests](Manifests).

## Versions in a catalog

Nothing stops two versions of the same package from being in the same catalog. If
both `4.1.0` and `4.2.0` list `Production`, both are in `Production.yaml` and the
client resolves to the highest version.

That mostly does what you want, but it makes the deployment state hard to read: a
glance at the pkgsinfo tree no longer tells you what production is running. The
cleaner discipline is one version per catalog per package — demote the old one
when you promote the new one — and let `repoclean` remove versions nothing
references.

`repoclean` groups versions into families using a key that includes the
`catalogs` list, so items that differ only by catalog are versioned
independently. Two versions in the same catalog are one family and will be
pruned against each other; the same two versions in different catalogs are two
families and both are kept. See [RepoClean](RepoClean).

## Loop fingerprints

`loop_fingerprint` is generated, never authored. Its purpose is to make an edit
to a pkgsinfo mean something to the client's loop suppression: when a package has
been suppressed for repeatedly failing to converge, changing anything in its
pkgsinfo changes the fingerprint, and a changed fingerprint clears the
suppression automatically.

The practical rule: **after fixing a package that was looping, republish it.** You
do not need to clear the suppression by hand, and you should not have to visit
the machines. See [Install Loop Prevention](Install-Loop-Prevention).

## Common failure modes

| Symptom | Cause |
|---|---|
| A promoted package never reaches clients | `makecatalogs` was not run after the edit. |
| A key in the pkgsinfo has no effect | `makecatalogs` dropped it on the way into the catalog. See [Pkgsinfo Reference](Pkgsinfo-Reference). |
| `makecatalogs` fails with a payload error | `installer.location` does not match a file under `pkgs/`. Paths are relative to `pkgs/`, not to the repository root. |
| A catalog file disappeared | No pkgsinfo lists that catalog any more, so `makecatalogs` deleted the stale file. |
| Clients get nothing after a repo move | The client fell back to the cached catalog, which is why nothing appeared to break at first. Check the repository URL. |
| An item reappears after being removed from a catalog | Another manifest in the tree still contributes a catalog that carries it. |

## Related pages

- [Repository Layout](Repository-Layout)
- [Pkgsinfo Reference](Pkgsinfo-Reference)
- [Manifests](Manifests)
- [Install Loop Prevention](Install-Loop-Prevention)
- [CLI Reference](CLI-Reference)
