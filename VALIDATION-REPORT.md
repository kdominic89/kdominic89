# Validation

Local verification on December 23, 2026 used Sourcefield v0.2.0 at
`d37833bdb0d7b23127aed065c83fbe8e8c345ee5` and the matching browser runtime.
The release and lock attestation were verified against the upstream repository.
Both profiles used the same authenticated installation.

## Inputs and migration

The personal baseline was `ed0fdd18d1bb`. The previous capture lacked projects referenced
by the new layout. Offline generation correctly rejected the missing Graph radius target.
The replacement capture came from the published doka-labs manifest at `0f64eb32f07c`.
Its exact bytes and SHA-256 matched the GitHub response. See [Sources](SOURCES.md).

The strict live run used GitHub authentication for the contribution query. Without it,
strict mode rejected the incomplete contribution source. The successful run reported all
34 sources live and no warnings. No private count was requested or captured. Generation
used `--no-history` to preserve all 24 archives and their index byte for byte.

## Results

- The release lock, reusable workflow, validation checkout and identity check agree.
  Actionlint and Ruff checks for E, F, I and W passed.
- All 46 consumer tests passed with the installed CLI. They cover composition, privacy,
  geometry, workflow permissions, stale deployment protection, version links, planned
  packages, missing curve targets, input tampering and replay.
- The strict live candidate and the offline candidate each validated with 84 nodes,
  127 edges and 22 published package IDs. The 44 imported motifs and six sets of release
  lines matched the separately generated organization candidate. All six private project
  descriptions remain unlinked.
- MySql, SafeMigrations and NestedSet each showed two maintained majors. Tabular showed
  one major targeting .NET 10 and 11. Graph showed one major. Scim showed nine planned
  packages without registry links. These observations describe the migration run.
- The publisher applied the strict candidate in an isolated checkout. The offline candidate
  retained its original dated source snapshot and displayed the expected Preview notice.
  Locked replay reproduced both candidate trees byte for byte.
- Chromium checks passed for the live and offline candidates. They covered both themes,
  static rendering, heading clearance at desktop and mobile widths, package links, icons,
  pause, reduced motion, interaction and simulation. The two headings cleared all 16 nodes.

The local checks did not run the personal repository's hosted workflows or deploy Pages.
After publication, check the deployed profile and its build metadata against the successful
`Update SOURCEFIELD` run.
