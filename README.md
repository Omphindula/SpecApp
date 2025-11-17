# SpecConnect - Local dev and Firebase emulator guide

This README contains commands and scripts to run the app locally with the Firebase Emulator or against a real Firebase project.

Important: I can't run Flutter or the Firebase emulator in this environment. The scripts below are created so you can run everything locally with one command.

Prerequisites
- Flutter SDK installed and on PATH
- Firebase CLI (firebase-tools) installed and logged in
- Android/iOS device or emulator available for `flutter run`

Quick commands

1) Fetch dependencies and run static analysis

```bash
# From the project root
flutter pub get
flutter analyze
```

2) Run the Firebase emulators (Auth + Firestore) and then run the app against them

Start the emulators in one terminal:

```bash
firebase emulators:start --only auth,firestore
```

Then in another terminal run the app (example for a connected device):

```bash
flutter run -d <device> --dart-define=USE_FIRESTORE=true --dart-define=USE_FIREBASE_EMULATOR=true
```

3) Run directly against your Firebase project (be careful, this writes to your project):

```bash
flutter run -d <device> --dart-define=USE_FIRESTORE=true
```

Automation scripts

- `scripts/run_with_emulator.sh` - Starts the emulators (background) and runs flutter with the right flags (bash)
- `scripts/run_with_emulator.ps1` - PowerShell wrapper for Windows
- `scripts/analyze_and_get.sh` - Runs `flutter pub get` and `flutter analyze`

Usage examples

```bash
# Make scripts executable
chmod +x scripts/*.sh

# Use analyzer script
scripts/analyze_and_get.sh

# Start emulator and run app (bash)
scripts/run_with_emulator.sh <deviceId?>

# Or on Windows PowerShell
./scripts/run_with_emulator.ps1 -DeviceId <deviceId>
```

Notes
- Sample/demo data seeding is disabled by default. Only enable it when explicitly running with `--dart-define=INIT_SAMPLE_DATA=true`.
- If you see permission errors in Firestore, verify your rules or use the emulator for testing.

If you want, I can add a GitHub Actions workflow that runs `flutter analyze` and optional tests on PRs. I can also add emulator-based integration tests; tell me if you want that next.
