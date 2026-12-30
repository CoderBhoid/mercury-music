<div align="center">

<img src="assets/mercury_logo_transparent.png" alt="Mercury Music logo" width="220" />

# Mercury Music

**Open-source, ad-free YouTube Music and local audio player for Android.**

Built with Kotlin, Jetpack Compose, Material 3, AndroidX Media3, dynamic AGSL shaders, synced lyrics, and offline caching. Maintained by [Sednium Technologies](https://www.sednium.com/) as a redesigned GPL-3.0 fork of [Metrolist](https://github.com/MetrolistGroup/Metrolist).

[![Latest release](https://img.shields.io/github/v/release/CoderBhoid/mercury-music?label=release&style=flat-square)](https://github.com/CoderBhoid/mercury-music/releases/latest)
[![Total downloads](https://img.shields.io/github/downloads/CoderBhoid/mercury-music/total?label=downloads&style=flat-square)](https://github.com/CoderBhoid/mercury-music/releases)
[![GitHub stars](https://img.shields.io/github/stars/CoderBhoid/mercury-music?style=flat-square)](https://github.com/CoderBhoid/mercury-music/stargazers)
[![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?style=flat-square)](https://github.com/CoderBhoid/mercury-music/releases/latest)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](LICENSE)

[Download APK](#download-and-install) · [Features](#features) · [Architecture](#architecture) · [Build from source](#build-from-source) · [FAQ](#faq) · [Agent docs](#for-ai-agents-and-contributors)

</div>

## Overview

Mercury Music (`com.sednium.mercury`) brings a custom liquid-shader player and floating glass navigation dock to the open-source YouTube Music playback base from Metrolist. It streams without ads, scans local device audio files, caches music for offline listening, and runs on Android 8.0 Oreo (API 26) and newer.

## Download and install

1. Open [Releases](https://github.com/CoderBhoid/mercury-music/releases/latest) on GitHub.
2. Download `Mercury-Music-v1.1-release.apk` (28 MB, universal build for `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`, signed with the Sednium release keystore).
3. Open the downloaded `.apk` and allow "Install unknown apps" for your browser or file manager if Android prompts you.
4. Launch Mercury Music.

The app checks `CoderBhoid/mercury-music/releases/latest` for updates automatically in `foss` and `gms` builds.

## Features

### Player UI and visuals
- **AGSL Kawarp shader background.** On Android 13+ (API 33+), `DynamicBackgroundView.kt` runs a domain-warped simplex noise `RuntimeShader` driven by the active album art palette. Older Android versions fall back to an animated orbital canvas.
- **Upper-half artwork dissolve.** `Thumbnail.kt` fills the upper portrait viewport with album artwork and fades the bottom edge into the shader background using `CompositingStrategy.Offscreen` and `BlendMode.DstIn`.
- **Orbital Dock navigation.** `AppNavigation.kt` renders a floating frosted-glass capsule dock powered by Haze 1.5.3 (`MercuryGlassModifiers.kt`).
- **Custom seekbar styles.** `MercuryPlayerSlider.kt` provides selectable player slider styles alongside Material 3 dynamic theming (`MaterialKolor`).

### Playback and offline audio
- **Media3 ExoPlayer 1.10.1.** Background playback, hardware audio offload, gapless transitions, crossfade, loudness normalization, silence skipping, AutoEq / biquad equalizer support (`eq/`), and sleep timer.
- **Offline caching and local library.** Cache streamed tracks for offline playback, scan local storage audio, read ID3 metadata, and export cached tracks (`LocalMediaScreen.kt`).
- **YouTube video downloader.** Adaptive format selector and MediaStore MP4 muxing up to 4K / 2160p (`YouTubeVideoDownloader.kt`).
- **Playlist URL importer.** Import public YouTube, YouTube Music, and Spotify playlists by URL (`PlaylistLinkImporter.kt`).
- **Hardware audio detection.** `DolbyDetector.kt` inspects `MediaCodecList`, system audio effects, and Android 13+ `Spatializer` for E-AC-3, E-AC-3 JOC (Dolby Atmos), and AC-4 decoders.

### Lyrics, sync, and integrations
- **Multi-provider synced lyrics.** `LyricsProviderRegistry.kt` supports `BetterLyrics`, `LrcLib`, `KuGou`, `Paxsenix`, `LyricsPlus`, `Zemer`, `YouTubeSubtitle`, and `YouTube`, with line timing, translation helpers, and Indic script rendering.
- **Listen Together.** Shared real-time playback sync rooms under `listentogether/`.
- **Android Auto.** Declares `com.google.android.gms.car.application` and `MediaBrowserService` in `AndroidManifest.xml`.
- **InnerTubeX extraction.** Uses `InnerTubeX` `v0.7.4` for YouTube Music catalog queries and streaming (`InnerTubeXPlayer.kt`).

## Build variants

| Flavor | Default | Google Cast | In-app updater | Notes |
| --- | --- | --- | --- | --- |
| `foss` | Yes | No | Yes | Standard GitHub Release APK |
| `gms` | No | Yes | Yes | Includes Media3 Cast and Play Services Cast framework |
| `izzy` | No | No | No | F-Droid / IzzyOnDroid compliant configuration |

## Tech stack

Exact versions come from `gradle/libs.versions.toml` and `app/build.gradle.kts`.

| Component | Version |
| --- | --- |
| Kotlin | `2.4.20` |
| JDK toolchain | `21` |
| Android Gradle Plugin | `9.4.1` |
| SDK (`min` / `target` / `compile`) | `26` / `36` / `37` |
| Jetpack Compose | `1.12.1` |
| Material 3 | `1.5.0-alpha28` |
| AndroidX Media3 | `1.10.1` |
| Hilt | `2.60.1` |
| Room | `2.8.5` |
| Coil 3 | `3.6.3` |
| Haze | `1.5.3` |
| Ktor | `3.6.0` |
| InnerTubeX | `v0.7.4` |

## Architecture

Mercury keeps upstream Metrolist's internal Kotlin namespace (`com.metrolist.music`) for clean rebasing while publishing under application ID `com.sednium.mercury`. See [docs/DECISIONS.md](docs/DECISIONS.md) for the recorded architecture decisions.

```text
mercury/
├── app/
│   ├── build.gradle.kts                     # Flavors (foss/gms/izzy), SDK 26-37, signing, dependencies
│   ├── schemas/                             # Exported Room database schemas
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml          # Permissions, MediaBrowserService, Android Auto metadata
│       │   ├── kotlin/com/metrolist/music/
│       │   │   ├── MainActivity.kt          # Root Activity, edge-to-edge layout, NavHost
│       │   │   ├── eq/                      # AutoEq lookup and biquad audio filter
│       │   │   ├── listentogether/          # Real-time shared playback rooms
│       │   │   ├── lyrics/                  # LyricsProviderRegistry and 8 lyrics providers
│       │   │   ├── playback/                # Media3 service, download util, offline cache
│       │   │   ├── ui/
│       │   │   │   ├── component/           # AppNavigation, DynamicBackgroundView, MercuryGlassModifiers, MercuryPlayerSlider
│       │   │   │   ├── player/              # Player, MiniPlayer, Thumbnail (DstIn dissolve)
│       │   │   │   └── screens/             # HomeScreen, local/LocalMediaScreen, settings/AboutScreen
│       │   │   └── utils/                   # DolbyDetector, InnerTubeXPlayer, PlaylistLinkImporter, Updater, YouTubeVideoDownloader
│       │   └── res/values/metrolist_strings.xml
│       └── test/kotlin/com/metrolist/music/ # JUnit + Robolectric unit tests
└── innertube/                               # YouTube Music API module and unit tests
```

## Build from source

### Prerequisites

- **JDK 21** (required by `jvmToolchain(21)` and `JavaVersion.VERSION_21` in `app/build.gradle.kts`)
- **Android SDK** with Platform 37 installed (`ANDROID_HOME` configured)
- **Git 2.30+**

### Commands

```bash
git clone https://github.com/CoderBhoid/mercury-music.git
cd mercury-music
chmod +x ./gradlew
./gradlew :app:assembleFossDebug
```

Debug APK output path is `app/build/outputs/apk/foss/debug/app-foss-debug.apk`. Install to a connected device over ADB:

```bash
adb install -r app/build/outputs/apk/foss/debug/app-foss-debug.apk
```

| Command | Purpose |
| --- | --- |
| `./gradlew :app:assembleFossDebug` | Build the default debug APK |
| `./gradlew :app:assembleFossRelease` | Build the minified release APK (uses `app/keystore/release.keystore` when configured) |
| `./gradlew :app:testFossDebugUnitTest` | Run `:app` unit tests |
| `./gradlew :innertube:test` | Run `:innertube` unit tests |
| `./gradlew :app:lintFossDebug` | Run Android Lint on the debug `foss` variant |

## For AI agents and contributors

- **[AGENTS.md](AGENTS.md)** (`CLAUDE.md` symlinks to it) holds concise rules, UI invariants, string-resource paths, and build/test commands for coding agents.
- **[llms.txt](llms.txt)** provides a structured plain-text index of canonical links, modules, and capabilities for LLM crawlers.
- **[CONTRIBUTING.md](CONTRIBUTING.md)** explains branch naming, PR checks, and issue reporting.
- **[SECURITY.md](SECURITY.md)** documents private vulnerability reporting.
- **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** covers community behavior expectations.
- **[docs/DECISIONS.md](docs/DECISIONS.md)** and **[docs/PERMISSION.md](docs/PERMISSION.md)** cover architecture decisions and clean-room design attribution.

## FAQ

### Is Mercury Music free and ad-free?
Yes. Mercury Music is free software under GPL-3.0 with no ads or paid tiers.

### What Android versions does Mercury Music support?
Android 8.0 Oreo (`minSdk 26`) through Android 16+ (`targetSdk 36`). The AGSL Kawarp shader runs on Android 13+ (API 33+); older devices use the orbital canvas fallback.

### Does Mercury Music support Android Auto?
Yes. `AndroidManifest.xml` configures `MediaBrowserService` and `com.google.android.gms.car.application`.

### Why does playback stop when my screen locks?
Aggressive OEM battery savers on MIUI, HyperOS, OxygenOS, and OneUI can throttle background services. Set Mercury Music battery usage to Unrestricted or Don't optimize in Android Settings.

### Why does audio stutter on some devices?
Toggle hardware audio offload under **Settings > Player** to switch between hardware offloading and software decoding.

### Why can't I import a Spotify playlist?
Only public or shared playlist URLs (`https://open.spotify.com/playlist/...`) can be fetched by `PlaylistLinkImporter.kt`.

### How is Mercury Music related to Metrolist and Obsidian Music?
Mercury Music is a GPL-3.0 fork of [Metrolist](https://github.com/MetrolistGroup/Metrolist) (`com.metrolist.music` internal namespace) with a redesigned interface inspired by [Obsidian Music](https://github.com/Varun7009/Obsidian-Music). See [docs/PERMISSION.md](docs/PERMISSION.md) for clean-room details.

## Screenshots

Verified Mercury Music v1.1 device screenshots are pending upload to `assets/screenshots/`. Older upstream images are intentionally omitted so this page reflects Mercury Music accurately.

## Credits and license

Licensed under the [GNU General Public License v3.0](LICENSE).

- **[Metrolist](https://github.com/MetrolistGroup/Metrolist)** by Mostafa Alagamy and contributors for the core YouTube Music architecture.
- **[OuterTune](https://github.com/DD3Boh/OuterTune)** and **[InnerTune](https://github.com/z-huang/InnerTune)** for the preceding open-source lineage.
- **[Obsidian Music](https://github.com/Varun7009/Obsidian-Music)** by Varun7009 for visual design inspiration.
- Key dependencies include [Jetpack Compose & Material 3](https://developer.android.com/jetpack/compose), [AndroidX Media3](https://developer.android.com/media/media3), [Haze](https://github.com/chrisbanes/haze), [Coil 3](https://coil-kt.github.io/coil/), [MaterialKolor](https://github.com/jordond/MaterialKolor), and [BetterLyrics](https://better-lyrics.boidu.dev).

## Contact

- Website: [www.sednium.com](https://www.sednium.com/)
- Maintainer: [CoderBhoid](https://github.com/CoderBhoid) ([bhoid.sednium.com](https://bhoid.sednium.com))
- Support email: [support@sednium.com](mailto:support@sednium.com)
- Bug reports and feature requests: [GitHub Issues](https://github.com/CoderBhoid/mercury-music/issues)
