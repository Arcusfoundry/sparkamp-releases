# Changelog

All notable user-facing changes to SparkAmp.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [v0.1.0-alpha] - 2026-05-07

### Added
- First public sideload-capable Android build (TWA wrapping the PWA).
- Signed APK + AAB published as GitHub Release assets.
- Digital asset links published at `https://sparkamp.sparkbase.dev/.well-known/assetlinks.json` so the Android system verifies the binding and runs the app fullscreen.
- PWA distribution at https://sparkamp.sparkbase.dev/ with offline-capable install on Windows, macOS, Linux, Android, iOS.
- OneDrive integration via Microsoft Graph (personal + work/school accounts).
- Streaming playback via Graph signed URLs (no full-file downloads).
- IndexedDB persistence of playlist, current track, shuffle, repeat, volume, and balance.
- Bulk-add tracks from any OneDrive folder (shallow + recursive walk).

### Known limitations
- APK signing key is ephemeral; future v0.1.x.y APKs require uninstall + reinstall to upgrade.
- 10-band EQ panel is a placeholder (slated for v0.2.0).
- Library cache (Artist/Album/Song traversal) is a placeholder (slated for v0.2.0).

## [Unreleased]

### Pending for v0.2.0
- Stable signing key via repo secret (so APK updates work without uninstall).
- 10-band parametric equalizer wired to BiquadFilterNode chain.
- Cached OneDrive library index for instant traversal.

[v0.1.0-alpha]: https://github.com/arcusfoundry/sparkamp-releases/releases/tag/v0.1.0-alpha
[Unreleased]: https://github.com/arcusfoundry/sparkamp-releases/compare/v0.1.0-alpha...HEAD
