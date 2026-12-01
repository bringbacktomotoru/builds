# Releasing

Releases are built and published by the **Build Android APKs** workflow in
`.github/workflows/build.yml`. A tagged build resolves the current `main`
revisions of `bringbacktomotoru/tools` and `bringbacktomotoru/offline`; both
compiled revisions are recorded in `source-revisions.txt`. For a historical
rebuild, use the source revisions recorded by that release.

## Before creating a tag

- Confirm the changes are ready to publish and the intended version is not
  already tagged.
- Ensure the repository Actions secrets are configured: `ONLINE_SERVER_URL`,
  `SIGNING_KEYSTORE_B64`, `SIGNING_KS_PASS`, `SIGNING_KEY_PASS`, and
  `SIGNING_KEY_ALIAS`. Never put secret values in source files or release notes.
- Test the workflow from the Actions tab if desired. Check the `release-apks`
  artifact and its `SHA256SUMS.txt`; debug APKs are uploaded separately as
  `offline-test` and `online-test`.
- The official tagged build requires `ONLINE_SERVER_URL`. Tagged builds use the
  configured signing key when present; use the same signing key as earlier
  revival APKs to allow in-place upgrades.

## Create a release

Use an annotated `v`-prefixed version tag, for example `v0.4.0`, on the tested
build commit. The workflow runs on new `v*` tags and automatically creates a
GitHub release. The archived `v0.0.1` and `v0.3.0` tags are explicitly excluded
from publishing.

```sh
git tag -a v0.4.0 -m "Describe the changes in this release"
git push origin refs/tags/v0.4.0
```

The workflow verifies the checksum manifest before publishing and attaches the
available release APKs, `SHA256SUMS.txt`, and `source-revisions.txt`. The APK
filenames are `tomotoru-v1.0.4-original.apk`, `tomotoru-offline.apk`, and
`tomotoru-online.apk` (the online APK is omitted if no server URL is configured,
which causes tagged publishing to fail). Release notes include edition
selection guidance, the tag annotation, and source revision links.

After publication, download the release assets together and verify them with:

```sh
sha256sum --check SHA256SUMS.txt
```

Do not replace the archived release assets or checksum manifest. Release
downloads and installation guidance are linked from the repository README.
