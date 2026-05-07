# SparkAmp Releases

Public distribution for **SparkAmp**, a Winamp-form-factor cloud music player by [Arcus Foundry](https://arcusfoundry.com).

Source code is hosted privately. This repository carries the public install instructions, the release changelog, and downloadable Android packages.

## Install the PWA (recommended)

The progressive web app at **[sparkamp.sparkbase.dev](https://sparkamp.sparkbase.dev/)** is the primary distribution. Nothing to download.

| Platform | How |
| - | - |
| Windows / macOS / Linux | Open the URL in Chrome, Edge, or Brave. Address-bar install icon (or browser menu) → "Install SparkAmp". |
| Android | Open the URL in Chrome. Menu → "Install app" or "Add to Home screen". |
| iOS / iPadOS | Open the URL in Safari. Share → "Add to Home Screen". |

The PWA works offline once first loaded, supports OS-level media keys, and gets updates automatically on next launch.

## Android (APK)

Sideloaded `.apk` builds are published as GitHub Releases on this repository. See the [Releases tab](https://github.com/arcusfoundry/sparkamp-releases/releases) for the latest version. APKs are signed; verify the SHA-256 against the release notes before installing.

Play Store distribution is planned but not yet active.

## iOS (App Store)

iOS uses the PWA path above. There is no separate App Store binary at this time.

## Connecting to OneDrive

SparkAmp streams audio directly from your Microsoft 365 OneDrive (personal or business) using delegated Microsoft Graph permissions. Sign in via the SIGN IN button in the player. Tokens are stored locally in your browser and never leave your device. SparkAmp does not operate any backend service.

Supported scopes: `User.Read`, `Files.Read`, `Files.Read.All`, `offline_access`.

## Codec support

The audio engine is [Symphonia](https://github.com/pdeljanov/Symphonia) compiled to WebAssembly. Out of the box: MP3, AAC, FLAC, ALAC, Vorbis, Opus, WAV, AIFF, plus their typical container formats (MP4, OGG, MKV, RIFF, CAF).

## Privacy

SparkAmp is client-only. No telemetry, no analytics, no server. All cloud requests go directly from your browser to Microsoft Graph. Local playlist state is persisted to your browser's IndexedDB.

## Issues and feature requests

[Open an issue](https://github.com/arcusfoundry/sparkamp-releases/issues) on this repository. Source-side issues are triaged internally; please file user-facing bugs and feature requests here.

## License

Distribution license terms will be attached to each release. Source license forthcoming.
