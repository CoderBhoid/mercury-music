# Mercury Music agent instructions

Android YouTube Music and local audio player (Kotlin `2.4.20`, Jetpack Compose `1.12.1`, Material 3, Media3 `1.10.1`, Hilt, Room). Application ID is `com.sednium.mercury`; internal Kotlin namespace is `com.metrolist.music`. See `README.md`, `llms.txt`, and `docs/DECISIONS.md` for architecture context.

## Build, lint, and test commands

JDK `21` and Android SDK Platform `37` are required (`app/build.gradle.kts`).

| Task | Command |
| --- | --- |
| Build debug APK (`foss` default) | `./gradlew :app:assembleFossDebug` |
| Build release APK | `./gradlew :app:assembleFossRelease` |
| Single `:app` unit test | `./gradlew :app:testFossDebugUnitTest --tests "com.metrolist.music.utils.UpdaterTest"` |
| Single `:innertube` unit test | `./gradlew :innertube:test --tests "com.metrolist.innertube.pages.AlbumPageTest"` |
| Lint `foss` debug | `./gradlew :app:lintFossDebug` |
| Install debug APK via ADB | `adb install -r app/build/outputs/apk/foss/debug/app-foss-debug.apk` |

## Commit attribution

- Format: `type(scope): short description` (e.g. `feat(player): add slider option`).
- AI commits must include:
```
Co-Authored-By: <agent model name> <noreply@example.com>
```

## Hard rules

- Never bump `versionCode` or `versionName` in `app/build.gradle.kts` unless explicitly asked.
- Never commit, push, merge, rebase, or delete branches unless explicitly asked.
- Never modify Room database schemas in `app/schemas/` unless the task requires a schema migration.
- Edit English UI strings only in `app/src/main/res/values/metrolist_strings.xml`. Do not edit `strings.xml` or translated locale files.
- Do not modify documentation or markdown files unless requested by the user.
- Do not revert custom Mercury features when fixing an isolated layout bug; inspect `git diff` and fix only the reported element.
- Keep comments minimal and focused on non-obvious reasons only.
- Run the relevant unit test or `./gradlew :app:assembleFossDebug` after code edits.

## Key UI invariants (do not regress)

- **Upper-half album art dissolve (`app/src/main/kotlin/com/metrolist/music/ui/player/Thumbnail.kt`).** Keep portrait artwork at `fillMaxWidth().fillMaxHeight()`, `cropArtwork = true`, `CompositingStrategy.Offscreen`, and vertical `BlendMode.DstIn` gradient stops (`0.0f` black, `0.5f` black, `0.68f` 0.90f alpha, `0.80f` 0.60f alpha, `0.90f` 0.25f alpha, `1.0f` transparent).
- **Dynamic background (`app/src/main/kotlin/com/metrolist/music/ui/component/DynamicBackgroundView.kt`, `ui/player/Player.kt`).** Keep the Kawarp AGSL simplex noise domain-warping shader (API 33+) with orbital canvas fallback on solid backdrop `Color(0xFF07080C)`. Do not cover it with an opaque dark overlay.
- **Branding and transitions (`MainActivity.kt`, `ui/screens/settings/AboutScreen.kt`).** Keep `mercury_logo_transparent` (28.dp home header, 64.dp About untinted), `small_icon.xml` notification icon, and NavHost `fadeIn(300ms) + scaleIn(0.95f)` / `fadeOut(300ms) + scaleOut(0.95f)` transitions.
- **Compose imports.** Import layout and animation modifiers explicitly (`androidx.compose.foundation.layout.fillMaxHeight`, `androidx.compose.animation.scaleIn`).

## Key file map

- Navigation dock: `app/src/main/kotlin/com/metrolist/music/ui/component/AppNavigation.kt`
- Frosted glass modifiers: `app/src/main/kotlin/com/metrolist/music/ui/component/MercuryGlassModifiers.kt`
- Seekbars: `app/src/main/kotlin/com/metrolist/music/ui/component/MercuryPlayerSlider.kt`
- Local media & MP3 export: `app/src/main/kotlin/com/metrolist/music/ui/screens/local/LocalMediaScreen.kt`
- Lyrics providers: `app/src/main/kotlin/com/metrolist/music/lyrics/LyricsProviderRegistry.kt`
- Release updater: `app/src/main/kotlin/com/metrolist/music/utils/Updater.kt`
- Video downloader: `app/src/main/kotlin/com/metrolist/music/utils/YouTubeVideoDownloader.kt`
- Playlist importer: `app/src/main/kotlin/com/metrolist/music/utils/PlaylistLinkImporter.kt`
- Dolby / spatial detection: `app/src/main/kotlin/com/metrolist/music/utils/DolbyDetector.kt`
- InnerTubeX client wrapper: `app/src/main/kotlin/com/metrolist/music/utils/InnerTubeXPlayer.kt`
