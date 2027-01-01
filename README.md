# Project Spite

**Spite-Driven Development — All because Blizzard wouldn't add controller support to Diablo III on PC.**

Project Spite is an experimental Android-native build, installation and update manager for [NSD3Recomp](https://github.com/loremipsum1077/NSD3Recomp).

## The goal

Install Project Spite on an Android device, provide your own legally obtained game and update files and any required local inputs, and let the device handle preparation, building, installation and future updates. A computer should not be required for the build itself.

## Current status — January 1, 2027

**Development alpha (v0.19-alpha manager). Not yet a public, end-to-end installer.**

The project has successfully built and run NSD3Recomp on a Samsung Galaxy S24 Ultra, including rebuilding from upstream changes. The latest breakthrough is fresh shader preparation entirely on the phone.

| Capability | Status |
| --- | --- |
| ARM64 native compilation on Android | Tested |
| APK packaging, signing and installation | Tested |
| Upstream update detection and candidate build | Tested |
| Live build progress and verified update promotion | Tested |
| File selection and persistent access | Tested with synthetic inputs |
| Multi-gigabyte file staging and cancellation cleanup | Tested with a synthetic file |
| Prepared asset import and game launch | Tested on S24 Ultra |
| Fresh on-device shader preparation | 1,315 / 1,315 translated |
| Clean first-time workflow from original local inputs | Not yet integrated or verified |
| Completely independent operation without Termux | Not yet demonstrated |
| Fresh installation on a second device | Pending |

The development build currently uses Termux for its native toolchain and build automation. A prepared-data installation workflow is also available in the private test environment, but neither workflow yet satisfies the entire original goal.

## Latest milestone: fresh on-device shader preparation

On January 1, 2027, the S24 Ultra translated every required shader in a new, isolated cache using the upstream shader tools locally. No PC shader generation was used for this test.

```text
Shaders: 1315 programs in 1569 shader files of your copy; 1315 new to translate.
1315 shaders translated, 0 could not be; cache now holds 1315
Translated shaders: 1315 / 1315
[PASS] Fresh on-device shader preparation completed
```

The output count and non-empty shader files passed verification. Runtime testing with this newly generated cache specifically remains outstanding.

## Follow development

- [Roadmap](ROADMAP.md)
- [Development history](CHANGELOG.md)
- [Testing and evidence](docs/TESTING.md)
- [Upstream Android discussion (#41)](https://github.com/loremipsum1077/NSD3Recomp/issues/41)
- [Upstream Android guide](https://github.com/loremipsum1077/NSD3Recomp/blob/dev/docs/ANDROID.md)

## Downloads and contributions

This repository is initially a public development journal, not a downloadable game or finished installer. No game files, personal game-derived APKs, keys, generated game code, or prepared game assets are included. Please do not attach such material to issues.

If you report a test result, include your device, Android version, the build revision, and a sanitized log. Never share personal keys, signing credentials, or copyrighted game data.

## Credits

Project Spite builds on the work of **loremipsum1077 and the NSD3Recomp contributors**. It is an independent companion project, not an official NSD3Recomp or Blizzard product.

Diablo III and its associated intellectual property belong to their respective owners.
