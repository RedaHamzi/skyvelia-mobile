# Skyvelia Mobile - Debug APK

A prebuilt Android debug build distributed as a single APK file.

## Overview

This repository contains only one artifact:

| File | Size | SHA-256 |
| --- | --- | --- |
| `app-debug.apk` | 8,687,052 bytes (~8.7 MB) | `FACC49E63BDA12E065DBD92A03854106D9F162D102D21B9277875ADBEE27A1B5` |

Source code, Gradle configuration, assets, signing details, version notes, and build instructions are **not** included in this repository. Because only a compiled binary is published here, the app's features and minimum Android version are not documented in the repository.

## Installing the APK

### On a device

1. Copy `app-debug.apk` to an Android device.
2. Open the file in a file manager.
3. If prompted, allow installation from the file manager/unknown sources for this one-time install.
4. Confirm installation.

### With ADB

With Android platform-tools installed and USB debugging enabled on the device:

```bash
adb install app-debug.apk
```

## Notes

- This is a **debug build** (`app-debug.apk`), not a release-signed production package. Debug builds are intended for testing and may contain debugging behavior that should not ship to end users.
- Verify the SHA-256 checksum above if you want to confirm the downloaded file matches the committed artifact.
- Only install APKs from sources you trust. Do not install modified copies of this file.
- If the source project is added later, this README should be updated with the tech stack, build commands, permissions, and a license.

## License

No license file is included. This repository contains only a compiled debug APK, and third-party components bundled inside the APK remain subject to their own licenses. No source-code license is granted by this README.
