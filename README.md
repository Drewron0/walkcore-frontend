# WalkCore for Android

A Kotlin and Jetpack Compose client for tracking walking sessions. The app brings session history, user profiles and fitness goals into one interface.

## Screen flow

[AppRouting.kt](app/src/main/java/com/aaron/walkcore/route/AppRouting.kt) connects registration and login to the home screen, profile, session creation and session details. Start there to trace how the app opens a specific walk.

## Run in Android Studio

Open the repository root, sync Gradle and select the `app` configuration. Run it on an emulator or device with Android API 24 or higher.

## Connect the API

Run the [WalkCore backend](https://github.com/Drewron0/walkcore-backend) with a local PostgreSQL database. Check the Retrofit server address before testing login. The API uses port `3000` and the path `/walkcore-backend/`. An Android emulator reaches the development machine at `10.0.2.2`.

For a manual check, create a test account, add a walking session and compare the details shown in the app with the values you entered.
