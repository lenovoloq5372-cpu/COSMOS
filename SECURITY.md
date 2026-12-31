# Security notes

- Never commit Picovoice AccessKeys, Gemini API keys, or the per-user `.ppn` keyword asset.
- User-entered provider keys are encrypted at rest with Android Keystore-backed AES-GCM. This does not prevent extraction from a rooted/compromised device.
- Gemini is opt-in, disabled by default, and only receives transcript text when the local parser returns UNKNOWN. Credential-like transcripts are blocked before cloud interpretation.
- Voice audio is processed locally by Vosk/Porcupine and is not uploaded or saved by this project.
- Do not use COSMOS to enter passwords, PINs, OTPs, payment information, or execute transactions. The app blocks common credential-entry patterns and sensitive tap labels, but no heuristic can identify every possible credential or unsafe UI label.
- Accessibility and notification access are powerful Android special permissions. Grant only if you trust the installed build; disable them from Android Settings at any time.
- WhatsApp message content is shown in COSMOS for confirmation and then opened as an editable draft. The user must tap Send in WhatsApp.
- Cellular and WhatsApp calls are not placed automatically. COSMOS opens the dialer or WhatsApp chat; the user taps the call control.
- Network requests are limited to model downloads and optional Gemini transcript parsing.
