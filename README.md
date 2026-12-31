# Where Good Travels

**Discover how far your kindness travels.**

Where Good Travels is a pay-it-forward app that makes the ripple effect
of kindness visible around the world.

## The idea

Help three people and encourage each of them to help three others.
What starts as a single act of kindness can grow into a worldwide
network of positive impact.

Through an interactive impact tree and world map, discover how your
actions inspire others, cross borders and connect people.

## Core concept

- **Pay it forward** — Help three people and inspire them to do the same.
- **Impact tree** — Visualize how individual acts of kindness multiply.
- **World map** — Discover where your kindness travels.
- **Easy sharing** — Connect acts of kindness through unique links and QR codes.
- **Anonymous participation** — Make a difference without revealing your identity.

## Technology

| Platform | Technology | Status |
| -------- | ---------- | ------ |
| Android | Kotlin, Jetpack Compose, Gradle Kotlin DSL | Initial project implemented |
| iOS | Swift, SwiftUI | Planned |

## Development

Open the `android/` directory in Android Studio, or use the Gradle wrapper
from that directory. Install Android SDK Platform 37.2 and use JDK 17 or another
JDK supported by Gradle 9.8.1. The wrapper supplies Gradle; AGP provides
built-in Kotlin support.

From `android/`, build and run the debug app with:

```shell
./gradlew assembleDebug
./gradlew installDebug
```

Run local unit tests and Android lint checks with:

```shell
./gradlew testDebugUnitTest
./gradlew lintDebug
```

Run the Compose UI test on a connected device or emulator with:

```shell
./gradlew connectedDebugAndroidTest
```

The Android app currently displays a centered placeholder with the app name
and supports the system light and dark themes. Future iOS development will
require Xcode on macOS.

## Documentation

- [Architecture](architecture.md) — Current architecture and technical decisions.
- [Agent guidelines](AGENTS.md) — Guidelines for AI coding agents.
- [GitHub Issues](https://github.com/dah-projects/where-good-travels/issues) — Feature planning, improvements and bug tracking.
