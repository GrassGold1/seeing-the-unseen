# Seeing the Unseen

An Android app for blind users. Open the app, tap the screen, and the phone's camera describes what it sees, shown as text and read aloud. Runs on the device, offline after first setup.

Grade 8 science project. Plan and checklist: see the Google Doc "Seeing the Unseen - Project Plan and Checklist".

## Folder layout

- `app/` - Android Studio project (Kotlin, Jetpack Compose, CameraX, TextToSpeech)
- `docs/science-fair/` - question, hypothesis, data, conclusion, and the lab notebook
- `docs/test-logs/` - timing and tester-rating logs for each test session
- `docs/privacy-policy.md` - privacy policy text for the Play Store listing

## Working rules

- Commit after each finished checklist item, with a short message that says what changed.
- Log every test result in `docs/test-logs/` the same day it happens.
- Never commit signing keys, keystores, or passwords. They are blocked by `.gitignore`.
