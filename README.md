# VidBook — Release

Release artifacts for the **VidBook** project by Sejuta Karya.

Source lives in the main repositories (`guestbook-app`, `guestbook-frontend`, `guestbook-backend`). This repository only hosts packaged builds.

## Downloads

| Version | Platform | Asset |
|---|---|---|
| 1.0.0 (build 5) | Android | `vidbook-1.0.0.apk` |

Grab them from the [Releases](../../releases) page.

## Build details — 1.0.0 (build 4)

| Field | Value |
|---|---|
| `versionName` | 1.0.0 |
| `versionCode` | 5 |
| `applicationId` | `id.co.sejutakarya.guestbook` |
| Application label | VidBook |
| minSdk / targetSdk | 26 / 36 |
| ABIs | arm64-v8a, armeabi-v7a, x86_64 |
| Signing | release keystore (PT Karya Inti Global) |
| SHA-256 | `E51D63A2DB4B700EB5BF4A0070E896637B9CE4B31C9D19ABBA735461E8332901` |

The `applicationId` is intentionally unchanged, so this build installs over an existing Guestbook install and keeps its data. Operators should still export their recordings before switching, because uninstalling the app clears its private storage.

## Why the APK is not in the tree

GitHub rejects any single file above 100 MB, and the fat APK is roughly 150 MB. Binaries are attached to each release instead; `.gitignore` keeps them out of git.

## License

Proprietary — © Sejuta Karya.
