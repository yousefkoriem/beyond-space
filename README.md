# Beyond Space

<p align="left">
  <img src="https://img.shields.io/badge/Flutter-Cross_Platform-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-3.x-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Firebase-Auth_%26_Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <a href="https://github.com/yousefkoriem/beyond-space/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" /></a>
</p>

A cross-platform **Flutter & Firebase** space and exoplanet exploration mobile application built for the **NASA Space Apps Challenge**. It combines interactive educational modules on exoplanet classification and discovery with gamified quizzes and Firebase authentication.

## Features

- **Firebase Authentication (`lib/auth/`):** Supports email/password, Google, Apple, GitHub, anonymous, and JWT authentication flows.
- **Exoplanet Education (`lib/education/`):** Dedicated interactive pages covering exoplanet discovery methods, classification, gas giants, and Neptunian worlds.
- **Gamified Quizzes (`lib/components/`):** Reusable multiple-choice (`mcq4`), true/false (`tf`), question progression, and star-rating reward widgets (`level_stars`, `aftereverylevel`).
- **Multi-Platform Support:** Configured for Android, iOS, and Flutter Web.

## Getting Started

```bash
# Install Flutter packages
flutter pub get

# Run on an attached device or emulator
flutter run
```

> Note: Configure your own Firebase project files (`google-services.json` / `lib/backend/firebase/firebase_config.dart`) before running authentication features.

## License

This project is licensed under the [MIT License](https://github.com/yousefkoriem/beyond-space/blob/main/LICENSE).
