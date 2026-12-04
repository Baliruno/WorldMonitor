# WorldMonitor Android

Native Android project. Application ID: `com.sentongoharuna.worldmonitor`.

Build with JDK 17, Gradle 8.13 and Android SDK 36. GitHub Actions workflow: `.github/workflows/android-release.yml`.

The workflow currently creates an unsigned release AAB. A Play upload requires a signing key. Do not commit keystores or passwords. The previous app package `com.sentongoharuna.worldsituationroom` is a different Play Store application ID.
