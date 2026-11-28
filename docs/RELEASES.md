# Releases

Versions follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). They cover the `mcpcd` command
line, its environment variables, the configuration file schema, the agent-facing MCP tools, the admin API and the Helm
chart values; before 1.0.0, a minor release may change any of them.

[release-please](https://github.com/googleapis/release-please) keeps a release pull request open whenever `main` has
unreleased `feat` or `fix` changes, with the next version and its [changelog](../CHANGELOG.md) entries. Merging it tags
the version and publishes the release, then GoReleaser attaches the binaries, and the image and Helm chart follow, all
signed and attested.

A maintainer merges the release pull request, except for security fixes: when a `fix(security):` commit reaches `main`
and the release pull request is a patch release, it merges itself once checks pass. If unreleased features have already
made it a minor release, it waits for a maintainer.

Renovate checks for updates daily. Vulnerability fixes and Go patch releases are grouped into one `fix(security):`
pull request as soon as they are published and merged once checks pass, which releases them as above. Base image
updates (`fix(deps):`) reach the next release; other dependency updates (`chore(deps):`, `ci(deps):`) are merged
without a release.
