# Agent guidelines

## Project
- Where Good Travels is a pay-it-forward app that visualizes the ripple effect of kindness.
- Prioritize simplicity, accessibility, privacy and a frictionless user experience.
- Preserve the ability to participate anonymously.

## Technology
- Android: Kotlin, Jetpack Compose and Gradle Kotlin DSL.
- iOS: Swift and SwiftUI.
- Android is the primary platform. Defer iOS development until Android is complete and validated.
- Follow native platform conventions and prefer native capabilities where appropriate.

## Development
- Keep changes focused, simple, readable and maintainable.
- Avoid premature abstractions, unnecessary dependencies and unrelated refactoring.
- Keep business logic independent of presentation.
- Reuse existing functionality before introducing new implementations.
- Do not introduce major architectural or technology decisions without explicit approval.

## Testing
- Test changes at the appropriate level.
- Run relevant existing checks and explain any that could not be run.
- Include regression tests for bug fixes where applicable.

## Security and privacy
- Collect and retain only necessary data.
- Never commit secrets or log personal information.
- Treat location data, identities and sharing links as potentially sensitive.

## Documentation
- Keep documentation concise, accurate and up to date.
- Review [architecture.md](architecture.md) with every pull request and update it whenever relevant.
- Clearly distinguish implemented functionality from confirmed architectural decisions.
- Use GitHub Issues as the single source of truth for planned features and future work.

## Pull requests
- Keep each pull request focused on its associated issue.
- Describe changes, relevant decisions and verification performed.
- Avoid implementing functionality outside the requested scope.
