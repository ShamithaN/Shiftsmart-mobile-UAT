# ShiftSmart Mobile — UAT

## Overview

This repository contains the Flutter mobile client for ShiftSmart workforce operations. It is a standalone mobile app, not the backend. The repository name identifies the build variant; use the matching service environment and test accounts when developing.

## Application areas

The source tree contains employee and manager navigation, authentication and password recovery screens, and shared notification screens. The service layer is organized around these operational areas:

- **People and organizations:** employee, company, profile, emergency-contact, and certificate services
- **Work management:** shifts, attendance, jobs, projects, sites, and leave requests
- **Field support:** location/geocoding, file and image selection, and profile/onboarding workflows
- **Reports:** attendance and performance report services, with PDF support
- **Communication:** chat-related models and Firebase push/local notification handling

The exact screens and permissions available depend on the app role, backend response, and build variant. Treat this as a client application that requires its configured services to be useful; local startup alone does not provision an account or backend.

## Technology

- Flutter and Dart
- Provider for application state
- HTTP clients and service classes under `lib/services/`
- Firebase Core, Firebase Messaging, and local notifications
- Google Maps/location packages, file/image pickers, secure storage, and local authentication
- Flutter platform projects for Android, iOS, Linux, macOS, web, and Windows are present; confirm plugin support and required native configuration for the target you build.

## Requirements

Install a Flutter SDK compatible with `pubspec.yaml`. For mobile builds, install the Android toolchain or Xcode and CocoaPods as appropriate. Confirm toolchain readiness with:

```bash
flutter doctor
```

## Set up and run

From the repository root:

```bash
flutter pub get
flutter run
```

To choose a connected device, list available targets with `flutter devices`, then use `flutter run -d <device-id>`.

## Environment and service configuration

Before using authentication, maps, notifications, or operational workflows, configure the app for an authorized development/UAT backend. Review `lib/main.dart`, `lib/services/api_client.dart`, and the service files in `lib/services/` to identify the environment-specific settings expected by this variant. Configure Firebase for the target platform and supply local environment values through the mechanism expected by the app. Do not commit `.env` files, service-account files, signing keys, access tokens, or production credentials. Use test data and non-production services for UAT.

## Tests and analysis

```bash
flutter test
flutter analyze
```

## Code map

- `lib/main.dart` — app startup, Firebase initialization, notification setup, and role-based startup flow
- `lib/screens/` — sign-in, password recovery, and notification screens
- `lib/widgets/` — employee/manager navigation, shared layout, forms, and controls
- `lib/models/` — API and UI data models
- `lib/providers/` — session and application state
- `lib/services/` — backend-facing operations and platform integrations
- `assets/` — images and map styling
- `test/` — automated Flutter tests

## Troubleshooting

- If dependencies fail to resolve, check the installed Flutter version and run `flutter pub get` again.
- If startup fails during Firebase initialization, verify the platform-specific Firebase configuration and selected app environment.
- If a screen loads without operational data, verify the API base configuration, network access, and that the account is authorized for the selected build variant.
- If a native plugin fails to build, follow its platform setup instructions and run `flutter clean` only when needed before rebuilding.
