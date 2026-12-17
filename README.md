# Fisch External Assistant v14.2

Paired Windows desktop assistant and native Android observation companion, with the Android layout tuned for the HONOR X6b.

## Build outputs

GitHub Actions builds two separate artifacts:

- `FischExternalAssistant-Windows-x64-v14.2`: Windows x64 bootstrap EXE, runtime source ZIP and SHA-256 files.
- `FischAssistant-HONOR-X6b-APK-v14.2`: installable debug APK, APK checksum and Android package metadata.

The builds are sourced from the checked-in, SHA-256-pinned project bundle under `source_archive/`. The Android companion is offline and observation-only. It imports desktop Test Debug exports selected by the user; it does not capture Roblox's live screen or send gameplay input.

## HONOR X6b profile

The UI targets the nominal 720 × 1612, 6.56-inch, approximately 269-ppi panel. The PPI-derived logical estimate is 428.3 × 958.8 dp before system bars, cutouts, display zoom and font scaling. The UI uses a fluid viewport, safe-area padding, 48 CSS-pixel minimum touch controls and a canvas device-pixel-ratio cap of 2 instead of fixed screen coordinates.

## Verification boundary

Actions verify Python tests, JavaScript/parser tests, Android APK integrity/signature metadata and the Windows x64 PE build. Those checks do not prove perfect live fishing, native PC input on every Windows setup, or physical installation/rendering on an HONOR X6b. Those require target-device testing.