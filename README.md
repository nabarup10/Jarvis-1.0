# Jarvis 1.0 (Android)

This is a complete Android Studio / GitHub Actions project for a personal voice assistant.

## Build with GitHub Actions

1. Upload the contents of this project to the root of a GitHub repository.
2. Open the repository's **Actions** tab.
3. Run **Build Jarvis APK** (or push a commit).
4. Wait for the workflow to finish with a green check.
5. Open that workflow run and download the `Jarvis-1.0-APK` artifact.
6. Extract the downloaded ZIP. Inside is `Jarvis-1.0.apk`.
7. Tap the APK on your Android phone to install it.

The green check means the APK built. It does not install the APK on your phone.

## First launch

1. Open Jarvis.
2. Enter a Gemini API key that you control.
3. Allow microphone permission.
4. Allow display-over-other-apps permission for the floating orb.
5. Accept Android's screen-sharing prompt if you want screen awareness. If declined, voice-only mode starts.
6. Keep the Jarvis notification visible while it runs.
7. Say **“Jarvis”**, wait for the assistant prompt, and ask your question.
8. Tap the floating orb to toggle its awake state. Drag it to move it.
9. Stop it with the Stop button in the notification or in the app.

## Important notes

- Vosk speech recognition runs on-device. Gemini answers require an internet connection and a valid API key.
- Screen content is attached only when your spoken request clearly asks about the screen. Android's screen-sharing permission is required.
- Android may stop microphone services because of battery restrictions. If that happens, open Jarvis and start it again. Check your device's app battery settings if it repeatedly stops.
- The app stores the API key in private app preferences, but this sample does not use hardware-backed encryption. Treat the key as private and do not share the installed app with the key saved.
- The assistant does not control other apps or perform actions on the phone. It answers spoken questions.
- The exact British voice depends on the text-to-speech voices installed on the phone. Select an English (UK) voice in Android text-to-speech settings if needed.
- This project targets Android 14 (API 34) behavior and compiles against API 35. It must be tested on the target device; Android/OEM behavior can vary.
