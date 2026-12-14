# Nagisumi Wallpapers

Standalone Android source for the Nagisumi wallpapers pack. Extracted without private assets,
signing material, or Git history from [Nagisumi v0.1.0](https://github.com/HomeLabGate/Nagisumi/tree/7c51e3a584a66e52fb923a4c65fcfa292093ea0f).
The app sources and published resources match that commit byte-for-byte.

The Modern and Traditional collections stay separate. The signature-protected provider contract stays `content://app.nagisumi.wallpapers.provider/wallpapers`; debug uses `app.nagisumi.permission.SUITE` and release uses `app.nagisumi.permission.SUITE_RELEASE`. Both use signature-level protection.

## Build

Use JDK 21 and Android SDK Platform 37.2. With the Android SDK installed and configured:

```sh
./gradlew :packs:wallpapers:assembleDebug :packs:wallpapers:lintDebug :packs:wallpapers:testDebugUnitTest
./gradlew :packs:wallpapers:assembleRelease
```

The upstream test task may have no tests for a given pack. Debug builds use package
`app.nagisumi.wallpapers.debug`; production uses `app.nagisumi.wallpapers` with the original
version baseline (`0.1.0`, code `10`). The second command builds an **unsigned** release
unless the owner has configured the existing suite release key locally. See
[releasing](docs/RELEASING.md) before distributing anything.

[Get the published pack from Nagisumi Releases](https://github.com/HomeLabGate/Nagisumi/releases/latest).
The current launcher expects catalog files and matching signed APKs in that central release.

## License and artwork

Code is GPL-3.0-or-later; see [LICENSE](LICENSE), [NOTICE](NOTICE) and
[THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES.md).
Nagisumi branding and marks are not granted under the code license. The shipped pack art
derives from owner-approved artwork provided to the original project, including Gemini-assisted
artwork and original Nagisumi marks. Full-size working exports are not part of this source tree.
