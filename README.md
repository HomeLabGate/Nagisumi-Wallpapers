# Nagisumi Wallpapers

Standalone Android source for the Nagisumi wallpapers pack. Extracted without private assets,
signing material, or Git history from [Nagisumi v0.1.0](https://github.com/HomeLabGate/Nagisumi/tree/v0.1.0).
This checkout now carries the v0.1.3 suite source. `SOURCE_COMMIT` identifies the synchronized revision.

The Modern and Traditional collections stay separate. The signature-protected provider contract stays `content://app.nagisumi.wallpapers.provider/wallpapers`; debug uses `app.nagisumi.permission.SUITE` and release uses `app.nagisumi.permission.SUITE_RELEASE`. Both use signature-level protection.

## Build

Use JDK 21 and Android SDK Platform 37.2. With the Android SDK installed and configured:

```sh
./gradlew :packs:wallpapers:assembleDebug :packs:wallpapers:lintDebug :packs:wallpapers:testDebugUnitTest
./gradlew :packs:wallpapers:assembleRelease
```

The upstream test task may have no tests for a given pack. Debug builds use package
`app.nagisumi.wallpapers.debug`; production uses `app.nagisumi.wallpapers` with the original
suite version (`0.1.3`, code `13`). The second command builds an **unsigned** release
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
