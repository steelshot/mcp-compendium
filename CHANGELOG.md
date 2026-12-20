# Changelog

## [0.4.4](https://github.com/steelshot/mcp-compendium/compare/v0.4.3...v0.4.4) (2026-12-19)


### Bug Fixes

* **deps:** update docker.io/library/alpine:3.25 docker digest to deacde4 ([#62](https://github.com/steelshot/mcp-compendium/issues/62)) ([3485770](https://github.com/steelshot/mcp-compendium/commit/34857706338a6afb13f6850f25bd7b196ee6b15d))

## [0.4.3](https://github.com/steelshot/mcp-compendium/compare/v0.4.2...v0.4.3) (2026-12-12)


### Bug Fixes

* **security:** update module golang.org/x/net to v0.64.0 [security] ([#54](https://github.com/steelshot/mcp-compendium/issues/54)) ([53fb914](https://github.com/steelshot/mcp-compendium/commit/53fb914d5140accfd9669c9c740c91fef63a730d))

## [0.4.2](https://github.com/steelshot/mcp-compendium/compare/v0.4.1...v0.4.2) (2026-12-08)


### Bug Fixes

* **deps:** update docker.io/library/alpine docker tag to v3.25 ([#50](https://github.com/steelshot/mcp-compendium/issues/50)) ([e58b2fe](https://github.com/steelshot/mcp-compendium/commit/e58b2fe0a5bcc24096f4ff3fb5d651faa8260f81))
* **security:** update go module directive to v1.27.5 ([#52](https://github.com/steelshot/mcp-compendium/issues/52)) ([2ea5a81](https://github.com/steelshot/mcp-compendium/commit/2ea5a81402c83e6a0d4eaf1a1a863748f1a151f6))

## [0.4.1](https://github.com/steelshot/mcp-compendium/compare/v0.4.0...v0.4.1) (2026-11-28)


### Bug Fixes

* **router:** declare every tool hint explicitly ([#40](https://github.com/steelshot/mcp-compendium/issues/40)) ([d2e449a](https://github.com/steelshot/mcp-compendium/commit/d2e449a648683aa17568efe7241db064a90b2996))

## [0.4.0](https://github.com/steelshot/mcp-compendium/compare/v0.3.4...v0.4.0) (2026-11-20)


### ⚠ BREAKING CHANGES

* drop the minimal image; auto-release only security fixes ([#35](https://github.com/steelshot/mcp-compendium/issues/35))

### Features

* drop the minimal image; auto-release only security fixes ([#35](https://github.com/steelshot/mcp-compendium/issues/35)) ([62c1825](https://github.com/steelshot/mcp-compendium/commit/62c1825c5a0a0fbab4a78ec58d20ab377f4f4945))

## [0.3.4](https://github.com/steelshot/mcp-compendium/compare/v0.3.3...v0.3.4) (2026-11-20)


### Bug Fixes

* **downstream:** read the closed connection's error under the lock ([#32](https://github.com/steelshot/mcp-compendium/issues/32)) ([dca759b](https://github.com/steelshot/mcp-compendium/commit/dca759b51d3542d17aab1fcb5b4d633199a0886e))

## [0.3.3](https://github.com/steelshot/mcp-compendium/compare/v0.3.2...v0.3.3) (2026-11-11)


### Bug Fixes

* **deps:** update module golang.org/x/crypto to v0.59.0 [security] ([#23](https://github.com/steelshot/mcp-compendium/issues/23)) ([249f3fc](https://github.com/steelshot/mcp-compendium/commit/249f3fc1c363f2f959a45b781021e0bb9c2f1804))

## [0.3.2](https://github.com/steelshot/mcp-compendium/compare/v0.3.1...v0.3.2) (2026-11-10)


### Bug Fixes

* **search:** match tool names on whole words ([#18](https://github.com/steelshot/mcp-compendium/issues/18)) ([b27ea65](https://github.com/steelshot/mcp-compendium/commit/b27ea65bfed5a33e2ad5de53e8451baf81716e80))

## [0.3.1](https://github.com/steelshot/mcp-compendium/compare/v0.3.0...v0.3.1) (2026-11-10)


### Bug Fixes

* **deps:** update go module directive to v1.27.4 ([#16](https://github.com/steelshot/mcp-compendium/issues/16)) ([bb8e669](https://github.com/steelshot/mcp-compendium/commit/bb8e669d1f1a2a6b68e78e8048c98c3ba69d3b63))

## [0.3.0](https://github.com/steelshot/mcp-compendium/compare/v0.2.1...v0.3.0) (2026-11-09)


### Features

* **cli:** add --ready and --wait to healthcheck ([#12](https://github.com/steelshot/mcp-compendium/issues/12)) ([98649d9](https://github.com/steelshot/mcp-compendium/commit/98649d9014792ca252f8cd1615a13fe5a9c9911f))

## [0.2.1](https://github.com/steelshot/mcp-compendium/compare/v0.2.0...v0.2.1) (2026-11-09)


### Bug Fixes

* **search:** rank tools that the query names first ([#11](https://github.com/steelshot/mcp-compendium/issues/11)) ([4584c03](https://github.com/steelshot/mcp-compendium/commit/4584c0371579631caf2bc97a99456415331545b3))

## [0.2.0](https://github.com/steelshot/mcp-compendium/compare/v0.1.0...v0.2.0) (2026-11-09)


### Features

* release macOS binaries for Apple Silicon ([#8](https://github.com/steelshot/mcp-compendium/issues/8)) ([57338ee](https://github.com/steelshot/mcp-compendium/commit/57338ee77a72d745d849f9f89a5ea3a3d4c8a1c2))

## 0.1.0 (2026-11-09)


### Features

* initial release ([#1](https://github.com/steelshot/mcp-compendium/issues/1)) ([5d17866](https://github.com/steelshot/mcp-compendium/commit/5d178664569e65e7839ebe55d780de0d2c4b0152))
