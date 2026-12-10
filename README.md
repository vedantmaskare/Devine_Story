# Devine Story — Android Studio starter

A Kotlin + Jetpack Compose dark-themed novel-reader starter project with:
- Home / discovery screen
- Search with genre filters
- Novel detail page
- Sample reader with chapter navigation and font-size control
- Local in-memory bookmarks
- Profile/settings placeholder
- Firebase Auth, Firestore and Storage dependencies ready to connect

## Open the project
1. Download and extract this ZIP.
2. Open the `DevineStory` folder in Android Studio (recent version).
3. Allow Gradle sync.
4. Run on an Android device or emulator (Android 7.0+).

## Connect Firebase
1. Create a Firebase project in the Firebase console.
2. Add an Android app with package name `com.example.devinestory`.
3. Download `google-services.json` and place it in the `app/` directory.
4. Add the Google Services Gradle plugin to the root plugin declarations and apply `com.google.gms.google-services` in `app/build.gradle.kts`.
5. Enable the Firebase products you need (Authentication / Firestore / Storage).
6. Implement Firebase repositories and security rules before storing real user data.

Firebase libraries are included, but this starter does not claim to be connected to a Firebase project yet. No Firebase credentials are included.

## Important notes
- Book catalogue and chapter text are demo content.
- Bookmarks are currently kept in memory and reset when the app process is restarted.
- No third-party novel scraping or copyrighted book content is included. Connect sources only when you have permission to use them.
- This is an original implementation inspired by common novel-reader features, not a copy of proprietary source code or branding assets.
