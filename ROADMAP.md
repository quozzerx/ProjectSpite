# Project Spite roadmap

## Definition of success

A user starts with a compatible Android device and their own authorized local game inputs. They install Project Spite, select those inputs, and follow a guided workflow to install and launch their personal build. They do not need to compile anything on a PC or enter terminal commands.

Android's normal installation approval is expected. A PC may be used for copying files, but it must not perform the build.

## Milestone 1 — Individual stages on Android

- [x] Native compilation on ARM64 with a local toolchain.
- [x] APK packaging, signing and installation.
- [x] Candidate update build and profile promotion.
- [x] Native archive-tool startup and unencrypted synthetic extraction outside Termux.
- [x] File selection and persistent permissions.
- [x] Synthetic multi-gigabyte staging and cleanup.
- [x] Prepared asset import and game launch on the development device.
- [x] Fresh on-device shader preparation (1315 of 1315).

## Milestone 2 — First-time installation orchestration

- [ ] Establish an isolated first-time workspace, with verified dependencies and storage preflight.
- [ ] Connect authorized local inputs to a supported preparation backend and the existing build workflow.
- [ ] Integrate fresh shader preparation with clear failure reporting.
- [ ] Connect preparation, native compilation, packaging, signing and installation in one guided run.
- [ ] Confirm runtime operation with newly prepared data and shaders.
- [ ] Verify safe cancellation, recovery, and removal of temporary copies without deleting originals.
- [ ] Make the installer clearly report which stages completed and which still require action.

Individual stages have been demonstrated, but their successful results do not prove a complete first-time workflow.

## Milestone 3 — Clean-device acceptance

- [ ] Test on a clean Android workspace without an existing personal APK, prepared assets, shader cache, or active build profile.
- [ ] Perform first installation and launch without PC compilation or manual shell commands.
- [ ] Test creation and retention of a disposable save across a subsequent update.
- [ ] Test automatic save backup and recovery before recommending updates to general users.
- [ ] Test on an additional compatible device (planned: AYN Thor).
- [ ] Document storage requirements, device compatibility, limitations and troubleshooting.

A PC-free build using Termux internally is a possible intermediate milestone. A fully standalone manager without a separate Termux installation is not yet proven and must be identified separately.

## Milestone 4 — Public release readiness

- [ ] Review upstream and dependency licensing and source distribution obligations.
- [ ] Audit the package and documentation for accidental inclusion of private or proprietary material.
- [ ] Establish a reproducible, user-local build and signing workflow.
- [ ] Publish verified installation instructions and a compatibility list.
- [ ] Only mark the original goal complete after the clean-device acceptance test succeeds.

No release date is promised. Progress is measured by acceptance tests rather than version numbers.
