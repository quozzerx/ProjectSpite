# Testing and evidence

## Primary test device

- Samsung Galaxy S24 Ultra (SM-S928U)
- ARM64 / Snapdragon 8 Gen 3
- Termux 0.119.0-beta.3 in the development environment
- Manager v0.19-alpha
- Tested experimental NSD3Recomp profile: 788650638b6b-32864b336e44

Results apply to this development device and these tested revisions, not to every Android device.

## Verified results

| Test | Evidence |
| --- | --- |
| Upstream build/update | A real candidate built on the phone, installed using Android's package installer and promoted to the active profile. |
| Live compilation progress | Native task count, elapsed time, progress bar and busy-button state displayed in the manager. |
| Installation integrity | Exported APK SHA-256, signing certificate and package identity checked before installation. |
| Environment inventory | 31 of 31 prerequisites detected on an already configured workspace. |
| Synthetic input persistence | Four document selections survived an app restart, and duplicate selection was rejected. |
| Native tool independence | Two bundled native tools started inside an isolated app sandbox without access to the private Termux runtime. |
| Synthetic archive extraction | Both tools extracted two original unencrypted fixture files; output SHA-256 hashes matched. |
| Large-file handling | 4,294,971,392 bytes copied and independently verified; temporary copies removed. Cancellation cleanup also passed. |
| Prepared asset import | Prepared files imported into app-specific storage; the game launched successfully. |
| Shader preparation | New isolated cache: 1,315 translated, 0 failed; 1,315 nonempty output files verified. |

## Not yet established

- Full clean first-time installation from original authorized local inputs in one guided workflow.
- Real encrypted-input processing in the standalone app sandbox.
- Native Android build without Termux.
- Gameplay using the particular freshly generated shader cache.
- Fresh independent installation on a second device without the existing development workspace.
- Automatic save backups and validated update recovery.
- Broad Android device and version compatibility.

## Reporting a result

Use the following checklist when opening a test report:

- Device and Android version
- Available storage before installation/build
- Manager version and upstream revision
- Operation attempted
- Expected behavior and actual result
- Sanitized log or screenshot
- Whether a clean or previously configured workspace was used

Remove personal paths, account identifiers, credentials and keys from public logs. Do not submit game inputs, game-derived binaries, generated shaders or other proprietary content.
