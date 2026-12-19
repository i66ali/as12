# Build fixes included

This project package is based on the supplied Dashboard Signals Full Android project.
The following two Kotlin source files were replaced with the corrected versions supplied for this build repair:

- `app/src/main/java/com/alisadeghi/tradingpro/MainActivity.kt`
  - Explicitly assigns Android Paint color via `this.color` to avoid Compose `Color` name resolution conflicts.
  - Declares the Compose state `refreshSignal` used by the refresh flow.
- `app/src/main/java/com/alisadeghi/tradingpro/GoldDailyFeed.kt`
  - Explicitly returns `GoldDailyResult` from `fetch()`.

Build in the repository root with:

```bash
gradle --no-daemon --stacktrace --warning-mode all clean :app:assembleDebug
```

GitHub Actions workflow: `.github/workflows/main.yml`

## GitHub Actions Android SDK setup fix

- Use `android-actions/setup-android@v4`. The previous CI log used `@v3`, which attempted to install the retired `tools` SDK package and failed with `Failed to find package 'tools'`.
- Keep the `packages` input as one space-separated string. The action parses this input by spaces, so a YAML multiline block can be passed as one invalid package name.
- The workflow installs `platform-tools`, `platforms;android-35`, and `build-tools;35.0.0` and accepts SDK licenses non-interactively.
