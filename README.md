# Ders Takip Android

This project wraps the Ders Takip web app in an Android WebView.

## Build APK without a computer (GitHub Actions)

1. Create a GitHub account and a new repository.
2. Upload the contents of this project ZIP to the repository (upload the files and folders inside `DersTakipAndroid`, not the outer folder itself).
3. Open the repository's **Actions** tab.
4. Select **Build Ders Takip APK** and press **Run workflow**.
5. When the run finishes successfully, open it and download the `ders-takip-debug-apk` artifact.
6. Extract the downloaded artifact ZIP. Install `app-debug.apk` on your Android phone.

The workflow builds a debug APK using Java 17, Gradle 8.9, and Android SDK 35.

## Build with Android Studio

Requires Android Studio, JDK 17, and Android SDK Platform 35. Open this folder in Android Studio, sync Gradle, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- The original web app is in `app/src/main/assets/index.html`.
- The app uses WebView with JavaScript and DOM storage enabled.
- Test JSON import/export on the target device; WebView file-download behavior can vary by Android version.
