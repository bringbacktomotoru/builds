# Changelog

All notable changes to this project are documented in this file.

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v0.5.2] - 2026-12-22

### Changed

- Pointed the official online APK at the new `tomoserver.clysnelzum.workers.dev` server endpoint.

## [v0.5.1] - 2026-12-22

### Fixed

- Seated eyes flush against head curvature across all 11 Sanrio characters (with higher head tessellation `20x32` and face-bone locking), regenerated curated character `.mdl`/`.pm` assets in `5-0109.sxr`.
- Refined Keroppi eye globes and eyelids.
- Matching texture pack updates in [`bringbacktomotoru/textures`](https://github.com/bringbacktomotoru/textures/commit/c1f2fb4).
- Updated `tomoserver.pages.dev` live deployment and package manifest (`pkg.json`) to match the v0.5.1 SXR bundles.

## [v0.5.0] - 2026-12-22

### Added

- 3D character body/hand meshes, alternate costumes, and textures across 11 Sanrio characters (with v3 rigging fixes for head crown closure, joint blending, and sitting pose deformation) injected into `5-0109.sxr` (344 total curated assets).
- 25 custom 3D furniture models and matching furniture icons.
- Panel Mission images (`100`–`102`) and regenerated UI art sources/assets.
- Blender asset converter (`tools/assets/blender_convert.py`) for OBJ/GLB round-trips, plus companion texture pack updates in [`bringbacktomotoru/textures`](https://github.com/bringbacktomotoru/textures/commit/27e195e).
- Optional Android HTTPS relay (`--android-https-relay` / `OnlineRelay.java`) and screenshot helper support.
- `PAT_COSTUME` state machine with cooldown, power/mood/health progression, and matching regression tests on both embedded offline and online servers.

### Fixed

- Clamped minimum furniture raytest hitbox size in `262.sk` and guarded missing furniture bone/parts lookups across room/furniture scripts.
- Aligned D1 CAS handling, IAP receipt array parsing, and gameplay parity between `offline` and `server`.
- Updated `tomoserver.pages.dev` live deployment and package manifest (`pkg.json`) to match the v0.5.0 SXR bundles.

## [v0.4.0] - 2026-12-03

### Added

- Curated Sanrio character icons, diary/slot portraits, room icons, gacha banners, menu/title icons, and furniture category icons injected into `5-0109.sxr` and registered in `main.sxr/pkg.json`.
- Smart runtime fallbacks in `130.sk`, `158.sk`, `270.sk`, and `SK3DObject.sk` routing missing 3D props, character rigs, 2D icons, BGMs, and voices to context-appropriate bundled/curated assets.
- 1-to-1 gameplay parity between the embedded offline server and online server across costume level-ups, Aurora/Happiness gacha draws, furniture production/taps, mail reward claiming, shop purchases, 9-character takeover codes, all 14 panel missions, room unlocking/buying/selling, slots, items, rentals, costume requests, motion rewards, and IAP flows.
- Added automated Android APK builds, test artifacts, and tagged GitHub release publishing.
- Documented APK editions, installation warnings, signing considerations, and build requirements.

### Changed

- Resolve build tools and the embedded offline server from their current `main` branches, recording both resolved revisions.

### Fixed

- Fixed `SHOP_BUY` and furniture reward `target_id` using room UID instead of 0-based room index.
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

[Unreleased]: https://github.com/bringbacktomotoru/builds/compare/v0.5.2...HEAD
[v0.5.2]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.5.2
[v0.5.1]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.5.1
[v0.5.0]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.5.0
[v0.4.0]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.4.0
[v0.3.0]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.3.0
[v0.0.1]: https://github.com/bringbacktomotoru/builds/releases/tag/v0.0.1
