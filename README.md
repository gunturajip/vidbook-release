# VidBook — Release

Release artifacts for the **VidBook** project by Sejuta Karya.

Source lives in the main repositories (`guestbook-app`, `guestbook-frontend`, `guestbook-backend`). This repository only hosts packaged builds.

## Downloads

| Version | Platform | Asset |
|---|---|---|
| 1.0.0 (build 4) | Android | `vidbook-1.0.0.apk` |

Grab them from the [Releases](../../releases) page.

## Build details — 1.0.0 (build 4)

| Field | Value |
|---|---|
| `versionName` | 1.0.0 |
| `versionCode` | 4 |
| `applicationId` | `id.co.sejutakarya.guestbook` |
| Application label | VidBook |
| minSdk / targetSdk | 26 / 36 |
| ABIs | arm64-v8a, armeabi-v7a, x86_64 |
| Signing | release keystore (PT Karya Inti Global) |
| SHA-256 | `51F0F73A703091817436881A066067765244A851CB0D385981037D353A510FBF` |

The `applicationId` is intentionally unchanged, so this build installs over an existing Guestbook install and keeps its data. Operators should still export their recordings before switching, because uninstalling the app clears its private storage.

## Why the APK is not in the tree

GitHub rejects any single file above 100 MB, and the fat APK is roughly 150 MB. Binaries are attached to each release instead; `.gitignore` keeps them out of git.

## License

Proprietary — © Sejuta Karya.
