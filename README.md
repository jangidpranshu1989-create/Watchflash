# WatchFlash

An open-source Android app for creating and uploading custom watch faces to Bluetooth (BLE) smartwatches. Pick any photo, crop and position it for your watch's screen shape, and send it to the watch over BLE.

## Features

- **Image picker:** choose any photo from the gallery
- **Interactive crop:** pinch to zoom, drag and rotate, with a live preview masked to the watch shape
- **Watch profiles:** choose the watch type and screen shape (round or square) and the output format
- **BLE upload:** `BleManager` scans for and connects to the watch, then transfers the generated face
- Reset and regenerate the crop at any time

## Tech stack

Kotlin, Jetpack Compose, Material 3, ViewModel and StateFlow, and the Android Bluetooth LE APIs.

## Build and run

Requirements: Android Studio (latest stable), JDK 17 and an Android device or emulator.

```bash
git clone https://github.com/jangidpranshu1989-create/Watchflash.git
cd Watchflash
cp .env.example .env          # add GEMINI_API_KEY if you use the AI features
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

Run the tests with `./gradlew test`. They include Robolectric and screenshot tests.

Grant the Bluetooth and nearby devices permissions when the app asks for them.
