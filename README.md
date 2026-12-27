# Study Echo

Study Echo is an Android study companion designed to help organize academic learning and revision. The project combines study workspaces with AI-assisted tutoring and locally stored study material.

## Features in the current codebase

- Subject and study setup.
- Main study dashboard.
- AI-assisted tutor workspace.
- Quiz and flashcard workspaces.
- Recall and pre-exam preparation screens.
- Local persistence using Room.
- Gemini API client integration.

## Tech stack

- Kotlin
- Android
- Jetpack Compose
- Room database
- Gemini API integration
- Gradle Kotlin DSL

## Run locally

1. Install Android Studio and a compatible Android SDK.
2. Clone the repository and open it in Android Studio.
3. Create a local `.env` file based on `.env.example` and configure the required Gemini API key using the approach expected by the project.
4. Sync Gradle.
5. Run the app on an emulator or connected Android device.

Do not commit API keys or other secrets. Keep local credentials out of version control.

## Project status

This is an evolving Android project. The repository contains the main screens, data layer, and study workflows; functionality may change as development continues.

## Author

[Ashu](https://github.com/Ashu-0143)
