<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Android app start and exit history icon">
</p>

<h1 align="center">Android app start and exit history</h1>

<p align="center">
  Inspect recent process starts and exits on Android 15 and later.
</p>

<p align="center">
  <img alt="Android API 35+" src="https://img.shields.io/badge/Android-API%2035%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="Language Kotlin" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&amp;logoColor=white">
  <img alt="UI Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&amp;logoColor=white">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

What happened the last time the process disappeared? Android keeps records of process starts and exits. This sample puts both histories on one screen so you can compare a launch with the events that preceded it.

## Try it

Install Android SDK Platform 35. Use a device or emulator running API 35 or later.

```sh
sh gradlew :app:installDebug
```

Open the app and check **Start history** and **Exit history**. Stop the app from system settings and launch it again. The screen requests up to four entries for each list, so a first launch may have little to show.

## Where to look

- [AppInfoRepo.kt](app/src/main/java/com/tomas/repcik/appstartinfodemo/appinforepo/AppInfoRepo.kt) reads the records from `ActivityManager` and maps them to app models.
- [MainActivity.kt](app/src/main/java/com/tomas/repcik/appstartinfodemo/MainActivity.kt) renders both histories in a scrollable Compose column.

[Read the original tutorial](https://proandroiddev.com/analyzing-app-startup-and-shutdown-in-android-15-new-update-7605369ae891)
