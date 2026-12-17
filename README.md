# MAXX AI – Android starter project

Configured as requested:
- App: MAXX AI
- Voice mode: Voice + Text
- Speech language: Hindi (hi-IN)
- Android TextToSpeech: requests Hindi voice from the phone's installed TTS engine.
- Minimum Android: 8.0 (API 26)

## Important limitations
This is a starter/demo app, not a full online AI assistant yet. Its replies are local demo replies. Real AI chat needs a secure HTTPS backend. Do not put an API key directly in the APK. The exact female voice depends on the Hindi voices installed in Android Text-to-Speech settings; select a natural Indian female Hindi voice there if available.

## Build from an Android phone
Recommended: use GitHub Actions to build in the cloud, because installing the full Android SDK and Gradle toolchain directly in Termux is difficult and storage-heavy.

1. Extract this ZIP.
2. Create a new GitHub repository in your browser.
3. Upload the extracted project files and folders to the repository root.
4. Open the repository's Actions tab.
5. Select `Build MAXX AI APK` and tap `Run workflow` (or push to `main`).
6. Open the completed workflow run, scroll to Artifacts, and download `MAXX_AI-debug-apk`.
7. Extract the artifact ZIP and install `app-debug.apk`. Android may ask you to allow installs from that browser/file manager.

## Local build
A Gradle wrapper is not included in this starter archive. If you have a configured Android/Gradle environment, run:
`gradle assembleDebug`
The APK output is:
`app/build/outputs/apk/debug/app-debug.apk`

## Permissions
Microphone access is requested only when the voice button is used. Speech recognition may use the Android speech service and may require internet depending on the device configuration.
