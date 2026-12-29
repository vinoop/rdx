# RandomExtreme Android WebView

Kotlin Android app for https://randomextreme.com.

## Build with Android Studio
1. Open this folder in Android Studio (Hedgehog or newer).
2. Allow Gradle sync and install Android SDK 35 if prompted.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Build automatically with GitHub Actions
1. Create a GitHub repository named `RandomExtreme`.
2. Upload/push all project files to the repository root.
3. Open **Actions**. The workflow builds on each push to `main` or `master`.
4. Open the completed workflow run and download the `RandomExtreme-debug-apk` artifact.

## App details
- App name: RandomExtreme
- Package: `com.randomextreme.app`
- Website: `https://randomextreme.com`
- Supports WebView navigation, upload chooser, loading progress and offline retry.

## Notes
- This starter supports the Android file picker for website uploads (images, videos and PDFs).
- Push notifications are not enabled yet. They require Firebase project configuration and the website's notification/backend integration.
- For production release, configure a private signing key and create a signed release APK/AAB.
