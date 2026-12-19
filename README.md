# TFT Pool Tracker - Android Studio project

This is an Android WebView wrapper around the current TFT Pool Tracker prototype.

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder (`TFT_Pool_Tracker_Android`) as an existing project.
3. Allow Android Studio to install the Android SDK Platform 35 and the matching Gradle plugin dependencies.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Current capabilities
- Add champions and set their cost and initial pool count.
- Enter copies held by you and copies confirmed on opponents.
- Calculate estimated copies remaining and copies needed for 3-star.
- Store entries locally on the device through browser local storage.

## Important limitations
- This app does NOT capture the TFT screen, inspect opponents automatically, or read Riot game data.
- Opponent counts must be entered manually. Incorrect or incomplete inputs produce incorrect estimates.
- Initial pool sizes must be entered for the correct TFT set/patch. No current-set roster or pool database is bundled yet.
- This project is source code, not a prebuilt APK. It requires Android Studio/Android SDK to build and sign an APK.
