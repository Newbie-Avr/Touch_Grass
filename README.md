# Touch Grass

## Credits to Olauncher

Touch Grass is a modified Android launcher based on [Olauncher](https://github.com/tanujnotes/Olauncher), created by Tanuj and its contributors. Olauncher provides the launcher foundation and remains the upstream project; its original authors' copyright notices and contributions are not reassigned to Touch Grass. This fork keeps Olauncher's GPL-3.0 license and adds Touch Grass-specific launcher, wellbeing, and local-AI features. See [NOTICE.md](NOTICE.md) for project-specific attribution and [LICENSE](LICENSE) for the complete license text.

## Features

- **Minimal home screen:** a simple clock/date, user-selected app shortcuts, and a daily outdoor mission preview. Fresh installs use centered alignment; saved alignment preferences remain respected.
  <img width="1080" height="2400" alt="Screenshot_2026-11-29-07-15-58-25_30c6983bc3d06c135b6bc01abf7f0e86" src="https://github.com/user-attachments/assets/d528a1e2-b90b-4061-b110-97b7aa4692fc" />

- **Brick Mode:** select distracting apps to interrupt. While Brick Mode is active, selected eligible apps are hidden from Olauncher's app list and home shortcuts; opening them elsewhere triggers the deliberate pause flow. Phone, emergency, navigation, system apps, and user-protected essentials are exempt. Bypasses are fixed at five minutes and retain a second confirmation and reflection friction after repeated bypasses.
  <img width="1080" height="2400" alt="Screenshot_2026-11-29-07-16-45-43_30c6983bc3d06c135b6bc01abf7f0e86" src="https://github.com/user-attachments/assets/adc3a4d5-b90c-4c89-aab0-c98beef7b975" />

- **Touch Grass missions and timer:** open the mission from the home screen, mark the daily outdoor activity complete, and choose a 15-, 30-, or 60-minute screen-free timer.
  <img width="1079" height="2399" alt="Screenshot_2026-11-29-07-55-17-61_2e107026da42866a5d7a260dd4baceed" src="https://github.com/user-attachments/assets/a93574ef-5f76-4f53-addf-e9a382ba4752" />

- **Optional on-device suggestions:** import a compatible `.litertlm` model from Settings → AI for local outdoor ideas. The model is not bundled; inference is offline, and the mission and timer work without a model or network access.
- **Liquid Glass settings:** nature-inspired settings surfaces organize launcher, wellbeing, Touch Grass, AI, and About controls.
  <img width="1080" height="2400" alt="Screenshot_2026-11-29-07-16-57-40_30c6983bc3d06c135b6bc01abf7f0e86" src="https://github.com/user-attachments/assets/fe7c261f-de2a-4022-a8bd-17e508922098" />


## Install and get started

The project builds a debug APK named Touch Grass. Open the APK on an Android device, allow installation from that file source if Android asks, install it, and choose Touch Grass as the default Home app. The supplied debug build uses the package ID `app.olauncher.debug` and an Android debug signature; it is for testing and personal installation, not a Play Store release. A debug-signed build is a separate Android app from a release-signed package.

After installation:

1. **Choose home apps.** Long-press a home-screen app slot and select the app you want there. Use Settings to adjust the number of slots and alignment.
2. **Set up Brick Mode.** In Settings → Digital Wellbeing, select the distracting apps. Turn Brick Mode on from the home screen or Settings, review its disclosure, and enable Olauncher's Accessibility service in Android settings when prompted. Selected apps are hidden only while Brick Mode is active; turn it off to restore them to launcher listings. The feature does not uninstall apps or prevent access through other launchers or system surfaces.
3. **Use Touch Grass.** Tap the home-screen Touch Grass Mode button or the mission preview. Mark the daily mission complete and optionally start a 15-, 30-, or 60-minute timer. Returning home shows whether a timer is active.
4. **Optionally add local AI.** Import a compatible `.litertlm` model under Settings → AI. A compatible model must be obtained separately and may require substantial storage and memory. The app does not download model weights. See [the local AI runtime notes](docs/LOCAL_AI_RUNTIME.md) for a model example and compatibility details.

## Build from source

### Requirements

- JDK 17
- Android SDK with Android platform/build tools for API 36
- The checked-in Gradle wrapper (Gradle 8.11.1)

From the repository root, run:

```bash
./gradlew testDebugUnitTest assembleDebug lintDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. The Android Gradle Plugin is 8.9.1 and Kotlin is 2.4.0 in this checkout. If changing compiler, Gradle, or LiteRT-LM versions, validate their compatibility together; see [docs/LOCAL_AI_RUNTIME.md](docs/LOCAL_AI_RUNTIME.md). No production signing key is included. Configure and protect your own release signing credentials before distributing a release build.

## What maintainers should update

When preparing a new release or changing the app, review all related items rather than changing only the visible app name:

- **Branding:** `app/src/main/res/values/strings.xml` (`app_name`), launcher icon resources under `app/src/main/res/mipmap-*`, and this README.
- **Release identity:** `applicationId`, `namespace`, `versionCode`, and `versionName` in `app/build.gradle`; check manifest/provider references before changing a package ID. Keep the debug suffix in mind when testing installation alongside another build.
- **Build toolchain:** SDK levels in `app/build.gradle`, the Android Gradle Plugin and Kotlin versions in `gradle/libs.versions.toml`, the Gradle wrapper in `gradle/wrapper/gradle-wrapper.properties`, and the required JDK. Run the full test/build/lint command after upgrades.
- **Brick Mode safety:** review the package exemptions and safe-target policy in `BrickModePolicy.kt`, accessibility disclosure and user-facing copy in `strings.xml`, and the policy unit tests whenever enforcement behavior changes.
- **Local AI:** update the LiteRT-LM dependency in `app/build.gradle`, compatibility rationale/model guidance in `docs/LOCAL_AI_RUNTIME.md`, and import/runtime behavior together. Check licenses for the runtime and for any model weights; model weights are separate from this source license and are not included in the APK or source archive.
- **Licensing and attribution:** keep the GPL-3.0 text in `LICENSE` intact, preserve upstream Olauncher notices, and update `NOTICE.md` or third-party notices if ownership, included components, or attributions change. Imported models have their own terms.
- **Release artifacts:** regenerate and verify the APK and source archive after source changes. Do not place signing keys, local machine settings, build caches, or private model files in the archive. Use a protected release key for production distribution.

## License and attribution

The project is distributed under the GNU General Public License, version 3. The standard license text is kept verbatim in [LICENSE](LICENSE); project-specific attribution is recorded separately in [NOTICE.md](NOTICE.md). Third-party components and user-supplied model weights remain subject to their respective licenses.
