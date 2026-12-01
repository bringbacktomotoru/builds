# Changelog

All notable changes to this project are documented in this file.

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Added automated Android APK builds, test artifacts, and tagged GitHub release publishing.
- Documented APK editions, installation warnings, signing considerations, and build requirements.

### Changed

- Resolve build tools and the embedded offline server from their current `main` branches, recording both resolved revisions.

### Fixed

- Validate upstream dispatch repository and commit metadata before rebuilding.
- Require the official online server endpoint when publishing a tagged release.

## [v0.3.0] - 2026-11-26

### Added

- Archived the original CyberStep v1.0.4 APK and the online and offline revival APKs.
- Included the release SHA-256 manifest and source-revision metadata.

## [v0.0.1] - 2026-11-26

### Added

- Archived the pinned Tomotoru v1.0.4 original APK and its binary asset archive.
- Preserved the original release checksum manifest and source attribution.

### Security

- Documented SHA-256 verification and warnings for installing APKs outside Google Play.

[Unreleased]: https://github.com/bringbacktomotoru/builds/compare/v0.3.0...HEAD
[v0.3.0]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.3.0
[v0.0.1]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.0.1
