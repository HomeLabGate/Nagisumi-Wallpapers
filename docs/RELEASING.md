# Pack release compatibility

Keep `app.nagisumi.wallpapers`, its published Android contracts and the existing Nagisumi
suite signer. Keep release version codes strictly increasing for subsequent APKs.
Do not generate a replacement key, commit a key/passphrase, or copy signing secrets
into GitHub Actions.

The optional original signing hook reads four values from the git-ignored local file
`keystore/keystore.properties` (`storeFile`, `storePassword`, `keyAlias`, and
`keyPassword`). For CI/downloadable source keep that file absent; unsigned release
artifacts are checks only, not installation updates. An owner-controlled signed build
must use the same release certificate as the published Nagisumi pack.

Do not replace the existing v0.1.0 release asset. A new official release goes through
the parent suite integration and catalog pipeline. For a future pack version X.Y.Z the
canonical unified asset name remains `nagisumi-wallpapers-X.Y.Z-universal-release.apk`;
the parent catalog stores the matching package ID, version, size, SHA-256 and cert
fingerprint. The launcher v0.1.0 only fetches filenames attached to the same GitHub
release as its catalog. A standalone GitHub release alone is not a launcher update.
