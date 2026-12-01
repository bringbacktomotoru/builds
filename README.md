# Tomotoru Android Builds

Download the Android APKs from [Releases](https://github.com/bringbacktomotoru/builds/releases). The [v0.3.0 release](https://github.com/bringbacktomotoru/builds/releases/tag/v0.3.0) contains both revival editions. This repository hosts the build workflows and release archive for the [Tomotoru preservation project](https://github.com/bringbacktomotoru).

| APK | Purpose |
| --- | --- |
| **Offline** (`tomotoru-offline.apk`) | The [server](https://github.com/bringbacktomotoru/offline) is built into the app. You can play without Internet or a separate server. Progress is saved on your device. |
| **Official Online** (`tomotoru-online.apk`) | Connects over the Internet to the server run by this project's maintainer. The server must be available to play, and it stores your progress. |
| **Original** (`tomotoru-v1.0.4-original.apk`) | The unmodified CyberStep Android client, version 1.0.4, kept for preservation and rebuilding. It is neither revival edition. |

For a self-hosted [Tomoserver](https://github.com/bringbacktomotoru/server), use the [build tools](https://github.com/bringbacktomotoru/tools#build-apks) to make a custom APK. The `online-test` build is for testing with a local server.

## Android installation warnings

Android may show a notice when you install an APK from outside Google Play or when an app was made for an older version of Android. That notice alone doesn't mean the app contains malware. If Google Play Protect explicitly says the app is harmful, don't install it.

Use the project's official release downloads and compare your APK's SHA-256 with `SHA256SUMS.txt` from the same release. To verify an entire release, put all its assets in one directory and run `sha256sum --check SHA256SUMS.txt` there. See [Installing APKs](https://github.com/bringbacktomotoru/game/wiki/Installing-APKs) for verification steps and signing details.

The project is setting up a consistent signing key for future revival releases. Older APKs may have a different signing certificate, which can prevent an in-place update. Uninstalling removes local data, including offline saves.

## Release archive

- See the [changelog](CHANGELOG.md) for archived release contents and the [release guide](RELEASING.md) for how new releases are built and published.
- [v0.0.1](https://github.com/bringbacktomotoru/builds/releases/tag/v0.0.1) contains the [pinned base APK](https://github.com/bringbacktomotoru/builds/releases/download/v0.0.1/tomotoru-v1.0.4-original.apk) and binary asset archive. The base APK SHA-256 is `e457b42783e245677cdf775fa161a5a54aefaaf788d1c73dcd67470f67fa831b`.
- [v0.3.0](https://github.com/bringbacktomotoru/builds/releases/tag/v0.3.0) contains the original and both patched APKs.

The archived releases preserve every asset and checksum manifest from the original releases in [game](https://github.com/bringbacktomotoru/game). The release notes record their original publication dates, authors, and source commits.

## Build and publish

The [Build Android APKs workflow](https://github.com/bringbacktomotoru/builds/actions/workflows/build.yml) checks out the current `main` of [Tomotoru Tools](https://github.com/bringbacktomotoru/tools) and resolves the embedded [offline server](https://github.com/bringbacktomotoru/offline) to its current `main` as well. Both compiled revisions are captured together in each run summary and in `source-revisions.txt` on release candidates, test artifacts, and releases. All APK variants are built in one job from this single source snapshot. The optional upstream event repository and commit are recorded separately as trigger metadata, not as compiled sources.

- **Check a change:** Push to `main` or open a pull request to exercise all five build modes. These runs use a temporary signing key and `https://example.com` for the online release variant.
- **Build after upstream changes:** Dispatch `upstream-changed` from `tools`, `offline`, or `server` to this repository with `client_payload.repo` set to the full repository name and `client_payload.sha` to the triggering 40-character commit SHA. The workflow accepts only `bringbacktomotoru/tools`, `bringbacktomotoru/offline`, or `bringbacktomotoru/server`, records the validated event metadata separately, and rebuilds against current tools/offline `main`. The online server is not checked out or compiled by this workflow.
- **Build without publishing:** Run the workflow from the **Actions** tab or use `gh workflow run build.yml --ref main`. The `release-apks` artifact contains the APKs and checksum manifest; the debug APKs are separately available as `offline-test` and `online-test`. An optional `online_url` dispatch input overrides the repository setting.
- **Publish a release:** Push a new annotated `v*` tag from a tested build commit. The workflow adds APK selection notes, includes the tag annotation, and records the tools and offline commits. Tagged releases require the repository's `ONLINE_SERVER_URL` secret for the maintained service. The archived `v0.0.1` and `v0.3.0` tags are excluded from the release trigger and remain preserved with their original APKs and checksum manifests.

For example, to publish a new version from the current commit:

```sh
git tag -a v0.4.0 -m "Describe the changes in this release"
git push origin refs/tags/v0.4.0
```

### GitHub Actions secrets

Configure these in **bringbacktomotoru/builds → Settings → Secrets and variables → Actions**:

| Secret | Purpose |
| --- | --- |
| `ONLINE_SERVER_URL` | Address of the maintained service. A tagged release fails if this secret is missing. A manual build can use the `online_url` override for a custom server and skips the online APK if no address is set. |
| `SIGNING_KEYSTORE_B64` | Base64-encoded signing keystore. Use the same key as the prior patched APKs to support in-place Android updates. Without it, each patched APK is signed with a temporary key. |
| `SIGNING_KS_PASS` | Keystore password; defaults to `android` for the temporary key. |
| `SIGNING_KEY_PASS` | Signing key password; defaults to `android` for the temporary key. |
| `SIGNING_KEY_ALIAS` | Signing key alias; defaults to `tomotoru`. |

### Rebuild a version locally

For an exact historical rebuild, use the revisions recorded in the release's `source-revisions.txt` (the original releases remain archived with their APKs and checksum manifests). For a new build, the workflow intentionally follows upstream `main` rather than pinning a tools commit. Use Python 3.12, OpenJDK 17, and the Android packages listed in the workflow. The [tools README](https://github.com/bringbacktomotoru/tools#readme) explains the build commands, keystore options, and local requirements.

```sh
git clone --recurse-submodules https://github.com/bringbacktomotoru/tools.git
cd tools
git checkout --detach "$TOOLS_REVISION"
git submodule update --init --recursive
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -e .
tomotoru-fetch-base
tomotoru-build --mode offline -o dist/tomotoru-offline.apk
```

To reproduce a signed online or offline release, use the same signing key, Android and Python tool versions, and server URL for the online variant. The pinned tools commit and verified base APK identify the source inputs; a fresh temporary key changes the patched APK bytes.
