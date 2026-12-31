# Agent guidelines

- Keep changes focused, simple, maintainable and consistent with native platform conventions. Avoid premature abstractions and unnecessary dependencies.
- Android is the primary platform. Defer iOS development until the Android app is complete and validated.
- Test changes at the appropriate level and run relevant existing checks. Explain any checks that could not be run.
- Protect security and privacy: minimize sensitive data, never commit secrets, and avoid logging personal information.
- Keep documentation concise and accurate. Review [architecture.md](architecture.md) for every pull request and update it whenever relevant; distinguish implemented functionality from confirmed decisions.
- Use GitHub Issues as the single source of truth for planned features and future work. Keep pull requests focused and describe their changes and verification.
