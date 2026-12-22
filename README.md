# ExploreLab

A Flutter learning app prototype for science lessons: users sign up, go through an onboarding flow and open lessons such as chemistry experiments, each with materials, step-by-step instructions and an embedded YouTube video.

> **Status:** Early prototype (April 2025). The sample lesson data in `assets/jsons/chemistry_experiments.json` contains two example experiments with placeholder image and video links. There is no published release.

## Features

- Splash screen and three-page onboarding (`smooth_page_indicator`)
- Email/password registration and login with Firebase Authentication; user profiles stored in Cloud Firestore
- Lessons and trainings pages that read topics from Firestore
- Lesson detail page with summary, materials, steps and an embedded YouTube player (`youtube_player_flutter`)
- Helper (`lib/dataUpload/json_upload.dart`) that uploads the lesson JSON to Firestore
- Language manager that loads translations from Firestore, and a light/dark theme manager

## Tech stack

- Flutter, Dart (SDK `^3.6.1`)
- Firebase: `firebase_core`, `firebase_auth`, `cloud_firestore`
- `provider`, `flutter_localization`, `smooth_page_indicator`, `url_launcher`, `youtube_player_flutter`

## Project structure

```text
lib/
├── core/            # locale and theme managers
├── dataUpload/      # uploads lesson JSON to Firestore
├── models/          # authentication model
├── onboarding/      # splash screen and intro pages
├── screens/         # home, lessons, trainings, Firestore service
└── userSystem/      # login and register screens
assets/
├── jsons/           # sample lesson data
└── lang/            # en / tr strings
```

## Run locally

The app is connected to a Firebase project through `lib/firebase_options.dart` and `android/app/google-services.json`. To use your own project, run `flutterfire configure`, then:

```bash
flutter pub get
flutter run
```
