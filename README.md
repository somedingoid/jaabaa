# Fisch External Assistant v14.2

Paired v14.2 release: Windows x64 desktop assistant plus a native, offline Android observation companion tuned for the HONOR X6b.

## Android — build already completed

The Android source is committed as ten verified base64 parts under `android_project_archive/`. `ANDROID_PROJECT_SHA256.txt` pins the complete source ZIP and `ANDROID_PROJECT_PART_COUNT.txt` triggers the build only after all ten parts exist.

**Successful build:** [GitHub Actions — HONOR X6b APK v14.2](https://github.com/somedingoid/jaabaa/actions/runs/50021276621)

The successful run built and signed the debug APK, checked its package ID and permissions, and uploaded the artifact named `FischAssistant-HONOR-X6b-APK-v14.2`. The artifact expires after 30 days from the build date. Download it from the run's Artifacts section.

## Windows PC — ready-to-use build and rebuild workflow

The v14.2 Windows x64 launcher and runtime source are included with the release package delivered alongside this repository. The local QA suite passed 72/72 tests and the EXE cross-compiled as a Windows x64 PE32+ GUI application.

To rebuild it through GitHub Actions, upload these three files into the repository root:

| File | Purpose |
|---|---|
| `FischExternalAssistant_v14_2_Windows_Runtime_Source.zip` | Windows runtime source |
| `FischExternalAssistant_v14_2_Windows_Runtime_Source.zip.sha256.txt` | Pinned source checksum |
| `FischExternalAssistant_v14_2_Launcher_Source.go` | Windows GUI bootstrap source |

The Windows workflow checks the source hash, compiles Python files, runs the offline regression suite and packaged Windows preflight, cross-compiles the x64 launcher and uploads an EXE/release ZIP artifact.

## HONOR X6b target profile

The interface is tuned around the published nominal 720 × 1612 px, 6.56-inch, approximately 269-ppi display. The PPI-derived estimate is approximately 428.3 × 958.8 dp before system bars, cutouts, display zoom and font scaling. The Android layout uses fluid sizing, safe-area padding, minimum 48 CSS-pixel controls and a canvas device-pixel-ratio cap of 2, not fixed screen-coordinate taps.

## Android companion scope

The Android app is a local/offline observation and Test Debug import companion. It imports files the user explicitly selects. It does not capture Roblox's live screen, access another app's private pixels, inject gameplay input or run an on-device fishing macro.

## Verification boundary

Verified: 72/72 desktop Python tests, 22 mobile parser assertions, Android JavaScript/manifest/config checks, successful GitHub APK build, APK ZIP integrity, signing verification, package ID and restricted-permission scan, plus Windows x64 PE cross-compilation.

Not verified: physical installation/rendering and MagicOS lifecycle on an actual HONOR X6b, native Windows runtime on the user's PC, or perfect live performance across all Fisch rods and updates. Those require real target-device sessions; CI cannot prove them.
