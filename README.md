# ME — AI Smart Mirror (Android starter)

This is an Android Studio starter project for the ME smart mirror app. It opens the front camera, shows a live mirror preview, and uses Google ML Kit face detection to display a face box.

## Build an APK
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder in Android Studio.
3. Allow Gradle to sync and download dependencies.
4. Connect an Android phone with USB debugging enabled, or use an emulator with a front camera.
5. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. Android Studio will show the APK location when the build completes.

## Notes
- Camera permission is requested at runtime.
- Face detection is on-device; this starter does not upload camera frames.
- Face detection is not medical or dermatological analysis.
- The overlay is a simple proportional guide and may need device-specific alignment tuning.
- This is source code, not a precompiled APK. An Android SDK/Gradle build environment is required to produce the APK.
