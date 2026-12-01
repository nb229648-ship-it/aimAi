# Carrom AI Assistant — Android starter project

Target device: Realme P3, Android 16  
Package: `com.example.carromai`

## Included
- Android Studio project scaffold
- Overlay permission request
- Floating guide panel that can be shown/hidden
- Placeholder fields for future shot analysis

## Build
1. Install Android Studio with Android SDK Platform 35 or newer.
2. Open this folder in Android Studio.
3. Allow Gradle sync to finish.
4. Connect the Realme P3 with USB debugging enabled.
5. Press **Run** to install the app.
6. Open the app, tap **Grant overlay permission**, and enable permission in Android settings.
7. Return to the app and tap **Show floating guide**.

## Current limitations
This is a starter scaffold, not a finished AI solver. The overlay currently shows placeholders; it does not yet detect the board, calculate real shots, or capture the screen. Those features require a separately implemented and user-consented screen-capture flow and tested board-detection/physics code.

This project is an aiming-assistance prototype only. It does not automate touches, aim, or shots in a competitive game.
