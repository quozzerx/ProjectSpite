# Development history

These entries summarize verified development milestones. Versions are internal experimental manager/build revisions, not public software releases.

## 2027-01-01 — Public developer source archive

- Published the sanitized pre-v0.19 source snapshot and the separate v0.19 manager integration patch under GPL-3.0-only.
- Removed personal build fingerprints, excluded private signing material, active candidate state, and game-derived outputs.
- Development paused; the public archive is a reference handoff, not a clean-build release or a playable game.

## 2027-01-01 — Fresh shader preparation

- Generated a new shader cache entirely on the Samsung Galaxy S24 Ultra using Termux and upstream tools.
- 1,315 shader programs from 1,569 shader files; all 1,315 translated successfully, with zero translation failures.
- Verified the new output count. Specific runtime testing with the new cache is pending.
- Exported a private prepared-install kit for personal testing; no game-derived binaries or data are intended for public distribution.

## 2026-12-31 — Manager v0.19-alpha and input/install workflow

- Simplified the manager interface to play, update and advanced tools.
- Tested actual upstream update with live build progress: NSD3Recomp revision d1353ad to 7886506. The candidate was verified, installed and promoted; the pending-update marker was cleared.
- Added setup inventory, toolchain checks and workspace preparation for an existing development environment.
- Implemented persistent document selection and duplicate selection rejection.
- Verified small synthetic input staging and cleanup.
- Verified a synthetic file of 4,294,971,392 bytes (4 GiB + 4 KiB) using SHA-256, including cancellation cleanup.
- Tested guided environment readiness.
- Developed prepared asset import and integrated the importer into the packaging recipe for future builds.
- Tested fresh installation of the experimental game package using a previously built APK, then imported prepared assets and launched the game successfully.
- Tested launching the installed game through the manager.

The successful prepared-install tests are distinct from a fresh build using original game inputs.

## 2026-12-30 — Native extractor probes

- Bundled ARM64 native archive tools and their required runtime in an isolated Android test application.
- Both hactool and nstool started in the application sandbox without access to Termux's private runtime.
- Both tools extracted a small, original, unencrypted synthetic PFS0 fixture, with exact output hashes verified.
- Encrypted game-input preparation outside Termux was not tested.

## 2026-12-29 — GUI-driven upstream update

- Completed a real upstream update from revision 2042f21 to d1353ad on the S24 Ultra.
- Verified candidate preparation, signing, installation and activation.
- Preserved the prior build profile during preparation.

## 2026-12-27 to 2026-12-28 — Initial proof of concept

- Established the ARM64 Android development toolchain using Termux.
- Demonstrated local native compilation, APK packaging/signing and game execution.
- Developed the initial build automation and experimental Android manager.
- Established separate experimental package and build profiles to protect the existing installation during development.
