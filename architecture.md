# Architecture

This is a living record of the current architecture and confirmed decisions.
Review it for every pull request and update it whenever relevant.

## Current implementation

The native Android project lives in `android/` and contains one application
module. Its single Compose activity displays the centered app name using a
Material 3 theme that follows the system light or dark setting. A Compose UI
test verifies that the app name is displayed. No product features or backend
services have been implemented.

## Technology stack

- Android: Kotlin, Jetpack Compose, Gradle Kotlin DSL and Android Studio.
- iOS: Swift, SwiftUI and Xcode.

Android is the primary development platform. iOS development is deferred
until Android is complete and validated.

The Android app uses API 26 as its minimum SDK, API 37.2 for compile SDK and
API 37 for target SDK. Dependency and plugin versions are managed in the
Gradle version catalog at `android/gradle/libs.versions.toml`.

## Core principles

- Keep business logic independent of presentation.
- Maintain a single source of truth for application state.
- Prefer native platform capabilities where appropriate.
- Introduce architectural layers only when justified by concrete requirements.
- Design for privacy, data minimization and anonymous participation.

## Open decisions

- Backend and API architecture.
- Database and persistence.
- Authentication and identity management.
- Mapping and geographical visualization providers.
- Deep linking and QR code generation.
- Infrastructure and hosting.

## Planning

GitHub Issues is the single source of truth for planned features and future work.
