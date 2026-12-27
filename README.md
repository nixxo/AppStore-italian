# App Store Italian localization fork

Italian localization fork of GrapheneOS AppStore
(`https://github.com/GrapheneOS/AppStore`), published as **App Store IT**
(application id `io.github.nixxo.gos.appstore`).

## Branches and releases

- `main` mirrors upstream and is never built.
- `ita-loc` contains the localization/build configuration and is the Weblate
  target. It is also the repository default branch.
- Release APKs are built only from commits based on exact upstream release tag
  commits.
- Increasing `modVersion` in `app/build.gradle.kts` on `ita-loc` builds, tags,
  and publishes a release. Translation updates alone do not trigger a release.
- The daily `Sync upstream and release` workflow merges new upstream release
  tags into `ita-loc` and publishes the modded release.
- `ita-loc` must remain the repository default branch; `main` remains the
  upstream mirror.

Release tags use `v<upstream>-it.<modVersion>` and APK assets are named
`AppStore-IT-<release-tag>.apk` with a matching `.sha256` checksum.
