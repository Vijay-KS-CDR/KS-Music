# KS Music fork changes

This file records all changes made in this fork
(`https://github.com/Vijay-KS-CDR/KS-Music`) relative to the upstream project
`TeamBitChord/BitChord`.

- Upstream base: `7709344e` (`Merge pull request #2619 from TeamBitChord/v1.12`, v1.12)
- Fork commits:
  - `e94ac9ee` — `Rebrand project to KS Music`
  - `beb5e7a5` — `Use new KS emblem as app logo everywhere`
  - The commit adding this `changes.md` file

> If an upstream pull overwrites files, these commits and this document identify
> what needs to be preserved. To restore this file alone:
> `git checkout origin/main -- changes.md`

---

## 1. Rebrand: BitChord → KS Music (`e94ac9ee`)

Roughly 1,061 files were changed, including 908 package/path renames.

### App identity and packages

- Renamed the Kotlin/Java package and Android namespace from
  `com.music.bitchord` to `com.music.ksmusic` throughout app, TV, Wear OS,
  tests, resources and native JNI code.
- Renamed `BitChordApplication` to `KSMusicApplication` and the application
  class reference in the manifest.
- Updated application IDs:
  - Phone prod: `com.music.ksmusic`
  - Phone dev: `com.dev.ksmusic`
  - TV prod: `com.music.ksmusic.tv`
  - TV dev: `com.dev.ksmusic.tv`
  - Wear OS shares the phone app ID by flavor, as before.
- Renamed theme/style names, e.g. `Theme.KSMusic`, `Theme.KSMusic.Car`,
  `Theme.KSMusicWear`.
- Renamed Gradle version properties:
  - `bitchordVersionCode` → `ksmusicVersionCode`
  - `bitchordVersionName` → `ksmusicVersionName`
  - `bitchordBetaSuffix` → `ksmusicBetaSuffix`
- Renamed resource IDs, string keys, intent actions, notification channels,
  broadcast actions, camera/photo/file-provider authorities, preference keys
  and other identifiers containing `bitchord`.
- Renamed app labels and all user-facing text in app, TV, Wear OS, Android
  Auto/Car, widgets, lock screen, onboarding, settings, dialogs, notifications
  and error messages from BitChord to KS Music.
- Updated the save folder name from `Music/BitChord` to `Music/KS Music`.

### Links, schemes and update endpoints

- Custom URL scheme: `bitchord://` → `ksmusic://`
- Web host/domain: `bitchord.kushagrasingh.in` → `ksmusic.kushagrasingh.in`
- Watch Data Layer paths: `/bitchord/...` → `/ksmusic/...`
- GitHub/release links and updater repository:
  - `TeamBitChord/BitChord` → `Vijay-KS-CDR/KS-Music`
  - PC app links: `TeamBitChord/BitChord-PC` → `Vijay-KS-CDR/KS-Music-PC`
- Update APK asset prefixes:
  - Phone: `BitChord-` → `KSMusic-`
  - TV: `BitChordTV-` → `KSMusicTV-`
- Automix/stem model download URL now points to:
  `https://github.com/Vijay-KS-CDR/KS-Music/releases/latest/download/model_`
- Default Listen Together server:
  `https://bitchord-listen-together.onrender.com` →
  `https://ksmusic-listen-together.onrender.com`
- User-Agent strings, README badges/links, docs, workflow names, artifact names
  and other repo URLs updated to KS Music.

### Build, CI, native code and backend

- `.github/workflows/android.yml`:
  - Keystore file `bitchord-release.jks` → `ksmusic-release.jks`
  - Artifact names `bitchord-*` → `ksmusic-*`
- Other workflows, scripts, docs and backend Go module/config/deploy files
  rebranded from BitChord to KS Music.
- Native CMake/JNI symbols, analyzer code and native build scripts renamed from
  `bitchord` to `ksmusic` where applicable.
- Backend module/config names, default service names and docs updated.
- No source-tree references to `bitchord` remain; only ignored CMake build
  cache files under `app/.cxx` may still contain old paths.

---

## 2. New KS Music logo everywhere (`beb5e7a5`)

Source image: `IMG-20261229-WA0005.jpg` (purple/white circular KS emblem with
headphones and waveform).

The emblem was extracted into a clean transparent master and reused across all
logo/icon surfaces. 213 files were changed/added.

### Launcher and system icons

- Legacy launcher icons:
  - `app/src/main/res/mipmap-*/ic_launcher.webp`
  - `app/src/main/res/mipmap-*/ic_launcher_round.webp`
- Adaptive icon layers:
  - `app/src/main/res/drawable-*/ic_launcher_foreground.png`
  - `app/src/main/res/drawable-*/ic_launcher_monochrome.png`
  - `app/src/main/res/mipmap-anydpi/ic_launcher.xml`
  - `app/src/main/res/mipmap-anydpi/ic_launcher_round.xml`
  - `app/src/main/res/mipmap-anydpi/ic_monochrome.xml`
  - Removed old vector drawables `ic_launcher_foreground.xml`,
    `ic_logo.xml`, `ic_notification_logo.xml`.
- Adaptive icon background gradients changed to purple/black:
  `#3A176E → #090312`.
- Monochrome adaptive layer now points to `@drawable/ic_launcher_monochrome`.
- Play Store icon: `app/src/main/ic_launcher-playstore.png`.
- Notification icons:
  - `app/src/main/res/drawable-*/ic_notification_logo.png`
  - `wearos/src/main/res/drawable-*/ic_notification.png`
- All alternate icon variants regenerated with the KS emblem:
  - `ic_liquid_glass_*`
  - `ic_neon_*`
  - `ic_pixel_*`
  - `ic_samsung_*`
  - `ic_monochrome_foreground`, `ic_glass_monochrome`
  - `ic_glass_*_background` recolored to the KS purple palette.

### In-app, TV and Wear OS branding

- Full-color square logo resources:
  - `app/src/main/res/drawable-xxxhdpi/ic_logo.png`
  - `sharedUi/src/commonMain/composeResources/drawable/ic_logo.png`
  - `wearos/src/main/res/drawable-xxhdpi/ic_logo.png`
- Removed old vector `ic_logo.xml` resources from app, sharedUi and Wear OS.
- Root branding assets:
  - `Logo.png` — transparent lockup with new emblem and white "KS Music" wordmark
  - `Banner.png` — old logo removed/inpainted, new emblem/wordmark added
  - `app/src/main/assets/Logo.svg`
  - `app/src/main/assets/LogoTransparent.svg`
- TV banner:
  - `tv/src/main/res/drawable/tv_banner.png`
  - `tv/src/main/res/drawable-mdpi/tv_banner.png`
  - `tv/src/main/res/drawable-hdpi/tv_banner.png`
  - `tv/src/main/res/drawable-xhdpi/tv_banner.png`
- TV adaptive/foreground/monochrome/notification icons in `wearos` and `tv`
  consuming app resources updated through the app resource tree.
- Compose/Canvas usages changed from white-tinted vector logo to full-color
  square `Image`/bitmap logo, with sizing/aspect updates:
  - `app/src/main/java/com/music/ksmusic/ui/lockscreen/LockScreenPlayer.kt`
  - `app/src/main/java/com/music/ksmusic/ui/onboarding/OnboardingScreen.kt`
  - `app/src/main/java/com/music/ksmusic/ui/player/LyricsShareCard.kt`
  - `app/src/main/java/com/music/ksmusic/ui/replay/ReplayPoster.kt`
  - `app/src/main/java/com/music/ksmusic/ui/replay/ReplayStories.kt`
  - `app/src/main/java/com/music/ksmusic/ui/replay/year/ReplayYearStories.kt`
  - `sharedUi/src/jvmSharedMain/kotlin/com/music/ksmusic/ui/screens/HomeScreen.kt`
    (logo aspect `1f`; Santa cap anchor adjusted for the round emblem)
  - `sharedUi/src/jvmSharedMain/kotlin/com/music/ksmusic/ui/screens/MixesScreen.kt`
  - `sharedUi/src/jvmSharedMain/kotlin/com/music/ksmusic/ui/screens/TopPicksShelf.kt`
  - `sharedUi/src/jvmSharedMain/kotlin/com/music/ksmusic/ui/replay/ReplayCard.kt`
  - `tv/src/main/java/com/music/ksmusic/ui/tv/TvApp.kt`
    (top bar logo and `TvAppMark` now use the full-color emblem)
  - `wearos/src/main/java/com/music/ksmusic/wear/ui/Ambient.kt`

---

## 3. Build/release preparation (local and GitHub settings)

- GitHub issue created: `#2 Replace BitChord wave logo with new KS Music emblem`.
- New fork-specific release keystore generated:
  - Local ignored files: `ksmusic-release.jks`, `keystore.properties`
  - Both are gitignored and **not** in the repository; keep a secure backup.
  - This is a new KS Music key, not the upstream BitChord signing key.
- GitHub Actions repository secrets configured:
  - `KEYSTORE_BASE64`
  - `KEYSTORE_PASSWORD`
  - `KEY_ALIAS`
  - `KEY_PASSWORD`
  - Values are intentionally not stored in this repository.
- Android build toolchain installed locally for testing:
  - JDK 17 and Gradle 8.11.1 under `/tmp/opencode`
  - Android SDK under `/home/itz37/Android/Sdk` (platform 36, platform 37.0
    symlinked as `android-37`, build-tools 36/37, CMake 3.22.1, NDK 27.0.12077973)
  - `local.properties` points to the local SDK and is gitignored.
- A local release build was started and then stopped before producing APKs.
- No APK has been released yet. When building a release, attach the APKs and
  the three model assets (`model_beat_this_final0_q8.onnx`,
  `model_stems_scnet_q8.onnx`, `model_vocals_umxhq_int8.onnx`) to a GitHub
  release so in-app updates and Automix model downloads work.
