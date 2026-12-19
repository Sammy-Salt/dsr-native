# DSR Native — Dark Souls Remastered for Android

[![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![ARM64](https://img.shields.io/badge/Architecture-ARM64-blue)](https://developer.android.com/ndk/guides/abis)
[![Build](https://github.com/Sammy-Salt/dsr-native/actions/workflows/build.yml/badge.svg)](https://github.com/Sammy-Salt/dsr-native/actions/workflows/build.yml)

**DSR Native** is an Android launcher/runtime for the Nintendo Switch version of *Dark Souls Remastered*. It runs the game's original ARM64 executable on compatible ARM64 Android devices using a native compatibility layer.

This repository is a community-maintained fork of [kvse/dsr-native](https://github.com/kvse/dsr-native). The fork's first focus is reliable game-folder selection and removable microSD storage, alongside the upstream project's Android runtime and graphics features.

> [!IMPORTANT]
> **Game data is not included.** You must supply your own legally obtained copy of *Dark Souls Remastered* for Nintendo Switch and prepare the required game files yourself. This project does not distribute game assets, firmware, prod.keys, title keys, or copyrighted game content.

## Project status

The Android build and host test suites pass in GitHub Actions. The removable-storage changes have also been tested successfully on a **Motorola Moto G (2025), Android 16**, with the game data stored on a removable microSD card.

Device compatibility varies. This is an early community fork and should be considered experimental outside the tested configuration. Performance depends heavily on the device's CPU, GPU, memory, graphics drivers, and thermal limits.

### Current platform targets

- Android 10 (API 29) or newer.
- ARM64 (arm64-v8a) devices.
- Snapdragon/Adreno devices have the broadest reported compatibility in the upstream project.
- Mali and other GPU families may work but can have device-specific rendering or driver issues.
- At least 6 GB RAM is recommended by the upstream project; devices with less memory may experience slowdowns or Android process termination.

## Features

The runtime inherits the following features from the upstream project (availability may vary by device):

- Native execution of the game's ARM64 code.
- In-game rendering, lighting, cutscenes, and audio.
- Controller input, rumble, and configurable mapping.
- Customizable on-screen touch controls.
- FPS cap and frame-presentation options.
- Aspect-ratio and render-scale settings.
- Custom graphics-driver support.
- FSR 1 support.
- Mod support.
- Game-file extraction and folder selection.
- Removable-storage folder resolution and additional diagnostics in this fork.

## Installing

1. Download and install the APK from the repository's GitHub Releases page when a release is published, or use the APK artifact attached to a successful GitHub Actions build.
2. Launch DSR Native and grant the requested file access.
3. Prepare the game files using one of the methods below.
4. Select the directory containing the extracted game data.
5. Launch the game.

### Method A — Import an NSP/XCI

The upstream application supports selecting a game NSP/XCI and (optionally) its update file, then extracting the required content into the app's game directory. This method requires the appropriate keys from your own legally owned game setup.

### Method B — Select an already-extracted game folder

Extract the required game content with a tool of your choice. Select the folder containing the game's extracted data. The expected layout includes the executable at `exefs/main` and the required game archives, including `dvdbnd0.bhd5` and `dvdbnd0.bdt`. Depending on the game data layout, the runtime may also use additional archives and resource folders.

Do not select an arbitrary parent folder that does not contain the game data. If the picker asks for a directory, select the actual game-data root (or the parent directory if the app's folder scanner is designed to locate the root beneath it).

### Using a microSD card

This fork includes improved resolution of Android Storage Access Framework volume IDs, plus diagnostics around folder selection, validation, and the Java-to-native folder handoff.

1. Keep the game data on the microSD card in a directory you can identify, for example `/storage/XXXX-XXXX/Games/Dark Souls/DSRNative/game`.
2. Open the app's game-folder picker and select the directory containing the extracted game files.
3. Confirm the app accepts the folder and try launching.

**Verified:** a successful launch with game data on removable microSD storage on a Motorola Moto G (2025), Android 16. Other Android versions, manufacturers, SD-card formats, and document providers have not all been tested.

## Troubleshooting and logs

If the game does not start, check that the selected folder contains the expected executable and archives. Re-select the folder if the SD card was removed, remounted, or assigned a different volume identifier.

The app writes diagnostic logs under:

```
Download/DSRNative/logs/
```

Log files include device information and runtime messages. When reporting a problem, attach the relevant `dsr_*.txt` and `dsr_*_logcat.txt` files. Include your Android version, device model, GPU, whether the game data is on internal storage or microSD, and the folder you selected. Never attach copyrighted game files, keys, or save data.

Please report reproducible issues through [GitHub Issues](https://github.com/Sammy-Salt/dsr-native/issues).

## Building from source

### GitHub Actions

The repository includes a GitHub Actions workflow at `.github/workflows/build.yml`. Each push and pull request runs the Android APK build and host tests on x86-64 and ARM64.

For a test build:
1. Open the **Actions** tab.
2. Select **Build**.
3. Open a successful workflow run.
4. Download the APK from the run's **Artifacts** section (artifact name begins with `dsr-native-apk-`).

For a versioned release:
1. Open **Actions → Build → Run workflow**.
2. Enable **Publish a GitHub Release after the Android APK build**.
3. Enter a semantic version tag such as `v0.1.0`.
4. Start the workflow. If the Android build succeeds, the workflow creates the GitHub Release and attaches the APK.

Normal pushes and pull requests do not publish releases. Test artifacts are temporary and expire according to GitHub's artifact-retention policy; GitHub Release assets are intended for stable distribution.

### Android Studio / command line

Open the `android/` directory in Android Studio with the Android SDK, NDK, and CMake installed, or build from a configured shell:

```bash
cd android
gradle assembleDebug
```

The Android project currently targets `arm64-v8a` and Android API 29 or newer.

### Host build and tests

On Linux, the host build can be used to test the loader and HLE layer against a locally prepared game-data directory:

```bash
cmake -S . -B build-host
cmake --build build-host -j
./build-host/dsr_dryrun /path/to/DarkSoulsR --list --verbose
```

See the source tree and workflow for the authoritative build configuration and test commands.

## Known limitations

- Compatibility is device- and GPU-dependent.
- The project may exhibit shader compilation stutter, texture flicker, graphics-driver issues, or performance drops.
- Memory pressure can terminate the app, particularly on devices with limited RAM.
- Removable-storage access depends on Android's storage provider and mount behavior; the Moto G (2025) / Android 16 configuration is verified, not every SD-card setup.
- This project does not provide game files, firmware, keys, or a game download.

## Credits and upstream

This fork builds on the work in [kvse/dsr-native](https://github.com/kvse/dsr-native). Please consult the upstream repository for the original project's technical background, implementation history, and contributor credits. Fork-specific changes are maintained in [Sammy-Salt/dsr-native](https://github.com/Sammy-Salt/dsr-native).

## Legal

*Dark Souls Remastered* and all associated game assets are the property of their respective rights holders. DSR Native is an unofficial, community-developed project and is not affiliated with, endorsed by, or sponsored by FromSoftware, Bandai Namco Entertainment, Nintendo, or any other rights holder. Users are responsible for complying with applicable laws and the terms governing their own game copies.

