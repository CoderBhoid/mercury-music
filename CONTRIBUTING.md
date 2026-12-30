# Contributing to Mercury Music

Thanks for contributing to Mercury Music. Read [AGENTS.md](AGENTS.md) as well if you use a coding agent.

## Development setup

1. Install **JDK 21** and the **Android SDK** with Platform 37.
2. Clone and build:
   ```bash
   git clone https://github.com/CoderBhoid/mercury-music.git
   cd mercury-music
   chmod +x ./gradlew
   ./gradlew :app:assembleFossDebug
   ```
3. Run unit tests:
   ```bash
   ./gradlew :app:testFossDebugUnitTest
   ./gradlew :innertube:test
   ```

## Submitting changes

1. Search existing [issues](https://github.com/CoderBhoid/mercury-music/issues) and pull requests first.
2. Create a topic branch from `main` (for example `fix/playlist-import` or `feat/player-slider`).
3. Keep changes scoped and avoid editing `versionCode`, `versionName`, or Room schemas unless required.
4. Add or update English strings only in `app/src/main/res/values/metrolist_strings.xml`.
5. Use conventional commit messages (`type(scope): short description`).
6. Include screenshots or screen recordings for UI changes, and verify `:app:assembleFossDebug` passes before opening a pull request.

## Licensing

By contributing, you agree that your contributions will be licensed under the [GNU General Public License v3.0](LICENSE).
