# Changelog

## [0.3.4] - 2026-12-08

### Fixed

- Push, schedule and release jobs run on the organization's AWS CodeBuild runners while the repository variable `BUILD_ON_CODEBUILD` is `true`; pull-request and merge-queue jobs stay on GitHub's runners. (#13)
- Give public Make agents current published module discovery and safe order/demand migration guidance while preserving production-only connections. (#16)

## [0.3.2] - 2026-11-19

### Fixed

- Synchronize public agent plugins with reviewed source. (#9)

## [0.3.1] - 2026-11-19

### Fixed

- Prepare public Make plugin validation for the production Cognito pool migration while requiring fresh release evidence. (#7)
- Align connection guidance and tester documentation with the qualified profile and fresh-connection cutover. (#7)
- Synchronize public agent plugins with reviewed source. (#8)

## [0.3.0] - 2026-11-18

### Added

- Publish the production-only Make agent plugin with its installation invitation, verified release provenance and complete module catalog. (#6)

## [0.2.0] - 2026-11-18

### Added

- Introduce the production-only Arda Cards Operations plugin and marketplace, with validated releases and customer setup guidance. (#1)
- Prepare a production-only Make integration plugin, customer guide and publication-aware validation without exposing it before the app is ready. (#5)

### Fixed

- Use client-specific browser authorization instructions for existing direct Arda connections in Claude Code and Codex. (#5)

### Previously unreleased

- Prepare the production-only Arda Cards Operations plugin and customer setup guidance.
- Check marketplace code with CodeQL and maintain dependency updates.
