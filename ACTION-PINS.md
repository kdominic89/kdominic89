# GitHub Action pins

The consumer uses the fixed references in the released Sourcefield
[consumer template](https://github.com/kdominic89/sourcefield/blob/d37833bdb0d7b23127aed065c83fbe8e8c345ee5/docs/consumer-workflow.yml.template).
On December 23, 2026 the personal profile adopted the template's Pages upload action at v5.0.1
and the deployment check for a stale default branch. The personal caller retains the daily schedule,
one README destination and the explicit opt-in for the private repository count.
Release labels describe the pinned commits.

| Action | Template release label | Verified commit |
| --- | --- | --- |
| actions/checkout | v7.0.1 | [3d3c42e5aac5ba805825da76410c181273ba90b1](https://github.com/actions/checkout/commit/3d3c42e5aac5ba805825da76410c181273ba90b1) |
| actions/download-artifact | v8.0.2 | [9000827ccba6bdab643e8b6fd33ac0654aef8333](https://github.com/actions/download-artifact/commit/9000827ccba6bdab643e8b6fd33ac0654aef8333) |
| actions/upload-pages-artifact | v5.0.1 | [184611a949513b20f61dfa428290541c8711cfdf](https://github.com/actions/upload-pages-artifact/commit/184611a949513b20f61dfa428290541c8711cfdf) |
| actions/deploy-pages | v5.0.1 | [368f82528645a54fb793d4d04e342629a3f51346](https://github.com/actions/deploy-pages/commit/368f82528645a54fb793d4d04e342629a3f51346) |

The update workflow pins
`kdominic89/sourcefield/.github/workflows/generate.yml@d37833bdb0d7b23127aed065c83fbe8e8c345ee5`.
That reference equals `sourcefield.lock.json` and selects the source of immutable `v0.2.0`.
Shared `scripts/check_pin.py` validates the lock/update-workflow agreement; the reusable workflow
checks its own executing source identity as well. The validation workflow checks out shared tooling
at that same SHA, verifies the lock/update-workflow agreement, and uses the released CLI/runtime pair
for consumer tests and an isolated offline candidate. Its job has read-only repository permissions.

See GitHub's [reusable workflow guidance](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
for literal SHA references. Pinning preserves selected identity; review job permissions and behavior
when adopting a different release.
