# Primary sources

Reviewed on December 31, 2026 against the actual published Sourcefield v0.3.0 source,
matched authenticated installation, current public canonical manifest and preserved personal
authorship/history. Contracts and actual test evidence remain separate; see [Validation](VALIDATION-REPORT.md).

## Consumer contracts

The upstream links below select the exact `source_commit` in the authenticated consumer lock.
The manifest link identifies the organization revision reviewed for this migration.

| Contract | Primary source |
| --- | --- |
| Matched CLI/browser assets, authenticated installation, caller/private-count wiring, and publication | [Sourcefield distribution](https://github.com/kdominic89/sourcefield/blob/c51beca58960549e3f05001dcc6afe998d1780bf/docs/distribution.md) |
| Explicit destinations, validation, offline/locked replay, migration, history, and recovery | [Sourcefield operations](https://github.com/kdominic89/sourcefield/blob/c51beca58960549e3f05001dcc6afe998d1780bf/docs/operations.md) |
| Native lifecycle, actual-browser gates, and limits of mocked wrapper checks | [Sourcefield verification](https://github.com/kdominic89/sourcefield/blob/c51beca58960549e3f05001dcc6afe998d1780bf/docs/verification.md) |
| Remote imports, canonical order, shared technology bindings, local affinities, and stack text | [Sourcefield configuration](https://github.com/kdominic89/sourcefield/blob/c51beca58960549e3f05001dcc6afe998d1780bf/docs/configuration.md) |
| Layered project motifs and animation | [Sourcefield icons](https://github.com/kdominic89/sourcefield/blob/c51beca58960549e3f05001dcc6afe998d1780bf/docs/icons.md) |
| Active majors, stable versions, framework targets and adaptive cards | [Sourcefield release lines](https://github.com/kdominic89/sourcefield/blob/c51beca58960549e3f05001dcc6afe998d1780bf/docs/families.md#release-lines) |
| Caller-owned schedule, permissions, checked publication, and deployment order | [Sourcefield consumer template](https://github.com/kdominic89/sourcefield/blob/c51beca58960549e3f05001dcc6afe998d1780bf/docs/consumer-workflow.yml.template) |
| CLI/runtime and input trust boundaries | [Sourcefield security policy](https://github.com/kdominic89/sourcefield/blob/c51beca58960549e3f05001dcc6afe998d1780bf/SECURITY.md) |
| Personal root README placement | [GitHub profile README](https://docs.github.com/en/account-and-profile/how-tos/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme) |
| Typed reusable-workflow inputs, named secrets, and SHA references | [GitHub reusable workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) |
| Selected Actions/reusable-workflow policy | [GitHub Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) |
| Pages artifacts and deployment jobs | [GitHub Pages custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) |
| Public contributions and owned private repository aggregate | [GitHub GraphQL User](https://docs.github.com/en/graphql/reference/objects#user) |
| NuGet owner/family discovery, prereleases, and pagination | [NuGet SearchQueryService](https://learn.microsoft.com/en-us/nuget/api/search-query-service-resource) |
| Published package versions | [NuGet PackageBaseAddress](https://learn.microsoft.com/en-us/nuget/api/package-base-address-resource) |

## Authored facts and captured inputs

Dominic K.'s identity, headline, professional context, hardware capacity, interests, memberships,
private-project abstractions, and technology affinities are owner-approved facts in
`config/profile.toml`. They are not inferred from package metadata or private source.

Shared organization facts come from the actual public
[doka-labs canonical manifest](https://github.com/doka-labs/.github/blob/0f64eb32f07c3e19ab94085325844c90a657b5d2/config/organization.toml).
The migration used commit
`0f64eb32f07c3e19ab94085325844c90a657b5d2`, with manifest SHA-256
`61436d36b43123df1f2f357905627365cf149067f0f8208d4a8bc1fdc36096e0`.
Each later refresh resolves `main` again. See [the retained capture](assets/import-capture.json)
for the current commit, exact manifest bytes and digest. Keep the organization manifest as
the source of shared project facts.

Canonical content includes the SafeMigrations orbital motif and
[SQL Server adapter](https://www.nuget.org/packages/Doka.EntityFrameworkCore.SafeMigrations.SqlServer/).
Registry package URLs identify publication; dated version/count observations do not establish a
permanent current version. The
[official SQL Server version list](https://api.nuget.org/v3-flatcontainer/doka.entityframeworkcore.safemigrations.sqlserver/index.json)
is the version source. Versions belong in collected observations rather than authored stack text.

The initial 24 legacy archives used for migration were captured from published history. The original local
working index was empty; its existence does not prove those archives were stored locally. Keep that
provenance distinction in migration and recovery evidence. The upgrade to v0.3.0 added earlier days
from the committed `profile-state.json` revisions of this repository with `import-history`.

Official Action identities are recorded in [Action pins](ACTION-PINS.md). The consumer's own
configuration and local checks are described in [Architecture](ARCHITECTURE.md) and
[Maintenance](MAINTAINING.md).
