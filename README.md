# Tomotoru Android Builds

Download the Android APKs from [Releases](https://github.com/bringbacktomotoru/builds/releases). This repository hosts the build workflows and release archive for the [Tomotoru preservation project](https://github.com/bringbacktomotoru).

| APK | Purpose |
| --- | --- |
| `tomotoru-offline.apk` | Standalone play with the embedded [offline server](https://github.com/bringbacktomotoru/offline). |
| `tomotoru-online.apk` | Connects to the [server](https://github.com/bringbacktomotoru/server) configured when the APK was built. |
| `tomotoru-v1.0.4-original.apk` | An unmodified archive of CyberStep’s original Android client, version 1.0.4. |

See [Installing APKs](https://github.com/bringbacktomotoru/game/wiki/Installing-APKs) for installation and signing details. To verify an entire release, put all its assets in one directory and run `sha256sum --check SHA256SUMS.txt` there.

## Release archive

- [v0.0.1](https://github.com/bringbacktomotoru/builds/releases/tag/v0.0.1) contains the [pinned base APK](https://github.com/bringbacktomotoru/builds/releases/download/v0.0.1/tomotoru-v1.0.4-original.apk) and binary asset archive. The base APK SHA-256 is `e457b42783e245677cdf775fa161a5a54aefaaf788d1c73dcd67470f67fa831b`.
- [v0.3.0](https://github.com/bringbacktomotoru/builds/releases/tag/v0.3.0) contains the original and both patched APKs.

The archived releases preserve every asset and checksum manifest from the original releases in [game](https://github.com/bringbacktomotoru/game). The release notes record their original publication dates, authors, and source commits.
