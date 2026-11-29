## What I Built

Touch Grass is a GPL-3.0 Android launcher fork based on [Olauncher](https://github.com/tanujnotes/Olauncher), created by Tanuj and its contributors. Olauncher remains the upstream foundation; its authorship and license notices are preserved in [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE).

It is for people who want to spend less time in distracting apps and make it easier to step outside. The home screen focuses on a clock, date, selected essentials, and a daily outdoor mission. Brick Mode lets users select distracting apps, hides selected apps from the launcher while the mode is active, and adds an intentional interruption before opening them. Calls, emergency use, navigation, and other protected essentials remain available. Touch Grass Mode provides a daily mission and an optional screen-free timer. The settings use a nature-inspired, translucent visual style.

To get started, choose home-screen shortcuts, select distracting apps under Settings → Digital Wellbeing, and enable Brick Mode with the requested Android accessibility permission. Tap the mission or Touch Grass Mode to start an outdoor activity and optionally set a timer. Local AI is optional: import a compatible model under Settings → AI; the launcher, Brick Mode, missions, and timer remain usable without a model or internet access.

## Demo

There is no public hosted demo or video link yet. 
<img width="1079" height="2399" alt="Screenshot_2026-11-29-07-55-17-61_2e107026da42866a5d7a260dd4baceed" src="https://github.com/user-attachments/assets/87e8bdcc-39ab-48ab-abb5-25c0410e0a18" />
<img width="1080" height="2400" alt="Screenshot_2026-11-29-07-16-45-43_30c6983bc3d06c135b6bc01abf7f0e86" src="https://github.com/user-attachments/assets/b4d5807c-04b0-40d5-b709-62c6ffb3a80b" />
<img width="1080" height="2400" alt="Screenshot_2026-11-29-07-15-58-25_30c6983bc3d06c135b6bc01abf7f0e86" src="https://github.com/user-attachments/assets/83b03b30-771d-4060-97f5-19c3ea99493e" />
<img width="1080" height="2400" alt="Screenshot_2026-11-29-07-16-45-43_30c6983bc3d06c135b6bc01abf7f0e86" src="https://github.com/user-attachments/assets/4946c2b6-c259-494e-802b-c4cbffa1a364" />




The separately supplied installable APK is the current demo build. It is about 11.5 MB, signed with an Android debug key for testing and personal installation, and supports arm64-v8a devices only. It is not a production or Play Store-signed release. No Android device/emulator installation smoke test has been performed.

## Code

The complete source is in this repository and the accompanying `Touch Grass source.zip` archive. Some relevant files are [`LocalOutdoorAiSession.kt`](app/src/main/java/app/olauncher/LocalOutdoorAiSession.kt), [`BrickInterruptionActivity.kt`](app/src/main/java/app/olauncher/BrickInterruptionActivity.kt), [`TouchGrassActivity.kt`](app/src/main/java/app/olauncher/TouchGrassActivity.kt), and [`app/build.gradle`](app/build.gradle). The project preserves the GPL-3.0 license and Olauncher attribution. The upstream project is [Olauncher on GitHub](https://github.com/tanujnotes/Olauncher).

## How I Built It

I adapted the existing Olauncher Android project rather than creating a new app. The app uses Kotlin and Android Views. Its optional local-AI path uses the open-source LiteRT-LM Android runtime (version 0.20.0) and explicitly selects the CPU backend. Users import a compatible `.litertlm` model; the app does not include model weights or send prompts to a cloud AI service. [Qwen3-0.6B from LiteRT Community](https://huggingface.co/litert-community/Qwen3-0.6B) is documented as one possible compatible starter model, not bundled in this build. AI suggestions are limited to outdoor activities and brief mindful prompts.

The compact release is built with `./gradlew assembleRelease`; unit tests can be run with `./gradlew testDebugUnitTest`. Release shrinking and resource shrinking are enabled, and native libraries are compressed in the APK for install-time extraction. The release targets arm64-v8a only. This checkout uses JDK 17, Android Gradle Plugin 8.9.1, Kotlin 2.4.0, and an R8 9.1.31 override for dependency compatibility. The release build succeeded and all 20 unit tests passed. Release lint completed with warnings; it did not fail the build.

## Why Does Open Innovation Matter?

Open innovation made it possible to build on Olauncher’s openly licensed launcher foundation, retain attribution, and adapt the project instead of starting from scratch. An open local inference runtime also lets the AI feature remain optional, inspectable, and model-replaceable. People can use the wellbeing tools without AI, choose compatible open-weight models for private on-device suggestions, and improve or redistribute the project under its GPL-3.0 terms without depending on a closed AI API.
