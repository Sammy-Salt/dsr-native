# DSR Native — Dark Souls Remastered for Android

[![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![ARM64](https://img.shields.io/badge/Architecture-ARM64-blue)](https://developer.android.com/ndk/guides/abis)
[![Build](https://github.com/Sammy-Salt/dsr-native/actions/workflows/build.yml/badge.svg)](https://github.com/Sammy-Salt/dsr-native/actions/workflows/build.yml)

**DSR Native** is an Android launcher/runtime for the Nintendo Switch version of *Dark Souls Remastered*. It runs the game's original ARM64 executable on compatible ARM64 Android devices using a native compatibility layer.

This repository is a community-maintained fork of [kvse/dsr-native](https://github.com/kvse/dsr-native). The fork's first focus is reliable game-folder selection and removable microSD storage, alongside the upstream project's Android runtime and graphics features.

> [!IMPORTANT]
> **Game data is not included.** You must supply your own legally obtained copy of *Dark Souls Remastered* for Nintendo Switch and prepare the required game files yourself. This project does not distribute game assets, firmware, prod.keys, title keys, or copyrighted game content.

## Project status

The Android build and host test suites pass in GitHub Actions. The removable-storage changes have also been tested successfully, with the game data stored on a removable microSD card.

Device compatibility varies. This is an early fork and should be considered experimental outside the tested configuration. Performance depends heavily on the device's CPU, GPU, memory, graphics drivers, and thermal limits.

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

### Do not select an arbitrary parent folder that does not contain the game data. If the picker asks for a directory, select the actual game-data root (or the parent directory if the app's folder scanner is designed to locate the root beneath it).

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


## Credits and upstream

This fork builds on the work in [kvse/dsr-native](https://github.com/kvse/dsr-native). Please consult the upstream repository for the original project's technical background, implementation history, and contributor credits. Fork-specific changes are maintained in [Sammy-Salt/dsr-native](https://github.com/Sammy-Salt/dsr-native).

## Legal

*Dark Souls Remastered* and all associated game assets are the property of their respective rights holders. DSR Native is an unofficial, community-developed project and is not affiliated with, endorsed by, or sponsored by FromSoftware, Bandai Namco Entertainment, Nintendo, or any other rights holder. Users are responsible for complying with applicable laws and the terms governing their own game copies.

