# Maintenance

Edit personal content, technology affinities, interests, setup, collection policy, and layout in
`config/profile.toml`. Shared doka-labs project and NuGet facts belong in
`doka-labs/.github:config/organization.toml`. The remote import brings those facts into this
profile's own presentation. Edit neither generated artifacts nor managed README sections as the
content source.

## Content refresh

Keep Dominic K.'s approved identity and personal voice, all 44 technology definitions, and their
15 doka-labs affinities unless a deliberate content change is reviewed. The 15 canonical
technology bindings must continue to match local labels/categories. When doka-labs publishes a
technology that this profile already defines, add its binding together with a new import capture. Layout overrides use full
stable graph IDs; remove obsolete overrides when removing a project. A new project should not move
existing authored anchors or silently replace approved copy. Update `presentation.curves` alongside
the corresponding project IDs. Keep the 14 personal hub markers independent of repository counts.

Keep canonical maintainer attribution accurate. When a maintainer is supplied, its role must be
nonempty after trimming whitespace; do not invent or silently drop that attribution. The same
admission rule applies to retained archives from older generators. Omitted optional maintainer
attribution is valid; supplied attribution requires a nonblank role. Inspect history before upgrading
instead of silently rewriting or discarding an archive.

Private-project labels, summaries, stacks, and connection purposes are public abstractions. Review edits for disclosure
and keep them unlinked. NuGet discovery stays inside the configured owner and package families.
Versions and counts are collected observations; do not copy dated values into permanent prose.
Adding a new family requires canonical content changes. Existing-family publication can be discovered
automatically without inventing unpublished package identities.

Keep release policy opt-ins in the organization manifest. Each project's release policy and build
properties determine its active majors and framework targets. Check the package sources when a
card reports mixed, partial or missing versions. Never add a guessed version link. Review planned
entries separately from published packages when a new family starts shipping.

Select `--readme README.md` or the candidate tool's `--readmes '["README.md"]'` explicitly. Retain
one complete Projects marker pair and one complete packages marker pair. The generated table keeps
approved stack text and canonical row order; authored content outside the markers remains separate.
See [Setup](SETUP.md) for preview in a new external directory.

Run consumer tests, the shared artifact validator, and actual-browser inspection. Check both themes,
static rendering, README/mobile readability, source status, all retained history, pause, reduced
motion, and accessible links. Use the matching installation rather than compiling copied generator
code here. Review browser evidence as well as command results.

## Imports, collection, and history

Online refresh resolves the required remote manifest at one commit and records its exact bytes and
digest. A failed required import stops generation independently of observation fallback. Never replace
the actual canonical manifest with a personal-derived extraction to make composition pass.

Keep both observation snapshots, import captures, and generation records tracked. The wrapper
selects `--fallback-snapshot assets/source-snapshot.json`. Offline preview and locked replay preserve
an existing source capture byte for byte, including its date, source statuses, and approved facts.
The effective rendering input is separate in `assets/render-snapshot.json`: offline Preview is
undated and applies current private-count policy there. Previously approved raw observations may
retain a prior aggregate while current rendering omits it. Locked replay reuses the recorded effective
input rather than today's credential selection.

Generation-record envelope schema 2 binds six fixed inputs, including both snapshots. Only envelope
schema 2 is supported; older generator records require regeneration with the matching pair.
Validation diagnostics distinguish record schema, generator identity, authored-input drift, and
capture corruption. After an implementation upgrade, regenerate with the matching pair before
validating or replaying.

Missing offline/replay observations or required import captures fail without seed substitution.
A first online refresh may collect without prior observations or the authoring seed; malformed existing
captures, unsupported snapshot schemas, and filesystem errors remain fatal. `config/offline-snapshot.json`
serves initial direct native offline authoring. A Preview seed or undated observation cannot serve
as live fallback evidence.

Strict live failures stop publication. Investigate the named incomplete source, limits, credentials,
or trust configuration instead of deleting warnings or labeling old data live. The optional private
aggregate retains the intent/token separation in [Privacy](PRIVACY.md). Missing optional caller
credentials warn and continue public collection; actual required public-source failures still fail.

The current published source capture has a genuine retrieval date from its successful live refresh.
Preserve that date during offline generation. Older captures or archives may have no retrieval date;
that absence remains empty and cannot authorize live fallback. Preview never fabricates a date.

The history covers the published days since September 5, 2026. The currently indexed states and
`docs/history/timeline.json` are the retained history to protect. Offline, locked
replay, and `--no-history` preserve the indexed archives and
index byte for byte, even when the configured limit is lowered. Allowed live history updates apply
`history_daily_days = 90` and `history_limit = 1024`, including when the current semantic hash is
already archived. Older full snapshots become weekly, but the daily record in the timeline is
permanent. It contains the names of all projects. Follow the upstream operations guide to withdraw one.

## Repository captions

The personal account domain uses `repository_caption = { source = "owner-repositories" }`.
It describes the observed account totals without changing the selected project circles. The private
part consumes only an already approved owned aggregate; normal policy keeps it unavailable rather
than displaying zero. Keep `collect_private_repository_count=false` and the existing manual/variable
intent plus optional `PROFILE_TOKEN` wiring. See [Privacy](PRIVACY.md).

Doka owns `repository_caption = { source = "selected-projects" }` in its canonical manifest.
The same setting reaches both profiles through their existing imports. RelationalLab remains
private-abstract and unlinked; selected project totals are independent from account-wide observations.
Caption text and its SVG accessible label agree. Edit organization wording at its canonical source
and refresh normally; no further generator release is needed for supported caption changes.

Offline generation reuses the captured canonical version; a normal online refresh resolves `main`
again. An offline preview explicitly supplied with `--private-counts` and a nonempty `PROFILE_TOKEN`
can retain the previously approved aggregate without new collection. Without that credential, the
explicit request warns and continues public-only. Locked replay uses its recorded effective input, even
when today's private collection policy is off. Preview is not new live evidence.

## Generator upgrades

Obtain a new authenticated lock from an actual reviewed immutable release. Use its source revision's
`scripts/check_pin.py --prepare` with the new lock, current update workflow, and a new external review
directory. Inspect the prepared lock and workflow together, and update the validation workflow's
tool checkout and identity checks to that same source SHA. Review [Action pins](ACTION-PINS.md).

Reuse one matching authenticated installation across both profile repositories. Bootstrap only when
that released pair is unavailable, then verify candidates and replay boundaries before adopting the change.
Update the exact reusable-workflow allowlist entry only when the repository policy requires it.
Ordinary profile refreshes do not upgrade the generator. Do not substitute a development
version, fabricated archive digest, or old release for the selected implementation.

Raw runtime verification precedes profile-specific HTML, favicon, and webmanifest projection. The
deployed manifest retains source identity and records projected output digests. Do not hand-edit
runtime files or claim every deployed byte is identical to the raw bundle. Generator, renderer,
collector, runtime, and release implementation changes belong upstream.

A pin-only upgrade can retain the existing capture until the next live update. A layout that
references new imported projects needs those projects in the tracked capture before offline
validation. Publish the compatible organization manifest first, then generate a strict live
candidate from the reviewed personal configuration. Use `--no-history` for the migration to
preserve the current archives. Validate and apply the complete owned set with the matching
publisher. Check offline generation and locked replay before committing. Never hand-edit the
capture or publish an offline Preview as a live update.

## Publication and recovery

Keep cron `17 3 * * *`, explicit single-README selection, and serialized publication. Upload the
complete Pages artifact before repository mutation. Check the expected source HEAD before applying
owned files. Deployment must depend on successful publication of the same candidate. Inspect a
stale revision or push conflict and generate from the correct source before retrying publication.

If repository publication succeeded but deployment failed, retry deployment of the saved artifact
identity only while the published commit is still the default branch head. Once the branch moves,
run a fresh update. Verify the served page after the
deployment; a local test result does not certify hosted publication.

Keep original working files, matching runtime, captured history, and recovery material outside the
repository under suitable access control. For interrupted generation, preserve the transaction
journal, confirm no writer remains, and follow the reviewed upstream recovery procedure with the
exact abandoned lock token. Do not delete locks blindly or mix old runtime with new state.
Restore the complete matching configuration, data, history index, and runtime set, then validate it.
Include the retained source snapshot, effective render snapshot, and matching generation record.
Actions artifacts are temporary copies; retain recovery evidence separately when it must survive
artifact expiration.

Sourcefield v0.2.0 rejects the project connections, the daily history and its larger limit.
A rollback must restore the complete compatible revision and matched installation, including captures,
outputs, ownership, and history. Pin a remote `main` import to a compatible older manifest before an
old generator's next online refresh. Changing only the release lock is insufficient.
