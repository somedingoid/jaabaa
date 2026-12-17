# v14.2 release and build guide

## HONOR X6b APK — ready

The native Android project is already committed to this repository as ten integrity-checked source parts. The APK build succeeded:

https://github.com/somedingoid/jaabaa/actions/runs/50021276621

Open that run and download the artifact named `FischAssistant-HONOR-X6b-APK-v14.2`. It contains the debug-signed APK, SHA-256 file, Android package metadata, permission report, device profile and QA status.

The APK is built for Android API 26+ with target API 34 and compile API 35. It is debug-signed, so Android may show its normal sideload/install warning. The package ID is `com.fischexternalassistant.mobile.debug`.

## Windows x64 PC build

The v14.2 EXE and release ZIP are supplied with the release package. The offline test suite passed 72/72 tests and the launcher was cross-compiled as Windows x64 PE32+.

To reproduce the Windows build in GitHub Actions, upload these three files into the repository root:

- `FischExternalAssistant_v14_2_Windows_Runtime_Source.zip`
- `FischExternalAssistant_v14_2_Windows_Runtime_Source.zip.sha256.txt`
- `FischExternalAssistant_v14_2_Launcher_Source.go`

Then open Actions and run **Build Fisch External Assistant Windows x64 v14.2**, or push an update to one of those three paths. The workflow validates the source hash, runs tests and packaged preflight, then builds and uploads the Windows x64 executable.

## Testing still needed on hardware

A successful Android CI build does not prove behaviour on every HONOR X6b firmware/display setting. Install the APK on the actual handset and check launch, portrait layout, safe areas, document picker, import and long-session memory. Run the EXE on the target Windows PC and check startup, game-window capture, focus handoff and controller behaviour there.

The Android companion is offline and observation-only; it cannot monitor or control Roblox live.
