# Bangla English Keyboard

Android Studio project for a basic bilingual Bangla/English on-screen keyboard.

## Included
- Android input method service (IME)
- Bangla character layout and English QWERTY layout toggle
- Clipboard history (up to 30 items saved locally)
- Paste latest item, copy/cut selected text, select all, backspace and enter
- No network permission; typed text is not uploaded

## Build
1. Open this folder in Android Studio (Hedgehog or newer).
2. Let Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Install the generated APK on your Android device.
5. Open the app, tap **Enable keyboard**, enable Bangla English Keyboard.
6. Tap **Choose keyboard** and select it.

## Important limitations
This is a starter keyboard project, not a finished Play Store release. Bangla layout is character-based (not phonetic Avro-style transliteration), and the number/symbol layer is a placeholder. Clipboard history stores text copied using this keyboard's Copy/Cut controls; Android restricts background clipboard reading on modern versions, so it cannot silently capture every copy made in other apps. Review and test on your Android version before daily use.
