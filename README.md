# ATLXS FLOAT v1.0

A native Android companion app that displays a persistent, draggable edge handle and an expandable floating sidebar over other apps. The sidebar UI is HTML/CSS/JavaScript loaded locally in an Android WebView.

## Features
- Android `TYPE_APPLICATION_OVERLAY` floating window
- Persistent foreground service while enabled
- Draggable right-edge handle
- Tap to expand/collapse the sidebar
- Local HTML UI; no website hosting required for the overlay UI
- ATLXS image used as the launcher icon

## Build
Open this folder in Android Studio (or a compatible Android Gradle IDE), allow Gradle sync, then build the debug APK using **Build > Build APK(s)**.

Requirements: Android Gradle Plugin 8.6.1, JDK 17, Android SDK Platform 35. The project uses Android's standard SDK only.

## Install and enable
1. Install the generated APK.
2. Open **ATLXS FLOAT**.
3. Tap **ENABLE FLOATING SIDEBAR**.
4. Android opens the **Display over other apps** permission page. Allow ATLXS FLOAT.
5. Return to the app and tap **ENABLE FLOATING SIDEBAR** again.
6. The small `A` handle appears at the right edge. Tap to open/close; drag vertically to reposition.
7. To stop it, reopen ATLXS FLOAT and tap **STOP FLOATING SIDEBAR**.

## Notes
- This is a native Android companion app, not a PWA. A PWA cannot draw over other apps.
- Android may stop the service under battery restrictions. If that happens, allow ATLXS FLOAT to run without battery optimization in Android settings (if your device offers that option).
- Android 14+ requires the special-use foreground-service declaration included in the manifest. Distribution through an app store may require additional policy review and disclosures.
- The sidebar buttons are starter placeholders; they show a toast until their actions are implemented.
