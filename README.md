# VidBook — Release

Release artifacts for the **VidBook** product by Sejuta Karya.

## Downloads

| Version | Platform | Asset |
|---|---|---|
| 1.1.1 (build 8) | Android | `vidbook-1.1.1.apk` |
| 1.1.0 (build 7) | Android | `vidbook-1.1.0.apk` |
| 1.0.1 (build 6) | Android | `vidbook-1.0.1.apk` |
| 1.0.0 (build 5) | Android | `vidbook-1.0.0.apk` |

Grab them from the [Releases](../../releases) page.

## Build details

### 1.1.1 (build 8)

| Field | Value |
|---|---|
| `versionName` | 1.1.1 |
| `versionCode` | 8 |
| `applicationId` | `id.co.sejutakarya.guestbook` |
| Application label | VidBook |
| minSdk / targetSdk | 26 / 36 |
| ABIs | arm64-v8a, armeabi-v7a, x86_64 |
| Signing | release keystore (PT Karya Inti Global) |
| SHA-256 | `8EAB5A134F13216CA69F29B9962782F92D13541E38BD5D1C0DC697FC97D7D82F` |

Adds an in-app update check on Android: **Settings → About → Check for updates**
downloads the next APK, verifies its SHA-256 and opens Android's installer.
The About screen now shows the real app version and build number.

### 1.1.0 (build 7)

| Field | Value |
|---|---|
| `versionName` | 1.1.0 |
| `versionCode` | 7 |
| `applicationId` | `id.co.sejutakarya.guestbook` |
| Application label | VidBook |
| minSdk / targetSdk | 26 / 36 |
| ABIs | arm64-v8a, armeabi-v7a, x86_64 |
| Signing | release keystore (PT Karya Inti Global) |
| SHA-256 | `4001A53D72FBA45106A76E450C5463B082749B9F2A230426EDA218C8CADFDF4F` |

Adds an audio-only export option: pick Audio or Video per recording when
exporting, with `All audio` / `All video` shortcuts and separate
`Open Video Folder` / `Open Audio Folder` buttons.

### 1.0.1 (build 6)

| Field | Value |
|---|---|
| `versionName` | 1.0.1 |
| `versionCode` | 6 |
| `applicationId` | `id.co.sejutakarya.guestbook` |
| Application label | VidBook |
| minSdk / targetSdk | 26 / 36 |
| ABIs | arm64-v8a, armeabi-v7a, x86_64 |
| Signing | release keystore (PT Karya Inti Global) |
| SHA-256 | `D113A5ADE77C9530066D802BB2FEAC40A7B8AD71290EE98DCA7BB8CBD6000995` |

Fixes blank gallery thumbnails and compositing stalls.

### 1.0.0 (build 5)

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

First VidBook-branded build.

The `applicationId` is intentionally unchanged, so these builds install over an existing Guestbook install and keep its data. Operators should still export their recordings before switching, because uninstalling the app clears its private storage.

## Why the APK is not in the tree

GitHub rejects any single file above 100 MB, and the fat APK is roughly 150 MB. Binaries are attached to each release instead; `.gitignore` keeps them out of git.

## Why the generated source archives are empty

GitHub attaches an auto-generated "Source code (zip)" and "Source code (tar.gz)" to every release. `.gitattributes` marks everything `export-ignore`, so releases cut from this commit onward ship empty archives. The application source is not published here.

## License

Proprietary — © Sejuta Karya.
