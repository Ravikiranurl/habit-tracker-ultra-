# Orbit — Habit Tracker Ultra

An Android app for tracking daily habits and routines with scheduled reminders.

## App Details

| Field | Value |
| :--- | :--- |
| **App Name** | Orbit |
| **Package** | `com.orbit.lifeos.debug` |
| **Version** | `1.0.0` |
| **Android Support** | Android 8.0+ (`minSdk 26`, `targetSdk 35`) |
| **ABIs** | `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` |
| **File** | [`app.orbit.apk`](./app.orbit.apk) |
| **SHA-256** | `6cbf5c36cd3cb4a7c21db7f11dbe7a8a63f6fb7dbfcd43d51e429c7c9cf450eb` |

## Permissions

- `POST_NOTIFICATIONS` — Habit reminder notifications
- `SCHEDULE_EXACT_ALARM` — Exact-time habit reminders
- `RECEIVE_BOOT_COMPLETED` — Reschedule reminders after device restart
- `VIBRATE` & `WAKE_LOCK` — Haptic feedback and reliable reminder delivery

No `INTERNET` permission is declared in the APK manifest.

## Install

1. Download [`app.orbit.apk`](./app.orbit.apk) on your Android device (Android 8.0 or newer).
2. Open the downloaded file and allow **Install unknown apps** if prompted.
3. Launch **Orbit** and allow notifications/alarms for reminders.

Or install via ADB:

```bash
adb install -r app.orbit.apk
```

## License

Licensed under the [Boost Software License 1.0](./LICENSE).
