# ShiftSmart Mobile (UAT)

ShiftSmart is a Flutter mobile client for workforce scheduling and operations. This repository contains the UAT build variant.

## Features

The codebase includes employee and manager flows and models for shifts, attendance, jobs, sites, leave requests, employee profiles, chat, and notifications. Firebase Messaging and local notifications are integrated for notification handling.

## Requirements

- Flutter SDK and Dart SDK compatible with `pubspec.yaml`
- Android Studio or Xcode for the platform you plan to run
- The Firebase project configuration and environment values required by your deployment

## Run locally

```bash
flutter pub get
flutter run
```

Run the test suite with:

```bash
flutter test
```

## Configuration

Set up the required Firebase platform files and local environment configuration before launching the app. Do not commit credentials, private keys, or production secrets. Use test/UAT service endpoints and accounts for this build variant.

## Project structure

- `lib/models/` — workforce and scheduling data models
- `lib/providers/` — app state providers
- `lib/screens/` and `lib/widgets/` — application screens and UI
- `assets/` — app assets and map styling
- `test/` — Flutter tests

