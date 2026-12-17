# Upload guide — v14.2 paired builds

1. Download the Android project ZIP and its SHA-256 file from the ChatGPT task response.
2. Download the Windows runtime ZIP, its SHA-256 file and the Go launcher source.
3. In this repository, choose **Add file → Upload files** and upload all five files into the repository root in one commit.
4. Open **Actions**. The Android build is named **Build HONOR X6b APK v14.2**. The desktop build is named **Build Fisch External Assistant Windows x64 v14.2**.
5. Open a completed successful run and download its artifact. The Android artifact contains the signed debug APK, checksum, package metadata and permission report. The Windows artifact contains the x64 EXE, checksum and release ZIP.

Do not install a Windows EXE or APK from a run that failed its tests or signature/package verification. The Android artifact is a debug-signed APK; Android may show the standard warning for apps installed outside the Play Store.

A successful CI build still does not substitute for installing the APK on a physical HONOR X6b and running the PC app on the target Windows machine.
