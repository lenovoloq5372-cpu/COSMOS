# COSMOS — Personal Android Voice-Control Assistant

COSMOS is a native Kotlin/Jetpack Compose Android application for personal, voice-driven phone control. It is local-first: the microphone audio is processed on the phone by Porcupine (wake phrase) and Vosk (speech-to-text). An optional Gemini fallback receives recognized text only and is disabled by default.

> **Build status:** This project source has been generated and statically reviewed, but it has **not** been compiled or exercised on a physical Samsung phone in this environment. A working Android Studio/SDK installation is required to build it; wake-word operation also requires your own Picovoice keyword file and AccessKey. Do not treat the untested source as a verified release APK.

## 1. Compatibility assumptions

- Android API 26 (Android 8.0) minimum.
- Compile SDK 36 / target SDK 36.
- Java 17 toolchain; Gradle 9.6.0; Android Gradle Plugin 9.4.1; Kotlin Compose plugin 2.5.0.
- Intended for recent Samsung Galaxy phones, but no exact model or One UI version was supplied. Test permissions, flashlight, battery behavior, speech models, and accessibility automation on the target phone.

The Gradle wrapper scripts in this archive bootstrap the official Gradle wrapper JAR on first invocation, then download the pinned Gradle distribution. Internet access is also needed for Android Gradle Plugin and Maven dependencies.

## 2. Architecture

```text
Microphone
   │
   ├── Porcupine custom keyword detector (on-device, “Okay Cosmos”)
   │
   └── Vosk one-shot speech recognition (on-device, English OR Hindi model)
          │
          ▼
   LocalCommandInterpreter
          │ unknown intent only, when enabled
          ▼
   Optional Gemini structured-JSON intent fallback (text transcript only)
          │
          ▼
   CommandValidator / sensitive-action guard
          │
          ▼
   PhoneAutomation
     ├── Android intents and system APIs
     ├── Android AccessibilityService (explicit user opt-in)
     ├── Contacts provider (explicit permission)
     └── NotificationListenerService (optional explicit access)
          │
          ▼
   Compose status UI + Android TextToSpeech
```

### Speech and wake-word components

- **Vosk:** downloaded from the in-app Setup section. The English and Hindi model archives are installed separately. Only one recognition language is selected at a time. The small models are intended for mobile use, but recognition quality varies with accent, microphone, noise, and device performance. Hindi-English code-switching (Hinglish) is not guaranteed by either single-language model.
- **Porcupine:** the Android SDK performs keyword spotting locally. The custom phrase model is not embedded because it is a per-keyword vendor-generated artifact. See **Wake-word setup** below.
- **Text-to-Speech:** Android's built-in TTS engine; language voice availability depends on the phone's installed TTS packages. Speech speed is adjustable in Setup. The Text-to-speech voice settings button opens Android's own voice selection/data-download screen, where an offline voice can be installed when the selected engine provides one.
- **Manual mode:** “Speak once” works without Porcupine once a Vosk model is installed. The command text field is available to test intent parsing even before installing speech assets.

## 3. Build and install

### Requirements

1. Android Studio with Android SDK Platform 36 and Build Tools installed.
2. JDK 17 or the JDK bundled with a compatible recent Android Studio release.
3. Internet access for the first Gradle sync and dependency/model downloads.
4. A physical Android phone for meaningful microphone, wake-word, accessibility, and Samsung battery testing.

### Android Studio

1. Extract the ZIP.
2. Open a terminal in the extracted `COSMOS` folder and run `.\gradlew.bat --version` on Windows or `./gradlew --version` on macOS/Linux. This first run downloads the Gradle wrapper JAR and the pinned Gradle distribution; internet access is required.
3. Open the extracted `COSMOS` folder (the folder containing `settings.gradle.kts`) in Android Studio.
4. Allow Gradle sync to complete and install SDK components if Android Studio requests them.
5. Select the `app` run configuration and install to the phone, or build the debug APK from **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
6. On the phone, open COSMOS and grant microphone permission when prompted.

### Command line

Windows PowerShell:

```powershell
.\gradlew.bat :app:assembleDebug
```

macOS / Linux:

```bash
chmod +x ./gradlew
./gradlew :app:assembleDebug
```

The APK is written to:

```text
app/build/outputs/apk/debug/app-debug.apk
```

Install with ADB:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Run local unit tests:

```bash
./gradlew :app:testDebugUnitTest
```

On Windows use `.\gradlew.bat :app:testDebugUnitTest` (from PowerShell, run `.\gradlew.bat :app:testDebugUnitTest`).

## 4. First-run setup

1. Open COSMOS.
2. In **Setup & Permissions → Offline Speech**, download the English model or Hindi model. Model downloads need internet and device storage. Select the matching language after download.
3. Grant microphone permission.
4. To use Home, Back, Recents, tap, scroll, long-press, text entry, visible-screen reading, or screenshots, enable **COSMOS Accessibility** in Android Accessibility settings. This access is powerful: Android will let the service inspect accessible screen text and perform gestures across apps. Enable it only if you trust this app and understand the scope.
5. Grant Contacts permission only if you want contact-name resolution for WhatsApp or the dialer.
6. Grant notification access only if you want COSMOS to read the latest notification summary. COSMOS holds one short summary in memory; it does not upload it.
7. Grant “Modify system settings” only if you want brightness changes.
8. Grant Camera permission only if the device requests it for flashlight control.

## 5. Custom “Okay Cosmos” wake word

The wake phrase model is intentionally not a placeholder. You must supply the actual custom `.ppn` generated for the phrase:

1. Create/sign in to a Picovoice Console account: <https://console.picovoice.ai/>.
2. Create a custom Porcupine keyword for **Okay Cosmos** and choose **Android** as the target platform. Choose the model language that matches your phrase.
3. Download the Android `.ppn` keyword file.
4. In the Android project, create `app/src/main/assets/` if it does not exist.
5. Copy the file there and rename it exactly:

   `okay-cosmos_android.ppn`

6. Build/install the app again so the asset is packaged into the APK.
7. Paste your Picovoice AccessKey into **Setup & Permissions → Custom Wake Phrase** and tap **Save key encrypted on device**.
8. Press **Hands-free** while COSMOS is visible. Android will display a persistent microphone foreground-service notification. Say “Okay Cosmos”, then speak the phone command.

The AccessKey is entered in the UI and encrypted at rest using Android Keystore-backed AES-GCM. Do not commit it to source control. The custom keyword file is also ignored by `.gitignore` because it is a personal/vendor-generated asset.

If the custom model or key is missing, hands-free mode stops with an explanatory message; the app does not silently pretend that wake-word detection is active. Manual “Speak once” mode remains available.

Picovoice account, keyword-generation, licensing, and usage terms are controlled by Picovoice. This project does not include a vendor-generated AccessKey or custom keyword asset.

## 6. Optional Gemini fallback

Gemini is disabled by default. To enable it:

1. Create an API key using Google's Gemini API documentation: <https://ai.google.dev/gemini-api/docs/api-key>.
2. Enter the key in **Optional Gemini Fallback** and save it. It is encrypted at rest with Android Keystore.
3. Enable the switch.

Gemini is only called when the local parser returns `UNKNOWN` and a key is present. The request sends the recognized transcript text and a command-parsing prompt to Google's Gemini API. It does **not** send microphone audio, Vosk model files, contacts, notification content, or the screen contents. Credential-like utterances containing common password/PIN/OTP words are blocked from Gemini requests and from automatic text entry by the local safety checks.

A key stored in a mobile app is not a strong production secret: a determined attacker with a rooted or compromised device can inspect app memory or network traffic. For a publicly distributed app, use a small authenticated backend proxy with quotas and key restrictions rather than embedding a provider key in every installation. Gemini requests require internet and may incur charges under your Google AI account terms. No paid voice/TTS service is used.

The default model name is set in `app/build.gradle.kts` as `GEMINI_MODEL`. Change it there if Google changes model availability or your account does not have access.

## 7. Supported actions and actual boundaries

| Command family | Current implementation | Important boundary |
|---|---|---|
| Open apps | Match installed launcher labels and launch app | App visibility/package availability varies by Android version and app |
| Leave current app | Return to Home using Accessibility global action | Android does not let ordinary apps force-stop another app |
| Home / Back / Recents / notification shade | Accessibility global actions | Requires enabling COSMOS Accessibility |
| Tap / long press / scroll / dictate text | Accessibility node actions and gestures | Only works when the target exposes accessible nodes and the right field is focused |
| Read visible screen | Reads text exposed by the active window's accessibility tree | Some apps, secure screens, custom canvases, or protected content expose no readable text |
| Screenshot | Accessibility screenshot API on Android 11+; saves under Pictures/COSMOS | Requires Accessibility enabled and Android/system permission; protected content may be blocked |
| Media volume / play-pause | AudioManager and media key dispatch | Volume command controls the media stream; media apps choose whether to respond |
| Brightness | Android system brightness setting | Requires the special “Modify system settings” app access; automatic brightness may override it |
| Flashlight | CameraManager torch API | Requires a flash-equipped camera and possibly Camera permission; some OEM states block it |
| Wi-Fi / Bluetooth | Opens the corresponding Android Settings screen | Does not silently toggle radios; Android restricts direct third-party toggling |
| Camera / browser / YouTube / Google search | Standard Android intents and HTTPS search URLs | The destination app/browser controls the actual result, playback, and navigation |
| Timer / alarm | Opens the Android Clock setup flow with the requested values | The Clock app may ask the user to confirm/save |
| Samsung Notes | Launches Samsung Notes if installed and visible | Not installed on every Galaxy device; no private Samsung Notes database API is used |
| Dial contact | Resolves a contact and opens ACTION_DIAL | COSMOS does not place the cellular call; user taps Call in the dialer |
| WhatsApp chat | Resolves a contact and opens the WhatsApp deep link | Requires Contacts permission, an unambiguous saved number, and WhatsApp installed |
| WhatsApp message | Shows confirmation in COSMOS and opens a draft with the exact dictated text | User must inspect and tap Send inside WhatsApp; COSMOS does not auto-send |
| WhatsApp voice call | Shows confirmation and opens the contact chat | User must tap WhatsApp's call icon; no supported public call intent is assumed |
| Notification summary | Reads the latest short notification title/body held in memory | Requires Notification access; not every notification exposes text |

**Not implemented as unrestricted operations:** silently placing calls, automatically sending WhatsApp messages, force-stopping other apps, bypassing a lock screen, entering passwords/PINs/OTPs, financial transactions, silent Wi-Fi/Bluetooth switches, or controlling private UI that apps do not expose to Accessibility. Sensitive payment/security tap labels are rejected by the command validator. Android may still reject any operation at runtime.

## 8. Android background and Samsung battery behavior

- Start hands-free mode while the COSMOS Activity is visible and microphone permission is granted. The microphone foreground service shows an ongoing notification with a Stop action.
- If you change wake sensitivity while listening, stop and start Hands-free again to recreate the Porcupine engine with the new sensitivity value.
- Android 14+ enforces while-in-use restrictions on microphone foreground services. An ordinary app cannot freely launch a microphone service from the background. Newer Android versions also restrict starting microphone foreground services from boot receivers. COSMOS therefore does not claim guaranteed auto-start after reboot.
- If Android kills the process, the user may need to reopen COSMOS and press Hands-free again. Force-stop, revoked permissions, battery saver, OS upgrades, OEM policy, or memory pressure can stop listening.
- Screen-off listening may continue while the foreground microphone service is running and the device allows it, but Samsung firmware and Android power management can still interrupt it. This is not guaranteed 24/7 service.
- The low-power wake-word engine is separate from the more expensive speech-recognition pass: Vosk runs only after the wake phrase (or user taps Speak once). After a command, COSMOS waits briefly for TTS to finish before restarting wake detection so it does not hear its own voice.

On many Samsung One UI versions, check the equivalent of:

1. **Settings → Apps → COSMOS → Battery → Unrestricted** (wording varies).
2. **Settings → Battery → Background usage limits**; remove COSMOS from Sleeping apps / Deep sleeping apps and, where available, add it to Never auto sleeping apps.
3. Keep COSMOS notifications enabled. Do not use Power saving mode while testing hands-free wake.
4. Re-open COSMOS after a restart and manually enable Hands-free.

Samsung changes these menus between One UI releases, so follow the labels shown on your particular phone.

## 9. Privacy and data handling

- Vosk speech recognition receives microphone audio locally in-process. Audio buffers are discarded after each recognition pass; this app does not save voice recordings.
- Porcupine performs wake-word detection on the phone. The `.ppn` keyword model and AccessKey are supplied by the user.
- Gemini receives only text transcripts for unknown commands when the user has enabled it and saved a key. The `GeminiInterpreter.kt` file contains the request construction.
- Contacts are queried locally only after Contacts permission is granted. Contact names/numbers are not included in the Gemini prompt.
- Notification summary is held only in process memory after user-granted Notification access.
- Accessibility can expose text from other apps. It is used only when a user-requested command asks to inspect or act on the screen. Avoid enabling the service if you do not want to grant this capability.
- Android Keystore protects locally stored API tokens at rest. It does not make a mobile API key impossible to extract from a compromised phone.
- Android backup is disabled in the manifest.

## 10. Test checklist for a real Samsung phone

- Install and launch; grant microphone permission; confirm the app opens without runtime permission errors.
- Download the English Vosk model; try “Open WhatsApp”, “Go home”, “Volume up”, and “Set a timer for 1 minute” in Speak once mode.
- Repeat using the Hindi model with Hindi commands. Test Hinglish separately and expect model-dependent misses.
- Enable Accessibility; check Home, Back, Recents, scroll, tap text, type text into a harmless field, and read visible text.
- Enable Notification access; receive a notification and ask COSMOS to read the latest notification.
- Grant Contacts access; try a unique contact name. Add duplicate contacts to verify the app rejects ambiguity.
- Set up the Picovoice keyword file and AccessKey; enable Hands-free from the foreground Activity; test wake detection while screen on, then screen off, then with battery saver enabled (expect OEM differences).
- Confirm WhatsApp message flow displays the exact dictated text, then opens a draft; verify it does not press Send.
- Confirm WhatsApp call flow opens the correct chat but requires you to tap the call control.
- Test volume, brightness, flashlight, Wi-Fi/Bluetooth settings launch, camera, timer, alarm, Google search, YouTube search, and Samsung Notes only if installed.
- Revoke each special permission and confirm COSMOS reports that Android blocked the action instead of claiming success.
- Restart the phone and verify hands-free is not falsely shown as auto-restored; start it again from COSMOS.

## 11. Troubleshooting

**“Offline speech model not installed”** — Select English or Hindi and download its model from Setup. Check free storage and internet connectivity. If you switch languages, download that language's model too.

**Vosk returns empty text** — Move closer to the microphone, reduce background noise, confirm the selected language/model, and check that another app is not monopolizing microphone input.

**Hands-free says keyword model missing** — Confirm the file is named `okay-cosmos_android.ppn` and is under `app/src/main/assets/`; rebuild and reinstall. It is not downloaded at runtime.

**Porcupine AccessKey rejected** — Verify the key, keyword target platform, and vendor account access. Ensure the keyword file was generated for Android and the language used for the wake phrase.

**Foreground service refused** — Open COSMOS visibly, regrant microphone permission, enable notifications where required, and press Hands-free from the app. Android may block background-start attempts.

**Home / tap / scroll does nothing** — Re-enable COSMOS Accessibility in Android settings. Keep the target visible; many protected/custom-drawn app screens do not expose accessibility nodes.

**Contact not found or ambiguous** — Grant Contacts permission, ensure the name matches a saved contact, and store the phone number with the correct country code. COSMOS intentionally refuses ambiguous matches.

**WhatsApp does not open** — Check WhatsApp installation, app defaults, the saved contact number, and that the device has internet for the `wa.me` deep link.

**Gemini does not interpret the request** — Confirm the toggle is on, the API key is saved, internet is available, the model identifier is enabled for your account, and the request is not credential-like. Local commands do not need Gemini.

**Screen-off detection stops** — Check Samsung battery settings above, ensure the ongoing notification remains, and restart Hands-free from the Activity. Android and OEM policy can still stop it.

## 12. Project layout

```text
COSMOS/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/cosmos/assistant/
│       │   │   ├── MainActivity.kt
│       │   │   ├── automation/       # app launch + phone/system actions
│       │   │   ├── core/             # command model, parser, validator, Gemini
│       │   │   ├── data/             # preferences, contacts, encrypted secrets, models
│       │   │   ├── service/          # microphone FGS, Accessibility, notifications
│       │   │   ├── speech/           # Porcupine + Vosk adapters
│       │   │   └── ui/               # Compose theme and interface
│       │   ├── assets/               # custom .ppn placement instructions
│       │   └── res/                  # strings, theme, accessibility service config
│       └── test/                     # local parser and validation unit tests
├── gradle/wrapper/gradle-wrapper.properties
├── gradlew / gradlew.bat
├── settings.gradle.kts
├── SECURITY.md
└── README.md
```

## 13. Known implementation limits

This is a substantial first implementation of the personal assistant workflow, not a finished commercial release. Exact speech accuracy, custom wake-word accuracy, background behavior, Samsung app compatibility, and Accessibility actions require real device testing. Some requested features are intentionally reduced to Android-supported alternatives, as documented above. The project intentionally does not bundle vendor secrets, downloaded machine-learning model archives, or a generated custom wake-word binary.
