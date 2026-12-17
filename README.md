# Fisch External Assistant v14.2

This repository contains the paired-build pipeline for the v14.2 Windows desktop assistant and the native Android observation companion tuned to the HONOR X6b.

## Upload the verified source packages

GitHub cannot build the APK or PC launcher until the source packages are present. Upload these files to the repository root in one commit (drag-and-drop via GitHub's Add file → Upload files is fine):

| File | Purpose |
|---|---|
| `FischAssistant_HONOR_X6b_Android_Project_v14_2.zip` | Native Android project source |
| `FischAssistant_HONOR_X6b_Android_Project_v14_2.zip.sha256.txt` | SHA-256 for Android source |
| `FischExternalAssistant_v14_2_Windows_Runtime_Source.zip` | Current Windows runtime source |
| `FischExternalAssistant_v14_2_Windows_Runtime_Source.zip.sha256.txt` | SHA-256 for Windows source |
| `FischExternalAssistant_v14_2_Launcher_Source.go` | Windows GUI bootstrap source |

The Android workflow starts when its project ZIP/checksum changes. It runs parser tests, JavaScript syntax checking, Android manifest/profile checks, builds the APK with JDK 17 / Android SDK 35 / Gradle 8.9, verifies its package ID and signature, checks the resulting permissions, and uploads an Actions artifact.

The Windows workflow starts when its source ZIP/checksum/launcher changes. It compiles the Python sources, runs the offline regression suite, runs packaged preflight, cross-compiles an x64 Windows GUI EXE and uploads the EXE, checksum and release ZIP.

## HONOR X6b target

The app is tuned around the published nominal display profile: 720 × 1612 pixels, 6.56 inches, approximately 269 ppi. The PPI-derived estimate is approximately 428.3 × 958.8 dp before system bars, display zoom, cutouts and font scaling. The interface uses fluid layout, safe-area padding, large touch targets and a canvas device-pixel-ratio cap instead of fixed screen coordinates.

## What the Android companion does

The Android app is a local/offline observation and Test Debug import companion. It imports files the user chooses from storage. It does not capture Roblox's live screen, read another app's private pixels, inject gameplay input, or run a background fishing macro. That would require separate, user-consented Android integrations and target-device testing.

## Verification boundary

The local v14.2 checks include 72/72 desktop Python tests, 22 mobile parser assertions, JavaScript syntax checks, Android manifest validation, source archive integrity and a Windows x64 PE cross-compile. These are not proof of a perfect live session or physical-device compatibility. GitHub Actions and a real HONOR X6b/Windows PC smoke test are the next verification gates.
