# Kankon Launcher releases

Built files only (no source code).

- `AppsLauncher-Setup.exe` - run this once to install Kankon Launcher (Windows 10/11, no admin needed).
- `app/version.json` - latest version; the launcher reads it to update itself.
- `app/<version>/AppsLauncher-<version>.zip` - update package used by the launcher.
- `app/mac/version.json` + `app/mac/<version>/Kankon-Launcher-<version>-mac.zip` - Kankon Launcher for Mac (Apple Silicon and Intel).
- `apps/<Id>/version.json` (Windows) and `apps/<Id>Mac/version.json` (Mac) - one folder per app: the latest version, its file and SHA-256, and `description.json` (English and Arabic).
- `website/site.tar.gz` + `website/version.txt` (`<version> <sha256>`) - the kankon.net website; the Synology NAS checks it every 5 minutes and installs new versions by itself.

- `android/iReport/version.json` + `android/iReport/<version>/iReport-<abi>.apk` - iReport File Recovery for Android. The app reads version.json and updates itself (arm64-v8a = new phones, armeabi-v7a = old phones).
- `android/PhotoStudio/version.json` + `android/PhotoStudio/<version>/PhotoStudio-<abi>.apk` - iReport Photo Studio for Android (album sorting, cleanup, photo editing, safe scan). Updates itself the same way.
