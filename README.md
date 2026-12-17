# YouTube-style Android app

Native Android project built with Kotlin and Jetpack Compose. This starter provides a custom video discovery interface and opens selected videos in the official YouTube app using Android intents.

## Build

GitHub Actions workflow: `.github/workflows/android.yml`

Run the workflow manually from Actions or push to `main`. The debug APK is uploaded as an artifact.

## Playback note

This project does not embed or extract YouTube streams. Playback is handed off to the official YouTube app (or the device's supported handler). Search/feed data are demo content for this starter; a production YouTube Data API integration requires a valid API key and compliance with YouTube API Services Terms.
