# Validation

Local verification on December 31, 2026 used Sourcefield v0.3.0 at
`c51beca58960549e3f05001dcc6afe998d1780bf` and the matching browser runtime.
The release, both archives and the lock were verified against the upstream repository.

## Inputs and migration

The personal baseline was `3ea1a2b2fe6f`. The upgrade changes the lock, workflow pins, authored
configuration and history. It leaves the generated page, images and captures of the previous
version in place until the next live refresh replaces them. See [Sources](SOURCES.md).

`import-history` read the committed states of this repository. The history now covers 117 published
days since September 5, 2026 with 94 full snapshots.

The later binding of fifteen shared technologies uses the doka-labs manifest published at
`b9649d946493`. It replaces only `assets/import-capture.json`, which a live run wrote, and its digest
in the ownership inventory. The next live refresh regenerates the remaining output.

## Results

- The release lock, reusable workflow, validation checkout and identity check agree. Actionlint
  passed.
- All 47 consumer tests passed with the installed CLI. They cover composition, privacy, geometry,
  project connections, workflow permissions, stale deployment protection, version links, planned
  packages, missing curve targets, input tampering, history and replay.
- The offline candidate validated with 107 nodes, 312 edges and 22 published package IDs. An offline
  preview keeps the nine Scim packages planned because only a live query confirms them.
- A live run without a GitHub token validated with 116 nodes, 328 edges and 31 published package
  IDs. Only the contribution query was unavailable, so its mode was partial. All seven private
  project descriptions remain unlinked. No technology appears twice.
- Before the shared bindings, Chromium showed both candidates without errors and without horizontal overflow at five widths from
  1440 to 320 pixels. The upstream browser checks for icons, packages, field and header passed. Its
  page checks expect the upstream sample's contribution total and an empty history, so they do not
  complete on this profile.

The local checks did not run the personal repository's hosted workflows or deploy Pages.
After publication, check the deployed profile and its build metadata against the successful
`Update SOURCEFIELD` run.
