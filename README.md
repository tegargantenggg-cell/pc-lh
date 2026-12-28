# LH Auto Quest Android

1. Upload the contents of this folder to the root of a GitHub repository (or merge into the existing repo).
2. In GitHub Actions, run **Build LH Auto Quest APK**.
3. Download `LH-AutoQuest-APK` from the workflow run's Artifacts.
4. Install `LH-AutoQuest.apk` on Android.

The app opens the official Lantern Hearth web client in Android WebView and injects the Auto Quest runtime from `app/src/main/assets/lh-auto-quest.js`. It does not contain game credentials or modify server data.
