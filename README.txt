TIDEBOUND ARENA - Offline Android game
=====================================
An original offline arena-survival game (not a copy of another game).
Features: 3 champions, touch controls, enemy waves, melee/tide blast, score and shards.
No internet permission is requested. Game logic and assets are bundled locally.

BUILD AN APK AUTOMATICALLY USING GITHUB (NO ANDROID STUDIO NEEDED)
1. On GitHub, create a new empty repository named Tidebound-Arena.
2. Extract this ZIP on your phone or computer.
3. Upload the CONTENTS of this folder to the repository's main branch.
   Important: include the hidden .github/workflows/android-apk.yml file/folder.
4. Open the repository's Actions tab. Select "Build Android APK".
5. If it has not started automatically, tap "Run workflow".
6. Wait for the workflow to finish successfully (green check mark).
7. Open that completed workflow run and download the artifact named
   "Tidebound-Arena-debug-APK". Extract the downloaded artifact ZIP to get
   app-debug.apk, then install that APK on your Android phone.

The GitHub workflow uses Java 17 and Gradle 8.9 to build the debug APK.
The APK is unsigned for Play Store publishing but can be installed for testing.

LOCAL BUILD (OPTIONAL)
Open this folder in Android Studio with Android SDK Platform 35 installed,
then build the app's debug APK.
