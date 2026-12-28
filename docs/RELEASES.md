# Releases

Versions follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). They cover the `mcpcd` command
line, its environment variables, the configuration file schema, the agent-facing MCP tools, the admin API and the Helm
chart values; before 1.0.0, a minor release may change any of them.

[release-please](https://github.com/googleapis/release-please) keeps a release pull request open whenever `main` has
unreleased `feat` or `fix` changes, with the next version and its [changelog](../CHANGELOG.md) entries. Merging it tags
the version and creates a draft GitHub release. GoReleaser uploads the binaries to that draft and the workflow adds
their provenance bundle. It builds the versioned image from the same binaries and pushes the Helm chart. Once all
three are signed and attested, the workflow publishes the draft and advances the image's `latest`, major and minor
tags to the signed image digest.

A maintainer merges the release pull request, except when its changelog lists a `fix(security):` entry under Bug Fixes
and its version is the next patch of the latest published release. In that case it merges itself once checks pass.
Drafts do not count as published releases, and a minor or major release still waits for a maintainer.

If a job fails, use **Re-run failed jobs** on the original Actions run, rather than **Re-run all jobs**. This reuses the
release-please job's draft and tag: partially uploaded assets are replaced when the binaries job retries. If the
release is already public and only image tag promotion failed, retry that job without rebuilding the release.
Resolve failed releases before merging the next release pull request. After the first successful draft-to-published
release, a repository maintainer can enable immutable releases in GitHub settings.

Renovate checks for updates daily. Vulnerability fixes and Go patch releases are grouped into one `fix(security):`
pull request as soon as they are published and merged once checks pass, which releases them as above. Base image
updates (`fix(deps):`) reach the next release; other dependency updates (`chore(deps):`, `ci(deps):`) are merged
without a release.
